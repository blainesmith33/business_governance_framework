# 01_Roles — recovered subsystem design

Source: [archived subsystem discussion](../extracted_chats/BGF%2001_Roles%20Subsystem_6a6cf000-2870-83e8-b9a8-a1eabc213b87.md). Baseline: `ea29fe3723d104047e9f9d040debbaa57bd3bf95`.

Status: recovered draft; not approved or operational.

The following historical design is adapted as a draft. Original archives remain unchanged; current numbering and the [architecture reconciliation](../ARCHITECTURE_RECONCILIATION.md) control. Illustrative permissions and maturity claims are not actual grants or verified results.


Perfect. We'll treat this chat as the **01_Roles** subsystem within the **Business Governance Framework (BGF)**.

The purpose of this subsystem is to define **who can do what**, independent of any specific business. It establishes responsibilities, authorities, accountabilities, capabilities, and interactions between actors.

I recommend organizing it like this:

```text
01_Roles/
├── README.md
├── Role_Model.md
├── Human_Roles.md
├── AI_Roles.md
├── Organizational_Roles.md
├── External_Roles.md
├── Authority_Model.md
├── Responsibility_Model.md
├── Capability_Model.md
├── Decision_Rights.md
├── Delegation_Model.md
├── Separation_of_Duties.md
└── RACI_Framework.md
```

### Scope of the Roles subsystem

This subsystem answers questions such as:

- Who performs an action?
- Who owns a process?
- Who is accountable?
- Who may approve?
- Who may delegate?
- Which AI agents have which authority?
- What capabilities are required?
- What permissions exist?
- What duties must remain separated?

---

## Core Role Types

### Human Roles

Examples:

- Business Owner
- Executive
- Manager
- Employee
- Contractor
- Customer
- Auditor
- Administrator

---

### AI Roles

Rather than treating ChatGPT as "one assistant," BGF treats AI as governed actors.

Examples:

- Governance Agent
- Knowledge Agent
- Research Agent
- Extraction Agent
- Verification Agent
- Automation Agent
- Documentation Agent
- Planning Agent
- Compliance Agent

Each AI role has:

- responsibilities
- capabilities
- permissions
- limitations
- escalation rules

---

### Organizational Roles

These represent positions within the governance structure rather than individuals.

Examples:

- Process Owner
- Data Owner
- System Owner
- Product Owner
- Service Owner
- Policy Owner

---

### External Roles

Examples:

- Vendor
- Client
- Government Agency
- Regulator
- Financial Institution
- Third-party Auditor

---

## Every role should define

```yaml
Role Name:
Role Type:
Description:

Purpose:

Responsibilities:

Authorities:

Decision Rights:

Required Capabilities:

Required Knowledge:

Inputs:

Outputs:

Accountabilities:

Constraints:

Escalation Path:

Delegation Rules:

Interfaces:

Related Policies:

Metrics:
```

---

## Relationship to the rest of BGF

```
00_Governance
        │
        ▼
01_Roles
        │
        ▼
02_Authority
        │
        ▼
03_Policies
        │
        ▼
04_Operations
        │
        ▼
05_Knowledge
        │
        ▼
06_Compliance
```

Roles provide the foundation because governance assigns responsibility before defining policies, processes, controls, and accountability.

For the ACMP and BGF projects, this subsystem will also define the AI governance model so that every AI agent has a clearly bounded role, explicit authority, and defined interfaces with other agents. This prevents capability overlap and establishes a governed multi-agent architecture rather than a collection of ad hoc assistants.


## Reconstructed companion documents

- [Role_Model](Role_Model.md)
- [Human_Roles](Human_Roles.md)
- [AI_Roles](AI_Roles.md)
- [Organizational_Roles](Organizational_Roles.md)
- [External_Roles](External_Roles.md)
- [Authority_Model](Authority_Model.md)
- [Responsibility_Model](Responsibility_Model.md)
- [Capability_Model](Capability_Model.md)
- [Decision_Rights](Decision_Rights.md)
- [Delegation_Model](Delegation_Model.md)
- [Separation_of_Duties](Separation_of_Duties.md)
- [RACI_Framework](RACI_Framework.md)
