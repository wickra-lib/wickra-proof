# Wickra Proof examples — Go

`prove.go` shows the two commands that matter, `prove` and `verify`, as format strings
for the [Go binding](../../bindings/go). In a checkout the binding links against a library
you stage for it:

```bash
cargo build -p wickra-proof-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_proof.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `prove.go` | Panics unless the verdict is exactly `{"ok":true,"valid":true}`. |
