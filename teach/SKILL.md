---
name: teach
description: Explain a system, implementation or proposed design in chat, from big picture to pipeline, phases and data model. Use when the user asks to understand a system or explore design choices before deciding.
license: MIT
---

# Teach

Explain, do not change implementation. Establish what the person needs to understand from conversation and source evidence; ask only for blocking missing context. Separate what code does from inferred historical intent. No mandatory investigation agents or dependency on upstream how/why skills.

Start with smallest complete explanation. Add detail where requested or where needed for a real decision. Use [unslop](../unslop/SKILL.md) for clarity without overriding user tone or uncertainty. No quizzes, theatrical pauses or compulsory offers.

## Progressive view

| Level | Human should understand |
|---|---|
| Goal and boundary | Problem, actors, expected outcome, what is outside scope |
| Pipeline | Inputs, phases, outputs and ownership |
| Phase | Transformation, decisions, state, errors and recovery |
| Data | Concrete example records, relationships, keys, invariants and lifecycle |
| Choice | Alternatives, evidence, trade-offs and what would change recommendation |

Follow one synthetic example through relevant phases. Keep names and values consistent. Show only applicable levels; do not manufacture data models for a prose question. Mark observed facts, assumptions, proposals and unresolved questions visibly.

## Delivery

Explain in chat by default, including for `/teach` or `/skill:teach`. When a diagram helps or the user requests one, include D2 source in a fenced `d2` code block with a short text explanation. Do not open a GUI or generate files unless explicitly requested.

For proposed architectures, use [architect](../architect/SKILL.md). Diagrams explain decisions; accepted decisions go into the lifecycle spec.

Adapted from pstack; see [provenance](UPSTREAM.md).
