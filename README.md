# Atlas

Atlas is an Open WebUI + Hermes based agent system.

## Goal

Build a usable MVP without rewriting chat UI, streaming, conversation history, or agent runtime from scratch.

## Initial Architecture

User -> Reverse Proxy / HTTPS -> Open WebUI -> Hermes API Server -> Hermes Agent Runtime

## MVP Order

1. Run Hermes standalone
2. Enable Hermes API Server
3. Connect Open WebUI to Hermes
4. Create Atlas Orchestrator profile
5. Add a small set of skills
6. Add safe tools
7. Add file analysis
8. Add RAG later