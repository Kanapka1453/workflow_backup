---
name: route-piechota-workflow
description: Route Piechota Frenzy work through the project-specific balance_analyst, plan_keeper, and increment_implementer agents while preserving the existing Kiro workflow. Use when validating a gameplay or balance idea, planning or updating an increment in ROADMAP.md/docs/spec, implementing a ready increment, or taking a feature through the Kiro-equivalent sequence in Codex.
---

# Route Piechota Workflow

Use this skill as the orchestration layer. The existing `.kiro/**` tree remains
the source for Kiro and must never be modified by this workflow.

## Select the route

- Gameplay/balance idea, live-number audit, counters, pacing, economy, ability
  power, bot fairness: delegate to `balance_analyst`.
- Roadmap work, increment discovery, scope, dependencies, acceptance criteria,
  or dev-spec maintenance: delegate to `plan_keeper`.
- Implementation of one approved and ready increment: delegate to
  `increment_implementer`.
- End-to-end feature request: run the relevant stages sequentially:
  `balance_analyst` (when balance is involved) -> `plan_keeper` ->
  `increment_implementer`.

Do not delegate ordinary explanations or tiny maintenance tasks unless one of
the three project roles clearly owns the requested outcome.

## Orchestrate sequentially

1. Give each agent a bounded task and the exact increment or idea in scope.
2. Wait for that agent's result before starting the dependent next stage.
3. Preserve the returned verdict, decisions, scope, and open questions in the
   handoff; do not reinterpret quantitative findings.
4. Stop at user decision gates:
   - after `balance_analyst` if it found a red flag requiring a product choice;
   - after `plan_keeper` proposes a structure and requests approval;
   - before implementation if the spec or predecessor is not ready.
5. Start `increment_implementer` only after the approved spec and entry
   conditions are present.

Never run `plan_keeper` and `increment_implementer` as concurrent writers. A
read-only balance analysis may be gathered independently only when it does not
depend on unresolved product decisions.

## Preserve the Kiro setup

- Never create, edit, move, or delete anything under `.kiro/**`.
- The Codex agents read their matching `.kiro/agents/*.json` prompt as the
  behavioral reference and translate only tool-specific mechanics.
- Kiro skills are exposed to Codex through `.agents/skills/` links; edit the
  original skill only when the user explicitly asks to change the shared Kiro
  workflow.
- Keep Codex-only routing and permissions under `.codex/**` and
  `.agents/skills/route-piechota-workflow/**`.

## Return to the user

Consolidate agent results in Polish. State which role ran, the decision or
artifact it produced, whether a user gate remains, and which role is next.
