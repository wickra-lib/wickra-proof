# Wickra Proof examples — R

`prove.R` works with the [R package](../../bindings/r), the released one or that of this
checkout:

```bash
cargo build -p wickra-proof-c --release
export WKPROOF_INC="$PWD/bindings/c/include" WKPROOF_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKPROOF_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/prove.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `prove.R` | Turns a vector of closes into candles, proves them, and stops in `stopifnot` if the proof fails. |
