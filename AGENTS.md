<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Cursor Cloud specific instructions

Single product: **Grok Forge**, a Next.js 16 (React 19, Turbopack) local AI studio. The studio lives at `/studio`. Standard commands are in `package.json` and `README.md`; only the non-obvious caveats are noted here.

- **Local chat needs Ollama.** Chat (`/api/chat`) calls a local Ollama model (`llama3.2:3b`). Ollama and the model are pre-installed in the VM snapshot (not by the update script). systemd is not available in this VM, so start the server yourself before testing chat, e.g. `ollama serve` in a tmux session. Verify with `curl http://127.0.0.1:11434/api/tags`. Everything else (studio UI, `/api/status`, `/api/config`, `/api/ledger`, `/api/memory`, THRML hash fallback, session export/import) works without Ollama.
- **CPU backend.** This VM's CPU advertises Intel AMX. The current Ollama build loads its AMX ggml backend and serves `llama3.2:3b` fine — no workaround is needed. If a future Ollama upgrade ever makes `llama-server` crash on model load ("signal: segmentation fault"), it is a ggml CPU-backend mismatch; the known fix is to move the offending `libggml-cpu-*.so` (historically `sapphirerapids`) out of `/usr/local/lib/ollama/` so ggml falls back to a compatible backend.
- **Run/verify.** Dev: `npm run dev:local` → http://localhost:3000/studio. With the server up, `npm run verify` health-checks every route (it also POSTs a fixture team bundle). Production-like: `npm run build` then `npm run forge:local` (port 3847).
- **Lint.** `npm run lint` reports pre-existing `react-hooks/set-state-in-effect` errors in committed source (e.g. `src/hooks/use-thrml-signal.ts`, `src/hooks/use-forge-model.ts`). These are code issues, not environment problems — do not "fix" them as part of setup.
- **Env.** `.env.local` (copied from `.env.example`) selects local-only mode (Ollama, no xAI key). `dev:local` also forces `FORGE_MODE=local` inline, so chat works even without `.env.local`.
