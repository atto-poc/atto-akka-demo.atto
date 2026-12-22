# Verification

This repository is verified by a zero-dependency Rust harness in `harness/`.
Run it with:

```sh
cargo test --manifest-path harness/Cargo.toml
```

The harness has four arms. Each is an independent test; arms whose optional
inputs are absent skip gracefully.

## 1. Manifest validation

`harness/src/manifest.rs` parses `.atto.pkg.toml` with a hand-rolled TOML
mini-parser and checks:

- `schema_version` is `"1"`;
- `[project] name` is `atto-akka-demo`;
- `[source] roots` contains only `src`;
- `[entrypoints] main` points at `src/main.atto`, which exists and declares
  a top-level `main` function.

## 2. Node models

`harness/src/models.rs` runs each model under `formal/` with `node` and
asserts exit code 0:

- `formal/exhaustive-supervisor.mjs` — exhaustive state-space enumeration of
  the supervision protocol;
- `formal/physical-retirement.mjs` — physical retirement/ledger model.

## 3. Z3 proofs

`harness/src/proofs.rs` runs each `formal/*.smt2` file through `z3` and
compares the sequence of results against the pinned expectation:

| file | expected results |
| --- | --- |
| `formal/retirement.smt2` | 8× unsat, 3× sat |
| `formal/supervisor-ledger.smt2` | 8× unsat, 3× sat |
| `formal/supervisor.smt2` | 5× unsat, 1× sat |

The arm skips when `z3` is not on `PATH`.

## 4. Pinned Java guest

`harness/src/guest.rs` runs the Atto sources on the pinned compiler
(`OresMain`) when `ATTO_COMPILER_CLASSES` and `ATTO_CLASSPATH_FILE` point at
a built compiler checkout. It:

- runs `OresMain --check` over the package;
- executes the manifest entrypoint `src/main.atto` and compares stdout with
  the pinned expectation (`PASS akka-supervisor`);
- executes each scenario under `tests/scenarios/` and compares stdout:
  - `tests/scenarios/supervisor-failover.atto` — supervised worker with
    restart budget and generation fencing (`PASS supervisor-failover`).

Without those environment variables the arm skips.

## CI

`.github/workflows/verification-harness.yml` runs `cargo test` on the
harness for pushes and pull requests touching the harness, tests, or formal
models.