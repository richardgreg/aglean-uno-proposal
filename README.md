# Understanding & Proposed First Contribution of Aglean

This is my mental model and a concrete proposal for Aglean development. **Corrections very welcome**, especially where I've guessed.*

> **Caveat.** I'm working from the EPF project description plus research into leanSpec and the lean-client ecosystem. I haven't seen the (private) `aglean` repo.

## What aglean is

- Aglean is both a Python lean consensus client (it already syncs on a local devnet) **and** an AI-driven cross-language generation framework layered on top. The framework is the novel part; the client is the baseline it operates on.

- **LeanSpec is the source of truth.** It's the executable Python spec *and* the fixture generator (`fill` → consensus test vectors). aglean implements that spec and verifies against those fixtures.

- **Current state:** a *one-shot client-porting demo*, single baseline, ported across languages.

- **EPF Goal:** Turn it into a client-diversity engine with interchangeable implementation subsystem permutations (storage, sync, etc) that hold protocol behaviour constant while varying language and architecture

---

## System & workflow (as I understand it)

```mermaid
flowchart TD
    classDef exists fill:#e6f7e6,stroke:#2e7d32,color:#000;
    classDef target fill:#fff3e0,stroke:#e65100,color:#000;

    LS["leanSpec — executable Python spec (source of truth)<br/>• protocol: state transition · 3SF-mini fork choice · SSZ types · p2p<br/>• fixture generator: fill → consensus test vectors"]:::exists

    BASE["aglean baseline client (Python)<br/>working · syncs on local devnet"]:::exists
    GEN["AI cross-language generation"]:::exists

    PERM["Permutation layer — EPF WORK<br/>common subsystem interfaces<br/>+ storage / sync / … axes"]:::target

    VER["Verification harness<br/>1. run vs leanSpec fixtures → assert identical state roots<br/>2. local devnet sync → interop check"]:::exists

    OUT["Client-diversity matrix — EPF GOAL<br/>protocol-identical, architecturally & linguistically diverse clients"]:::target

    LS -- spec --> BASE
    LS -- fixtures --> VER
    BASE --> GEN
    PERM -- subsystem choices --> GEN
    GEN -- "generated permutation" --> VER
    VER -- pass --> OUT
    VER -- "divergence = bug" --> GEN
```

*Green = exists today · Orange = the EPF work / target.*

---

## Proposed first contribution: make **storage** the first interchangeable axis

I'd start with storage as it is the most ideal to test the permutation thesis:

- A different backend must produce the same state-root and fork choice outputs
- Run the same leanSpec fixtures + devnet sync on backend A vs. backend B and assert identical state roots. The axis should be genuinely interchangeable and divergence means there is a bug.. It must adhere to the root equalit check: **stability / reproducibility of generated clients**

**Profile of the work**
1. Define a **backend-neutral** storage interface (no backend leaking into trait names or error types).
2. Re-express the domain tables (state, blocks, fork-choice checkpoints, pending blocks) against that interface.
3. Provide **≥2 backends** (the existing one + an in-memory implementation (cheapest second backend, easiest to make deterministic)).
4. Wire **root-equality verification across permutations** as the reproducibility harness.

## Questions for you
1. By **"subspec permutation"**, do you mean swappable *implementation* subsystems (storage / sync) with protocol behavior held constant or something closer to leanSpec's own subspecs (e.g. `poseidon1`)?
2. Is the AI codegen meant to permute across **architectures**, across **languages**, or both?
3. Does **storage-as-first-axis** match where you'd want a fellow to start, or is there a higher-priority axis I should target instead?

# aglean-uno-proposal
