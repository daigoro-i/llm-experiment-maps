# Externalized Inference Chain (EIC)

The **Externalized Inference Chain (EIC)** is a structural method for placing inference steps **outside** the language model, treating them as explicit, inspectable artifacts rather than assumed internal processes.

EIC does not describe how a model reasons.  
It describes **where reasoning is allowed to be placed** during experimentation.

---

## Motivation

In many LLM experiments, there is an implicit slide from:

- model output  
to  
- inferred reasoning  
to  
- claims about internal capability.

This slide often occurs without clear boundaries, relying on:

- unverified assumptions about internal model states,
- retrospective rationalization of outputs,
- or narrative explanations that cannot be inspected.

The Externalized Inference Chain addresses this by **refusing to locate inference inside the model**.

---

## Core Principle

**All inference steps belong outside the model.**

The model produces outputs.  
Humans (or external systems) perform inference *about* those outputs.

EIC formalizes this separation by requiring that:

- inference steps are written down,
- inference steps are sequenced explicitly,
- and inference steps remain external to the model.

No internal reasoning is presumed, reconstructed, or attributed.

---

## What Counts as an Inference Step

An inference step may include, for example:

- interpreting an output as an answer to a question,
- mapping text to a task category,
- identifying an apparent pattern or consistency,
- or drawing a conclusion from multiple outputs.

Under EIC, these steps are:

- **explicit** (they are stated
