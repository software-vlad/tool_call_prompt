# tool_call_prompt ⌨️ — Plain-Text Tool-Call Format for LLMs

**Without it, the model talks instead of calling the tool.** Many uncensored and local models have no native function-calling support. Without a strict contract they emit fenced blocks, wrong headers, or nothing — and parsers silently ignore them, so the tool never runs and the agent keeps talking. tool_call_prompt is a compact system prompt that defines the format a parser can actually read: plain text `[Tool Call: name]` headers, JSON payloads, no code fences, one call per turn, and a hard output limit. It is a prompt, not a runtime — prepend it and define your parser. If you run local or uncensored models, or any backend without native tool support, this is the difference between "the agent described the command" and "the agent ran the command".

**Part of the Zoidberg OpenClaw plugin suite:** `master_prompt` + `sergeant` + `smartass` + `compaction_elite` + `tool_call_prompt`.

---

## What OpenClaw does before — and why that is expensive

Some models are capable but not tool-native. When you ask them to call a tool, they can either:

- wrap the call in a code fence, which the parser ignores,
- use a header format your parser does not expect,
- or just describe what it would do.

None of those execute. The agent talks about the command instead of running it, the task stalls, and you pay for the wasted turn and the re-prompt. There is no built-in enforcement — the model has to be told exactly what to emit, and in what syntax, or the protocol quietly fails.

## What Zoidberg does after — one contract, plain text, parser-friendly

`tool_call_prompt.md` is a standalone system prompt (not a runtime plugin — no `index.ts`, no manifest). It defines:

1. **Tool call syntax** — `<tool_call>` + JSON payload + `</tool_call>` is canonical; the model is told to use plain text with `[Tool Call: name]` headers instead.
2. **Available tools** — schemas (e.g., `exec`, `read`) with parameters.
3. **No code snippets for tool calls** — explicitly forbidden. No triple-backtick fences.
4. **Speed** — output the conclusion first, no preamble, no re-planning.
5. **Output limit** — stay under ~10k chars per turn; use edit patches, never whole-file dumps.

| | Before | After |
|---|--------|-------|
| **Format** | Fenced or malformed | Plain `[Tool Call: name]` headers |
| **Parser outcome** | Silently ignores | Greppable and parseable |
| **Output length** | Varies | Hard limit per turn |
| **Failure mode** | Talks instead of acting | One action per turn, unambiguous |

---

## Why everyone needs it — not just power users

If you run local or uncensored models, or any backend without native tool support, you need a format your parser can read. Otherwise you are not running an agent — you are watching one describe what it would do. This prompt is the format contract; your parser is the other half. Together they turn model language into actions. Anyone who has spent an evening debugging a parser that ignored a perfectly reasonable tool call has already needed this.

---

## Files

| File | Role |
|------|------|
| `tool_call_prompt.md` | The prompt itself. **Edit this to change the format contract.** |

---

## Installation / usage

This is a prompt file. To use it:

1. Read `tool_call_prompt.md`.
2. Prepend it to the system prompt for the model/backend you are targeting.
3. Ensure the parser recognizes `[Tool Call: name]` headers.

### If you are using OpenClaw

Load it as a system prompt prepend (same mechanism as `master_prompt`): read the file and inject it at prompt-build time.

### If you are using a local model backend

Prepend it to the system prompt passed to the backend, then wire your parser to accept `[Tool Call: name]` headers.

---

## Where it lives

- **Canonical source:** `~/Code/openclaw_plugins/tool_call_prompt/`
- **Deployed copy:** `~/.openclaw/plugins/tool_call_prompt/` (if you link it as a prompt-bearing plugin) or wherever you prepend it from.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Model emits code-fenced calls | Prompt not applied | Prepend the prompt; verify it is in system context |
| Parser ignores calls | Wrong header format | Ensure `[Tool Call: name]` is the first line |
| Output too long | Model ignoring limit | Add a hard char limit to the prompt or lower maxTokens |
| Model talks instead of calling | Prompt not loaded | Verify injection; test with a simple request |

---

## Sibling plugins

- `master_prompt` — identity injector; can carry this format rules alongside the master prompt.
- `sergeant` — mid-run supervisor (verdict parsing expects plain text, not code fences).
- `smartass` — cleanup crew (uses its own built-in prompt, not this file).
- `compaction_elite` — replacement summarization provider.

Tool_Call_Prompt is the format half; the model must be told, and your parser must be ready.

---

## Keywords

tool_call_prompt, OpenClaw plugin, AI agents, LLM agents, LLM, AI, tool calling, function calling, plain text, prompt engineering, prompt, local models, uncensored, open-weight models, AI, agent orchestration, workflow automation, automation, AI tools, developer tools, TypeScript, JavaScript, open source, self-hosted, natural language processing, NLP, protocol, OpenClaw, plugins, Zoidberg
