<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/nuget.svg)](https://www.nuget.org/packages/Wickra.Proof)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — C#

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for C#. `dotnet add package Wickra.Proof` — prebuilt native library, no system dependencies.**

Sign off a backtest from .NET: the report and two hashes, and a reader who has your
strategy and candles gets the same two on any other machine.

## Install

```bash
dotnet add package Wickra.Proof     # .NET 8 or later; the namespace is Wickra.Proof too
```

### Building from this repository (contributors)

```sh
cargo build -p wickra-proof-c --release     # the tests load it from target/release
dotnet test bindings/csharp
```

## Quick start

`spec.json` holds a `ProofSpec`, `data.json` the candles by symbol:

```csharp
using System.Text.Json;
using Wickra.Proof;

string spec = File.ReadAllText("spec.json");
string data = File.ReadAllText("data.json");

using var prover = new Prover();
string proof = prover.Command($$"""{"cmd":"prove","spec":{{spec}},"data":{{data}}}""");
File.WriteAllText("proof.json", proof);

using var doc = JsonDocument.Parse(proof);
Console.WriteLine(doc.RootElement.GetProperty("report_hash").GetString());
```

`GetProperty` throws when the spec was refused, because the answer then has only `ok` and
`error`. For the way back send `verify` with `proof`, `spec` and `data`, as described in
[PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope).

### What travels with the package

`Wickra.Proof.dll`, and a native prover for each platform below
`runtimes/<rid>/native/`, from which .NET loads the one it needs.

## Benchmark

`Command` asks the native side twice, once for the length of the answer, so a proof over
1 000 bars costs two backtests of about 6 ms each
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://proof.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Prove/Program.cs`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/csharp/Prove/Program.cs)
- **Fields of a spec and of a proof:** [PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md)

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
