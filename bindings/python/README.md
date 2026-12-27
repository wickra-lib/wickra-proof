<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/pypi.svg)](https://pypi.org/project/wickra-proof/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — Python

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for Python. `pip install wickra-proof` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

For the results section of a notebook or a paper: print the hash of the backtest beside
its table. Whoever has the strategy and the prices can recompute it years later, with
the engine version that is written into the proof.

## Install

```bash
pip install wickra-proof     # CPython 3.9 or newer, no dependencies
```

### Building from this repository (contributors)

```sh
maturin develop --release
pytest tests -q
```

## Quick start

`strategy` is a dict for the `wickra-backtest` engine with `"symbol": "BTCUSDT"`;
`candles` a list of dicts with `time`, `open`, `high`, `low`, `close` and `volume`:

```python
import json
from wickra_proof import Prover

prover = Prover()
spec = {"strategy": strategy, "dataset_ref": "BTCUSDT/1h"}
data = {"BTCUSDT": candles}

proof = json.loads(prover.command(json.dumps({"cmd": "prove", "spec": spec, "data": data})))
print(proof["report_hash"])

verdict = json.loads(prover.command(json.dumps({
    "cmd": "verify", "proof": proof, "spec": spec, "data": data,
})))
assert verdict == {"ok": True, "valid": True}
```

### Commands

`{"cmd": "version"}` tells you the engine a proof will name; note it next to the hash,
because another release of the engine gives another `inputs_hash`. `canonicalize` returns
the very string that is hashed, which helps to find out why two hashes differ. All four
commands: [PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope).
Nothing raises on a bad spec or on text that is not JSON; you get a dict with
`"ok": False` and the reason in `"error"`.

## Benchmark

5 000 daily bars, some twenty years, are proven in about 30 ms with two indicators and
32 with ten. Hashing the report is under 5 ms of that
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://proof.wickra.org/api/python>
- **Example:** [`examples/python/prove.py`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/python/prove.py)
- **Rounding, key order, numbers:** [CANONICAL.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/CANONICAL.md)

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
