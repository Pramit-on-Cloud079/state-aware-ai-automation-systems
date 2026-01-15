# AI Task Intake & Orchestration Engine

## Problem
Organizations receive tasks via voice notes, messages, and free text.
These inputs are unstructured, variable in size, and prone to API bottlenecks if processed naïvely.

This system ensures:
• Fast response for small inputs  
• Safe, throttled processing for large uploads  
• Consistent categorization and assignment  
• Full auditability and cleanup  

---

## High-Level Design

All inputs enter through a single intake webhook.

A **binary count check** determines execution strategy:

• **Rapid Intake Flow** — low-latency path for small uploads  
• **Scalable Batch Flow** — scheduled, rate-safe processing for large uploads  

Both paths converge into a shared AI reasoning and task execution pipeline.

---

## Rapid Intake Flow (Low Latency)

Used when input volume is small.

Key steps:
1. Detect text vs binary input
2. Transcribe audio where needed
3. Enrich with internal context (knowledge base + client list)
4. Invoke AI categorization and prioritization
5. Write structured records downstream

This path prioritizes speed while preserving observability.

---

## Scalable Batch Flow (Rate-Safe)

Used when input volume exceeds safe real-time limits.

Key design choices:
• Files are staged in storage
• Metadata is logged immediately
• A scheduled worker processes records in fixed-size batches
• Each record is deleted after successful processing

This avoids:
• API throttling
• Memory overload
• Partial failures blocking future runs

---

## Key Architectural Patterns

• Adaptive routing based on payload size  
• Stateless workers with state persisted externally  
• Idempotent record handling  
• Explicit cleanup after success  
• Shared AI logic reused across flows  

---

## Observability & Safety

Every execution:
• Logs inputs and outputs
• Captures AI decisions
• Records errors in a normalized format
• Supports replay without duplication

This makes the system suitable for high-stakes operational use.
