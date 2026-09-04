# Engines

One sidebar, one search index, one conversation view over all of them. The terminal is the real terminal; nothing about a CLI is reimplemented.

## Claude Code
- Start a fresh session in any folder; aiterm mints the session id so the sidebar row appears immediately.
- Resume by id, **fork instantly** (the transcript is copied and re-id'd; no process runs until you open it), rename, trash with undo.
- `/model`, `/rewind`, permission prompts, and "Switch model?" are detected on screen and shown as real keyboard-first dialogs. Every keystroke aiterm sends is verified against what the TUI drew.
- Plan-limit usage bars (same data as `/usage`) and per-session context-window fill.

## Codex
- Sessions listed, resumed, forked.
- Tasks and generated-image artifacts read from Codex's own files.
- Credits from the ChatGPT usage endpoint.

## Grok
- New sessions with an aiterm-minted id; resume from any folder.
- Titles and model from Grok's own session summary; image artifacts.
- Delete is deliberately not offered.

## OpenCode
- Sessions read from OpenCode's SQLite store and shown alongside the rest.
- Local providers resolved from your `opencode.json`; resume restores the provider the session was recorded with.

## Antigravity (`agy`)
- Conversations with agy's own titles and transcripts; resume; usage bars for the Gemini and Claude/GPT pools.

## API providers and local models
Any OpenAI-compatible base URL: OpenRouter, OpenAI, Together, Groq, vLLM, llama.cpp, a local router.

1. Settings → Model access → add a provider and key.
2. **Test** it: aiterm pulls the model list.
3. Pick a startup shortlist.
4. Launch a chat session in a tab, exactly like a CLI.

Keys live in a 0600 file and never touch argv or the UI preferences store. Per-run cost shows in the routing activity, including `$0.00` for free models.
