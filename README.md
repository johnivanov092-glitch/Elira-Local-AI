# Elira — a fully local AI workspace

[Русская версия](README.ru.md)

Elira is a desktop AI assistant that runs entirely on my own hardware. A Windows
desktop app holds the agent, its tools, memory and conversations. A Linux AI server
on the home network serves every model it uses. **No cloud inference:** prompts,
files and answers stay inside the local network. Only web search and page reading
reach the internet.

This repository is a showcase of the architecture. The source code is private and
available on request.

## Architecture

```mermaid
flowchart TB
  user([User]) --> app

  subgraph pc["Windows PC: Elira desktop"]
    app["Tauri 2 shell + React / TypeScript UI"] --> api["FastAPI backend, Python"]
    api --> loop["Agent loop: model, tools, observations, answer check"]
    loop --> exec["Tool executor: permission modes, approvals, audit"]
    loop --> mem["Memory and library: SQLite, RAG index, run journals"]
    exec --> tools["42 built-in tools, MCP servers, SSH, skills"]
  end

  subgraph srv["AI server on the LAN: Ubuntu, Docker, ROCm"]
    llm["GPU: main LLM<br/>Qwen 4 MoE, W4A8, 262K context"]
    cpu["CPU services<br/>Embeddings: Qwen3-Embedding 0.6B<br/>Reranker: BGE<br/>Vision: MiniCPM-V 4.6<br/>OCR: PaddleOCR<br/>Speech: faster-whisper, Silero"]
    sx["SearXNG metasearch"]
  end

  api -- "OpenAI-compatible API, LAN only" --> llm
  api --> cpu
  api --> sx
  sx --> web((Internet))
```

The split is deliberate. The PC owns everything that belongs to the user: tools,
files, chats, memory and the decision of what to run. The server only computes.
The GPU is reserved for the main model. Embeddings, reranking, vision, OCR and
speech run on the CPU so they never compete with it for video memory.

## What the agent does

- **Agent loop.** A single coordinator per run: model → tools → observations →
  answer check. Runs are journaled to disk, survive a backend restart and can be
  resumed.
- **Tools under control.** Every tool call goes through one executor with
  permission modes (ask, accept edits, full access), one-click approvals in the
  chat and an audit trail.
- **Extensible.** 42 built-in tools (files, shell, documents, web, code, SSH and
  more), MCP servers over stdio and HTTP (Blender, Unity, GitHub, Playwright,
  Home Assistant and others) and skills: folders with instructions and scripts that
  the agent loads when a task needs them.
- **Memory.** Chats, user facts and a semantic search index live in local SQLite.
  The library turns user files into searchable text.
- **Long tasks.** The context window is watched and compacted. Large jobs are split
  into slices that fit the window. Workflows run on a schedule, and several agents
  can work on one task.
- **Voice and vision.** Russian speech in and out, image understanding and OCR for
  scans.
- **Secrets.** Credentials live in a local encrypted vault, and secrets are redacted
  from tool output and logs.
- **Desktop companion.** A small always-on-top spark at the screen edge that opens
  a quick question to Elira.

## Stack

| Layer | Technology |
|---|---|
| Desktop shell | Tauri 2 (Rust), WebView2 |
| UI | React, Vite, TypeScript |
| Backend | Python, FastAPI, SQLite |
| Inference | vLLM (main model), llama.cpp (embeddings, reranker, vision) |
| Services | PaddleOCR, faster-whisper, Silero TTS, SearXNG |
| Agent protocols | OpenAI-compatible API, MCP (stdio and HTTP), SSH |

## How it is built

One person and two AI coding agents.

- **Early 2026:** I wrote the first backend by hand (the project was called Jarvis):
  API, React interface, library, memory, agents, tools, web search, Python executor
  and task graph.
- **April 2026:** I designed the full refactor. Backend monoliths of 2–3 thousand
  lines were split into application, domain and infrastructure layers, and the
  frontend moved to TypeScript. Python stayed for the backend, and Rust only for the
  desktop shell. The refactor was carried out with Claude Code and Codex.
- **Since then:** I set the architecture and priorities, give tasks to the agents
  and review and accept their work. About 700 commits since the end of May 2026 and about
  3,900 automated backend tests.
- **Atlas:** a live map of the project (contracts, file passports, invariants,
  known defects) that the agents query over MCP before they change anything.

## Principles

- **Local first.** Models run on my own hardware. Nothing depends on a cloud LLM.
- **One working function instead of layers of patches.** If a component works only
  halfway, fix it or replace it; do not wrap it in more checks.
- **Evidence over claims.** A tool result in the run journal counts as proof. The
  model's text about it does not.
