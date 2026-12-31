# Core Banking & Digital Banking Architecture

**Status:** Target-state architecture proposal; no vendor, system or production environment is confirmed.

## 1. Design principles
Security by design; least privilege; segregation of duties; privacy by design; auditable transactions; resilience; open standards where safe; controlled change; data accuracy; and compliance with applicable BNM technology and outsourcing requirements.

## 2. Logical architecture
Proposed modular domains:
- Core ledger and customer/account master.
- Deposits and financing/loan servicing (activated only if authorised).
- Payments and settlement interfaces (only within approved permissions).
- Treasury, liquidity and financial accounting.
- Customer onboarding, KYC and case management.
- Digital channels: web, mobile, contact centre and secure messaging.
- Fraud monitoring, AML transaction monitoring and sanctions screening.
- Risk data mart, regulatory reporting and management information.
- Document management, consent, complaints and customer communications.
- Identity, access management, security monitoring and audit logging.

## 3. Architecture controls
- Maintain authoritative books and records with immutable audit trails.
- Use maker-checker controls for sensitive transactions and privileged changes.
- Enforce multifactor authentication, privileged-access management and periodic recertification.
- Encrypt sensitive data in transit and at rest; manage keys independently.
- Segment production, test, development and disaster-recovery environments.
- Use secure APIs, rate limits, authentication, monitoring and third-party access controls.
- Reconcile ledgers, payment files and external statements daily or at a risk-appropriate frequency.
- Prohibit shared administrator accounts and unlogged manual database changes.

## 4. Data governance
Define data owners, classification, permitted purposes, retention schedules, lineage, quality controls, access logs and deletion rules. Cross-border transfers and vendor hosting require legal, privacy, security and regulatory assessment. Customer data must not be shared with other group entities for unrelated purposes.

## 5. Resilience
Set business impact analyses, recovery time and recovery point objectives based on criticality and applicable requirements. Maintain backups protected from alteration, geographically separated recovery capability, incident response playbooks and regular recovery exercises. Document critical third-party dependencies and exit plans.

## 6. Software and vendor selection
Run due diligence on financial stability, security certifications, operational track record, data location, subcontractors, incident history, service levels, audit rights, regulatory access, business continuity, portability and termination support. Contract terms must permit appropriate oversight and access by the institution, auditors and regulators as required.

## 7. Development lifecycle
Requirements → architecture review → threat modelling → secure development → independent testing → user acceptance → change approval → controlled deployment → monitoring. High-risk releases require rollback plans and post-implementation review.

## 8. AI and automation
AI may assist with document classification, anomaly detection and staff decision support only after validation and governance. No autonomous approval of credit, account restrictions, suspicious-activity decisions or customer outcomes without legally compliant human oversight and explainability. Maintain model inventory, validation, bias testing, drift monitoring and appeal/escalation channels.

## 9. Implementation gates
Do not select or procure a production core banking platform until the legal business model, licence pathway, operating scale, product scope, security requirements and budget are approved. Conduct independent architecture and penetration testing before go-live.
