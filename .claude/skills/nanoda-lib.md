# nanoda_lib — Lean 4 External Type Checker

## When to use this skill

Use when the user asks about:
- Understanding, using, building, or running nanoda_lib
- Lean 4 kernel type checking concepts
- Debugging or modifying the nanoda_lib codebase
- Finding soundness bugs in type checker implementations
- Working with the lean-kernel-arena benchmark framework
- Understanding Lean 4 export format (NDJSON)

---

## 1. What is nanoda_lib?

nanoda_lib is an **external type checker for Lean 4**, written in Rust. It reads NDJSON export files produced by [lean4export](https://github.com/leanprover/lean4export) and validates all declarations independently from the Lean compiler.

**Why use an external checker?**
- Proofs can be verified by a small, independent codebase (the "de Bruijn criterion")
- Trust is limited to: (1) Lean's logic being sound, (2) the checker implementation, (3) hardware/OS
- Tactics, metaprograms, the elaborator, and the compiler do NOT need to be trusted

### Data flow

```
Lean 4 source → lean4export → NDJSON file → nanoda_lib → pass/fail
```

---

## 2. Building and Running

### Build
```bash
cargo build --release
# Binary: target/release/nanoda_bin
```

### Run
```bash
# With config file:
cargo run --release -- <path_to_config.json>

# Or with stdin:
cat export.ndjson | target/release/nanoda_bin config.json
```

### Configuration file (JSON)

```json
{
    "export_file_path": "path/to/export.ndjson",
    "use_stdin": false,
    "permitted_axioms": ["propext", "Classical.choice", "Quot.sound", "Lean.trustCompiler"],
    "unpermitted_axiom_hard_error": false,
    "nat_extension": true,
    "string_extension": true,
    "num_threads": 4,
    "print_success_message": true,
    "pp_declars": ["Nat.add_zero"],
    "pp_to_stdout": false,
    "pp_output_path": "/tmp/output.txt",
    "pp_options": {
        "explicit": false,
        "universes": null,
        "notation": null,
        "proofs": false,
        "indent": 2,
        "width": 100
    }
}
```

**Key config options:**
- `export_file_path` / `use_stdin`: mutually exclusive input sources
- `permitted_axioms`: whitelist of allowed axioms (most users want propext, Classical.choice, Quot.sound, Lean.trustCompiler)
- `unpermitted_axiom_hard_error`: `true` = abort on unknown axiom, `false` = skip and only error if actually used
- `nat_extension` / `string_extension`: enable kernel extensions for Nat/String literals (most users want `true`)
- `num_threads`: parallel checking threads
- `unsafe_permit_all_axioms`: bypass axiom checking entirely (for arena use)

### Exit codes (arena integration)
- `0` = accepted (proof valid)
- `1` = rejected (proof invalid or error)
- `2` = declined (checker cannot handle this input)

### End-to-end workflow: Checking a Lean project
```bash
# 1. Build lean4export for your Lean toolchain version
# 2. Export your project
lean4export MyProject > export.ndjson
# 3. Create config.json (see above)
# 4. Run nanoda
target/release/nanoda_bin config.json
```

---

## 3. Module Map

| Module | Lines | Purpose |
|---|---|---|
| `tc.rs` | ~1400 | **Core**: type inference, definitional equality, WHNF reduction |
| `inductive.rs` | ~1600 | **Most complex**: inductive type validation, recursor generation |
| `parser.rs` | ~800 | NDJSON export format parsing (streaming) |
| `pretty_printer.rs` | ~900 | Render expressions back to Lean syntax |
| `expr.rs` | ~500 | Expression types, instantiation, abstraction |
| `level.rs` | ~350 | Universe levels and constraint solving |
| `env.rs` | ~350 | Environment, declarations, declaration checking |
| `name.rs` | ~100 | Hierarchical name representation |
| `quot.rs` | ~150 | Quotient type checking |
| `util.rs` | ~900 | Config, DAG memory management, Ptr system |
| `union_find.rs` | ~100 | Union-find for def_eq caching |

### Entry point (`main.rs`)
```
main() → Config::try_from(path) → cfg.to_export_file() → export_file.check_all_declars()
```

---

## 4. Key Data Structures

### Expr (expressions) — `src/expr.rs`
```rust
enum Expr<'a> {
    Var { dbj_idx: u16, .. },              // Bound variable (de Bruijn index)
    Sort { level: LevelPtr<'a>, .. },       // Type universe
    Const { name: NamePtr<'a>, levels: LevelsPtr<'a>, .. },  // Declaration reference
    App { fun: ExprPtr<'a>, arg: ExprPtr<'a>, .. },          // Function application
    Lambda { binder_name, binder_style, binder_type, body, .. }, // Lambda abstraction
    Pi { binder_name, binder_style, binder_type, body, .. },     // Dependent function type (forall)
    Let { binder_name, binder_type, val, body, nondep, .. },     // Let binding
    Proj { ty_name: NamePtr, idx: usize, structure: ExprPtr, .. }, // Structure projection
    NatLit { ptr: BigUintPtr, .. },         // Natural number literal
    StringLit { ptr: StringPtr, .. },       // String literal
    Local { binder_name, binder_style, binder_type, id: FVarId, .. }, // Free variable
}
```

### Level (universe levels) — `src/level.rs`
```rust
enum Level<'a> {
    Zero,
    Succ(LevelPtr<'a>, u64),              // level + 1
    Max(LevelPtr<'a>, LevelPtr<'a>, u64),  // max(l, r)
    IMax(LevelPtr<'a>, LevelPtr<'a>, u64), // imax(l, r) — special: resolves to 0 if r = 0
    Param(NamePtr<'a>, u64),               // Universe parameter variable
}
```

**IMax is critical**: `IMax(l, r)` = `Max(l, r)` unless `r` simplifies to `Zero`, then `IMax(l, r) = Zero`. This ensures `forall (x : Sort 3), True` is `Prop` (not `Sort 4`).

### Name (hierarchical names) — `src/name.rs`
```rust
enum Name<'a> {
    Anon,
    Str(NamePtr<'a>, StringPtr<'a>, u64),  // prefix.suffix_string
    Num(NamePtr<'a>, u64, u64),            // prefix.suffix_number
}
```

### Declar (declarations) — `src/env.rs`
```rust
enum Declar<'a> {
    Axiom { info: DeclarInfo },
    Quot { info: DeclarInfo },
    Theorem { info: DeclarInfo, val: ExprPtr },
    Definition { info: DeclarInfo, val: ExprPtr, hint: ReducibilityHint },
    Opaque { info: DeclarInfo, val: ExprPtr },
    Inductive(InductiveData),
    Constructor(ConstructorData),
    Recursor(RecursorData),
}

struct DeclarInfo { name, uparams, ty }
enum ReducibilityHint { Opaque, Regular(u16), Abbrev }
```

### Memory Management — `src/util.rs`
```rust
struct Ptr<A> { idx: u32, dag_marker: DagMarker, .. }
enum DagMarker { ExportFile, TcCtx }
```
- **Two-tier DAG**: `ExportFile` (persistent, from parsed export) and `TcCtx` (temporary, during type checking)
- 32-bit indices for memory efficiency
- Structural sharing via deduplication

---

## 5. Core Type Checking Algorithms

### The big picture

For each declaration in the environment:
1. Assert not already declared, no duplicate universe params
2. Assert `infer(declar.ty)` returns `Sort n` (the type is actually a type)
3. Assert no free variables in the type
4. For definitions/theorems/opaques: assert `def_eq(infer(declar.val), declar.ty)`
5. For inductives: validate constructors, generate and verify recursors
6. For quotients: verify correct types and that `Eq` exists properly

### Type Inference (`tc.rs:infer`, line ~486)

```
infer(Var)         → error (should be instantiated)
infer(Sort level)  → Sort(succ level)
infer(Const n lvls)→ env[n].type with level substitution
infer(App f arg)   → match whnf(infer f) with Pi _ body → assert def_eq(binder.type, infer arg); inst(body, arg)
infer(Lambda b bd) → assert infers_as_sort(b.type); Pi b (abstract (infer(inst bd fvar)) fvar)
infer(Pi b body)   → Sort(imax(infer_sort_of b, infer_sort_of(inst body fvar)))
infer(Let b val bd)→ assert infers_as_sort(b.type); assert def_eq(infer val, b.type); infer(inst bd val)
infer(Proj idx s)  → traverse constructor telescope, substitute params, return field type at idx
infer(NatLit _)    → Const(Nat, [])
infer(StringLit _) → Const(String, [])
infer(Local fvar)  → fvar.binder_type
```

### Definitional Equality (`tc.rs:def_eq`, line ~928)

Two expressions are definitionally equal if any of these checks succeed:

1. **Pointer/structural equality**: same object → equal
2. **Sort equality**: `Sort x == Sort y` iff `x ≤ y ∧ y ≤ x`
3. **Const equality**: same name + all levels equal by antisymmetry
4. **Free variable equality**: same identifier
5. **App congruence**: `def_eq(f1, f2) ∧ def_eq(a1, a2)`
6. **Pi/Lambda**: `def_eq(binder_types) ∧ def_eq(bodies)` (after instantiation with shared fvar)
7. **Structural eta**: structure `x` vs constructor application `T.mk args` — compare fields
8. **Unit-like equality**: single-constructor, no-field inductives with def_eq types
9. **Eta expansion**: `λ x. f x == f` (expand non-lambda side)
10. **Proof irrelevance**: any two proofs of the same Prop are equal
11. **Nat literal equality**: recursive on zero/succ structure
12. **String literal equality**: convert to `String.mk (List Char)` form
13. **Lazy delta reduction**: unfold definitions using reducibility hints, check congruence

**Performance-critical**: The order of these checks matters enormously. Lazy delta uses reducibility hints (`Abbrev` > `Regular(height)` > `Opaque`) to unfold the "cheaper" side first.

### WHNF Reduction (`tc.rs:whnf`, line ~737)

Weak Head Normal Form — reduce only the outermost "head" of the expression:

```
whnf(App(Lambda _ body, arg)) → beta reduce: inst(body, arg)
whnf(Let _ val body)          → zeta reduce: inst(body, val)
whnf(Const name levels)       → delta reduce: unfold definition, substitute levels
whnf(Proj idx structure)      → projection reduce: extract field from constructor args
whnf(App(Const(Nat.succ) n))  → nat succ: NatLit(n'+1) if n reduces to NatLit(n')
whnf(App(Const(Nat.add) x y)) → nat binop: NatLit(x'+y') if both reduce to literals
whnf(App(recursor, args))     → iota reduce: pattern match on major premise constructor
whnf(App(Quot.lift/ind, args))→ quot reduce: apply function to unwrapped quotient element
```

### Universe Level Ordering (`level.rs`)

```
leq(x, y, balance):
  Zero, _           if balance ≥ 0  → true
  _, Zero            if balance < 0  → false
  Param(i), Param(j) if i == j      → balance ≥ 0
  Succ(l1_), _                      → leq(l1_, y, balance-1)
  _, Succ(l2_)                      → leq(x, l2_, balance+1)
  Max(a,b), _                       → leq(a,y,bal) ∧ leq(b,y,bal)
  _, Max(a,b)                       → leq(x,a,bal) ∨ leq(x,b,bal)
  IMax(_, Param(p)), _              → cases(p)  // substitute p=0 AND p=succ(p)
  _, IMax(_, Param(p))              → cases(p)
  IMax(a,b) == IMax(a,b)            → balance ≥ 0
  // + IMax distribution rules for nested IMax/Max
```

**`cases(p)`**: Check `leq` holds when `p=Zero` AND when `p=Succ(p)`.

---

## 6. Inductive Types — The Hardest Part (`inductive.rs`)

Inductive type checking is the most complex module (~1600 lines). It validates:

1. **Well-formedness**: parameters, indices, constructors are properly typed
2. **Positivity**: the inductive type only appears positively in constructor arguments (prevents logical inconsistency)
3. **Universe constraints**: constructors live in appropriate universes
4. **Recursor generation**: independently construct the recursor and its rules, then verify they match the imported ones
5. **Mutual inductives**: multiple types declared together
6. **Nested inductives**: inductives that reference other inductives in their parameters

Key data structures:
```rust
struct InductiveData {
    info: DeclarInfo,
    is_recursive: bool,
    is_nested: bool,
    num_params: u16,
    num_indices: u16,
    all_ind_names: Arc<[NamePtr]>,
    all_ctor_names: Arc<[NamePtr]>,
}

struct RecursorData {
    info: DeclarInfo,
    all_inductives: Arc<[NamePtr]>,
    num_params, num_indices, num_motives, num_minors: u16,
    rec_rules: Arc<[RecRule]>,
    is_k: bool,  // subsingleton eliminator
}

struct RecRule {
    ctor_name: NamePtr,
    ctor_telescope_size_wo_params: u16,
    val: ExprPtr,  // the actual reduction rule
}
```

---

## 7. Known Soundness Bugs (from lean-kernel-arena)

These bugs were discovered in nanoda_lib and serve as important test cases:

### level-imax-leq (universe collapsing)
**Bug**: `leq_core` compared IMax arguments structurally without accounting for accumulated successor offset, incorrectly accepting `leq(imax(u,v)+1, imax(u,v))`.
**Exploit**: Create `down.{u,v} : Sort (succ (imax u v)) → Sort (imax u v)`, then use `Bool.rec` at `Sort (imax 0 0) = Prop` to prove `False`.

### level-imax-normalization (normalization bypass)
**Bug**: Level normalization drops accumulated successor offset when decomposing `imax u (param v)`, making `imax 0 v` and `succ(imax 0 v)` have identical normal forms.
**Exploit**: Create `down.{v} : Sort (succ (imax 0 v)) → Sort (imax 0 v)`, then `myProp : Prop := down.{0} Bool`. Proof irrelevance on `myProp` equates `Bool.true` and `Bool.false`.

### nat-rec-rules (recursor rule validation)
**Bug**: Checker compares imported recursor rules against themselves instead of independently constructed rules, accepting arbitrary recursor reduction behavior.
**Exploit**: Define `Nat` with a wrong `Nat.rec` succ rule that always returns `hzero`, yielding a proof of `False`.

### Pattern: How soundness bugs lead to False
1. Find an inconsistency in level comparison, reduction, or validation
2. Construct a type-collapsing function (e.g., `Sort n → Sort m` where `n > m`)
3. Use proof irrelevance or `Bool.rec` to equate distinct values
4. Derive `False` from the inconsistency

---

## 8. Testing with lean-kernel-arena

The arena is a YAML-based benchmarking framework at `lean-kernel-arena/`.

### nanoda checker config (`checkers/nanoda.yaml`)
```yaml
url: https://github.com/ammkrn/nanoda_lib
ref: master
build: |
  cargo build --release
  cat > config.json <<__END__
   {
     "use_stdin": true,
     "nat_extension": true,
     "string_extension": true,
     "unpermitted_axiom_hard_error": false,
     "unsafe_permit_all_axioms": true,
     "num_threads": 4
   }
  __END__
run: |
  target/release/nanoda_bin config.json < "$IN" || exit 1
```

### Test structure (`tests/*.yaml`)
- **Correctness tests**: `init.yaml`, `std.yaml`, `mathlib.yaml` (real libraries)
- **Exploit tests**: `level-imax-leq.yaml`, `level-imax-normalization.yaml`, `nat-rec-rules.yaml`, `bogus1.yaml`
- **Edge cases**: `constlevels.yaml`, `name-collision-tests` (via renamings)
- **Tutorial**: `tutorial.yaml` → progressive test sequence in `good/` and `bad/` subdirs

### Running the arena
```bash
cd lean-kernel-arena
nix develop  # or set up Python environment
python lka.py  # orchestration script
```

### Test format
Tests are NDJSON files (from lean4export). Each test YAML specifies:
- `description`: what the test checks
- Expected outcome: should checkers accept or reject?
- Source: git repo + module, single Lean file, or static NDJSON

---

## 9. Key Function Locations (for code navigation)

| Function | File:Line | Purpose |
|---|---|---|
| `infer` | `tc.rs:486` | Type inference |
| `def_eq` | `tc.rs:928` | Definitional equality |
| `whnf` | `tc.rs:737` | Weak head normal form reduction |
| `assert_def_eq` | `tc.rs:926` | Assert two expressions are def_eq |
| `infer_sort_of` | `tc.rs:267` | Infer and assert result is Sort |
| `check_all_declars` | `env.rs` | Entry: check all declarations |
| `check_inductive` | `inductive.rs` | Validate inductive type |
| `mk_recursors` | `inductive.rs:1291` | Construct recursors for verification |
| `leq_core` | `level.rs` | Universe level comparison |
| `Config::try_from` | `util.rs` | Parse config JSON |

---

## 10. Glossary

- **WHNF**: Weak Head Normal Form — reduce only the outermost head
- **de Bruijn index**: Bound variable representation using index (0 = innermost binder)
- **Delta reduction**: Unfold a definition to its value
- **Iota reduction**: Pattern match / recursor application
- **Eta reduction/expansion**: `f == λ x. f x`
- **Zeta reduction**: Reduce `let` expressions
- **Major premise**: The actual value being eliminated in a recursor application
- **Reducibility hint**: Controls definition unfolding order (Abbrev > Regular(height) > Opaque)
- **K-like reduction**: Iota reduction for subsingleton eliminators without exposing the constructor
- **IMax**: Universe level `max(l,r)` that collapses to 0 when `r=0` (key for Prop)

---

## 11. NDJSON Export Format — Complete Schema

Each line is a self-contained JSON object. **Every line (except `meta`) carries an index field** (`"in"`, `"il"`, or `"ie"`) that is the auto-incremented 0-based index for that entity type. These indices are used as back-references in subsequent lines.

### Index namespaces
- `"in": N` — Name index N (names are referenced by number)
- `"il": N` — Level index N
- `"ie": N` — Expr index N

**Note**: Index 0 in each namespace is always pre-defined:
- Name 0 = `Anon` (anonymous/root name)
- Level 0 = `Zero`
- Expr 0 = `Sort(0)` = `Prop`  ← **implicit, not in the file**

Actually for Exprs, index 0 is the first explicit expression in the file.

### Line types

#### Metadata (first line only)
```json
{"meta": {"exporter": {"name": "lean4export", "version": "3.1.0"},
          "format":   {"version": "3.1.0"},
          "lean":     {"githash": "abc123", "version": "4.29.0-rc2"}}}
```

#### Names
```json
{"in": 1, "str": {"pre": 0, "str": "Nat"}}      // Name 1 = Anon.Nat
{"in": 2, "num": {"pre": 1, "i": 0}}            // Name 2 = Nat.0
```
- `"str"` → `Name::Str(pre, str)`: hierarchical string component
- `"num"` → `Name::Num(pre, i)`: hierarchical number component

#### Levels
```json
{"il": 1, "succ": 0}          // Level 1 = Succ(Level 0) = 1
{"il": 2, "max":  [1, 0]}     // Level 2 = Max(1, 0)
{"il": 3, "imax": [1, 2]}     // Level 3 = IMax(1, 2)
{"il": 4, "param": 6}         // Level 4 = Param(Name 6)
```

#### Expressions
```json
{"ie": 0, "sort": 1}                                         // Sort(Level 1)
{"ie": 1, "bvar": 0}                                         // Var(de Bruijn 0)
{"ie": 2, "const": {"name": 1, "us": [0, 1]}}               // Const(Name 1, levels [0,1])
{"ie": 3, "app":  {"fn": 2, "arg": 1}}                       // App(Expr 2, Expr 1)
{"ie": 4, "forallE": {"name": 5, "type": 0, "body": 1, "binderInfo": "default"}}  // Pi
{"ie": 5, "lam":    {"name": 5, "type": 0, "body": 1, "binderInfo": "default"}}   // Lambda
{"ie": 6, "letE":   {"name": 5, "type": 0, "value": 1, "body": 2, "nondep": false}}
{"ie": 7, "proj":   {"typeName": 1, "idx": 0, "struct": 3}}  // Proj
{"ie": 8, "natVal": "42"}                                    // NatLit (string-encoded!)
{"ie": 9, "strVal": "hello"}                                 // StringLit
```

**`binderInfo` values**: `"default"` | `"implicit"` | `"strictImplicit"` | `"instImplicit"`

#### Declarations (no index field — these are the final declarations)
```json
// Axiom
{"axiom": {"name": 1, "levelParams": [], "type": 0, "isUnsafe": false}}

// Theorem
{"thm": {"name": 1, "levelParams": [2], "type": 4, "value": 7}}

// Definition
{"def": {"name": 1, "levelParams": [], "type": 2, "value": 3,
         "hints": "abbrev",              // or {"regular": 5} or "opaque"
         "safety": "safe",              // or "unsafe" or "partial"
         "all": [1]}}                   // mutual group names

// Opaque
{"opaque": {"name": 1, "levelParams": [], "type": 0, "value": 1, "isUnsafe": false}}

// Quotient primitive
{"quot": {"name": 1, "levelParams": [2], "type": 4, "kind": "type"}}
// quot kind values: "type" | "ctor" | "lift" | "ind"

// Inductive (one object per mutual block — contains all types + ctors + recs)
{"inductive": {
  "types": [{
    "name": 1, "levelParams": [2], "type": 0,
    "all": [1],           // all inductive names in mutual block
    "ctors": [3, 4],      // constructor name indices
    "isRec": true, "isReflexive": false,
    "numParams": 1, "numIndices": 0, "numNested": 0,
    "isUnsafe": false
  }],
  "ctors": [{
    "name": 3, "levelParams": [2], "type": 5,
    "isUnsafe": false,
    "numParams": 1,        // parameters (shared with inductive)
    "numFields": 2,        // actual constructor fields
    "induct": 1            // name index of the parent inductive
  }],
  "recs": [{
    "name": 6, "levelParams": [2, 7], "type": 8,
    "isUnsafe": false, "k": false,
    "numParams": 1, "numIndices": 0, "numMotives": 1, "numMinors": 2,
    "all": [1],
    "rules": [{"ctor": 3, "nfields": 2, "rhs": 9}]
  }]
}}
```

### Minimal valid export (copy-paste template)
```ndjson
{"meta":{"exporter":{"name":"lean4export","version":"3.1.0"},"format":{"version":"3.1.0"},"lean":{"githash":"abc","version":"4.29.0-rc2"}}}
{"in":1,"str":{"pre":0,"str":"myDef"}}
{"in":2,"str":{"pre":0,"str":"x"}}
{"ie":0,"sort":0}
{"bvar":0,"ie":1}
{"forallE":{"binderInfo":"default","body":0,"name":2,"type":0},"ie":2}
{"lam":{"binderInfo":"default","body":1,"name":2,"type":0},"ie":3}
{"def":{"all":[1],"hints":{"regular":0},"levelParams":[],"name":1,"safety":"safe","type":2,"value":3}}
```
This defines `myDef : Prop → Prop := fun x => x`.

---

## 12. Real `def_eq` Control Flow (from `tc.rs:928`)

The actual execution order in nanoda (not the textbook description):

```
def_eq(x, y):
  1. def_eq_quick_check(x, y)          ← pointer equality, sort equality, nat lit equality
     → if Some(result), return early

  2. whnf_no_unfolding_cheap_proj(x)   ← beta/zeta/proj reduction, NO delta
     whnf_no_unfolding_cheap_proj(y)   ← produces x_n, y_n

  3. bool true fast-path:              ← if y_n = Bool.true and x_n also reduces to Bool.true → true

  4. def_eq_quick_check(x_n, y_n)      ← repeat quick check on reduced forms

  5. proof_irrel_eq(x_n, y_n)          ← if both infer as Sort(0), check types are def_eq

  6. lazy_delta_step(x_n, y_n):
     → FoundEqResult(b): return b      ← delta unfolded and found answer (or congruence hit/miss)
     → Exhausted(x_n, y_n):            ← delta couldn't make progress
         a. def_eq_const(x_n, y_n)     ← same name + antisymm level equality
         b. def_eq_local(x_n, y_n)     ← same fvar id + type def_eq
         c. def_eq_proj(x_n, y_n)      ← same idx + structure def_eq
         d. whnf_no_unfolding(x_n)     ← try more reduction (iota, eta, etc.) without delta
            whnf_no_unfolding(y_n)
            → if changed, recurse def_eq
         e. def_eq_app               ← unfold apps, check f1==f2 and all args
         f. try_eta_expansion         ← λ x. f x  ==  f
         g. try_eta_struct            ← struct vs constructor application
         h. try_string_lit_expansion  ← StringLit "ok" == String.mk (List.cons ...)
         i. def_eq_unit               ← unit-like equality (single ctor, no fields)

  7. If result = true: cache in tc_cache.eq_cache (union-find)
```

**Key insight**: `lazy_delta_step` uses reducibility hints to decide **which side to unfold first**:
- `Abbrev` > `Regular(higher height)` > `Regular(lower height)` > `Opaque`
- If both sides are the same definition → congruence check (args pairwise def_eq)
- Congruence failures are **cached** — this is a critical performance optimization

---

## 13. Practical Debugging Guide

### Reading panic messages
```
panicked at src/tc.rs:926:71: assertion failed: self.def_eq(u, v)
```
This is `assert_def_eq` — the declaration's value doesn't type-check against its stated type.

Stack frames tell you which declaration kind failed:
- `check_declar_info` in stack → type of declaration is not a Sort
- `check_declar` (definition/theorem) → value doesn't match type
- `assert_nonnested_recursors_def_eq` → recursor rules don't match constructed rules
- `check_inductive` → inductive structure is malformed

### Diagnosing "which declaration failed"
Add `RUST_BACKTRACE=full` for more detail, or add `"print_success_message": true` and watch progress. The panic message doesn't name the failing declaration — to find it, binary-search the export file (truncate it progressively until you find the last accepted declaration).

### Common mistakes when writing NDJSON by hand
| Mistake | Symptom |
|---|---|
| Using `"ax"` instead of `"axiom"` | Parse error: "no variant of enum ExportJsonVal found" |
| Forgetting `"in":N` / `"ie":N` index fields | Parse error or wrong back-references |
| `bvar` de Bruijn index wrong (off by 1) | `assert_def_eq` panic during type check |
| `"natVal"` must be a **string**, not a number | Parse error |
| Declaration missing from `"all"` list | May panic during inductive checking |
| `"hints"` wrong format | Use `"abbrev"`, `"opaque"`, or `{"regular": N}` |

### Testing a hypothesis without lean4export
Write a minimal NDJSON by hand:
1. Start from the template in §11
2. Build up declarations step by step
3. Run: `cat export.ndjson | ./target/release/nanoda_bin config.json`
4. If it panics, the last declaration added is the culprit
