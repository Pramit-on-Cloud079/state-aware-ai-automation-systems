# Conversational AI Agents (Voice & WhatsApp)

These agents act as **entry points** into the automation ecosystem.

They:
• Normalize inbound messages
• Resolve client identity
• Load existing memory
• Decide next actions using AI reasoning
• Log every step for observability

---

## Key Capabilities

• Existing-client detection & de-duplication  
• Intent classification (buy / sell / task / support)  
• Context-aware questioning  
• Safe fallback and escalation paths  
• End-of-interaction structured reporting  

---

## Design Principle

Agents do not “do everything”.

They:
• Collect intent
• Update memory
• Trigger downstream systems

This keeps conversations fast and systems composable.
