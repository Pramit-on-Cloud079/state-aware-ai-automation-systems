# State-Aware AI Automation Systems (n8n)

This repository documents a set of **production-grade automation systems** built using **n8n, LLMs, and a centralized memory layer**.

These systems are designed for real-world operation where:
- Inputs are unstructured (voice, chat, text)
- Context must persist across sessions and channels
- Automations must scale safely without API throttling
- Failures must be isolated, observable, and recoverable

The focus of this repository is **system architecture and design decisions**, not raw workflow exports.

---

## What This Repository Demonstrates

• Adaptive intake orchestration (low-latency vs batch-safe execution)  
• State-aware AI reasoning using shared memory (Supabase/PostgreSQL)  
• Client-facing automation systems (voice, WhatsApp, web)  
• Deterministic execution layers decoupled from AI reasoning  
• Leadership-level synthesis from operational data  
• Production-grade failure handling, normalization, and observability  

---

## Systems Overview

### 1. AI Task Intake & Orchestration Engine
Transforms unstructured voice or text inputs into categorized, assigned, and auditable tasks using adaptive routing (rapid vs batch-safe execution) and AI reasoning.

📁 `systems/ai-task-intake-orchestrator/`

---

### 2. Client Memory & Lookup Engine
A centralized memory layer that allows AI agents and workflows to retain identity, preferences, and conversation context across channels and sessions.

📁 `systems/memory-engine/`

---

### 3. Task Execution Layer (Airtable → ClickUp)
A deterministic execution layer that translates AI decisions into operational tasks while enforcing validation, idempotency, and auditability.

📁 `systems/task-execution-layer/`

---

### 4. Conversational AI Agents (Voice & WhatsApp)
Client-facing AI agents that handle intake, lookup, qualification, and routing while persisting memory and emitting structured execution events.

📁 `systems/conversational-agents/`

---

### 5. Leadership Advisory & Digest Engine
Generates leadership advisory notes and periodic digests by synthesizing operational task data into decision-ready insights.

📁 `systems/leadership-advisory-engine/`

---

### 6. Fail-Safe Execution & Observability Layer
A cross-cutting system that ensures failures are contained, normalized, logged, and recoverable without blocking overall system progress.

This includes:
- Item-level fault isolation
- Centralized error normalization
- Structured error logging
- Asynchronous, non-blocking execution
- AI guardrails between reasoning and execution

📁 `systems/fail-safe-observability/`

---

## What You Will Not Find Here

• Raw n8n JSON exports  
• Client-specific secrets or proprietary business logic  
• Node-by-node or click-through tutorials  

This repository is intentionally **architecture-first** and focused on how real-world automation systems are designed, reasoned about, and operated.

---

If you'd like a walkthrough of any system, I’m happy to explain the architecture, tradeoffs, and failure-handling strategies live.
