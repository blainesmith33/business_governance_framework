# 02_Authority — recovered subsystem design

Source: [archived subsystem discussion](../extracted_chats/02_Authority%20in%20BGF_6a6cf02d-6ebc-83e8-b491-98464dc3f991.md). Baseline: `ea29fe3723d104047e9f9d040debbaa57bd3bf95`.

Status: recovered draft; not approved or operational.

The following historical design is adapted as a draft. Original archives remain unchanged; current numbering and the [architecture reconciliation](../ARCHITECTURE_RECONCILIATION.md) control. Illustrative permissions and maturity claims are not actual grants or verified results.


Excellent. We'll treat **02_Authority** as the subsystem that defines **who has the legal and operational right to make decisions** within the Business Governance Framework (BGF). This subsystem sits between **01_Roles** ("who exists") and the policies/protocols that govern their behavior.

## 02_Authority

**Purpose**

Define, document, delegate, and verify every authority granted within the business. Authority is not the same as responsibility.

- **Role** = what someone is.
- **Responsibility** = what they are expected to accomplish.
- **Authority** = what they are permitted to decide or approve.
- **Accountability** = who answers if something goes wrong.

A mature governance framework explicitly separates these concepts to avoid ambiguity. turn0search0

---

## Objectives

- Define every source of authority.
- Prevent unauthorized decisions.
- Document delegation of authority.
- Create clear approval chains.
- Support automation by making authority machine-readable.

---

## Scope

### Organizational Authority

Defines authority granted by the business itself.

Examples:

- Owner
- CEO
- COO
- Department Head
- Project Manager
- Team Lead

---

### Functional Authority

Authority limited to a specific function.

Examples:

Marketing Manager may approve:

- campaigns
- advertising
- marketing budget

but cannot

- hire staff
- approve payroll
- modify accounting records

---

### Financial Authority

Defines monetary approval limits.

Example

| Role | Approval Limit |
|--------|---------------:|
| Owner | Unlimited |
| Director | $50,000 |
| Manager | $5,000 |
| Team Lead | $500 |

---

### Operational Authority

Authority to make operational decisions.

Examples

- deploy software
- publish website
- release product
- approve inventory
- schedule employees

---

### Policy Authority

Who may

- create policy
- modify policy
- retire policy
- approve exceptions

---

### Information Authority

Who may

- read
- edit
- publish
- archive
- destroy

business information.

---

### AI Authority

Critical for an AI-assisted business.

Defines:

What AI may

- recommend
- generate
- classify
- automate

versus what requires human approval.

For example:

AI may

✔ Draft policy

Human must

✔ Approve policy

AI may

✔ Generate invoices

Human approves

✔ Payment

This follows the governance principle of separating an AI system's technical capability from the authority it is actually granted. turn0academia13

---

## Core Documents

- Authority Charter
- Delegation Matrix
- Approval Matrix
- Decision Rights Register
- Signature Authority Register
- Spending Authority Matrix
- Escalation Matrix
- AI Authority Matrix

---

## Data Model

Each authority should include fields such as:

- Authority ID
- Name
- Description
- Authority Type
- Granted By
- Assigned To (Role)
- Scope
- Constraints
- Financial Limits
- Geographic Limits
- Effective Date
- Expiration Date
- Review Cycle
- Status
- Evidence
- Related Policies

---

## Relationships

This subsystem depends on:

- **00_Governance**
- **01_Roles**

And is used by:

- **03_Policies**
- **04_Operations**
- **05_Knowledge**
- **06_Compliance**
- **07_AI**

---

## Guiding Principle

A concise rule for the framework:

> **Authority grants the right to decide. Responsibility assigns the duty to act. Accountability requires ownership of outcomes. Delegation transfers authority, but accountability remains with the delegating authority unless explicitly reassigned.**

This separation is a foundational element of effective governance frameworks because it makes decision rights, oversight, and accountability explicit rather than implicit. turn0search0

For BGF, I would make **02_Authority** the canonical source of truth for all decision rights, so every policy, process, automation, and AI agent can determine not just **what** can be done, but **who is authorized** to approve or perform it.


## Reconstructed companion documents

- [Authority_Charter](Authority_Charter.md)
- [Delegation_Matrix](Delegation_Matrix.md)
- [Approval_Matrix](Approval_Matrix.md)
- [Decision_Rights_Register](Decision_Rights_Register.md)
- [Signature_Authority_Register](Signature_Authority_Register.md)
- [Spending_Authority_Matrix](Spending_Authority_Matrix.md)
- [Escalation_Matrix](Escalation_Matrix.md)
- [AI_Authority_Matrix](AI_Authority_Matrix.md)
