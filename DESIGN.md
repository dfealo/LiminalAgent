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

The desktop surface translates that flight recorder into a calm workspace: saved conversations and project identity sit to the left, the active conversation and composer own the center, and operational activity remains visible on the right or in a compact drawer. It borrows the familiar topology of modern desktop assistants without obscuring Liminal's provider, tool, and permission state.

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
- **Warm Canvas** (`#f7f6f2`) and **Paper** (`#fffefa`): establish the desktop workspace and active conversation plane.
- **Warm Sidebar** (`#efeee9`) and **Hairline** (`#dedcd4`): separate navigation and activity without card-heavy chrome.
- **Instrument Ink** (`#25241f`) and **Secondary Ink** (`#67645d`): carry desktop primary and supporting text at accessible contrast.
- **Local Teal** (`#286e65`) and **Local Wash** (`#dcebe6`): identify connection, focus, remembered grants, and successful local activity.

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

On desktop, Aptos or Segoe UI carries controls and conversation text. Georgia is reserved for the empty-state question and the small Liminal mark; it never replaces the product UI voice.

## Layout

The frame is a vertical instrument stack: header rail, chronological timeline, status rail, composer, then help. At four or more rows the timeline receives every row left after those four rails. At three rows it collapses to header, status, and composer; at two rows to header and composer; at one row to the composer alone.

Width degrades by dropping whole secondary fields before clipping the active trace. The workspace appears only from 72 columns, the session identifier only from 100 columns, and the product header compacts below 20 columns. Status fields remain atomic and end with an explicit ellipsis when more telemetry exists than fits. Long timeline content wraps; bounded operational results end with `[truncated]`.

The newest trace is visible by default. PageUp/PageDown or Ctrl+U/Ctrl+D moves through wrapped timeline lines, while Up/Down navigates composer history. Resize immediately recomputes the bounded frame.

**The Rails Hold Rule.** Preserve the composer and essential state rails before secondary workspace, session, token, or help detail.

Desktop uses a 260px conversation rail, a fluid center with a 760px reading measure, and a 300px activity rail. Below 1080px the activity rail becomes a right-side drawer with explicit open and close controls; below 760px the conversation rail recedes so the composer and active task retain priority.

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

### Desktop Workspace Shell

Use `liminalsmall.png` for compact product and assistant marks, and reserve `liminallogo.png` for spacious brand moments such as the empty state. Do not substitute the product mark with a text-only “L”.

- **Conversation rail:** product identity, new chat, a Project/Chats scope selector, selected project, saved sessions, and local-provider health. The project control opens with “Open new project…” followed only by previously opened projects containing at least one message. Project scope shows only the active workspace; Chats aggregates known projects and labels every conversation by project.
- **Conversation plane:** compact title and routing selector, bounded transcript, inline approval alert, and an anchored expanding composer.
- **Image prompts:** the composer accepts up to four JPEG, PNG, WebP, or GIF images through a quiet attachment control. Removable thumbnails appear before sending, persisted messages retain a bounded gallery, and the same images remain available to planning, workers, and final integration without exposing their original filesystem paths.
- **Activity rail:** tools, routing, verification, errors, and remembered launch permissions. It becomes a keyboard-operable drawer at compact widths rather than disappearing.
- **Permission memory:** accepted categories remain visible as “Allowed this launch” and expose a Reset action; approval and activity changes are live-region announcements.
- **Workspace tools:** Activity, Files, Changes, Usage, and Settings share one right-hand rail instead of opening modal windows. Settings groups local model, routing, permissions, Codex, and context as a continuous scroll.
- **Reasoning and compaction:** all local reasoning iterations in one run share one closed “Pensó X…” disclosure with a bounded scrollable body, and context compaction appears only when messages were omitted; both expand in place.
- **Immediate single-agent path:** Auto, Local, and Cloud begin the selected provider's inspect/tool/edit loop without a preliminary model-planning request. Routing remains visible, but it never blocks the first useful action.
- **Optional orchestration:** subagent planning is an explicit Settings choice, disabled by default. Only this mode pauses for review of worker responsibilities, contracts, file ownership, and provider assignments.
- **Parallel agents:** complex tasks may reveal a flat operational board in the conversation plane with one coordinator and up to two workers. Columns show provider, dynamically assigned responsibility, explicit status, latest structured progress, and reported tokens. The board counts active workers separately from the coordinator. The coordinator plans first, remains model-idle while workers use at most two local generation slots, and reuses one slot for final integration. Git projects isolate each worker in a detached worktree containing the user's current dirty state; non-Git projects use a disposable copy. The column states which isolation mode is active, and all isolated state is cleaned after integration or failure.
- **Hybrid interface design:** in Auto mode, interface work begins with a closed, durable Qwen conceptual brief and then routes implementation and verification to Codex. The visible execution plan labels this Local → Cloud boundary before work starts.
- **Message control:** persisted user and assistant messages expose a quiet delete action; deleting a summarized message invalidates the summary so stale content cannot leak into later context.
- **Queued follow-ups:** the composer remains available during a run and accepts at most three persisted follow-ups. Each appears as a removable `En cola` message; a separate stop control cancels the active run without disguising Send as Cancel.
- **Context strategy:** Settings defaults to an OpenCode-style strategy that keeps literal history until the configured reserve is reached, then checkpoints older exchanges while preserving a recent literal tail. The previous incremental strategy remains selectable; only it appends a closed “Estado actualizado” record after each successful task.
- **Failed runs:** the inline assistant error exposes one compact Retry action that repeats the exact objective and task profile without duplicating the user's message.
- **Shared context:** full history remains stored locally and auditable. Under the default strategy, both providers derive from the latest checkpoint plus a literal recent tail; Codex still receives a smaller redacted projection. Optional incremental mode updates the durable summary after each completed objective.
- **Context sizing:** Settings reports the llama.cpp context detected from `/props` or model metadata. Automatic mode disables the numeric field; disabling it turns the same token field into an explicit override.
- **Reasoning effort:** a three-stop Low / Balanced / High control changes only Qwen's system-prompt guidance. Its helper copy explicitly states that it never imposes a reasoning-token budget.
- **Compaction recovery:** failed Qwen compaction never degrades silently. The assistant error offers Retry and Use Codex; cloud recovery follows the normal approval boundary before Codex compacts and resumes the task.

## Do's and Don'ts

### Do:

- **Do** keep every event meaningful through its textual tag when ANSI color is unavailable.
- **Do** preserve chronological checkpoints after streaming, routing, approval, verification, or failure.
- **Do** remove secondary rail fields as complete units before clipping active task content.
- **Do** keep the readline interface complete as the accessibility and unsupported-terminal fallback.
- **Do** keep provider, activity, and remembered-permission state inspectable on desktop at every supported width.

### Don't:

- **Don't** use color as the only provider, success, warning, or failure signal.
- **Don't** add ornamental animation; streaming text and immediate state changes are the authored motion.
- **Don't** wrap every event in a panel, border, or modal dialog.
- **Don't** report cost, token, or context values the provider did not supply.
