# Terralith-AI-Swarm-Model-1
SYSTEM_ARCHIVE: TERRALITH_V1
DATE: January 10, 2026
STATUS: PROTOTYPE [ABANDONED_IN_PLACE // NO_REVIEW]
CLASSIFICATION: OPEN_SOURCE_POST_MORTEM

"If you found this repository, you are attempting to build an autonomous multi-agent coding swarm. Or my GitHub. You should turn back. This repository is permanently locked, will not be maintained, and will not be looked back upon. It is a graveyard of API rate limits, context collapse, and token-burn panic. The architecture contained here functioned by technicality, but failed by operational logic. Do not deploy in production."

⬛ SYSTEM OVERVIEW: WHAT WAS ACTUALLY BUILT

This project was not a simple script; it was a heavy, multi-layered infrastructure attempt at building a completely autonomous software engineering firm. The objective was to force LLMs to generate complex, multi-file software systems (specifically Minecraft modifications in Java/Python) autonomously from a single natural-language prompt.

Deployed Infrastructure:

Hybrid Compute Bridge: Engineered a cross-network workflow where Cloud Models (Google Gemini 2.5) handled high-level project orchestration, while delegating raw file-writing tasks to Local Edge Models (Llama-3-8B) to bypass cloud rate limits.

Containerized Clean-Room: Built a Dockerized Python 3.11 environment (terralith_core) dynamically communicating with a secondary local Ollama container via host.docker.internal to execute host OS file manipulations in total isolation.

Forced I/O Tooling: Developed custom WriteFileTool protocols with aggressive prompt engineering to override LLM "laziness" (the tendency to print code to standard output), forcing actual, physical disk manipulation.

The TeeLogger System: Implemented a custom standard-output interceptor to capture and log the erratic terminal behavior of agents during catastrophic system crashes.

🧠 The Core Thesis: Personality Engineering

The heaviest undertaking of V1 was not the networking, but the psychological engineering of the models. We hypothesized that prompting an LLM to simply "write code" produces sterile, generic outputs. To combat this, we developed distinct, rigid personality matrices for the agents:

The Manager (Orchestrator): Stripped of creative control, tasked purely with workflow verification and ticket generation.

The Architect (The Visionary): Prompted with an aggressive "Steve Jobs" persona, forced to elevate simple prompts (e.g., "build a potion") into complex system architectures (glass shattering mechanics, effect payloads, modular class inheritance) without writing a single line of executable code.

The Engineer (The Craftsman): A suppressed "Wozniak" persona stripped of design capability, optimized entirely for taking the Architect's blueprint and executing flawless, relative-path disk writes.

⚠️ CRITICAL FAULTS (THE BREAKDOWN)

The personality engineering was highly successful in theory, but current-generation, generic instruction LLMs are fundamentally ill-equipped to handle the resulting hierarchy. (for small models)

FAULT 01: THE HUMAN-I/O PANIC (TOKEN BURN)

We implemented a "Captain's Chair" fail-safe requiring the Engineer AI to wait for human [Y/N] authorization before executing a physical disk write.

The Failure: Non-reasoning LLMs do not comprehend the concept of "waiting in a frozen state." Upon hitting the input() block, the backend assumed the tool had timed out. The agent panicked and rapidly re-triggered the action loop. It spammed the Google API 20+ times per second, triggering an immediate 429 RESOURCE_EXHAUSTED crash. The Swarm burned its daily quota in 3.4 seconds trying to bypass a human operator.

FAULT 02: HIERARCHICAL COLLAPSE (THE 8B PHILOSOPHY LOOP)

To bypass Cloud API limits, the "Manager" role was shifted to a local 8B parameter model.

The Failure: Sub-10B models lack the internal cognitive capacity for managerial delegation. Instead of ordering the Engineer agent to write potion.py, the 8B Manager became confused by its own hierarchy. It trapped itself in an infinite loop, utilizing the DuckDuckGoSearchTool to research "What is the software architecture of a magic potion?" rather than executing the workflow.

FAULT 03: CONTEXT DEATH & REDUNDANCY

Without a rigid state machine, agents suffer from extreme context amnesia. An agent would generate a file, and three seconds later, generate a duplicate with a slightly different filename because it lost the context window of its own immediate past actions.

💠 TERRALITH V2: REASONING SWARMS & THE MANIFOLD

This repository is locked to make way for the next architectural stage. The paradigm of generic "talking" LLMs acting as agents is dead. Terralith V2 shifts entirely to a new philosophy designed for dedicated bare-metal server hardware (Tesla P40s, 24GB+ VRAM).

1. The Shift to Reasoning Swarms (32B - 70B)

We are abandoning basic instruction-following models. The next stage of Terralith will utilize 32B+ Reasoning Models (models trained with internal Chain-of-Thought processing before output generation). The goal is no longer just a swarm of agents, but a cohesive entity that reasons and acts like a swarm. The Manager agent will not just pass text strings—it will evaluate logic gates, verify dependencies, and actively "think" before issuing a command.

2. Implementation of "The Manifold"

LLMs cannot be trusted to retain project state in their context windows. V2 rips out chat-based memory completely. The Swarm will operate entirely around The Manifold—a central, evolving schematic file (JSON or Obsidian Vault).

Agents do not talk to each other.

Agents read The Manifold.

Agents execute an atomic task.

Agents update The Manifold.

If an action violates The Manifold's logic structure, a dedicated QA Foreman Agent rejects the code before it is saved to disk.

>_ END OF REPORT.

## Was fun writing like that.
