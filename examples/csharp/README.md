# Wickra Proof examples — C#

`Prove/Program.cs` proves a backtest over twelve candles with the
[C# binding](../../bindings/csharp) and has the proof verified again. The prover it loads
comes out of your checkout:

```bash
cargo build -p wickra-proof-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Prove
```

## The examples

| Example | What it does |
|---------|--------------|
| `Prove/Program.cs` | Hands `RootElement` of the parsed proof back to `verify`; throws if the answer is not `valid`. |
