---
name: Liminal
description: A code-first ANSI flight recorder for local-first coding work.
colors:
  local: "cyan"
  cloud: "magenta"
  success: "green"
  warning: "yellow"
  failure: "red"
  secondary: "gray"
  input: "white"
typography:
  body:
    fontFamily: "monospace"
    fontWeight: 400
    lineHeight: 1
spacing:
  cell: "1ch"
  rail-gap: "2ch"
components:
  timeline-local:
    textColor: "{colors.local}"
    typography: "{typography.body}"
  timeline-cloud:
    textColor: "{colors.cloud}"
    typography: "{typography.body}"
  timeline-success:
    textColor: "{colors.success}"
    typography: "{typography.body}"
  timeline-warning:
    textColor: "{colors.warning}"
    typography: "{typography.body}"
  timeline-error:
    textColor: "{colors.failure}"
    typography: "{typography.body}"
  thinking-row:
    textColor: "{colors.secondary}"
    typography: "{typography.body}"
  composer:
    textColor: "{colors.input}"
    typography: "{typography.body}"
---

# Design System: Liminal

## Overview

**Creative North Star: "The Coding Flight Recorder"**

Liminal is a serious terminal instrument: one active run owns attention, consequential events become durable checkpoints in a chronological trace, and compact rails keep routing and resource state visible without enclosing every event in chrome. Streaming assistant text is the live signal; tools, approvals, routing, verification, and failures are the record.

The surface is terminal-native and code-first. Hierarchy comes from position, stable textual tags, brightness, and semantic ANSI roles rather than panels or decoration. The same state must remain unambiguous when color is disabled or controlled by the user's terminal palette.

**Key Characteristics:**

- Continuous chronological trace with in-place assistant streaming.
- Ephemeral local reasoning appears as one dim `[thinking]` row and is removed when final output begins; it never becomes a checkpoint.
- Compact header, telemetry, composer, and help rails.
- Explicit provider, event, approval, and failure labels.
- Keyboard-complete, bounded, and readable without color.

## Colors

The palette uses the terminal's standard ANSI roles, allowing the user's terminal theme to choose the exact rendered values while Liminal owns their semantics.

### Primary

- **Local Cyan:** identifies local-provider selection, output, and local diff headers.
- **Cloud Magenta:** identifies cloud-provider selection and routing checkpoints.

### Secondary

- **Verified Green:** marks completed tools, verified outcomes, approvals, and diff additions.
- **Decision Yellow:** marks active runs, tool starts, approval requests, and cancellation requests.

### Tertiary

- **Failure Red:** marks denied actions, errors, failed verification, and diff removals.

### Neutral

- **Secondary Gray:** recedes telemetry, rules, help, and system guidance without removing their labels.
- **Active White:** keeps the composer label brighter than surrounding telemetry.

### Named Rules

**The Text Survives Color Rule.** Every semantic color is paired with a stable textual label such as `[route]`, `[approval]`, `[verified]`, or `[error]`; `NO_COLOR` removes decoration, never meaning.

**The Provider Split Rule.** Local and cloud never share a color or an unlabeled state: cyan belongs to local work, magenta belongs to cloud work and routing.

## Typography

**Display Font:** the user's configured terminal monospace
**Body Font:** the user's configured terminal monospace
**Label/Mono Font:** the user's configured terminal monospace

**Character:** A single terminal-owned monospace keeps code, operational events, and telemetry aligned. Hierarchy comes from casing, fixed tags, brightness, and density rather than font substitution or ornamental type.

### Hierarchy

- **Header label:** uppercase product, mode, and provider for instant scanning.
- **Timeline body:** normal-weight prose and operational output; wrapped continuations align after the tag.
- **Event label:** square-bracketed text at the start of the first line, preserving identity without color.
- **Telemetry and help:** compact, dimmed labels that retain explicit words and values.
- **Composer:** bright prompt or approval label followed by the visible tail of the current input.

### Named Rules

**The One Terminal Voice Rule.** Do not simulate display typography with ASCII art, oversized banners, or mixed character sets; the trace earns hierarchy through structure.

## Layout

The frame is a vertical instrument stack: header rail, chronological timeline, status rail, composer, then help. At four or more rows the timeline receives every row left after those four rails. At three rows it collapses to header, status, and composer; at two rows to header and composer; at one row to the composer alone.

Width degrades by dropping whole secondary fields before clipping the active trace. The workspace appears only from 72 columns, the session identifier only from 100 columns, and the product header compacts below 20 columns. Status fields remain atomic and end with an explicit ellipsis when more telemetry exists than fits. Long timeline content wraps; bounded operational results end with `[truncated]`.

The newest trace is visible by default. PageUp/PageDown or Ctrl+U/Ctrl+D moves through wrapped timeline lines, while Up/Down navigates composer history. Resize immediately recomputes the bounded frame.

**The Rails Hold Rule.** Preserve the composer and essential state rails before secondary workspace, session, token, or help detail.

## Elevation & Depth

There are no shadows, overlays, translucent surfaces, or nested cards. Depth is temporal: immutable checkpoints accumulate behind the active streaming entry, while the header and bottom rails anchor the present state.

**The Flat Instrument Rule.** Use position, a single header rule, brightness, and persistent tags for separation; never put every event in a box.

## Shapes

The system is rectilinear and terminal-native. Timeline identity uses square brackets, the header uses one horizontal rule, and the composer uses the single `›` prompt. Continuation lines align to the content column rather than repeating the event tag. No rounded-corner or bordered-card metaphor is present.

## Components

### Header Rail

- **Content:** product name, routing mode, active provider, and—when width permits—the workspace basename.
- **State:** the provider segment takes the local or cloud semantic color; the rule and workspace are secondary.
- **Responsive behavior:** use a provider initial below 20 columns and omit workspace detail below 72 columns.

### Timeline Row

- **Shape:** `[tag] content` on the first line with aligned wrapped continuations.
- **State:** the tag remains visible in no-color mode; assistant deltas coalesce into the current assistant row.
- **Operational bounds:** tool inputs and results are capped and expose truncation explicitly.

### Ephemeral Thinking Row

- **Shape:** one dim `[thinking]` row that grows in place from separated local `reasoning_content` deltas.
- **Lifecycle:** exists only while the local model reasons; final text, tool execution, errors, cancellation, retry boundaries, and completion all clear it immediately.
- **Privacy:** never enters the session, durable timeline, cloud handoff, or line-oriented transcript.
- **Fallback:** when the provider does not separate reasoning, Liminal does not attempt to infer or display hidden thought from ordinary content.

### Diff Row

- **State:** additions, removals, and headers use success, failure, and local-header roles while retaining `+`, `-`, `@@`, `+++`, `---`, or `diff` markers.
- **Structure:** one durable timeline row per diff line.

### Telemetry Rail

- **Content:** `RUNNING` or `READY`, local/cloud request counts, context utilization, reported token totals, cost availability, and an optional short session identifier.
- **Responsive behavior:** fields are removed as complete units and an ellipsis signals omitted telemetry; unknown provider values say `not reported` rather than inventing metrics.

### Composer and Approval Prompt

- **Default:** a bright `›` label and the visible tail of the current input.
- **Approval:** replaces the label with the permission category, explicit “for this launch” scope, and `y/N`; the resulting checkpoint records permission, tool, and reason.
- **Memory:** an accepted category is reused silently across tasks and `/clear`, while `/status` keeps launch grants inspectable. Denials are not cached; `/exit` or process restart resets the grants.
- **Guardrails:** configured `deny` policy and destructive shell detection override remembered grants.
- **Keyboard behavior:** Enter submits, Backspace edits, history uses Up/Down, and Ctrl+C cancels active work or clears idle input.

### Help Rail

- **Content:** cancellation, `/help`, scrolling, and history affordances.
- **Responsive behavior:** retain `^C` and `/help` at the narrowest supported widths, then add detail as space permits.

## Do's and Don'ts

### Do:

- **Do** keep every event meaningful through its textual tag when ANSI color is unavailable.
- **Do** preserve chronological checkpoints after streaming, routing, approval, verification, or failure.
- **Do** remove secondary rail fields as complete units before clipping active task content.
- **Do** keep the readline interface complete as the accessibility and unsupported-terminal fallback.

### Don't:

- **Don't** use color as the only provider, success, warning, or failure signal.
- **Don't** add ornamental animation; streaming text and immediate state changes are the authored motion.
- **Don't** wrap every event in a panel, border, or modal dialog.
- **Don't** report cost, token, or context values the provider did not supply.
