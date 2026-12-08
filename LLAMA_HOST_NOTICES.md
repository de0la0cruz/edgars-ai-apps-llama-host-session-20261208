# Llama host notices — 2026-12-08 12:44 ET

This session is one of three competing chats in the same bot. It did not start a Llama process. Another chat already has the only runner this Mac can safely keep.

## Host was not idle

Measured before any start attempt:

- Machine: Mac17,15, Apple M5 Ultra, 30 cores.
- Physical RAM: 103079215104 bytes (96 GiB).
- Budget: model plus KV cache stays under about 60% of physical RAM (57.6 GiB). Leave the rest for macOS and the IDE.
- `memory_pressure`: system-wide free about 15% on the first read and about 18% on the second. Pages free were only a few hundred MiB. Wired pages were about 67 GiB. Compressor and swap were already active (swapins about 3.5 million, swapouts about 4.6 million).
- Data volume: about 16 GiB free and reported at 100% capacity. `~/.ollama/models` is about 15 GiB. No multi-tens-of-GB download.

## Model already running (not started by this chat)

`ollama ps` on `127.0.0.1:11434`:

| Field | Value |
|---|---|
| Name | `llama3.3:70b-32k` |
| Digest | `35adb000bad9` |
| Family | llama, 70.6B, Q4_K_M |
| Reported size | 52 GB (API `size_vram` 52946890915 bytes, about 49.3 GiB) |
| Processor | 100% GPU |
| Context | 32768 |
| Keep-alive | Forever (expires year 2319) |
| Runner | llamacpp |

That resident size is already about 51% of physical RAM, inside the 60% cap with little room left. A second model of any size would push past the cap.

Why this model, and why nothing else was started:

- It is the largest Llama already installed (`llama3.3:70b` and `llama3.3:70b-32k`, both about 42 GB on disk). It is already loaded. Loading it again would be a second copy.
- Larger than 70B is not installed. Disk free space and the RAM cap cannot hold another multi-tens-of-GB weight file beside this runner.
- Smaller installed models (`llama3.2:3b` at 2.0 GB, plus Qwen and Gemma tags) were rejected because the rule is one Llama server, not a second process next to the 70B.
- `qwen3:30b-a3b` and `qwen3-coder:30b` (18 GB each) were rejected for the same reason. 49 GiB plus 18 GiB exceeds 57.6 GiB.

## Processes this chat refused to touch

- `Ollama.app` PID 2103, and its `ollama serve` PID 2338 listening on `*:11434`.
- agng2 Studio `ollama serve` PID 1921 listening on `127.0.0.1:11434`.
- Hot `llama-server` PID 34849, `127.0.0.1:49199`, context 32768, `-np 1`, about 50 GiB RSS, still about 70–90% CPU while checked. This is the 70B runner.
- Second `llama-server` PID 24048, `127.0.0.1:64838`, from `Ollama.app`, about 6 GiB RSS. Left alone.
- Client `ollama run llama3.3:70b` PID 9904 (up about 20 hours). Left alone.
- Long jobs: `batch_antiessays.py` PID 19659 (and `caffeinate` 19661), `cerg_ollama_largest.run` PID 24822, `agng-app rhizome run` PID 31755 (and `caffeinate` 31757), `batch_rhizome1000.py` PID 31764, Neo4j Java PID 52602.
- Claude Code sessions and the agng2 ollama bridge PID 1922 on `100.82.160.85:11435`.
- Sibling terminals already open on this host. This chat did not write into them:
  - `837017.txt` — email-calendar-ops gmail lane, shell pid 76562. It waited on the single resident Llama lock and did not load a second 70B.
  - `837018.txt` — email-calendar-ops portal lane, shell pid 76610, still running. At 12:48 ET it reported the lock held and started its app play. No mail is sent.
  - `837019.txt` — email-calendar-ops iCloud lane, shell pid 77102, still running, same lock notice.

Those three lanes are the other chat's tasks. This session did not take them over.

No process was killed. No second `ollama serve` or `llama-server` was started. `/api/generate` was not called, because the single runner slot (`-np 1`) is busy and a queued request would delay those jobs.

## How work was supposed to flow

App or CLI (`Ollama.app` / `ollama` on `127.0.0.1:11434`) → one shared model → task files in this folder → git commit in this folder only.

This session stopped before the generate step. The three task terminals re-check the runner and print the same hold. They do not call the model.

## MCP / cloud

No cloud MCP in this session can take over terminals. Namespaces that are present:

- `cursor-app-control` (local editor and workspace). Ready. Not a remote terminal backend.
- `cursor-computer-use` (local Mac UI). Ready. Not a cloud terminal backend.
- `cursor-ide-browser` (local browser). Ready.
- `plugin-aikido-cursor-plugin-aikido` (local scan). Ready.
- `cursor` (native tools).

`mcp_auth` was not called. Nothing here needed a sign-in, and there is no cloud terminal namespace to authenticate. The local file `cosmos-bft-host-bridge/` is an on-disk ledger app, not an MCP. A sibling chat already recorded that a cloud write was not sent. This chat did not append that ledger and did not rewrite `bridge-state.json`.

This file is the cloud-side stand-in.

## Git

- Workspace root `Edgar's AI Applications` is not a git repository. Confirmed after this session. It was not initialized.
- Nested repos exist and were not used: `CERG-RASELDLOMLAN Generations`, `_private-owner-only/co-parenting-aide`, `edgardaiappswebsite`.
- This folder is a new repository created only for this run. The commit, if present, records these notices. It does not record Llama output, because Llama was not asked to write files.

## Tasks (not sent to the model)

1. Studio lane status. Read `ollama-parallel-agents/README.md`. The Studio folder is built for `qwen2.5:7b-instruct` with several simultaneous calls. That must not start while `llama3.3:70b-32k` owns the GPU.
2. Cosmos bridge status. The bridge’s Ollama lane is the existing server on port 11434. Do not refresh `bridge.py` while another chat owns the runner, and do not treat the bridge as a cloud terminal takeover.
3. Single-runner routing. When PID 34849 is idle, three terminals may curl the same `127.0.0.1:11434` model. They must not start a second server.

Other chats: do not start another Llama copy. Use the loaded `llama3.3:70b-32k` only when its runner is idle, or wait until it is released.

## Live check from the three task terminals

Each terminal re-read PID 34849 and refused `/api/generate`.

| Terminal | Task | Runner CPU | RSS | System free |
|---|---|---|---|---|
| 1 | studio-lane-status | 101.7% | 51520768 KB | 15% |
| 2 | cosmos-bridge-status | 90.2% | 51518848 KB | 14% |
| 3 | single-runner-routing | 92.9% | 51512000 KB | 14% |

Captured output is in `terminal-1-studio-lane-status.txt`, `terminal-2-cosmos-bridge-status.txt`, and `terminal-3-single-runner-routing.txt`. The last line of each is the hold.
