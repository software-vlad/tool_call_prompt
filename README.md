# tool_call_prompt ⌨️ — Tool-Call Output Format

**The system prompt that teaches an uncensored model how to emit tool calls in plain text, without code fences.**

Part of the Zoidberg OpenClaw plugin suite (`~/Code/openclaw_plugins/`): `master_prompt` + `sergeant` + `smartass` + `compaction_elite` + `tool_call_prompt`.

---

## Why this exists

Some uncensored / open-weight models (notably via Venice-style or local backends) do not support native tool-calling. Instead they emit tool calls as text. Without a strict format, the model either:

- wraps the call in a code fence (which the parser ignores), or
- uses a `[Tool Call: name]` header that confuses the parser, or
- just talks about calling a tool instead of calling it.

`tool_call_prompt.md` is a compact system prompt that defines the exact output contract. It says: emit ONLY this, plain text, no fences, one call per turn, stay under the output limit.

---

## How it works

The plugin provides a system prompt (a `.md` file). You prepend it to the agent's system context when you want the model to use plain-text tool calls.

This is a **prompt**, not a runtime plugin hook. There is no `index.ts` and no manifest — it is a standalone prompt file you load wherever you need it.

### Why no code fences

Code fences are ambiguous: a tool-call payload containing a triple backtick would break the parse. Plain text avoids the escape problem entirely.

### Why `[Tool Call: name]`

The header line is a simple, greppable marker. Parsers can regex for `\[Tool Call: (\w+)\]` and then parse the following lines as JSON or key-value pairs.

---

## Files

| File | Role |
|------|------|
| `tool_call_prompt.md` | The prompt itself. **Edit this to change the format contract.** |
| `README.md` | This file. |

---

## The format contract

The prompt defines:

1. **Tool call syntax** — `<tool_call>` + JSON payload + `</tool_call>` is the canonical form, but the model is told to use plain text with `[Tool Call: name]` headers instead.
2. **Available tools** — the prompt lists tool schemas (e.g., `exec`, `read`) with parameters.
3. **No code snippets for tool calls** — explicitly forbidden. No triple-backtick fences.
4. **Speed** — output the conclusion first, no preamble, no re-planning.
5. **Output limit** — stay under ~10k chars per turn. Use edit-tool patches, never whole-file dumps.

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
