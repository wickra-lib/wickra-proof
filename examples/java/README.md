# Wickra Proof examples — Java

`Prove.java` makes a proof with the [Java binding](../../bindings/java), cuts the hash out
of it and has the whole string verified. It needs the native prover and the classes of
the binding:

```bash
cargo build -p wickra-proof-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Prove.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Prove
```

On Windows the two class paths are separated by `;`. With the released jar
`native.lib.dir` is not needed.

## The examples

| Example | What it does |
|---------|--------------|
| `Prove.java` | Has no other dependency; an `IllegalStateException` ends it if the proof does not hold. |
