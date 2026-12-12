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

## 7. V0.5-rc2: depth limits

- **`stack-depth-exceeded` (phase `runtime`).** The call depth of user
  functions and closures is limited to 10 000. Builtins and native functions do
  not count. On overflow the error is "Превышена максимальная глубина рекурсии
  (10000). Проверьте условие выхода.".
- **`nesting-too-deep` (phase `parse`, `location` with `span`).** Parenthesis
  nesting is limited to 1 000. On overflow the error is "Слишком глубокая
  вложенность скобок (>1000)."; `span` points at the opening parenthesis that
  crossed the limit.
- For legal recursion up to 10 000 calls the CLI evaluates in a separate thread
  with an enlarged stack (a tree-walk eval in a debug build spends a lot of
  stack per call). The logical limit does not change.

## 8. V0.5-rc2: arithmetic and exit

- **`integer-overflow` (phase `runtime`).** Integer `+`, `-`, `*`, `/`, `%`,
  unary `-`, `abs` and `pow` use checked operations. Overflow returns
  `integer-overflow`, not `type-mismatch` and not a panic.
- **`divide-by-zero` (phase `runtime`).** Integer `/` and `%` with a zero
  divisor give `divide-by-zero`. The overflows `MIN / -1` and `MIN % -1` give
  `integer-overflow`.
- **`invalid-exit-code` (phase `runtime`).** `(exit n)` accepts only `0..=255`;
  any other code is a runtime error and the process does not exit with it.
- **`int->float` above 2^53.** The conversion loses precision for integers
  larger than `2^53` — that is intended IEEE 754 binary64 semantics, not a bug.

## 9. V0.5-rc2: oracle differential

> **Prefix comparison of stdout for exit≠0.** V0.4.0 printed diagnostics to
> stdout, V0.5 prints JSON to stderr. For failing programs the oracle compares
> stdout by prefix (`expected.stdout.starts_with(actual.stdout)`) to ignore the
> diagnostic tail. For exit 0 the comparison is byte-for-byte. A difference in
> the tail of an error message is not caught by the differential.

- The corpus includes all `tests/golden/*.lupus` and `examples/*.lupus`; files
  with V0.5 constructs (`import`, `Map`, generics, `test`, new escapes) are
  marked SKIP. In addition 60 deterministic programs are generated (seed=42,
  42 successful / 18 failing) into `target/oracle_corpus_seed42`.

## 10. V0.5.1: audit and Unicode identifiers

- **`no-tests-found` (phase `runtime`, `location = null`).** `lupus test`
  exits with code 1 when no test is found in a file or directory. Message:
  "в <path> не найдено ни одного теста". A `test-summary` with `total=0` is not
  a success. An empty directory and a file without `(test ...)` forms are
  errors.
- **`invalid-escape` (phase `lex`, `location` with position).** An unknown
  escape sequence (e.g. `\q`) and a malformed `\u`/`\x` give `invalid-escape`.
  A lone surrogate (`\uD83D` without the low half) is also `invalid-escape`; a
  correct surrogate pair (`\uD83D\uDE00`) is assembled into one Unicode scalar
  (`😀`).
- **Exit code 2 — CLI usage error.** An unknown flag (`lupus --нет-флага`,
  `lupus run --нет-флага f.lupus`) prints plain-text usage to stderr and exits
  with code 2. This is neither a JSON language diagnostic nor code 1. Codes 0/1
  remain for success and for program/lint/test failures.
- **`Location.col` is counted in characters, `span` — in bytes.**
  `col = line[..byte].chars().count() + 1`; Cyrillic and emoji before the error
  count as one character. The byte `start`/`end` in `span` are unchanged.
- **A BOM (U+FEFF) at the start of the source is skipped.** The lexer starts
  after the BOM; a BOM in the middle of a file remains `unknown-token`.
- **§1.1 extended: IDENTIFIER accepts Unicode alphabetic (spec revision 1.1).**
  The first identifier character is `char::is_alphabetic()` or `_`; the
  continuation is alphabetic / decimal digit / `_` / `-`. Keywords stay ASCII.
  Emoji are not alphabetic and give `unknown-token` (e.g. `(define 🐺 1)`). `/`
  is not part of the identifier alphabet; qualified names (`senko/sqrt`) are
  still lexed as a single token.
- **Variable capture in loops — two semantics.** `while`: the body runs in the
  same environment, so closures see the final value of the variable (late
  binding, like Python's `while`). `for`: a fresh child environment is created
  on every iteration, so closures capture the value of their own iteration (like
  `let` in JavaScript's `for`). See §1.3 of the specification, "Variable
  capture in loops" (revision 1.1 addition).

## 11. Lexer: `/` inside the symbolic token

> **Lexer: `/` inside the symbolic token.** The lexer keeps `/` inside a
> symbolic token (`senko/sqrt` is one token), although spec §1.1 requires
> qualified names to be split in the parser (IDENT, SLASH, IDENT). The
> semantics are identical; the tokenizer refactor is deferred to V0.6.

## 12. V0.5.2: NikoGPT delta audit

- **BUG-45: combining marks only in the identifier continuation.** Mn/Mc ranges
  from the compact table (`src/unicode_marks.rs`) are allowed after the first
  character of a name but not at the start: `(define ко́фе 1)` and the NFD name
  `cafe` + U+0301 are valid, while a combining mark as the first character gives
  `unknown-token`. The source is not normalised: NFC and NFD are different
  identifiers. Full Unicode tables and NFC normalisation are V1.0 backlog
  (BUG-45). Module file names are recommended to stay ASCII to avoid depending
  on the normalisation form.
- **BUG-46: exit 2 for any CLI usage error.** A missing positional file or
  expression, extra positional arguments, a flag without a command and a bare
  invocation print plain-text usage to stderr and exit with code 2; stdout is
  empty and there is no JSON diagnostic. Unknown flags take the same path. The
  regular `--help`/`-h` remains a separate success path (usage on stdout, code
  0). Usage for errors always goes to stderr.
- **BUG-47: single-dash flags.** A token that starts with `-` and a letter
  (`-x`, `-я`) is treated as an unknown flag: usage on stderr, code 2. A lone
  `-` and `-` with a digit (`-1`) remain positional arguments.
- **BUG-48: letter tail on a number.** If an identifier-start character
  (alphabetic or `_`) immediately follows a numeric token, the lexer emits
  `unknown-token` with a position: `1a` is an error, while `1.5e3` and `2` are
  valid numbers. Space-separated `1 a` remain two tokens (e.g.
  `arity-mismatch`).
- **By design: `char::is_alphabetic()` includes Nl at the start of an
  identifier.** Characters of category Nl (e.g. `Ⅴ`) are allowed as the first
  character of a name. This matches UAX31 (ID_Start includes Nl) and Python's
  behaviour.
- **`lupus eval` and modules (#35).** `lupus eval` evaluates one expression in
  an environment with core bindings only. V0.6 adds explicit pre-import
  `lupus eval --import w,senko "<expr>"`; without the flag the behaviour is
  unchanged (see §17.5). For other module scenarios use `lupus run`.
