# Fuzzing Wickra Proof

A hash is worth something only if the same value never has two canonical forms, and if no
input brings the prover down. Four
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets look for a
counterexample.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a `ProofSpec`, in JSON and in TOML, and as a `Config`. |
| `canonicalize` | Any JSON value: canonicalizing its canonical form must give the same bytes. |
| `prove` | Arbitrary bytes as a command; the answer, error or not, must be a single line. |
| `verify_roundtrip` | Random but valid candles under a fixed strategy: proving twice must agree, and the proof must verify. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu canonicalize
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu prove
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu verify_roundtrip
```

They run until stopped. CI gives each thirty seconds:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```

A command that cannot be run is answered with `"ok":false`, a spec that cannot be read is
an `Err`. A panic in either is a finding.
