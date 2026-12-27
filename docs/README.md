# Documentation

Making and checking a proof from your own language is explained at
**[proof.wickra.org](https://proof.wickra.org)**. The four pages here are the
specification behind it, for anyone who wants to reimplement or audit a hash:

- [`CANONICAL.md`](CANONICAL.md) — the rules that turn a JSON value into the bytes that
  are hashed; normative
- [`PROOF_FORMAT.md`](PROOF_FORMAT.md) — `ProofSpec`, `Proof`, and the four commands of a
  `Prover`
- [`VERIFYING.md`](VERIFYING.md) — what `valid` means, and what it does not
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — the way from a spec to its two hashes

That split is deliberate. A page describing *how the thing works* belongs where
the thing is, so a change to the mechanism and a change to its description are
reviewed together. A page describing *how to use it* belongs on the site, where
it can be versioned, searched, and read without cloning anything.

## Editing the docs

A change to `CANONICAL.md` is a change of format: every hash ever published stops
matching. It goes into one pull request with the re-blessed [`golden/`](../golden)
proofs and a word in the changelog. Pages under proof.wickra.org are edited in
[wickra-proof-site](https://github.com/wickra-lib/wickra-proof-site).
