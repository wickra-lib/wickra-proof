# Wickra Proof examples

A runnable "prove then verify" example in every language. Each one proves the
same `(spec, data)` pair — an EMA-cross strategy on a short V-shaped price path
for symbol `AAA` — prints the resulting `report_hash`, then verifies the proof
against its own inputs and asserts the verdict is `valid`.

## What every example prints

```text
wickra-proof 0.2.4
report_hash: b63909002621f33009f3259fa13c194e5e7c1bf5fb81a94359d53f1318399b0d
verify: valid
```

One hash for ten languages: CI reads it from this page and holds the Rust, Python,
Node.js, Go and C# programs to it. C, C++, Java and R print only its first digits,
because they search the JSON for it instead of parsing.

Run the commands from the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Calls `prove` and `verify` on Rust types; the only one here without a JSON command. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-proof-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `prove.c` | Joins two string constants to a command and pastes the answer into the next one. |
| `prove.cpp` | Does the same with `std::string`. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-proof-c --release
dotnet run --project examples/csharp/Prove
```

| Example | What it does |
| --- | --- |
| `Prove/Program.cs` | Serializes anonymous objects with `System.Text.Json`, the candles made from twelve closes. |

## Go — `examples/go/`

```bash
cargo build -p wickra-proof-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `prove.go` | Formats the commands with `Sprintf` and unmarshals only the hash. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/prove.R
```

| Example | What it does |
| --- | --- |
| `prove.R` | Builds the candles with `vapply` and `paste0`, without a JSON package. |

## Java — `examples/java/`

```bash
cargo build -p wickra-proof-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/Prove.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Prove
```

| Example | What it does |
| --- | --- |
| `Prove.java` | Assembles the candles in a `StringBuilder`. |

## Python — `examples/python/`

```bash
pip install wickra-proof
python examples/python/prove.py
```

| Example | What it does |
| --- | --- |
| `prove.py` | Passes dicts through `json.dumps` and compares the verdict with `{"ok": True, "valid": True}`. |

## Node.js — `examples/node/`

`package.json` there takes `wickra-proof` from `../../bindings/node`, so the addon is
built first:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/prove.js
```

| Example | What it does |
| --- | --- |
| `prove.js` | Maps twelve closing prices to candles and ends in `assert.deepStrictEqual`. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/prove.html
```

| Example | What it does |
| --- | --- |
| `prove.html` | A button that proves and verifies, then shows the hash and the whole proof. |

## Example datasets

The programs carry their spec and candles in the source, so that each runs on its own.
The command line tool reads the same pair from files; what the language tests compare
themselves with is in [`../golden/`](../golden) instead.

| File | What it is |
|------|------------|
| [`data/specs/example.json`](data/specs/example.json) | the `ProofSpec` (EMA-cross on `AAA`, `1h`) |
| [`data/config.json`](data/config.json) | that spec under the key `spec`, the form `--spec` takes |
| [`data/candles/AAA.csv`](data/candles/AAA.csv) | the 12-bar V-shaped price path (`ts,open,high,low,close,volume`) |
| [`data/config.proof.json`](data/config.proof.json) | the proof of the two, indented, for `--proof` |
| [`data/proofs/example.json`](data/proofs/example.json) | the same proof in its canonical form, on one line |

```bash
cargo run -p wickra-proof-cli -- verify --proof examples/data/config.proof.json \
  --spec examples/data/config.json --data examples/data/candles/AAA.csv     # valid
```
