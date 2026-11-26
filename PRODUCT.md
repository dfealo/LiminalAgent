# Product

<!-- impeccable:product-schema 1 -->

> Product facts in this initial record are inferred from the supplied implementation brief and verified repository behavior; no separate product interview was available in the current tool mode.

## Platform

adaptive

## Stack

TypeScript on Node.js 22+, with a pnpm monorepo. Liminal ships a portable terminal application and an Electron desktop surface on Windows, Linux, and macOS; both consume the same core engine.

## Users

Software developers working inside an existing project who want a modern coding assistant while keeping most repository exploration, routine implementation, and context processing on their own machine.

## Product Purpose

Liminal is a local-first AI coding agent. It receives a coding objective, inspects and changes a selected workspace through permissioned tools, verifies work, persists the conversation, and escalates to Codex only when the configured mode or explainable failure signals justify it.

Success means useful coding work completes locally whenever practical, cloud usage remains bounded and visible, and switching providers does not fragment the agent, context, tools, or session.

## Positioning

Simple work uses one agent and one durable conversation with interchangeable local and cloud execution backends. Complex work may use a flat Qwen-orchestrated run with up to two dynamically assigned, isolated workers and a final integration pass. In Auto mode, Qwen proposes an explicit phase plan that the user can edit before execution; Local and Cloud modes remain strict provider overrides.

## Operating Context

- Launched from a project directory in an interactive terminal or as a one-shot command.
- Common work includes repository exploration, targeted edits, tests, Git inspection, approvals, cancellation, diff review, and session resume.
- A llama.cpp OpenAI-compatible endpoint provides local inference.
- The supported non-interactive Codex CLI provides optional cloud execution.
- Users may work with private source code and credentials, so workspace containment and handoff privacy are core trust boundaries.

## Capabilities and Constraints

- Default mode is `auto`, beginning with the local provider.
- `local` forbids cloud escalation; `cloud` deliberately starts with Codex.
- Core logic cannot depend on terminal or Electron APIs.
- Tool output, context, retries, iterations, and handoffs are bounded.
- Destructive shell commands are denied; other sensitive actions follow configurable approval policies.
- Sessions are stored locally in a versioned format.
- Node 22 and 24 remain supported; OpenTUI 0.9.8 is deferred because it requires Node 26.4 or Bun.
- Electron remains isolated in `apps/desktop` and must not enter the core or CLI dependency graph.

## Brand Commitments

- Product name: Liminal.
- Core phrase: “Local first. Cloud when needed.”
- Voice: concise, technically precise, calm under failure, explicit about risk and routing.
- The interface should resemble a serious coding instrument rather than a chat novelty.

## Evidence on Hand

- Working CLI, agent engine, providers, tool registry, sessions, routing, tests, and distributable tarball in this repository.
- Automated tests cover local and cloud simulations, temporary Git repositories, safety boundaries, persistence, and CLI execution.
- No customer claims, testimonials, cost claims, or usage benchmarks are available and none should be fabricated.

## Product Principles

1. Local first; cloud only with a concrete reason.
2. One agent, shared state, interchangeable providers.
3. Make routing, permissions, usage, and failures legible.
4. Prefer safe, targeted, verifiable actions.
5. Preserve portability and recoverability over ornamental complexity.

## Accessibility & Inclusion

The terminal UI must remain keyboard-complete, readable without color, usable with narrow terminals, respectful of `NO_COLOR`, and compatible with the existing line-oriented CLI for assistive technology or unsupported terminals.
