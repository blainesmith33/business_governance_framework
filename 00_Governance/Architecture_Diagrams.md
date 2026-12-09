# Architecture diagrams

Status: recovered conceptual draft, not implemented architecture.

Source: [Roadmap conversation](../extracted_chats/09%20Roadmap%20Overview_6a6cf106-10b8-83e8-823b-e4500b9b4e4e.md) and subsystem overview designs.

```mermaid
flowchart TD
 G[00 Governance] --> R[01 Roles]
 R --> A[02 Authority]
 A --> P[03 Policies]
 P --> O[04 Operations]
 O --> K[05 Knowledge]
 K --> C[06 Compliance]
 A --> AI[07 AI]
 K --> AI
 C --> AI
 G --> I[08 Implementation]
 I --> E[09 Roadmap]
 E --> G
```

Conceptual relationships only; arrows do not imply exclusive dependencies or implemented interfaces. See [architecture reconciliation](../ARCHITECTURE_RECONCILIATION.md).
