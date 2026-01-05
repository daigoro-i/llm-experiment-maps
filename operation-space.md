# Operation Space

The **Operation Space** defines a constrained structural space that specifies **what kinds of operations are allowed, forbidden, or intentionally left undefined** during an LLM experiment.

It does not prescribe procedures or workflows.  
It establishes **boundaries on experimental action** so that conclusions do not silently depend on hidden operations or implicit optimizations.

---

## Purpose

In many experiments, critical operations are introduced implicitly:

- aggregation of outputs,
- selective filtering,
- iterative prompt refinement,
- or post-hoc adjustment of criteria.

When these operations are not made explicit, experimental results become difficult to interpret, compare, or critique.

The Operation Space addresses this by requiring that **the space of permissible operations be specified in advance**, even if only at a high level.

---

## Three Categories of Operations

The Operation Space distinguishes three categories:

1. **Allowed Operations**
2. **Forbidden Operations**
3. **Undefined Operations**

This distinction is structural, not normative.  
It clarifies placement, not value.

---

## 1. Allowed Operations

**Allowed Operations** are actions that are explicitly permitted within the experiment.

Examples may include:

- issuing a single prompt per trial,
- recording raw outputs verbatim,
- annotating outputs after interaction,
- or comparing multiple runs descriptively.

Allowed Operations define **what is known to occur** during experimentation.

They do not imply that these operations are optimal, correct, or exhaustive.

---

## 2. Forbidden Operations

**Forbidden Operations** are actions that are explicitly excluded.

Examples may include:

- iterative optimization of prompts based on observed outputs,
- ranking or scoring outputs according to performance metrics,
- selectively discarding unfavorable results,
- or attributing internal reasoning to the model.

Forbidden Operations protect the experiment from silently drifting into a different kind of activity, such as optimization, evaluation, or capability demonstration.

---

## 3. Undefined Operations

**Undefined Operations** are intentionally left unspecified.

This category is essential.

Leaving an operation undefined means:

- it is not assumed to occur,
- it is not prohibited by default,
- but any use of it must be explicitly declared if introduced.

Undefined Operations preserve flexibility without collapsing structure.

They prevent the experiment from being interpreted as more complete, controlled, or optimized than it actually is.

---

## Why Undefined Space Matters

Many experimental claims rely on operations that are neither stated nor denied.

By explicitly acknowledging an Undefined Space, the Operation Space:

- resists over-interpretation,
- avoids false completeness,
- and keeps responsibility with the experimenter.

Silence is treated as **absence of assumption**, not implicit permission.

---

## Directionality Constraint

Operations in the Operation Space follow a one-directional constraint:

- Operations shape what is observed.
- Observations do not retroactively justify or introduce operations.

If an operation is required to support a conclusion, that operation must be placed explicitly in the Allowed Space.

---

## Relation to Other Maps

Within LLM Experiment Maps:

- The Operation Space constrains the **Interaction Structure**,
- applies during and after interaction,
- and is made visible in the **Observation / Recording Space**.

It does not alter the **Experiment Environment**.

---

## What the Operation Space Is Not

The Operation Space does **not**:

- define experimental success,
- prescribe best practices,
- optimize workflows,
- or guarantee validity of conclusions.

It is a **boundary specification**, not a method.

---

## Summary

The Operation Space provides a minimal way to:

- make experimental actions explicit,
- distinguish permission from omission,
- and prevent hidden operations from carrying unintended interpretive weight.

By clearly marking what is allowed, forbidden, and undefined, experiments remain structurally legible—even when their outcomes are ambiguous.
