# measurement-agent
# Autonomous Causal Measurement Agent

This project implements a minimal, end-to-end **agentic system for causal measurement** in settings where randomized experiments are unavailable or costly.  
The agent assists analysts by autonomously proposing causal estimands, selecting identification strategies, running diagnostics, and assessing the credibility of estimated effects.

Rather than optimizing for predictive accuracy, the focus of this system is **measurement quality, evaluation, and judgment** under imperfect observational data.

---

## Motivation

In many platform and marketplace settings, analysts are routinely asked to answer questions such as:

- *What was the effect of a policy or algorithm change?*
- *Can we trust an observational estimate, or do we need an experiment?*
- *Which identification strategy is credible given the data constraints?*

These decisions often require substantial human judgment and are difficult to automate reliably.  
This project explores how **LLM-based agents can assist with causal measurement while explicitly surfacing uncertainty, diagnostics, and failure modes**, rather than producing point estimates without context.

---

## What the Agent Does

Given:
- a business or policy question, and
- a structured description of an observational dataset,

the agent executes the following workflow:

1. **Estimand Specification**  
   Proposes a causal estimand aligned with the question (e.g., ATT over a specific post-treatment window).

2. **Identification Strategy Selection**  
   Selects an appropriate identification strategy (currently Difference-in-Differences).

3. **Estimation**  
   Computes a naive causal estimate using the chosen method.

4. **Diagnostics**  
   Runs basic validity checks (e.g., parallel trends, placebo tests).

5. **Credibility Assessment**  
   Evaluates the reliability of the estimate and assigns a qualitative credibility level.

6. **Recommendation**  
   Either reports the estimate with caveats or recommends further validation (e.g., running an experiment).

Crucially, **evaluation and self-critique are first-class components of the workflow**, not post-hoc explanations.

---

## What the Agent Does *Not* Do

This system is intentionally scoped and does **not**:

- Guarantee causal correctness  
- Replace randomized experiments  
- Automatically discover arbitrary DAGs  
- Optimize over multiple identification strategies  

The goal is not generality, but **transparent, auditable decision support for measurement tasks**.

---

## System Design

The agent is implemented as an explicit **decision graph using LangGraph**, where each node corresponds to a distinct measurement or evaluation step:

Question
↓
Estimand Proposal
↓
Identification Choice
↓
Estimation
↓
Diagnostics
↓
Credibility Assessment
↓
Recommendation

Conditional transitions allow the agent to revise decisions or recommend experimentation when diagnostics fail.

This design makes the agent’s reasoning process:
- explicit,
- inspectable, and
- evaluable at each stage.

---

## Evaluation Philosophy

This project treats **evaluation as part of the agent’s behavior**, not just an external metric.

Evaluation mechanisms include:
- rule-based diagnostic checks (e.g., pre-trend comparisons),
- qualitative credibility scoring (Low / Medium / High),
- explicit fallback rules when observational evidence is insufficient.

The agent is designed to **recognize when it should not be confident**, and to surface that uncertainty to the user.

---

## Repository Structure
