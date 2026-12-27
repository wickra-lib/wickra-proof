<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Proof — a deterministic (spec, data) → blake3 hash, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/ci.svg)](https://github.com/wickra-lib/wickra-proof/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-proof)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-proof)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-proof/license.svg)](https://github.com/wickra-lib/wickra-proof#license)

# Wickra Proof — Java

---

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for Java. `org.wickra:wickra-proof` — prebuilt native library inside the jar, no JNI, no system dependencies.**

One class for the JVM that turns a strategy and its candles into a report with a hash, and
tells you whether a hash you were given belongs to a strategy and candles.

## Requirements

- **Java 22 or later**, where `java.lang.foreign` is final.
- `--enable-native-access=ALL-UNNAMED` on the command line, or the JVM warns about the
  native prover.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-proof</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-proof:0.2.3")
```

The jar holds the prover for every platform and unpacks yours on first use. A prover you
built yourself goes first if you name its folder: `-Dnative.lib.dir=/path/to/target/release`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-proof-c              # the tests look in target/debug
mvn -f bindings/java/pom.xml test
```

## Quick start

```java
import org.wickra.proof.Prover;

try (Prover prover = new Prover()) {
    String cmd = """
        {"cmd":"prove","spec":{"strategy":{...},"dataset_ref":"BTCUSDT/1h"},
        "data":{"BTCUSDT":[{"time":1,"open":100,"high":101,"low":99,"close":100,"volume":1000}]}}""";
    System.out.println(prover.command(cmd));
    // {"engine_version":"…","inputs_hash":"…","report":…,"report_hash":"…"}
}
System.out.println(Prover.version());
```

### API

`command` is all there is besides `close` and the static `version`. After `close` it
throws `IllegalStateException`; a spec it cannot prove does not throw, the string then
begins with `{"error":`.

### Commands

In the text block above only the `{...}` is missing, a strategy for `wickra-backtest`.
Replace `prove` by `verify` and add the `proof` to have one checked. All four commands and
their answers:
[PROOF_FORMAT.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/PROOF_FORMAT.md#command-envelope).

## Benchmark

The engine gets through roughly 150 000 to 177 000 bars a second while proving, at any
length measured. `command` lets it run twice per call, so count half of that
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-proof/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://proof.wickra.org/api/java>
- **Example:** [`examples/java/Prove.java`](https://github.com/wickra-lib/wickra-proof/blob/main/examples/java/Prove.java)
- **What `valid` stands for:** [VERIFYING.md](https://github.com/wickra-lib/wickra-proof/blob/main/docs/VERIFYING.md)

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
