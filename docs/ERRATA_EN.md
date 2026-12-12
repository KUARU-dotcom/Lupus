# ERRATA to the Lupus V1.0 specification (Rust implementation)

> English translation of [`ERRATA.md`](./ERRATA.md). The Russian document is
> canonical: if the two disagree, `ERRATA.md` wins.

This document records the deliberate deviations of the Rust interpreter from
`docs/specification-v1.0.md`. Every item is an owner decision, not an
implementation defect. Where the specification and this file disagree, this
file takes priority.

## 1. Modules and import

- **Single-level import by default.** `(import senko)` imports the package
  `senko`; qualified names get the `senko/` prefix (e.g. `(senko/sqrt 25.0)`).
  The `(import (senko math))` form from the spec is kept for multi-module
  packages: the module name becomes the prefix (`math/`). V0.5 used only
  single-level imports; in V0.6 the canonical imports of `texas` and `amiya`
  use the second level (`(import (texas net) :as net)`,
  `(import (amiya async) :as async)`).
- **`:as` overrides the prefix.** `(import senko :as math)` yields `math/`.
- **`:all`** imports names without a prefix; a collision with an existing name
  is the lint error `import-collision`.
- **V0.5 packages:** native `senko` (math), `kaltsit` (files), `w` (tests).
  V0.6 adds `texas` (networking), `lappland` (fault injection) and `amiya`
  (async); `exusiai` (Tensor) is V2.0. Module error codes are named per
  package; core runtime codes come from the §6 catalogue of the spec.
- **Module lookup:** native registry → `stdlib/<name>.lupus` → directories from
  the `LUPUS_PATH` environment variable.
- **File modules** execute once (cache keyed by canonical path) and export only
  names declared with `define-public`. An import cycle is diagnosed with the
  code `import-cycle` (an extension of the §6 catalogue).

## 2. FFI

- **Python FFI is declared replaced** by native modules. The directive
  `(#lupus ffi python "...")` is diagnosed as `invalid-directive` with a hint to
  move to `(import senko)` / `(import kaltsit)` / `(import w)`. The `ffi-*`
  codes from §6.2 are never emitted in V0.5.

## 3. Errors

- **stderr always contains strict JSON** per §6.1. The `--pretty` flag prints a
  human-readable rendering of the same JSON to stderr; stdout stays clean
  program output.
- **`location` is present whenever the AST node has a span.** This covers
  `lex`/`parse` as well as `runtime`/`lint`/`type` errors raised while
  evaluating a node. `location = null` remains only for errors not tied to
  source: `io-error` before parsing/starting, spawn refusal, `no-tests-found`.
- **Strings in JSON errors** are always escaped per JSON rules; newlines in
  `message`/`context` are encoded as `\n`, not as raw characters.
- **`io-error` (phase `runtime`)** is a failure to read the main program file
  (missing or unreadable). The `unknown-module` code is reserved for `import`
  resolution only (native packages, `stdlib`, `LUPUS_PATH`).
- **New V0.5 codes** (extension of the §6.2 catalogue):
  `import-cycle`, `math-domain-error`, `const-non-literal`.
- The `match-redundant` code is not emitted: static pattern-redundancy analysis
  arrives together with the HM type checker in later versions.
- The `value-restriction` code is not emitted: the value restriction belongs to
  HM.
- `runtime/exhausted` was unused in V0.5; in V0.6 it is emitted by the kennel
  limits (see §17).

## 4. Syntax and semantics

- **A single `;` starts a comment** to the end of the line (same as `;;`).
  Otherwise the lexer would spin on a lone `;` character.
- **`nth` does not return `Option`.** By owner decision
  `(nth list index)` returns the element itself, and an out-of-range index is
  the runtime error `index-out-of-bounds`. This is a deliberate deviation from
  §2.2/§3.1.
- **Unary minus for floats** is written `(- x)` or `(- 0.0 x)`. There are no
  negative float literals in the source (the lexer parses `-3` as an integer
  but `-3.5` as the symbols `-` and `3.5`).
- **`define-const`** is semantically identical to `define` (an immutable
  binding). The `const-non-literal` lint warns when the value is not a literal.
- **Tensor** is not implemented; the types and operations arrive in V2.0 with
  the `exusiai` package.

## 5. Types and generics

- The HM type checker is absent in V0.5. Only the syntactic requirements of
  `define-public` are checked (`missing-return-type`, `missing-param-type`).
  Parameter and `defstruct` field annotations are parsed but not checked.
- **Generic struct parameters** are identifiers; case is not checked (`a`, `T`,
  `Element` are equivalent). `(Option (Node a))` in fields is parsed as a
  `type_expr` without unification.
- `Map` is stored as a list of pairs ordered by insertion; the key may be any
  comparable value except `Float`-NaN.

## 6. Misc

- The sandbox, kennel/host API and execution limits appeared in V0.6
  (see §17).
- `#lupus` directives other than those documented in the spec are recognised as
  `invalid-directive`.
