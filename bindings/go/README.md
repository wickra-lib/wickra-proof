<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-proof-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — Go

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for Go. `go get github.com/wickra-lib/wickra-proof-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

Publish a backtest from a Go service so that a reader need not believe it: with the
strategy and the candles they arrive at the hash you printed, or they do not.

## Install

```bash
go get github.com/wickra-lib/wickra-proof-go     # needs cgo and a C compiler
```

The prover for each platform is in the module. A program built for Windows needs
`wickra_proof.dll` beside it or on `PATH`; on Linux and macOS the path is linked in.

### Building from this repository (contributors)

```bash
cargo build -p wickra-proof-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_proof.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

`{...}` stands for a `wickra-backtest` strategy; a complete one is in the example linked
below:

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-proof-go"
)

func main() {
	p := wickra.New()
	defer p.Close()

	cmd := `{"cmd":"prove","spec":{"strategy":{...},"dataset_ref":"BTCUSDT/1h"},` +
		`"data":{"BTCUSDT":[{"time":1,"open":100,"high":101,"low":99,"close":100,"volume":1000}]}}`

	proof, err := p.Command(cmd)
	if err != nil {
		panic(err)
	}
	fmt.Println(proof) // {"engine_version":"…","inputs_hash":"…","report":…,"report_hash":"…"}
	fmt.Println(wickra.Version())
}
```

### Commands

`prove`, `verify`, `canonicalize` and `version`:
[PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope).
A symbol without candles or a strategy the engine cannot read leaves `err` nil; unmarshal
the answer and look for `"ok": false`. Embed the proof in a `verify` command as
`json.RawMessage` or with `%s`, without decoding it.

## Benchmark

The time follows the candles, 1.13 ms for 200 and 6.02 ms for 1 000, and hardly the
strategy: ten indicators instead of two make that 6.49 ms. `Command` does the work twice,
the first time to size its buffer. Source:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md).

## Documentation

- **Go API page:** <https://proof.wickra.org/api/go>
- **Example:** [`examples/go/prove.go`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/go/prove.go)
- **Three proofs to compare with yours:** [`golden/expected/`](https://github.com/wickra-lib/wickra-proof/tree/main/golden/expected)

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
