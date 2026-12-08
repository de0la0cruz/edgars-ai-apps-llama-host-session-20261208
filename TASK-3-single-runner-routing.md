# Task 3 — single-runner routing

Chat: llama-host-backend session, 2026-12-08 12:44 ET (one of three competing chats).
Terminal role: task terminal, not a second model.

Model already running: `llama3.3:70b-32k` via Ollama, PID 34849, port 49199, front door `127.0.0.1:11434`.
RAM: 96 GiB physical. Cap for model plus KV about 57.6 GiB. Current runner about 49.3 GiB and still on the GPU. Memory pressure was already high (about 15–18% free).

Other chats must not start another copy. One server, even if three task terminals are open.

Task: write the routing rule for when PID 34849 goes idle. Three terminals share one `ollama` on port 11434. They curl that API, save the reply into this folder, and commit only here. They do not run `ollama pull`, `ollama serve`, or a second `llama-server`.

Status: NOT SENT to `/api/generate`, because the runner was busy. This file records the rule. It is not model output.

Flow: app/CLI → `http://127.0.0.1:11434/api/generate` with model `llama3.3:70b-32k` → task file → `git` in `llama-host-session-20261208` only. Stopped before generate.
