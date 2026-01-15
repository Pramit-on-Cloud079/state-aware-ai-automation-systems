# Client Memory Engine

## Purpose
Enable AI agents and workflows to maintain **long-term context** across conversations, channels, and time.

This system acts as the **single source of truth** for:
• Client identity
• Preferences
• Conversation summaries
• Operational history

---

## Core Tables

• clients  
• conversations  
• client_memory  
• agent_events  
• property_search_requests (domain-specific)

Each workflow reads from and writes to this layer instead of relying on transient execution memory.

---

## Why This Matters

Without a memory layer:
• Every interaction starts from zero
• AI agents repeat questions
• Context is fragmented across tools

With this design:
• WhatsApp, voice, and web agents share state
• AI decisions improve over time
• Leadership can analyze behavior longitudinally
