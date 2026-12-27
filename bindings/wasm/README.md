<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/npm.svg)](https://www.npmjs.com/package/wickra-proof-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — WASM

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for WASM. `npm install wickra-proof-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

Let the reader of a published backtest recompute its hash in the page. Strategy and
candles are on it anyway; the browser does the rest, and no server has to be believed.

The core is built with `--no-default-features`, so the backtest engine runs
**sequentially** (no rayon thread pool in the browser sandbox) and the report
and its blake3 hash are byte-identical to the native ones — the exact
cross-language golden check.

## Install

```bash
npm install wickra-proof-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # into pkg/; such a page calls await init() first
```

## Quick start

```js
import { Prover, version } from "wickra-proof-wasm";

const prover = new Prover();
const proof = JSON.parse(
  prover.command(JSON.stringify({ cmd: "prove", spec, data })),
);
// proof.report_hash / proof.inputs_hash are 64-hex blake3 digests, identical
// to the native CLI for the same (spec, data).

const verdict = JSON.parse(
  prover.command(JSON.stringify({ cmd: "verify", proof, spec, data })),
);
// { ok: true, valid: true }

console.log(version()); // the library version
```

### Commands

Fill the page's table from the `report` that `prove` returned in the browser, not from the
one you downloaded: `verify` answers for the hashes only. What each of the four commands
takes and returns is in
[PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope).
A spec the engine refuses gives `{ ok: false, error }`. `prover.free()` releases the
memory of the module.

## Benchmark

Nobody has timed it in a browser yet. Natively 1 000 bars take about 6 ms; run longer
histories in a Web Worker so that the page stays alive
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://proof.wickra.org/api/wasm>
- **A page to start from:** [`examples/wasm/prove.html`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/wasm/prove.html)
- **Why one browser hashes like another:** [CANONICAL.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/CANONICAL.md)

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
