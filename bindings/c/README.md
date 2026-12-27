<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/release.svg)](https://github.com/wickra-lib/wickra-proof/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — C / C++

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for C / C++. `cargo build -p wickra-proof-c --release` — a prebuilt shared/static library plus a generated `wickra_proof.h`, no system dependencies.**

Four C functions stamp a backtest with a hash and check the stamp of somebody else's.
The proof is a JSON string that can be pasted into the next command as it is.

## Install

```bash
# wickra-proof-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-proof/releases
# or from a checkout, into target/release/:
cargo build -p wickra-proof-c --release
```

The archives hold the C header alone. The C++ wrapper is
[`wickra_proof.hpp`](https://github.com/wickra-lib/wickra-proof/blob/main/bindings/c/include/wickra_proof.hpp)
in the repository.

## Quick start

[`examples/c/prove.c`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/c/prove.c) proves an EMA cross over twelve candles, then verifies its own proof:

```c
/* A minimal C example: prove a (spec, data) pair through the wickra-proof C ABI,
 * print the report hash, then verify the proof and assert it holds.
 *
 * The prove response is itself a JSON object, so the verify command embeds it
 * verbatim as the "proof" value — no JSON parser is needed on the C side. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include "wickra_proof.h"

static const char *SPEC =
    "{\"strategy\":{\"symbol\":\"AAA\",\"timeframe\":\"1h\","
    "\"indicators\":{\"ema_fast\":{\"type\":\"Ema\",\"params\":[3]},"
    "\"ema_slow\":{\"type\":\"Ema\",\"params\":[8]}},"
    "\"entry\":{\"cross_above\":[\"ema_fast\",\"ema_slow\"]},"
    "\"exit\":{\"cross_below\":[\"ema_fast\",\"ema_slow\"]},"
    "\"sizing\":{\"type\":\"fixed_fraction\",\"fraction\":0.95},"
    "\"costs\":{\"taker_bps\":5,\"slippage\":{\"type\":\"fixed_bps\",\"bps\":2}},"
    "\"risk\":{}},\"dataset_ref\":\"example/AAA/1h\"}";

/* A short V-shaped price path so the fast/slow EMA cross fires at least once. */
static const char *DATA =
    "{\"AAA\":["
    "{\"time\":1700000000,\"open\":120,\"high\":121,\"low\":119,\"close\":120,\"volume\":1000},"
    "{\"time\":1700003600,\"open\":120,\"high\":121,\"low\":117,\"close\":118,\"volume\":1000},"
    "{\"time\":1700007200,\"open\":118,\"high\":119,\"low\":115,\"close\":116,\"volume\":1000},"
    "{\"time\":1700010800,\"open\":116,\"high\":117,\"low\":113,\"close\":114,\"volume\":1000},"
    "{\"time\":1700014400,\"open\":114,\"high\":115,\"low\":111,\"close\":112,\"volume\":1000},"
    "{\"time\":1700018000,\"open\":112,\"high\":113,\"low\":109,\"close\":110,\"volume\":1000},"
    "{\"time\":1700021600,\"open\":110,\"high\":111,\"low\":107,\"close\":108,\"volume\":1000},"
    "{\"time\":1700025200,\"open\":108,\"high\":113,\"low\":107,\"close\":112,\"volume\":1000},"
    "{\"time\":1700028800,\"open\":112,\"high\":117,\"low\":111,\"close\":116,\"volume\":1000},"
    "{\"time\":1700032400,\"open\":116,\"high\":121,\"low\":115,\"close\":120,\"volume\":1000},"
    "{\"time\":1700036000,\"open\":120,\"high\":125,\"low\":119,\"close\":124,\"volume\":1000},"
    "{\"time\":1700039600,\"open\":124,\"high\":129,\"low\":123,\"close\":128,\"volume\":1000}]}";

/* Read a command response into a freshly malloc'd, NUL-terminated buffer using
 * the length-out protocol. Returns NULL on failure. */
static char *run(WickraProof *prover, const char *cmd) {
    int len = wickra_proof_command(prover, cmd, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        return NULL;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        return NULL;
    }
    wickra_proof_command(prover, cmd, buf, (size_t)len + 1);
    return buf;
}

int main(void) {
    WickraProof *prover = wickra_proof_new();
    if (!prover) {
        fprintf(stderr, "failed to create prover\n");
        return 1;
    }

    /* Build and run the prove command. */
    size_t prove_cap = strlen(SPEC) + strlen(DATA) + 64;
    char *prove_cmd = (char *)malloc(prove_cap);
    if (!prove_cmd) {
        wickra_proof_free(prover);
        return 1;
    }
    snprintf(prove_cmd, prove_cap, "{\"cmd\":\"prove\",\"spec\":%s,\"data\":%s}", SPEC, DATA);

    char *proof = run(prover, prove_cmd);
    if (!proof) {
        free(prove_cmd);
        wickra_proof_free(prover);
        return 1;
    }

    printf("wickra-proof %s\n", wickra_proof_version());
    const char *hash = strstr(proof, "\"report_hash\":");
    if (hash) {
        printf("proof: %.*s...\n", 30, hash);
    }

    /* Verify: the prove response is valid JSON, so it drops straight in as the
     * "proof" value. Assert the round-trip holds. */
    size_t verify_cap = strlen(proof) + strlen(SPEC) + strlen(DATA) + 64;
    char *verify_cmd = (char *)malloc(verify_cap);
    if (!verify_cmd) {
        free(proof);
        free(prove_cmd);
        wickra_proof_free(prover);
        return 1;
    }
    snprintf(verify_cmd, verify_cap,
             "{\"cmd\":\"verify\",\"proof\":%s,\"spec\":%s,\"data\":%s}", proof, SPEC, DATA);

    char *verdict = run(prover, verify_cmd);
    int ok = verdict && strstr(verdict, "\"valid\":true") != NULL;
    printf("verify: %s\n", ok ? "valid" : "INVALID");

    free(verdict);
    free(verify_cmd);
    free(proof);
    free(prove_cmd);
    wickra_proof_free(prover);

    if (!ok) {
        fprintf(stderr, "verification did not hold\n");
        return 1;
    }
    return 0;
}
```

### Surface

```c
#include "wickra_proof.h"

WickraProof *wickra_proof_new(void);
void         wickra_proof_free(WickraProof *handle);
int32_t      wickra_proof_command(WickraProof *handle,
                                  const char *cmd_json,
                                  char *out, size_t cap);
const char  *wickra_proof_version(void);
```

A prover has no settings and remembers nothing, so one handle does for any number of
proofs. Freeing `NULL` is harmless; the version string is static. The caller owns the
buffer for the answer:

```c
int32_t len = wickra_proof_command(p, cmd, NULL, 0);        /* bytes, the NUL not counted */
char *proof = malloc((size_t)len + 1);
wickra_proof_command(p, cmd, proof, (size_t)len + 1);       /* written only if it fits whole */
/* len < 0: -1 a null pointer, -2 cmd is not UTF-8, -3 a panic was caught */
```

Each of those calls runs the backtest. A proof carries the whole equity curve, so its
size grows with the candles: once you know roughly how large yours are, pass a buffer of
that size at once and save the first run. A spec that is wrong is not a negative
number but `{"ok":false,"error":...}`. The commands:
[PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope).

### Header generation

```sh
# after a change to the ABI; CI regenerates the header and compares
cbindgen --config cbindgen.toml --crate wickra-proof-c --output include/wickra_proof.h
```

## Benchmark

1.13 ms for a proof over 200 bars, 30.3 ms over 5 000, each with two indicators and for a
single call; the two-call way above takes twice that. Median of Criterion on Windows
x86-64: [BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://proof.wickra.org/api/c>
- **Examples:** [`prove.c` and `prove.cpp`](https://github.com/wickra-lib/wickra-proof/tree/main/examples/c)
- **To compute the hash without this library:** [CANONICAL.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/CANONICAL.md)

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

[cbindgen]: https://github.com/mozilla/cbindgen
