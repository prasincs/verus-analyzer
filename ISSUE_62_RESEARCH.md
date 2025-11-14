# Research Report: Issue #62 - Go to Definition Failure in requires/ensures

**Issue**: https://github.com/verus-lang/verus-analyzer/issues/62
**Date**: 2025-11-14
**Status**: Root cause identified, solution proposed

## Problem Statement

The "go to definition" feature fails for method calls like `Self::METHOD` within `requires` and `ensures` clauses. Interestingly, it works for:
- The `Self` keyword itself
- Function calls without `Self::` prefix

### Example (from issue)
```rust
pub proof fn lemma_level_to_dep(level: nat)
    requires
        1 <= level <= 4,
    ensures
        Self::dep_to_level(Self::level_to_dep(level)) == level,
        //    ^ go-to-def fails          ^ go-to-def fails
{
}
```

## Root Cause Analysis

### 1. Parser is Working Correctly ✓

**Location**: `crates/parser/src/grammar/verus.rs:321-441`

The parser correctly handles requires/ensures clauses:
- `requires()` function uses `expressions::expr_no_struct(p)` to parse expressions
- `ensures()` function does the same
- AST nodes `RequiresClause` and `EnsuresClause` are properly created with `exprs: Vec<Expr>`

**Conclusion**: Parsing is not the problem.

### 2. HIR Lowering is Incomplete ✗

**Location**: `crates/hir-def/src/body/lower.rs`

The `ExprCollector` converts AST expressions to HIR expressions, but:

1. **Function requires/ensures are never lowered**:
   - `lower()` function (line 52) only collects:
     - Parameters from `params`
     - Body expression from `body`
   - It never examines the function's AST node to extract requires/ensures clauses

2. **Assert requires clause is ignored** (line 689-693):
   ```rust
   ast::Expr::AssertExpr(e) => {
       let body = e.block_expr().map(|e| self.collect_block(e));
       let condition = self.collect_expr_opt(e.expr());
       // Missing: e.requires_clause() is never collected!
       self.alloc_expr(Expr::Assert { condition, body }, syntax_ptr)
   }
   ```

3. **AssertForallExpr is completely ignored** (line 699):
   ```rust
   ast::Expr::AssertForallExpr(_) => self.alloc_expr(Expr::Missing, syntax_ptr),
   ```

4. **No storage for these expressions**:
   - Searched entire `crates/hir-def/src/` directory
   - No references to `RequiresClause` or `EnsuresClause` in any HIR code
   - Function metadata (`FunctionData` in `data.rs`) doesn't store them
   - `Body` structure doesn't have fields for them

### 3. Why IDE Features Fail

**Location**: `crates/ide/src/goto_definition.rs`

The go-to-definition feature works by:
1. Finding the token at cursor position
2. Using `Semantics` to descend into macros
3. Calling `IdentClass::classify_node` to get the definition
4. This classification relies on HIR having indexed the identifier

**Problem**: Since requires/ensures expressions aren't in HIR, the identifiers within them are never indexed, so `classify_node` returns `None`.

## Proposed Solution

### Option A: Add Expressions to Body (Recommended)

Extend the HIR Body to include expressions from Verus specification clauses.

**Changes required**:

1. **Modify `Body` struct** (`crates/hir-def/src/body.rs`):
   ```rust
   pub struct Body {
       exprs: Arena<Expr>,
       pats: Arena<Pat>,
       labels: Arena<Label>,
       params: Box<[PatId]>,
       body_expr: ExprId,
       // NEW: Store specification expressions
       pub spec_exprs: SpecExprs,  // New struct defined below
   }

   #[derive(Debug, Default, Clone, PartialEq, Eq)]
   pub struct SpecExprs {
       pub requires: Vec<ExprId>,
       pub ensures: Vec<ExprId>,
       pub decreases: Vec<ExprId>,
       pub invariants: Vec<ExprId>,
       // etc.
   }
   ```

2. **Update `ExprCollector::collect()`** (`crates/hir-def/src/body/lower.rs:52-76`):
   ```rust
   pub(super) fn lower(
       db: &dyn DefDatabase,
       owner: DefWithBodyId,
       expander: Expander,
       params: Option<(ast::ParamList, impl Iterator<Item = bool>)>,
       body: Option<ast::Expr>,
       krate: CrateId,
       is_async_fn: bool,
   ) -> (Body, BodySourceMap) {
       let mut collector = ExprCollector { /* ... */ };

       // Collect function specification clauses BEFORE collecting body
       if let DefWithBodyId::FunctionId(func_id) = owner {
           collector.collect_function_specs(db, func_id);
       }

       collector.collect(params, body, is_async_fn)
   }
   ```

3. **Add `collect_function_specs()` method**:
   ```rust
   impl ExprCollector<'_> {
       fn collect_function_specs(&mut self, db: &dyn DefDatabase, func: FunctionId) {
           let func_data = db.function_data(func);
           let ast_id = func.lookup(db).id;
           let file_id = ast_id.file_id;
           let ast = ast_id.to_node(db);

           // Collect requires clauses
           for requires in ast.requires_clauses() {
               for expr in requires.exprs() {
                   let expr_id = self.collect_expr(expr);
                   self.body.spec_exprs.requires.push(expr_id);
               }
           }

           // Collect ensures clauses
           for ensures in ast.ensures_clauses() {
               for expr in ensures.exprs() {
                   let expr_id = self.collect_expr(expr);
                   self.body.spec_exprs.ensures.push(expr_id);
               }
           }

           // Similar for decreases, invariants, etc.
       }
   }
   ```

4. **Fix `AssertExpr` handling** (line 689):
   ```rust
   ast::Expr::AssertExpr(e) => {
       let body = e.block_expr().map(|e| self.collect_block(e));
       let condition = self.collect_expr_opt(e.expr());

       // NEW: Collect requires clause
       if let Some(req) = e.requires_clause() {
           for expr in req.exprs() {
               self.collect_expr(expr);
           }
       }

       self.alloc_expr(Expr::Assert { condition, body }, syntax_ptr)
   }
   ```

5. **Implement `AssertForallExpr`** (line 699):
   ```rust
   ast::Expr::AssertForallExpr(e) => {
       // Collect the forall closure
       let closure = e.closure_expr().map(|c| {
           let expr = ast::Expr::cast(c.syntax().clone()).unwrap();
           self.collect_expr(expr)
       });

       // Collect the implies expression
       let implies = e.implies_expr().map(|e| self.collect_expr(e));

       // Collect the by block
       let block = e.block_expr().map(|b| self.collect_block(b));

       self.alloc_expr(
           Expr::AssertForall { closure, implies, block },
           syntax_ptr
       )
   }
   ```

**Note**: You'll need to define `Expr::AssertForall` variant in the HIR Expr enum.

### Option B: Store in Function Metadata (Alternative)

Store requires/ensures as part of the function's metadata rather than in the body.

**Pros**:
- Architecturally cleaner (specs are part of signature, not body)
- Aligns with "typing in body doesn't invalidate globals" invariant

**Cons**:
- More extensive changes required
- Need to modify item_tree, FunctionData, and possibly type inference
- Affects how function signatures are cached

### Recommendation

**Use Option A** because:
1. Smaller scope of changes
2. Faster to implement and test
3. Follows existing patterns (e.g., default parameter values)
4. Can be refactored to Option B later if needed

## Testing Strategy

### 1. Unit Tests

**Location**: `crates/hir-def/src/body/tests.rs`

```rust
#[test]
fn lower_requires_clause() {
    check_body(
        r#"
fn foo(x: nat)
    requires x > 0,
{ }
        "#,
    );
    // Verify spec_exprs.requires is not empty
}

#[test]
fn lower_ensures_with_self_method() {
    check_body(
        r#"
impl Foo {
    fn bar() -> nat { 1 }
    fn test()
        ensures Self::bar() == 1,
    { }
}
        "#,
    );
    // Verify Self::bar is in spec_exprs.ensures
}

#[test]
fn lower_assert_requires() {
    check_body(
        r#"
fn foo() {
    assert(true) by requires x > 0, { }
}
        "#,
    );
}

#[test]
fn lower_assert_forall() {
    check_body(
        r#"
fn foo() {
    assert forall |i: nat| i < 10 implies i < 100 by { }
}
        "#,
    );
}
```

### 2. Integration Tests

**Location**: `crates/ide/src/goto_definition.rs`

Add tests at the end of the file:

```rust
#[test]
fn goto_def_self_method_in_requires() {
    check(
        r#"
struct Foo {}
impl Foo {
    fn helper() -> nat { 1 }
      //^^^^^^

    proof fn test()
        requires Self::helper$0() == 1,
    { }
}
        "#,
    );
}

#[test]
fn goto_def_self_method_in_ensures() {
    check(
        r#"
struct Foo {}
impl Foo {
    fn helper() -> nat { 1 }
      //^^^^^^

    proof fn test()
        ensures Self::helper$0() == 1,
    { }
}
        "#,
    );
}

#[test]
fn goto_def_method_chain_in_ensures() {
    check(
        r#"
struct Foo {}
impl Foo {
    fn level_to_dep(n: nat) -> nat { n }
      //^^^^^^^^^^^^
    fn dep_to_level(n: nat) -> nat { n }

    proof fn test(level: nat)
        ensures Self::dep_to_level(Self::level_to_dep$0(level)) == level,
    { }
}
        "#,
    );
}
```

### 3. Find References Tests

**Location**: `crates/ide/src/references.rs`

```rust
#[test]
fn find_refs_includes_requires_ensures() {
    check(
        r#"
impl Foo {
    fn helper$0() -> nat { 1 }
     //^^^^^^

    fn test()
        requires Self::helper() == 1,
              // ^^^^^^ reference here
        ensures Self::helper() == 1,
             // ^^^^^^ and here
    { }
}
        "#,
    );
}
```

### 4. Manual Testing

1. Build verus-analyzer with changes: `cargo build -p rust-analyzer`
2. Create test Verus project with the reproduction case
3. Test these IDE features:
   - Go to definition (F12) on `Self::method` in requires/ensures
   - Find all references (Shift+F12)
   - Hover (should show type info)
   - Rename (F2)
   - Code completion (Ctrl+Space after `Self::`)

## Implementation Checklist

- [ ] Add `SpecExprs` struct to `crates/hir-def/src/body.rs`
- [ ] Modify `Body` to include `spec_exprs` field
- [ ] Add `collect_function_specs()` method to `ExprCollector`
- [ ] Update `lower()` to call `collect_function_specs()`
- [ ] Fix `AssertExpr` to collect requires clause
- [ ] Implement `AssertForallExpr` lowering
- [ ] Add `Expr::AssertForall` variant to HIR
- [ ] Write unit tests in `body/tests.rs`
- [ ] Write integration tests in IDE crates
- [ ] Manual testing with reproduction case
- [ ] Update CHANGELOG.md
- [ ] Consider similar fixes for: decreases, invariant, recommends

## Estimated Effort

**Time**: 2-4 days for experienced contributor (familiar with rust-analyzer internals)
**Complexity**: Medium
**Risk**: Low-Medium (well-isolated change, comprehensive tests possible)

## Known Limitations

After this fix, the following will still not work (mentioned in README.md):
- Custom Verus operators (e.g., `==>`) won't have full type inference
- vstd is not scanned by default (separate issue)

These require additional work beyond HIR lowering.

## References

- Issue: https://github.com/verus-lang/verus-analyzer/issues/62
- Architecture docs: `docs/dev/architecture.md`
- Verus grammar: `crates/parser/src/grammar/verus.rs`
- Body lowering: `crates/hir-def/src/body/lower.rs`
- Go to definition: `crates/ide/src/goto_definition.rs`
- README known issues: `README.md:64` (section 2.1)
