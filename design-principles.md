# Design Principles

This document outlines the core design principles underlying **LLM Experiment Maps**.

These principles are not methodological recommendations or philosophical claims.  
They describe the **structural posture** of the project: how it positions itself with respect to models, experiments, and interpretation.

The principles are intended to remain stable even as models, interfaces, and research practices change.

---

## Non-Intrusive

LLM Experiment Maps does not modify, probe, or assume access to internal model mechanisms.

- No internal states are inspected.
- No hidden variables are inferred.
- No training or fine-tuning is implied.

The model is treated strictly as an external system that produces outputs under specified conditions.

This preserves compatibility across:
- closed and open models,
- API-based and offline settings,
- present and future architectures.

---

## Non-Teleological

The project does not define or pursue goals such as:

- performance improvement,
- capability gain,
- alignment,
- optimization,
- or task success.

LLM Experiment Maps is concerned with **how experiments are framed**, not with what they should achieve.

By avoiding teleological framing, the maps resist being repurposed as tools for progress narratives or competitive evaluation.

---

## One-Directional

All structures in LLM Experiment Maps follow a one-directional constraint:

- experimental structure informs observation,
- observation does not redefine structure.

This applies across maps:

- environment → interaction → observation,
- operation space → recorded outcomes,
- externalized inference → interpretive claims.

The directionality prevents conclusions from retroactively justifying experimental choices.

---

## Low Authority

LLM Experiment Maps makes no claims about:

- correctness,
- truth,
- optimality,
- or explanatory adequacy.

It does not certify results, validate interpretations, or arbitrate disputes.

The maps provide **placement**, not judgment.

Authority remains with the reader, reviewer, or researcher—not with the framework.

---

## Durable

The design aims to remain valid across:

- different model generations,
- changing interface conventions,
- evolving research norms.

This durability is achieved by:

- avoiding model-specific assumptions,
- minimizing dependency on technical details,
- and focusing on structural relations rather than outcomes.

The maps are designed to age slowly.

---

## Principle Interaction

These principles are interdependent.

- Non-intrusiveness supports durability.
- Non-teleology reinforces low authority.
- One-directionality prevents intrusive or goal-driven reinterpretation.

No single principle is sufficient on its own; stability arises from their combination.

---

## What These Principles Are Not

These principles are **not**:

- ethical guidelines,
- best-practice recommendations,
- or claims about how experiments should be conducted.

They describe the **constraints under which the maps operate**, not rules imposed on users.

---

## Summary

The design principles of LLM Experiment Maps establish a framework that is:

- structurally explicit,
- interpretively modest,
- and resistant to overreach.

By maintaining non-intrusion, non-teleology, one-directionality, low authority, and durability, the project remains a stable reference point rather than an active agent in experimental outcomes.
