---
type: concept
title: Cross-agent knowledge and workflow synchronization
tags: [agent-memory, skills, mcp, workflows, provenance]
sources: [raw/2026-10-17-shared-conversation-selected-notes.md, raw/sources.md]
confidence: medium
updated: 2026-10-17
---

# Cross-agent knowledge and workflow synchronization

A shared conversation can contain requirements, useful explanations, proposed actions, and evidence of completed work. These carry different authority. The source request for this page asks for a research digest, reusable workflows, durable memory, and synchronized agent guidance; the observed response was still in progress. Its unavailable attachments and promised follow-up are open inputs, not compiled knowledge. [Selected source record](../raw/2026-10-17-shared-conversation-selected-notes.md)

## An implementation model

The following is a proposed application of the wiki's [[architecture]] to agent handoffs. Keep evidence, synthesized knowledge, procedural guidance, persistent instructions, and tool configuration independently reviewable. This is a design inference from the source request and the client documentation below, not an assertion that the source conversation completed this architecture.

| Layer | Durable artifact | Review question |
|---|---|---|
| Source evidence | Dated snapshot, source URL, availability note | What was actually read? |
| Knowledge | Cited digest, related concepts, index entry | What is supported and useful? |
| Procedure | A focused skill with task-specific steps | When should the agent use this? |
| Shared guidance | A small maintained instruction source | What matters across future tasks? |
| Tool access | A registry translated into each client schema | Is a capability configured and connected? |
| Verification | Status, relevant checks, unresolved work | What changed in practice? |

```mermaid
flowchart TD
    A[Shared conversation and readable sources] --> B[Availability and provenance record]
    B --> C[Cited wiki digest]
    C --> D[Index and append-only log]
    C --> E[Reusable workflow skill]
    C --> F[Small shared instruction source]
    E --> G[Client-specific discovery paths]
    F --> H[Client-specific instruction loading]
    I[Managed tool registry] --> J[Schema translation and merge]
    J --> K[Drift check]
    K --> L[Connection and tool smoke test]
    D --> M[Reviewable handoff]
    G --> M
    H --> M
    L --> M
    B --> N[Unread sources and unfinished proposals]
    N -. Later evidence .-> C
```

## Client compatibility matters

Claude Code documents user instructions in `~/.claude/CLAUDE.md` and supports `@path` imports. Its instruction files and automatically recorded memory have different purposes. A thin import can point at a maintained shared file while detailed workflows remain in skills. [Claude memory documentation](https://code.claude.com/docs/en/memory)

Gemini CLI supports `GEMINI.md` imports and configurable context filenames. That behavior should not be assumed for another Google client merely because it also uses `GEMINI.md`. [Gemini CLI context documentation](https://geminicli.com/docs/cli/gemini-md/)

Antigravity discovers global `GEMINI.md` or `AGENTS.md`. Its inline include is `@[label](path)`; a bare `@filename` is a file reference. Sharing the same full instruction content through managed links avoids relying on a single import syntax. [Antigravity rules](https://www.antigravity.google/docs/rules/)

Antigravity CLI's global skills directory is `~/.gemini/antigravity-cli/skills/`; its app and IDE use `~/.gemini/config/skills/`. A skill present in one directory is not sufficient evidence that all client surfaces discover it. [Antigravity skills](https://www.antigravity.google/docs/skills/)

Antigravity's global MCP definitions live in `~/.gemini/config/mcp_config.json`. Remote entries use `serverUrl`; legacy `url` and `httpUrl` fields are unsupported there. A shared registry therefore needs explicit translation, not byte-for-byte copying between clients. [Antigravity MCP documentation](https://www.antigravity.google/docs/mcp/)

## Practical workflow

1. **Read and bound the source.** Record capture time, visible messages, source availability, and whether the conversation is complete. Do not infer attachment contents from titles.
2. **Reconcile current state.** Inspect the actual repository, generated-file owner, active work, and installed client. Historical migration notes are evidence of past design rather than current settings.
3. **Compile supported knowledge.** Add a focused source-backed page, connect related concepts, update the index, and append a log entry. Preserve raw evidence according to the wiki's schema.
4. **Promote selectively.** Put a repeated procedure in a skill and stable cross-task guidance in a compact shared instruction source. A source-specific decision need not become a global rule.
5. **Sync through adapters.** Preserve client preferences, unmanaged servers, permissions, and authentication. Validate all files before writing; use atomic writes and an idempotence check.
6. **Verify the outcome.** Check discovery paths, loaded instruction content, schema compatibility, and relevant tool behavior. Report what remains unavailable or unfinished.

These steps are proposed engineering practice, not a new protocol or a requirement to install another server. Markdown synthesis and existing file tools may cover the needed capability. A new MCP service earns its place when it provides access or behavior the existing tools lack. See [[comparisons]] for the separate roles of domain knowledge and user memory.

## Completion states

Use explicit states to prevent a plan from becoming false memory:

- **Read:** the source contents were accessible and inspected.
- **Declared:** the maintained configuration describes the intended behavior.
- **Built:** the relevant artifact passed its build or validation.
- **Applied:** the effective file or active system has changed.
- **Discovered:** the client identifies the instruction, skill, or server.
- **Connected:** the server initializes or a relevant tool request succeeds.

A configuration drift check establishes agreement between files. It does not establish connection, authentication, tool health, or a performance improvement. Unread artifacts remain an explicit input queue, and a live source conversation requires another handoff after it finishes. [Source availability record](../raw/2026-10-17-shared-conversation-selected-notes.md)

Private transcripts and personal workstation details belong in a private store. A public research wiki should contain the reusable knowledge and approved source excerpts. That separation is a recommendation for applying this design; it is not an instruction to copy personal memory into this repository. See [[limitations]] for the pattern's governance limits.
