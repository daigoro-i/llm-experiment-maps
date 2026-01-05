# Three Maps

This document defines the **Three Maps**, a minimal structural separation for organizing and interpreting experiments with large language models (LLMs).

The purpose of the Three Maps is not to improve model performance or prescribe experimental procedures, but to **prevent structural collapse**—that is, the conflation of environment, interaction, and observation that often leads to over-interpretation of results.

---

## Overview

Many LLM experiments implicitly mix together:

- the conditions under which an experiment is run,
- the form of interaction with the model,
- and the way results are observed, recorded, or interpreted.

The Three Maps separates these into three distinct but related spaces:

1. **Experiment Environment**
2. **Interaction Structure**
3. **Observation / Recording Space**

Each map answers a different question, and no map should be used to substitute for another.

---

## 1. Experiment Environment

The **Experiment Environment** describes the external conditions under which an experiment is defined.

This includes, for example:

- the model or models being referenced,
- the interface or medium (chat UI, API, offline transcripts, paper-based reasoning),
- fixed constraints such as context limits or turn structure,
- and any external artifacts assumed to exist.

What matters is not technical detail, but **what is treated as given**.

The Experiment Environment:

- exists prior to any interaction,
- is not modified by model outputs,
- and is not inferred from observed behavior.

It defines *where* the experiment takes place, not *what happens* within it.

---

## 2. Interaction Structure

The **Interaction Structure** describes how exchanges between human and model are organized.

This includes:

- how prompts are formed and sequenced,
- how turns are delimited,
- whether intermediate artifacts are introduced,
- and what kinds of inputs are permitted or excluded.

Importantly, the Interaction Structure is:

- a description of form, not intent,
- independent of output quality or correctness,
- and not equivalent to a procedure for optimization.

Prompts belong to this map only insofar as they define interaction shape, not strategy or effectiveness.

---

## 3. Observation / Recording Space

The **Observation / Recording Space** describes how results are captured, inspected, or discussed.

This includes:

- transcripts,
- annotations,
- summaries,
- diagrams,
- and any external reasoning applied after interaction.

This space is explicitly **outside** the model.

Model outputs may enter the Observation Space, but interpretations, explanations, and conclusions originate here, not within the model.

No assumptions about internal model reasoning are required or permitted.

---

## Separation and Directionality

The Three Maps are related, but they are **not interchangeable**.

- The Experiment Environment constrains the Interaction Structure.
- The Interaction Structure generates material for the Observation Space.
- The Observation Space does not retroactively redefine the Environment or Interaction.

This one-directional relationship is intentional.

Allowing observations to redefine interaction or environment risks collapsing experimental structure into narrative or capability claims.

---

## What the Three Maps Do Not Do

The Three Maps do **not**:

- define success criteria,
- rank models or methods,
- specify evaluation metrics,
- or explain why a model behaves as it does.

They provide **placement**, not explanation.

---

## Use Without Execution

The Three Maps can be applied even when no model is executed.

For example:

- analyzing hypothetical interactions,
- comparing experimental designs on paper,
- or reviewing published studies without access to raw systems.

This reflects the core principle of LLM Experiment Maps:  
**structure precedes execution**.

---

## Summary

The Three Maps provide a minimal coordinate system for LLM experimentation by separating:

- where an experiment is situated,
- how interaction is structured,
- and where observation and reasoning occur.

By maintaining this separation, experiments remain inspectable, comparable, and resistant to over-interpretation.
