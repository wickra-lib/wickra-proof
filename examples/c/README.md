# Wickra Proof — C / C++ examples

A proof made and checked without a JSON parser: spec and candles are string constants in
`prove.c`, and the answer to `prove` is JSON already, so it goes into the `verify`
command unchanged. `prove.cpp` does it with `std::string`. Both call the functions of
[`wickra_proof.h`](../../bindings/c/include/wickra_proof.h); a C++ class around them is in
[`wickra_proof.hpp`](../../bindings/c/include/wickra_proof.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-proof-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/prove.c -I bindings/c/include -L target/release -lwickra_proof -lm -o prove
LD_LIBRARY_PATH=target/release ./prove        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/prove.c -I bindings/c/include target/release/wickra_proof.dll -lm -o prove.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `prove.c` | Finds the hash with `strstr` and checks for `"valid":true`; every buffer is freed on the way out. |
| `prove.cpp` | Keeps the commands readable with raw string literals. |
| `golden_test.c` | A test: the three proofs of [`golden/`](../../golden), made again and compared byte for byte. |

## Usage shape

Both programs return 1 when their own proof does not verify, so `ctest` notices. What the
negative return codes of `wickra_proof_command` say is in
[`bindings/c/README.md`](../../bindings/c/README.md).
