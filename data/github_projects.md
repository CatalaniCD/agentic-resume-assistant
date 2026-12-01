# GitHub Projects

> Only repositories **created by Claudio Catalani** are listed below. Forks
> (Mastodon, ECC, Gruvbox, Novatorem, Dopamine, Interview, docker-tws,
> Finta, Backtrader, Freqtrade, py-quantmod, TradingGym, Stockfish, etc.)
> are intentionally excluded.

---

## Agentic AI · MCP · LangGraph

### [agent-workspace-ui](https://github.com/CatalaniCD/agent-workspace-ui)
**TypeScript · MIT · ★1**

Operator-friendly LangGraph workspace with streaming chat, agent selection,
thread management, scheduled runs, monitoring, and human-in-the-loop reviews.

- Provides a full operator surface for LangGraph agents: live streaming,
  multi-agent routing, thread persistence, scheduled execution, and review
  gates before actions are committed.
- Relevant to forward-deployed and platform work: turns a research graph into
  a product a non-technical operator can actually run.

### [rag-architecture](https://github.com/CatalaniCD/rag-architecture)
**TypeScript · ★1**

RAG Architecture + LangChain.

- Reference implementation of a Retrieval-Augmented Generation pipeline built
  with LangChain, covering ingestion, chunking, embedding, retrieval, and
  answer synthesis.
- Demonstrates production-oriented RAG structure rather than a single-file demo.

### [deep-research-local](https://github.com/CatalaniCD/deep-research-local)
**Python · ★1**

Deep Research Local Application — LLM Provider OpenRouter.

- Local deep-research agent that routes through OpenRouter, so it can use
  frontier and open models without a vendor lock-in.
- Useful for private research workflows where data cannot leave the machine
  or the chosen provider.

### [agentic-chat-openrouter](https://github.com/CatalaniCD/agentic-chat-openrouter)
**HTML · MIT · ★1**

Agentic Chat Interface with OpenRouter.

- Lightweight, browser-based chat front-end for agentic workflows backed by
  OpenRouter.
- Good example of shipping a usable agent interface without a heavy framework.

### [chrome-agent-mcp-light](https://github.com/CatalaniCD/chrome-agent-mcp-light)
**Python · ★1**

MCP server for Chrome CDP tools.

- Implements a Model Context Protocol (MCP) server that exposes Chrome DevTools
  Protocol capabilities to agents.
- Lets an LLM-driven agent inspect and drive a real browser safely through a
  typed tool interface.

### [agentic-resume-assistant](https://github.com/CatalaniCD/agentic-resume-assistant)
**HTML · MIT · ★1**

Agentic Chat Interface for resume review.

- Agentic workflow for reviewing and iterating on resumes, built as a chat
  interface.
- Shows the same agentic pattern applied to a concrete, client-facing use case.

## Quant & Trading Infrastructure

### [algo-trading-websocket](https://github.com/CatalaniCD/algo-trading-websocket)
**Python · MIT**

Real-time WebSocket execution layer for algorithmic trading strategies.

- asyncio-based WebSocket layer that normalises streams from multiple venues
  and feeds an execution engine.
- Covers reconnection, heartbeat, order-state reconciliation, and latency
  monitoring — the plumbing behind live systematic trading.

### [machine_learning](https://github.com/CatalaniCD/machine_learning)
**Python · MIT · ★1**

Machine learning (supervised, unsupervised, and reinforcement learning).

- Collection of ML implementations and experiments across the three main
  paradigms.
- Reference material for model selection and feature engineering in trading
  and operations contexts.

### [furry-goggles](https://github.com/CatalaniCD/furry-goggles)
**Python · MIT · ★1**

Technical analysis library.

- Python library of technical indicators and signal helpers used in strategy
  research and backtesting.
- Lightweight alternative to larger TA frameworks for quick prototyping.

### [linux-trading-ops](https://github.com/CatalaniCD/linux-trading-ops)
**Shell · MIT**

Shell scripts for Linux-based trading server automation.

- Operational scripts for provisioning, monitoring, and maintaining trading
  servers on Linux.
- Covers the “keep it running at 3 a.m.” side of production trading.

### `IITBx C++ Algorithms` (C++) — course implementations
**C++ · MIT**

IITBx Courses — C++ Algorithms.

- C++ implementations of classic algorithms and data structures from the
  IITBombayX programme.
- Demonstrates algorithmic fundamentals in a compiled language.

---

## Learning · Reference · Web

### [design_patterns](https://github.com/CatalaniCD/design_patterns)
**Python · MIT**

Repository about Design Patterns.

- Python examples of creational, structural, and behavioural design patterns.
- Used as a reference when structuring larger Python codebases.

### `CS fundamentals` (Python) — algorithms, data structures, graph theory
**Python · MIT**

CS fundamentals reference — algorithms, data structures, graph theory.

- Consolidated notes and implementations for common CS topics.
- Supports the algorithm-heavy coursework (UCSanDiegoX, StanfordOnline) and
  quant interview preparation.

### `Quant freelancing website` (HTML) — digital freelancing site
**HTML · MIT**

Website about digital freelancing on Quantitative Finance & Computational
Mathematics.

- Static site that presents quant-finance and computational-mathematics
  freelancing services.
- Early public-facing project that led to the current quant-studio and
  Bocho work.

### [CatalaniCD](https://github.com/CatalaniCD/CatalaniCD)
**Config · ★0**

Config files for my GitHub profile.

- Profile README and GitHub configuration.

---

## Notes on excluded repositories

The following are **forks** and therefore omitted from the list above, per
the “only repos I created” requirement:

- `conectar` — fork of `mastodon/mastodon`
- `ECC` — fork of `affaan-m/ECC`
- `gruvbox` — fork of `morhetz/gruvbox`
- `novatorem` — fork of `novatorem/novatorem`
- `dopamine` — fork of `google/dopamine`
- `interview` — fork of `Olshansk/interview`
- `docker-tws` — fork of `docker-tws/docker-tws`
- `finta` — fork of `peerchemist/finta`
- `backtrader` — fork of `mementum/backtrader`
- `freqtrade` — fork of `freqtrade/freqtrade`
- `py-quantmod` — fork of `jackluo/py-quantmod`
- `TradingGym` — fork of `Yvictor/TradingGym`
- `Stockfish` — fork of the official Stockfish chess engine
- `ML for Algorithmic Trading` — course code companion (fork of the book’s repo)

If you later want any of these treated as original work (for example, if you
made substantial changes to a fork), add them back with a clear note.
