# ebren-showcase

Architectural overview of **Ebren**, a private Windows PE-focused, AI-assisted reverse engineering platform.

> **Note:** Ebren's source code is maintained in a private repository. This repository contains only the public architectural summary for technical reviewers and recruiters; happy to walk through implementation details and live demos in interviews.

## Architecture Overview

The diagram below outlines the conceptual pipeline from binary ingestion through deterministic analysis, evidence-grounded reconstruction and analyst-facing interfaces.

```mermaid
flowchart LR
    A["Binary Input\nWindows PE · ELF · Mach-O · Shellcode"] --> B["Deterministic Analysis\nGhidra · capa · YARA · Unicorn · Z3"]
    B --> C["Unified Knowledge Graph"]
    C --> D["Evidence-Grounded Local LLM\nOllama · Prompt Injection Defense"]
    C --> E["Gatekeeper Multi-Agent\nOrchestration & Verification"]
    D --> F["Multi-Layer Reconstruction\nPseudo-code · Estimated C"]
    E --> F
    F --> G["Interactive Call Graph Workbench\nFastAPI · React"]
    F --> H["Reporting & Integration\nSTIX 2.1 · JSON · Markdown · MCP Server"]
```

## Core Capabilities

- **Multi-format static & emulation pipeline:** Windows PE-focused analysis with support for ELF, Mach-O and shellcode, unifying Ghidra, capa, YARA, Unicorn emulation and Z3 output inside a single knowledge graph.
- **Evidence-grounded local LLM reconstruction:** Multi-layer pseudo-code and estimated-C reconstruction running on a local Ollama LLM with deterministic reconciliation and prompt injection defense.
- **Gatekeeper-verified multi-agent workflows:** Dynamic API resolution, unpacking and multi-agent analysis verified by a deterministic gatekeeper; produced no incorrect solutions on a synthetic benchmark while keeping false positives low.
- **Analyst workbench & reporting:** Interactive FastAPI and React call graph interface paired with STIX 2.1, JSON and Markdown reporting alongside an MCP server for analyst workflows.

## Scope & Contact

This showcase intentionally contains no source code, internal file layout, prompts or configuration files.

For technical walkthroughs or internship/role discussions: [mert.kurthasan@hotmail.com](mailto:mert.kurthasan@hotmail.com) · [LinkedIn](https://linkedin.com/in/mert-kurthasan)

<!-- Owner: Mert Kurthasan | Last reviewed: 2026-12-19 | Review triggers: CV update, major Ebren milestone, demo screenshots added -->
