<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — R

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for R. `install.packages("wickraproof", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Reproducible research for backtests: an R Markdown report can carry the hash of its own
backtest, and a referee who knits it again sees at once whether the numbers moved.

## Install

```r
install.packages("wickraproof", repos = "https://wickra-lib.r-universe.dev")
```

This compiles a little C (Rtools on Windows) and downloads the prover of the same
version.

### Building from this repository (contributors)

With these two variables set, the package links the prover you built and downloads none:

```bash
cargo build -p wickra-proof-c --release
export WKPROOF_INC="$PWD/bindings/c/include" WKPROOF_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKPROOF_LIB:$LD_LIBRARY_PATH"   # macOS: DYLD_LIBRARY_PATH, Windows: PATH
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

## Quick start

`{...}` is your strategy in the notation of `wickra-backtest`:

```r
library(wickraproof)

prover <- wkproof_new()
cmd <- paste0(
  '{"cmd":"prove","spec":{"strategy":{...},"dataset_ref":"BTCUSDT/1h"},',
  '"data":{"BTCUSDT":[{"time":1,"open":100,"high":101,"low":99,"close":100,"volume":1000}]}}'
)
cat(wkproof_command(prover, cmd), "\n")
# {"engine_version":"…","inputs_hash":"…","report":…,"report_hash":"…"}
cat(wkproof_version(), "\n")
```

### Commands

Write candle times with `format(t, scientific = FALSE)`, or R may turn a Unix time into
`1.7e+09`. The proof goes back into a `verify` command as the string it is. Fields and
answers of the four commands:
[PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope);
one that fails returns `{"error":...,"ok":false}` and raises nothing.

## Benchmark

About 1 ms for 200 candles and 30 ms for 5 000, measured on the Rust core with two
indicators ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://proof.wickra.org/api/r>
- **Example:** [`examples/r/prove.R`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/r/prove.R)
- **What the two hashes cover:** [ARCHITECTURE.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/ARCHITECTURE.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-proof/blob/main/SECURITY.md>.

## Disclaimer

`wickra-proof` is research and engineering tooling, not financial advice. A proof
attests only that a given report is the deterministic result of a given spec over
given data — it makes no claim about the quality, profitability or future
performance of any strategy. Trading carries risk; you are responsible for your
own decisions.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-proof/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-proof/blob/main/LICENSE-MIT) at your option.
