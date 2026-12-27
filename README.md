<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/status.svg)](https://github.com/wickra-lib/wickra-proof)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codeql.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/release.svg)](https://github.com/wickra-lib/wickra-proof/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/crates.svg)](https://crates.io/crates/wickra-proof-cli)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/pypi.svg)](https://pypi.org/project/wickra-proof/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/npm.svg)](https://www.npmjs.com/package/wickra-proof)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/nuget.svg)](https://www.nuget.org/packages/Wickra.Proof)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-proof)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-proof-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-proof)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/best-practices.svg)](https://www.bestpractices.dev/projects/18844)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/provenance.svg)](https://github.com/wickra-lib/wickra-proof/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/docs.svg)](https://proof.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/verified.svg)](golden/)

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages.**

How a proof is made and checked in your language is on **[proof.wickra.org](https://proof.wickra.org)**; what the indicators of a proven strategy compute, on [docs.wickra.org](https://docs.wickra.org/Indicators-Overview).

`wickra-proof` is a thin, deterministic layer over the Wickra backtest engine.
Given a strategy spec and candle data it produces a `BacktestReport` and a
`report_hash` (blake3 over a canonical serialization). The same core logic is
callable from **Rust, Python, Node.js, WASM, C, C++, C#, Go, Java and R** over a
single JSON-over-C-ABI boundary, so the hash is identical everywhere — that
identity *is* the proof.

Stop trusting backtest screenshots. A screenshot proves nothing: numbers can be
typed, curves can be drawn. A proof has the report and two hashes, one of the report and
one of what went into it. Hand over the spec and the candles beside it, and anyone, in any
supported language, recomputes both and either matches them or doesn't. This is the foundation for
fund transparency, reproducible research and higher-order tools
([`wickra-verify`](https://github.com/wickra-lib/wickra-verify),
[`wickra-zk`](https://github.com/wickra-lib/wickra-zk)).

```rust
use wickra_proof_core::{prove, verify, ProofSpec};

// A ProofSpec is the strategy and a dataset reference; the candles are
// supplied beside it. `prove` folds the two into a report and its hashes.
let spec = ProofSpec::from_json(spec_json)?;
let proof = prove(&spec, &candles_by_symbol)?;
println!("report_hash: {}", proof.report_hash);

// Anyone with the same spec and data recomputes the same bytes, in any of
// the ten languages -- and a proof that does not recompute is not valid.
assert!(verify(&proof, &spec, &candles_by_symbol)?);
```

The same two calls from the command line, over the spec and candles shipped
in `examples/data`:

```bash
cargo run -p wickra-proof-cli -- prove \
  --spec examples/data/config.json \
  --data examples/data/candles/AAA.csv \
  --format json

cargo run -p wickra-proof-cli -- verify \
  --proof examples/data/config.proof.json \
  --spec examples/data/config.json \
  --data examples/data/candles/AAA.csv
```

## Status

**0.2.4 — the current release.** The core
([`wickra-proof-core`](crates/wickra-proof-core)), the CLI, all ten language
bindings, the byte-exact golden corpus, property + fuzz tests, benchmarks and
one runnable example per language are in place. What is planned stands in
[ROADMAP.md](ROADMAP.md); the command line tool alone comes with
`cargo install wickra-proof-cli`.

## Documentation

- [Architecture](ARCHITECTURE.md) — the core, the canonicalization boundary, the binding surface.
- Deep dives in [`docs/`](docs): [Architecture internals](docs/ARCHITECTURE.md) · [Canonicalization (normative)](docs/CANONICAL.md) · [Proof format](docs/PROOF_FORMAT.md) · [Verifying a foreign proof](docs/VERIFYING.md).
- [What a proof does not tell you](docs/VERIFYING.md#what-verification-does-and-does-not-attest) — read it before you rely on somebody else's.

## Determinism is the product

- **Canonical JSON before hashing:** keys sorted at every depth (`BTreeMap`),
  floats quantized to `1e-8` by pure decimal rounding (`{:.8}`, trailing zeros
  trimmed, whole values collapsed to their integer token so a host language's
  `1.0`-vs-`1` ambiguity can never shift the hash), no whitespace, and no
  `NaN`/`±inf` (rejected at parse time).
- **No RNG, fixed float operation order** — the same inputs always reduce to the
  same bytes.
- **`engine_version` stands in the proof** and goes into its `inputs_hash`, so another
  version of the backtest engine always changes that hash. The `report_hash` changes only
  if the result does.
- Any divergence of `report_hash` between two languages or two runs is a bug,
  caught by the byte-exact golden corpus and the canonicalize fuzz target.

## Quickstart

`--spec` takes a config file (`{ "spec": <ProofSpec> }`); `--data` a CSV or a
directory of `<SYMBOL>.csv` files. `prove` prints the `BacktestReport` and its
`report_hash`; `verify` runs the backtest again on the same spec and data and
prints `valid` only if both hashes and the engine version come out as claimed.
It does not read the `report` inside the proof: take the figures from your own
`prove`, not from the file you were sent.

## ProofSpec and Proof

A **`ProofSpec`** is what you want proven: the `strategy`, a `dataset_ref` that names the
data, and, if you want to insist on one, the `engine_version`. A **`Proof`** is what comes
out:

- **`report`** — the resulting `BacktestReport` (metrics, equity, trades).
- **`report_hash`** — the blake3 of the canonical serialization of the report.
- **`inputs_hash`** — the blake3 of strategy, `dataset_ref`, candles and engine version
  together.
- **`engine_version`** — the version of the engine that ran.

The spec and the candles are not in it. A verifier needs them from the prover or from the
source the `dataset_ref` names; if they are not the ones that were proven, the
`inputs_hash` does not match. Nothing has to be taken on trust: the verifier recomputes
and compares.

## Canonicalization and hashing

The hash is only as trustworthy as the serialization it runs over, so
canonicalization is the load-bearing contract every binding reproduces exactly
(see [`crates/wickra-proof-core/src/canonical.rs`](crates/wickra-proof-core/src/canonical.rs)):

1. Object keys sorted ascending by Unicode code point.
2. No structural whitespace.
3. Floats quantized to `1e-8` by decimal rounding, trailing zeros trimmed, whole
   values collapsed to their integer token; magnitudes at or above the point
   where the f64 ULP reaches the `1e-8` grid fall back to the shortest
   round-trippable form so canonicalization stays a fixed point.
4. `NaN`/`±inf` cannot occur.
5. Arrays keep their order; strings use the standard JSON escaping.

`blake3` over that canonical string yields the 64-hex `report_hash`. The
canonicalize fuzz target pins the fixed-point property (`canonicalize → parse →
canonicalize` yields identical bytes) across the full finite f64 range.

## Verifying a foreign proof

Any supported language can verify a proof produced by any other — that is the
whole point. Each binding exposes the same JSON-over-C-ABI command surface
(`prove` / `verify`), returns the core's canonical response verbatim, and the
cross-language golden tests assert byte-for-byte equality. A proof minted in
Python verifies in Go; a proof minted in Rust verifies in the browser over WASM.

## Engine-version pinning

Every proof names the engine it was made with. `verify` with another version of the engine
finds the proof not valid, even where the report comes out the same, because the version
is compared and is part of the `inputs_hash`. Put an `engine_version` into the `ProofSpec`,
which may also go without one, and `prove` refuses to run on any other: the answer is an
`EngineMismatch`, not a proof.

## Use in any language

A `Prover` takes one JSON command and answers with one canonical JSON object. The four
commands stand in
[`docs/PROOF_FORMAT.md`](docs/PROOF_FORMAT.md#command-envelope). The programs under
[`examples/`](examples) prove the same strategy over the same twelve candles, so they
all arrive at the same `report_hash`.

| Language | Package | README |
| -------- | ------- | ------ |
| Rust | `cargo add wickra-proof-core` | [crate](crates/wickra-proof-core) |
| Python | `pip install wickra-proof` | [python](bindings/python/README.md) |
| Node.js | `npm install wickra-proof` | [node](bindings/node/README.md) |
| WASM | `npm install wickra-proof-wasm` | [wasm](bindings/wasm/README.md) |
| C / C++ | header and library from the [releases](https://github.com/wickra-lib/wickra-proof/releases) | [c](bindings/c/README.md) |
| C# | `dotnet add package Wickra.Proof` | [csharp](bindings/csharp/README.md) |
| Go | `go get github.com/wickra-lib/wickra-proof-go` | [go](bindings/go/README.md) |
| Java | `org.wickra:wickra-proof` | [java](bindings/java/README.md) |
| R | `wickraproof` from R-universe | [r](bindings/r/README.md) |

## Project layout

```
crates/wickra-proof-core          the library: canonicalize + prove + verify
crates/wickra-proof-cli    reference CLI (prove / verify), binary `wickra-proof`
crates/proof-bench         Criterion benchmarks
bindings/{c,python,node,wasm,go,csharp,java,r}   ten-language surface
golden/                    fixed (spec, data) -> expected (report, hash)
examples/                  runnable per-language demos
fuzz/                      cargo-fuzz targets (spec parse, canonicalize, prove, verify)
```

## Building everything from source
```bash
cargo build --workspace
cargo test  --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

C, C++, C#, Go, Java and R call the library that `cargo build -p wickra-proof-c --release`
makes, so that comes before their own build; the commands are in each binding's README.

## Testing

Run the suites with the commands in
[Building everything from source](#building-everything-from-source).

- **`wickra-proof-core`** — unit tests for canonicalization (key ordering, float
  quantization, whitespace), the prove/round-trip path, changed hashes and versions,
  and the engine-version pin. The golden fixtures in `golden/` are the anchor: the
  same `(spec, data)` pair must fold to the same canonical bytes and the same
  blake3 hash here as in every binding.
- **Every binding** proves the three specs of [`golden/`](golden) and must return the
  stored proof to the byte: Python with pytest, Node with `node --test`, WASM
  with `wasm-bindgen-test`, C and C++ through `ctest`, C# with `dotnet test`,
  Go with `go test`, Java with JUnit, and R with the shipped `tests/smoke.R`
  plus the repository-level `tests/run_tests.R`.
- **`fuzz/`** — libfuzzer targets over the JSON boundary, run as a time-boxed
  smoke in CI. The goal is catching a regression in the harness, not
  discovering novel bugs; long campaigns belong on dedicated infrastructure.
- **Repository checks** — `scripts/check_version_sync.py`,
  `check_license_copies.py` and `check_readme_links.py` run in CI and assert
  what the repository ships rather than what it computes.

## Requirements

- **Rust** — workspace MSRV 1.86 (the Node binding needs 1.88).
- Optional per binding: Python 3.9+, Node.js 22+, a C toolchain + CMake, .NET 8
  SDK, JDK 22+, Go 1.23+, R ≥ 4.1.

## Benchmarks

A proof over 1 000 bars with two indicators takes about 6 ms, one over 5 000 about 30,
nearly all of it the backtest itself (Criterion, Windows x86-64). How it is measured,
and the rest of the figures: [BENCHMARKS.md](BENCHMARKS.md).

## Ecosystem

A proof is made by one engine,
[**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest), pinned to an exact
release: its version is part of what gets hashed. The strategy in a `ProofSpec` is that
project's `StrategySpec`. Two tools go on where a proof ends:

- [**wickra-verify**](https://github.com/wickra-lib/wickra-verify) — somebody sends a
  report without a hash. It compares the figures one by one, with a tolerance, and names
  the ones that are off.
- [**wickra-zk**](https://github.com/wickra-lib/wickra-zk) — a proof here needs the
  strategy and the candles in the open. There they can stay private.

Everything else from Wickra is at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). All commits are signed and DCO-signed off;
CI must be green across every language before merge.

## Security

Report vulnerabilities per [SECURITY.md](SECURITY.md). The trust model — what a
proof does and does not guarantee — is in [THREAT_MODEL.md](THREAT_MODEL.md).

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

`wickra-proof` is research and engineering tooling, not financial advice. A proof
attests only that a given report is the deterministic result of a given spec over
given data — it makes no claim about the quality, profitability or future
performance of any strategy. Trading carries risk; you are responsible for your
own decisions.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-proof">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-proof/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-proof/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-proof star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/star-history.svg">
</p>
