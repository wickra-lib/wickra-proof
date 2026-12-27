<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/npm.svg)](https://www.npmjs.com/package/wickra-proof)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — Node.js

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for Node.js. `npm install wickra-proof` — prebuilt native binary, no system dependencies.**

Put a `report_hash` under every backtest you publish. A visitor who runs your strategy
over your candles, in Node.js or elsewhere, gets the same 64 characters; a screenshot
cannot offer that.

## Install

```bash
npm install wickra-proof     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

### Building from this repository (contributors)

```bash
npm install
npm run build   # regenerates index.js / index.d.ts and the .node addon
npm test
```

## Quick start

`strategy` is a `wickra-backtest` strategy for `BTCUSDT`, `candles` an array of
`{ time, open, high, low, close, volume }`:

```js
const { Prover } = require("wickra-proof");

const prover = new Prover();
const spec = { strategy, dataset_ref: "BTCUSDT/1h" };
const data = { BTCUSDT: candles };

const proof = JSON.parse(prover.command(JSON.stringify({ cmd: "prove", spec, data })));
console.log(proof.report_hash);

const verdict = JSON.parse(prover.command(JSON.stringify({
  cmd: "verify", proof, spec, data,
})));
// { ok: true, valid: true }
```

### Commands

When you verify an upload, show the visitor the `report` of your own `prove`: `verify`
compares the hashes and the engine version, not the figures that came with them. The
fields of each command are in
[PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope).
A refused spec does not throw, it answers `{ ok: false, error }`.

## Benchmark

A proof over 1 000 bars blocks the event loop for about 6 ms, over 5 000 for about 30,
and a `verify` for as long again, since it proves anew. A worker thread is the place for
more ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://proof.wickra.org/api/node>
- **Example:** [`examples/node/prove.js`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/node/prove.js)
- **What a proof leaves open:** [VERIFYING.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/VERIFYING.md#what-verification-does-and-does-not-attest)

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
