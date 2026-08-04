# AGENTS.md

## Cursor Cloud specific instructions

This repo is a minimal single-file **Bun** CLI script (`my-agent`). It is a one-shot process — there is no server, no ports, and no database. `index.ts` uses the Vercel AI SDK (`ai`) with the Google provider (`@ai-sdk/google`) to call Gemini and prints the response to stdout, then exits.

Standard commands (install/run) are documented in `README.md`. Use Bun for everything (see `.cursor/rules/use-bun-instead-of-node-vite-npm-pnpm.mdc`): `bun install`, `bun run index.ts`, `bun test`, `bun x tsc --noEmit` for a type check.

Non-obvious caveats:
- **Bun is installed at `~/.bun/bin` and added to PATH via `~/.bashrc`.** Non-interactive/one-shot shells may not source `.bashrc`, so if `bun` is not found, run it as `~/.bun/bin/bun ...` (or `export PATH="$HOME/.bun/bin:$PATH"` first).
- **Running the app requires the `GOOGLE_GENERATIVE_AI_API_KEY` env var** (a Google Gemini API key). Bun auto-loads `.env`, so a local `.env` with `GOOGLE_GENERATIVE_AI_API_KEY=...` also works. Without it, `bun run index.ts` throws `AI_LoadAPIKeyError` at the API-call step even though everything else is set up correctly.
- `prompts.ts` exports a `SYSTEM_PROMPT` that is currently **not imported** by `index.ts` — it is unused scaffolding, not dead code to "fix".
