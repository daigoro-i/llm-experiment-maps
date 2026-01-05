# LLM Experiment Maps

LLM Experiment Maps is a collection of conceptual maps for structuring experiments with large language models, without relying on internal model access, performance claims, or optimization goals.

The project provides environment-independent frameworks that help researchers and practitioners:

- describe what is being experimented on,
- locate where observations are made,
- and separate experimental structure from interpretation, evaluation, or claims of improvement.

Rather than proposing new algorithms or benchmarks, LLM Experiment Maps focuses on how experiments are framed, where reasoning is placed, and which parts of the process are intentionally left outside the model.

---

## Core Idea

Modern LLM experiments often conflate:

- prompts with procedures,
- outputs with reasoning,
- and observed behavior with implied capability.

LLM Experiment Maps addresses this by offering explicit structural maps that:

- externalize reasoning paths,
- distinguish environment, interaction, and observation layers,
- and prevent experimental conclusions from collapsing into model-centric narratives.

These maps are designed to be usable with any LLM, any interface, and even without executing a model at all.

---

## What This Project Is Not

LLM Experiment Maps does **not**:

- claim performance improvements,
- propose optimization techniques,
- provide training methods,
- define evaluation metrics or rankings,
- or function as an autonomous agent framework.

It is not a benchmark or toolkit for “making LLMs better.”  
It is a structural aid for humans designing and interpreting experiments.

---

## Composition

The project consists of three complementary maps:

- **Three Maps**  
  A minimal separation of experiment environment, interaction structure, and observation / recording space.

- **Externalized Inference Chain (EIC)**  
  A method for placing inference steps outside the model as explicit, inspectable artifacts.

- **Operation Space**  
  A constrained space describing which experimental operations are allowed, forbidden, or intentionally left undefined.

Each map can be used independently, but they are designed to interlock without forming a closed system.

---

## Design Posture

LLM Experiment Maps is intentionally:

- non-intrusive with respect to model internals,
- non-teleological with respect to improvement or optimization,
- one-directional in its experimental structure,
- and low-authority in its claims.

These constraints are part of the design, not limitations to be overcome.

---

## Intended Audience

- Researchers conducting conceptual or methodological studies of LLM behavior  
- Engineers and designers running exploratory or safety-oriented experiments  
- Reviewers and readers seeking to understand how conclusions were derived  
- Anyone needing to reason about LLM behavior without over-interpreting outputs

---

## Why GitHub

This project is published on GitHub as a static reference.

The repository is intended to function as:

- a shared coordinate system,
- a citation-stable artifact,
- and a quiet place where experimental structure can be checked without debate or persuasion.

---

## Status

This project is intentionally minimal.

Future additions, if any, will prioritize structural clarity, backward compatibility, and resistance to misuse or over-interpretation.

---

## Documents

- [Three Maps](three-maps.md)
- [Externalized Inference Chain](externalized-inference-chain.md)
- [Operation Space](operation-space.md)
- [Design Principles](design-principles.md)
- [Scope and Non-Goals](scope-and-non-goals.md)

---

## License

Licensed under the MIT License.
