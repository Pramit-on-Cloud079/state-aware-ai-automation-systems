# State-Aware AI Automation Systems (n8n)

This repository documents a set of **production-grade automation systems** built using **n8n, LLMs, and a centralized memory layer**.

These systems are designed for real-world operation where:
- Inputs are unstructured (voice, chat, text)
- Context must persist across sessions and channels
- Automations must scale safely without API throttling
- Failures must be observable and recoverable

The focus of this repository is **system architecture and design decisions**, not raw workflow exports.

---

## What This Repository Demonstrates

• Adaptive intake orchestration (low-latency vs batch-safe execution)  
• State-aware AI reasoning using shared memory (Supabase)  
• Client-facing automation systems (voice, WhatsApp, web)  
• Leadership-level synthesis from operational data  
• Production patterns: normalization, idempotency, cleanup, observability  

---

## Systems Overview

### 1. AI Task Intake & Orchestration Engine
Transforms unstructured voice or text inputs into categorized, assigned, and auditable tasks using adaptive routing and AI reasoning.

📁 `systems/ai-task-intake-orchestrator/`

---

### 2. Client Memory & Lookup Engine
A shared memory layer that allows AI agents and workflows to retain context across channels and sessions.

📁 `systems/memory-engine/`

---

### 3. Airtable → ClickUp Execution Layer
Maps structured intake data into ClickUp tasks with conditional logic, leadership advisory injection, and idempotent execution.

📁 `systems/task-execution-layer/`

---

### 4. Conversational AI Agents (Voice & WhatsApp)
Client-facing AI agents that handle intake, qualification, lookup, and routing while logging all actions for observability.

📁 `systems/conversational-agents/`

---

### 5. Leadership Advisory & Digest Engine
Generates advisory notes and weekly leadership summaries from operational task data.

📁 `systems/leadership-advisory-engine/`

---

## What You Will Not Find Here

• Raw n8n JSON exports  
• Client-specific secrets or business logic  
• Step-by-step tutorials  

This repository is meant to show **how I think, design, and reason about automation systems**.

---

If you'd like a walkthrough of any system, I’m happy to explain the architecture live.
