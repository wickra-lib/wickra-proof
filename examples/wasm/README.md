# Wickra Proof WASM examples

`prove.html` runs a backtest in the browser and shows its hash. Compare it with the one in
[`examples/README.md`](../README.md): it comes from the same strategy and candles, only
from another machine.

## Build

The page imports `../../bindings/wasm/pkg/wickra_proof_wasm.js`, which this makes:

```bash
wasm-pack build bindings/wasm --target web
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/prove.html>. Opened as a file the page
stays at *Loading*, because browsers load modules over HTTP only.

## Demos

| Demo | What it shows |
|------|---------------|
| `prove.html` | One button, the verdict, the hash and the proof as JSON. Change a number in `CLOSES` and the hash is another. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the npm package, which is
  built for bundlers and starts without `init()`.
- [`docs/VERIFYING.md`](../../docs/VERIFYING.md) — what the word `valid` on the page covers.
