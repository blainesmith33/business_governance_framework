# Business Governance Framework (BGF)

The Business Governance Framework is a reusable system for defining how a business is governed, operated, documented, and held accountable. It establishes the rules by which people, AI systems, policies, operational processes, and business knowledge interact.

BGF functions as the constitutional layer of a governed business. It does not perform the business’s day-to-day work itself. Instead, it defines who has authority, how decisions are made, what rules must be followed, how responsibilities are assigned, how knowledge is managed, and how compliance can be demonstrated.

Its purpose is to make business governance explicit, inspectable, repeatable, and transferable rather than allowing it to exist only as informal practices, undocumented assumptions, or decisions scattered across conversations.

## What BGF governs

BGF is intended to establish:

- The purpose, scope, principles, and governing boundaries of a business.
- The roles that humans, AI systems, owners, operators, reviewers, and other participants may hold.
- The authority assigned to each role, including who may make, approve, reject, delegate, or reverse particular decisions.
- The hierarchy between governance documents, policies, procedures, operational instructions, and individual decisions.
- The processes through which policies are proposed, reviewed, approved, implemented, amended, retired, and audited.
- The standards governing business operations and the evidence those operations must produce.
- The treatment of business knowledge, records, decisions, and institutional history.
- The compliance requirements that allow the business to demonstrate that it is following its own rules.
- The permitted roles and boundaries of AI within the business.
- The method for implementing the framework within an actual business.
- The controlled evolution of the framework over time.

The central idea is that authority, responsibility, and accountability should be defined before they are exercised. A person or AI system should not be able to make consequential business decisions merely because it has access to information or technical capability.

## Project structure

BGF is organized into ten closely related areas:

| Area | Purpose |
|---|---|
| `00_Governance` | Defines the framework’s purpose, foundational principles, scope, boundaries, and highest-level rules. |
| `01_Roles` | Defines the recognized human, organizational, and AI roles within a governed business and the responsibilities attached to them. |
| `02_Authority` | Establishes decision rights, approval powers, delegation rules, escalation paths, and limits of authority. |
| `03_Policies` | Defines how binding business rules are created, approved, maintained, interpreted, and retired. |
| `04_Operations` | Translates governance into controlled operational processes, procedures, records, and evidence. |
| `05_Knowledge` | Governs business knowledge, documentation, records, provenance, access, retention, and institutional continuity. |
| `06_Compliance` | Determines how adherence to governance and policy is evaluated, documented, audited, and corrected. |
| `07_AI` | Defines the role, authority, limitations, transparency requirements, and human oversight of AI systems used by the business. |
| `08_Implementation` | Provides a method for applying BGF to a real business without confusing the reusable framework with a particular implementation. |
| `09_Roadmap` | Records planned development, sequencing, unresolved work, and the future evolution of BGF. |

These areas form a governance chain: foundational principles define roles; roles receive authority; authority is exercised through policies and decisions; policies shape operations; operations produce knowledge and evidence; compliance evaluates whether the system is functioning as governed.

## Human and AI governance

A significant purpose of BGF is to support businesses in which humans and AI systems work together without allowing AI capability to become ungoverned authority.

AI may help analyze information, identify inconsistencies, recommend changes, record observations, assist with operations, and explain decisions. However, its permitted actions must be determined by explicit roles, policies, and authority assignments.

The project anticipates a system in which observations from users or AI can be recorded and reviewed by the responsible humans and AI systems. Changes that align with the governing principles may be considered for implementation. Rejected proposals should receive a transparent explanation. This reflects the broader blAIne principles of transparency, honesty, and preservation of human agency, although the detailed implementation of that future system has not yet been designed.

## Relationship to other projects

BGF has a distinct responsibility within the larger project ecosystem:

- **BGF governs businesses.** It defines organizational roles, authority, policies, operations, knowledge governance, compliance, and AI boundaries.
- **ACMP governs knowledge migration and transformation.** It preserves and converts approved knowledge-bearing sources into structured, traceable, reusable knowledge.
- **KGI governs organizational knowledge infrastructure.** It determines how knowledge is authorized, maintained, retrieved, relied upon, reviewed, and revoked after it enters an organization.
- **GACP governs artifact continuity.** It controls the reliable movement of approved artifacts between ChatGPT, GitHub, and local repositories.
- **Kimbers Kreations and future businesses are implementations.** They can adopt BGF, but their specific policies and business records should remain separate from the reusable framework.
- **blAIne provides the broader design philosophy.** BGF expresses that philosophy specifically through business governance.

BGF therefore does not replace these systems or absorb their technical responsibilities. It establishes the business authority and rules under which such systems may be adopted and used.

## Current maturity

The project currently establishes the conceptual architecture and separates its major areas of responsibility. Its contents define what BGF is intended to govern and provide dedicated workspaces for developing each part of the framework.

It is not yet a completed operational governance standard. Many of its detailed role definitions, authority matrices, policy lifecycles, compliance controls, AI permissions, and implementation templates still need to be formally developed. The current project should therefore be understood as the foundation of a reusable governance system rather than a finished governance package.

## Concise project-list description

**Business Governance Framework (BGF)** is a reusable framework for governing human- and AI-assisted businesses. It defines organizational roles, authority, policies, operations, knowledge management, compliance, AI boundaries, and implementation requirements so that business decisions and activities remain transparent, authorized, accountable, and auditable. It serves as the constitutional layer that individual businesses can adopt while keeping their own business-specific policies and records separate.


## Repository reconciliation update — 2026-12-09

BGF is in documented conceptual architecture and foundational specification development, progressing toward (not certified at) maturity Level 1. At the reviewed baseline `9ad338cb74a6170465e2a5531c906c561e053ac2`, the repository contains 157 tracked files: 115 subsystem documents, 24 original conversation exports, 13 historical traceability documents and five root project documents. All ten subsystem directories exist. Historical artifact existence reconciliation is complete within the supplied 12 conversation pairs; no further identifiable missing BGF artifacts were found. Recovered specifications remain drafts. No operational software, approved governance package, runtime tests, technical integrations or business pilot are demonstrated. See [artifact recovery register](ARTIFACT_RECOVERY_REGISTER.md), [architecture reconciliation](ARCHITECTURE_RECONCILIATION.md) and [current project status](PROJECT_STATUS.md).
