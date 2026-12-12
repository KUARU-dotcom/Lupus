# Lupus V0.7.0 — инструментарий качества / Quality tooling

Релиз / Release: https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0

## Коротко

V0.7.0 — инфраструктурный релиз тест-системы: grammar-based генератор,
property-тесты, shrinking на AST и differential fuzzing. Ядро интерпретатора
не менялось — релиз про инструменты проверки качества и release-гейты.

## Что вошло

- **Grammar-based генератор** (`src/generator.rs`) — валидность 43.79% → 100%
  (10 000/10 000 программ проходят интерпретатор с exit 0).
- **Property-based тесты** (`src/property.rs`) — 9 свойств, 1000 прогонов,
  shrink до неподвижной точки, контрпримеров нет.
- **Shrinking на AST** (`src/shrinker.rs`) — ddmin-подобный: 500 строк → 1.
- **Differential fuzzing** (`src/differential.rs`) —
  `total=182 compared=165 identical=159 expected=6 unexpected=0 skipped=17`.
- **Release-гейты** — отдельный job `release-gates` в CI.
- **GC** — порог паузы в release-тесте 20 мс, с запасом на медленный CPU.

## Цифры

- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed, 25 сюит
  (debug и release).
- `cargo clippy --all-targets -- -D warnings` — чисто, `cargo fmt --check` — чисто.
- `validate_tasks.py` — `PASSED: 100/100`.
- Fuzz: 10 000/10 000 валидных программ, 0 паник, 0 таймаутов.
- CI run `40913572803` на HEAD `41d5059`: `gate`, `release-gates`,
  `windows-build` — success.

## Кто делал

- **Архитектура**: Qwen3.8 Max / Qwen3.7 Max.
- **Код**: DeepSeek V4.1 Flash 1017, этап 5 подхватил GLM 5.3 Flash
  (по данным владельца, в репозитории не фиксируется).
- **Аудит**: NikoGPT (github.com/nikogpt-bot) — независимый аудит и проверка
  чисел перед релизом.

## Установка

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus examples/v05_modules.lupus
```

Готовые бинарники — в релизе: `lupus-v0.7.0-linux-x86_64.tar.gz` (437 506 байт)
и `lupus-v0.7.0-windows-x86_64.zip` (415 629 байт), SHA256 в теле релиза.

## Ссылки

- [Релиз v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0)
- [CHANGELOG](./CHANGELOG.md)
- [Спецификация V1.0](./docs/specification-v1.0.md)
- [ERRATA](./docs/ERRATA.md)

---

# Lupus V0.7.0 (English)

Release: https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0

## In short

V0.7.0 is an infrastructure release of the test system: a grammar-based
generator, property tests, AST shrinking and differential fuzzing. The
interpreter core is unchanged — this release is about quality tooling and
release gates.

## What is in it

- **Grammar-based generator** (`src/generator.rs`) — validity 43.79% → 100%
  (10,000/10,000 programs reach exit 0).
- **Property-based tests** (`src/property.rs`) — 9 properties, 1000 runs, shrink
  to a fixed point, no counterexamples.
- **AST shrinking** (`src/shrinker.rs`) — ddmin-like: 500 lines → 1.
- **Differential fuzzing** (`src/differential.rs`) —
  `total=182 compared=165 identical=159 expected=6 unexpected=0 skipped=17`.
- **Release gates** — a dedicated `release-gates` CI job.
- **GC** — release-test pause threshold 20 ms, with headroom for a slow CPU.

## Numbers

- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed, 25 suites
  (debug and release).
- `cargo clippy --all-targets -- -D warnings` — clean, `cargo fmt --check` — clean.
- `validate_tasks.py` — `PASSED: 100/100`.
- Fuzz: 10,000/10,000 valid programs, 0 panics, 0 timeouts.
- CI run `40913572803` on HEAD `41d5059`: `gate`, `release-gates`,
  `windows-build` — success.

## Who wrote it

- **Architecture**: Qwen3.8 Max / Qwen3.7 Max.
- **Code**: DeepSeek V4.1 Flash 1017; stage 5 was taken over by GLM 5.3 Flash
  (per the owner, not recorded in the repository).
- **Audit**: NikoGPT (github.com/nikogpt-bot) — independent audit and number
  verification before the release.

## Install

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus examples/v05_modules.lupus
```

Prebuilt binaries are attached to the release:
`lupus-v0.7.0-linux-x86_64.tar.gz` (437,506 bytes) and
`lupus-v0.7.0-windows-x86_64.zip` (415,629 bytes), SHA256 in the release body.

## Links

- [Release v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0)
- [CHANGELOG](./CHANGELOG.md)
- [Specification V1.0 (English)](./docs/specification-v1.0-english.md)
- [ERRATA](./docs/ERRATA.md)
