# TopN on Index Walkthrough

This note is a living walkthrough for the `TopNOnIndexRule` path. It is intentionally example-driven:
start from one concrete SQL statement, bind each optimizer step to that example, and append more cases
later instead of rewriting the whole note.

## Why this note exists

The `topn-on-index-order` fix is easy to forget if we only remember the abstract rule:

- an equality predicate can "peel off" an index prefix
- the proof prefix should help us decide whether an index can satisfy an order
- the proof prefix must not be written back into the user-visible `TopN.order`

That sounds simple, but the full flow crosses planner, logical optimization, scan rewriting, and batch
physical planning. This note keeps those pieces in one place.

## Running example

Use one stable example for the main walkthrough:

```sql
create table t1 (a int, b int);
create index idx1 on t1(a, b desc);

select * from t1
where a = 1
order by b desc
limit 2 offset 1;
```

Use the following rows when reasoning about the result:

| a | b |
|---|---|
| 1 | 100 |
| 1 | 90 |
| 1 | 80 |
| 1 | 70 |
| 2 | 999 |

After filtering `a = 1`, the remaining rows are ordered by `b desc` as:

```text
(1, 100), (1, 90), (1, 80), (1, 70)
```

Applying `limit 2 offset 1` returns:

```text
(1, 90), (1, 80)
```

The important mental model is:

1. The index order is physically `(a asc, b desc)`.
2. The predicate `a = 1` fixes the first index column to a constant.
3. Inside that fixed sub-range, the user still only asked for `b desc`.
4. The optimizer may use the fixed prefix to prove that the index scan already provides `b desc`.
5. The optimizer must not rewrite the user's `TopN.order` from `[b desc]` to `[a asc, b desc]`.

## End-to-end flow

### 1. Planner creates `LogicalTopN`

Entry point: `src/frontend/src/planner/query.rs`

`Planner::plan_query` builds a `LogicalTopN` whenever a query has both `ORDER BY` and `LIMIT` or
`OFFSET`.

```rust
if limit.is_some() || offset.is_some() {
    ...
    plan = if order.column_orders.is_empty() {
        LogicalLimit::create(plan, limit, offset)
    } else {
        LogicalTopN::create(plan, limit, offset, order.clone(), with_ties, vec![])?
    }
}
```

For the running example, the user-visible order at this point is simply:

```text
[b DESC]
```

That order is the one we need to preserve all the way down.

### 2. Logical optimization runs `TopNOnIndexRule`

Entry point: `src/frontend/src/optimizer/logical_optimization.rs`

The relevant stage is:

```rust
OptimizationStage::new(
    "TopN/SimpleAgg on Index",
    vec![
        TopNProjectTransposeRule::create(),
        TopNOnIndexRule::create(),
        MinMaxOnIndexRule::create(),
    ],
    ApplyOrder::TopDown,
)
```

`TopNOnIndexRule` only fires on:

- a `LogicalTopN`
- whose input is a `LogicalScan`
- with a non-empty requested order

The rule first tries the table primary key path and then the secondary-index path.

### 3. `prepare_scan_for_predicate` widens the scan and records the fixed prefix

Entry point: `src/frontend/src/optimizer/rule/top_n_on_index_rule.rs`

The first important helper is:

```rust
let (scan_for_index, output_len, _output_col_map, prefix) =
    Self::prepare_scan_for_predicate(logical_scan);
```

This does four things:

1. It remembers the original output width as `output_len`.
2. It widens the scan to `required_col_idx` if predicate columns are not already projected.
3. It builds `output_col_map`, which maps table column indexes to scan output positions.
4. It builds `prefix`, the set of equality-constrained columns in both directions.

The scan widening matters because `required_col_idx` is not the same as `output_col_idx`.
`required_col_idx` is built in `src/frontend/src/optimizer/plan_node/generic/table_scan.rs` by
starting from `output_col_idx` and appending predicate columns:

```rust
let mut required_col_idx = output_col_idx.clone();
let predicate_col_idx = predicate.collect_input_refs(table_catalog.columns().len());
predicate_col_idx.ones().for_each(|idx| {
    if !required_col_idx.contains(&idx) {
        required_col_idx.push(idx);
    }
});
```

For the running example:

- `output_col_idx` is `[a, b]` for `select *`
- `required_col_idx` is also `[a, b]`
- if the query were `select b ... where a = 1 order by b desc`, then `output_col_idx` would be
  `[b]` but `required_col_idx` would still include `a`

The prefix for `a = 1` is recorded as both `a asc` and `a desc`, because once a column is fixed to
a constant, its direction no longer matters for order satisfaction.

### 4. `indexes_satisfy_order_with_prefix` peels the fixed prefix off the index order

Entry point: `src/frontend/src/optimizer/plan_node/logical_scan.rs`

For each candidate index, `indexes_satisfy_order_with_prefix` walks its key order from left to right:

1. consume as many leading index columns as are fixed by the equality prefix
2. compare the remaining order with the requested order
3. keep the index if the remaining order satisfies the request

For the running example:

- index order: `[a asc, b desc]`
- equality prefix from the predicate: `{a asc, a desc}`
- remaining order after peeling the fixed prefix: `[b desc]`

Since `[b desc]` satisfies the user's requested order `[b desc]`, the index is a valid candidate.

This is the key idea of the rule: the fixed prefix is used as a proof artifact, not as a new user
requirement.

### 5. `to_index_scan_if_index_covered` checks coverage with `required_col_idx`

Entry point: `src/frontend/src/optimizer/plan_node/logical_scan.rs`

Once an index candidate satisfies the order proof, the rule still needs to make sure the index can
cover every column the scan really needs:

```rust
if self
    .required_col_idx()
    .iter()
    .all(|x| p2s_mapping.contains_key(x))
{
    ...
}
```

Coverage is checked against `required_col_idx`, not just `output_col_idx`.

That detail matters for queries such as:

```sql
select b from t1 where a = 1 order by b desc limit 2 offset 1;
```

Even though the final output only needs `b`, the scan still needs `a` while it is proving the fixed
prefix and applying the predicate. The extra `Project` is added later, not here.

### 6. `finish_top_n` swaps the input but preserves the original `TopN.order`

Entry point: `src/frontend/src/optimizer/rule/top_n_on_index_rule.rs`

This helper is the semantic heart of the fix:

```rust
let top_n = logical_top_n.clone_with_input(input);
if scan_output_len == output_len {
    top_n.into()
} else {
    LogicalProject::with_out_col_idx(top_n.into(), 0..output_len).into()
}
```

Two invariants are important here:

1. only the `TopN` input changes
2. the requested `TopN.order` stays exactly as the user asked for it

If the scan was widened to include predicate columns, `finish_top_n` places a `LogicalProject`
*above* the `TopN`, not below it. `TopN` may still need those extra columns while preserving order.

### 7. What the old bug did

Before the fix, the rule effectively treated the proof prefix as part of the user-visible order.
For the running example, it turned:

```text
[b DESC]
```

into:

```text
[a ASC, b DESC]
```

That looked harmless because `a = 1`, but it changed what later phases thought the `TopN` promised.
Downstream order enforcement then compared:

- parent requirement: `[b DESC]`
- advertised `BatchTopN` output order: `[a ASC, b DESC]`

and could fail to match them precisely, which introduced a redundant `BatchSort` above the
`BatchTopN`.

The fixed prefix belongs in the feasibility proof, not in the persisted `TopN.order`.

### 8. Batch planning can now collapse `TopN` to `Limit`

Entry points:

- `src/frontend/src/optimizer/plan_node/batch_topn.rs`
- `src/frontend/src/optimizer/plan_node/batch_limit.rs`

The batch physical layer now checks all provided input orders:

```rust
if input.orders().iter().any(|o| o.satisfies(&self.core.order))
```

This matters because a scan can expose equivalent provided orders after peeling an equality prefix.
For example, an index-backed scan may effectively provide both:

```text
[a ASC, b DESC]
[b DESC]
```

Checking only the canonical order would miss the second one and keep a `BatchTopN` unnecessarily.

For non-`WITH TIES` queries:

- if the input already satisfies the requested order, `BatchTopN` can become `BatchLimit`
- `BatchLimit::new` preserves the input's provided orders, so later phases do not lose the proof

For the running example in distributed mode, the plan shape becomes:

```text
BatchLimit { limit: 2, offset: 1 }
└─BatchExchange { order: [idx1.b DESC], dist: Single }
  └─BatchLimit { limit: 3, offset: 0 }
    └─BatchScan { table: idx1, scan_ranges: [idx1.a = Int32(1)], ... }
```

The same pattern is covered by planner regressions in
`src/frontend/planner_test/tests/testdata/input/index_selection.yaml`.

### 9. Why `WITH TIES` is different

SQL example:

```sql
select * from t1
where a = 1
order by b desc
fetch next 2 rows with ties;
```

`WITH TIES` means rows tied with the boundary row must also be returned. A plain `Limit` cannot
express that semantics, so the distributed path keeps a global `BatchTopN`.

That is why `batch_topn.rs` uses:

```rust
let exchange_order = if self.core.limit_attr.with_ties() {
    Order::any()
} else {
    self.core.order.clone()
};
```

For `WITH TIES`:

- the local phase may still perform a partial `TopN`
- the exchange does not claim a final user-visible order
- the global phase keeps `BatchTopN` and re-evaluates ties correctly

### 10. Why `OFFSET` and widened output need extra care

Two easy-to-forget variants are covered by regressions:

1. point-get plus `OFFSET`
2. output-column pruning plus `OFFSET`

The second variant looks like:

```sql
create table t (c int, b int, a int);
create index idx on t(a, b desc, c desc);

select b from t
where a = 1
order by b desc, c desc
limit 2 offset 1;
```

This case proves two separate details:

1. the scan still needs hidden columns such as `a` and `c` while proving order and applying the
   predicate
2. the final `Project` must stay above the `TopN` or `Limit`, not below it

### 11. Debugging checklist

When this path breaks again, start from a concrete SQL statement and ask these questions in order:

1. What is the user-visible requested order?
2. Which index columns are fixed by equality predicates?
3. What does `required_col_idx` contain?
4. Does `indexes_satisfy_order_with_prefix` peel the correct prefix?
5. Does `to_index_scan_if_index_covered` fail because the index misses a required column?
6. After `finish_top_n`, is the `TopN.order` still the original user order?
7. In batch mode, does `input.orders()` contain an equivalent suffix order that should satisfy the request?
8. Is `WITH TIES` forcing the global phase to stay as `BatchTopN`?

Useful regression files:

- `src/frontend/planner_test/tests/testdata/input/index_selection.yaml`
- `src/frontend/planner_test/tests/testdata/output/index_selection.yaml`
- `src/frontend/planner_test/tests/testdata/output/order_by.yaml`
- `src/frontend/planner_test/tests/testdata/output/functional_dependency.yaml`

## How to extend this note

Keep the running example above stable. When adding a new case, append a new subsection instead of
rewriting the main flow.

For each new subsection, prefer this template:

1. SQL
2. Small sample data
3. Expected sorted rows after filtering
4. Key code paths
5. Final plan shape
6. What invariant the case is testing

Good candidates for future additions:

- reviewer comments from `topn-on-index-order`
- more `WITH TIES` examples with duplicate boundary keys
- multi-point-get or non-singleton distributed cases
- examples where coverage fails and the rule intentionally gives up
