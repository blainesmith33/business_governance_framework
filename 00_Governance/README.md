# 00_Governance — recovered subsystem design

Source: [archived subsystem discussion](../extracted_chats/00_Governance%20Structure_6a6cefa9-10dc-83e8-ba54-d326e91dee82.md). Baseline: `ea29fe3723d104047e9f9d040debbaa57bd3bf95`.

Status: recovered draft; not approved or operational.

The following historical design is adapted as a draft. Original archives remain unchanged; current numbering and the [architecture reconciliation](../ARCHITECTURE_RECONCILIATION.md) control. Illustrative permissions and maturity claims are not actual grants or verified results.


Perfect. This chat will serve as the **00_Governance** subsystem for the **Business Governance Framework (BGF)**.

The purpose of this subsystem is to define the governing rules that every other subsystem must follow. It is the highest authority within the framework and should change infrequently compared to the implementation subsystems.

I recommend structuring it roughly as follows:

1. **Purpose & Scope**
   - Mission of the Business Governance Framework
   - What is governed
   - What is intentionally outside the scope

2. **Governing Principles**
   - Single source of truth
   - Evidence over assumption
   - Traceability
   - Version control
   - Auditability
   - Automation-first
   - Human oversight
   - Continuous improvement

3. **Authority Hierarchy**
   - Governance
   - Policies
   - Standards
   - Procedures
   - Work Instructions
   - Automation Rules
   - Operational Records

4. **Decision Governance**
   - How decisions are proposed
   - Review requirements
   - Approval authority
   - Versioning
   - Deprecation process
   - Exception handling

5. **Document Governance**
   - Naming conventions
   - Metadata requirements
   - Version numbering
   - Lifecycle states (Draft → Review → Approved → Archived)

6. **Risk & Compliance**
   - Risk classification
   - Control requirements
   - Evidence retention
   - Audit requirements

7. **AI Governance**
   - Approved AI roles
   - Human approval requirements
   - Verification standards
   - Prompt governance
   - AI-generated artifact handling

8. **Framework Governance**
   - How BGF governs itself
   - Change management
   - Framework evolution
   - Compatibility between framework versions

9. **Interfaces**
   - Relationship to ACMP
   - Relationship to future projects
   - Integration requirements

10. **Governance Charter**
    - The foundational principles that every subsystem inherits.

Since you've separated the projects, I would treat **BGF** as the permanent governance framework and **ACMP** as the first project that is governed by BGF. That allows future projects to reuse the same governance model instead of embedding governance inside each project. 


## Reconstructed companion documents

- [Governance_Charter](Governance_Charter.md)
- [Decision_Governance](Decision_Governance.md)
- [Document_Governance](Document_Governance.md)
- [Framework_Change_Control](Framework_Change_Control.md)

## Additional recovered drafts

- [Guiding principles](Guiding_Principles.md)
- [Definitions](Definitions.md)
- [Risk and compliance](Risk_and_Compliance.md)
- [Framework interfaces](Framework_Interfaces.md)
