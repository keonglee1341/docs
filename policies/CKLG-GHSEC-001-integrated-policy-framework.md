# Integrated Policy Framework
## CK LEE GLOBAL — Policy Suite 2027
**Document ID:** CKLG-GHSEC-001  
**Version:** 0.2 — Draft for review  
**Prepared:** 12 December 2026  
**Repository:** keonglee1341/docs  
**Status:** Proposed; not approved or legally certified

---

## 1. Purpose and status

This framework establishes baseline governance, information-security, privacy, compliance, software-development, records-management and operational-resilience controls for projects that the relevant organisation formally adopts.

It is a proposed internal policy framework only. It does not create a company, bank, financial institution, regulator, government department, public authority, licence, legal appointment, approval, partnership or right to conduct regulated activity. It must not be represented as an official Malaysian Government, Bank Negara Malaysia, Securities Commission Malaysia, Bursa Malaysia, court or law-enforcement policy.

Each legal entity must adopt this framework through its own properly authorised board or management process. Where entities operate in different jurisdictions, local law and binding regulatory requirements take precedence. Conflicts must be referred to qualified local counsel and the relevant compliance officer.

**Approval fields:** Legal entity: [TO BE CONFIRMED] · Board/approving body: [PENDING] · Effective date: [PENDING] · Policy owner: [PENDING] · Review date: [PENDING].

## 2. Governance and accountability

1. The board or equivalent governing body retains ultimate accountability for risk appetite, policy approval, oversight and adequate resources.
2. Management implements approved controls and maintains evidence of operation.
3. A designated policy owner coordinates maintenance, training, exceptions and annual review.
4. Compliance, risk, information security and internal audit functions must have appropriate independence, access and escalation routes.
5. Where an Independent Audit & Integrity Committee is established, it reports to the board and operates independently of business sponsors and persons whose conduct may be under review.
6. No founder, director, investor, employee, contractor, public official or external party may bypass mandatory legal, security, audit or approval controls.
7. Conflicts of interest must be declared, recorded, assessed and managed. Recusals and decisions must be documented.

## 3. Information security policy

- Classify information as Public, Internal, Confidential or Restricted.
- Apply least-privilege access, role-based permissions, unique user accounts and periodic access recertification.
- Require multi-factor authentication (MFA) for GitHub, cloud, email, financial and administrative accounts wherever supported.
- Use approved password managers; prohibit shared passwords, plaintext secrets and credential reuse.
- Encrypt sensitive information in transit and at rest using current, supported standards.
- Store production credentials in an approved secrets manager; never commit credentials, private keys, tokens or recovery codes to source control.
- Patch supported systems according to risk and documented service-level targets.
- Maintain asset inventories, threat assessments, secure configuration baselines and security logs.
- Report suspected compromise immediately through the incident-response process.
- Test security controls periodically and track remediation to closure.

## 4. GitHub repository and software-development policy

- Repositories containing non-public business material must be private unless an authorised owner documents a reason for public release.
- Enable MFA and enforce organisation/repository access controls.
- Grant access only to named users and approved teams; remove access promptly when roles end or change.
- Protect the default and release branches. Require pull requests, at least one independent review, passing required checks and resolution of review conversations before merge where the platform supports these controls.
- Restrict force pushes and branch deletion on protected branches.
- Use CODEOWNERS or an equivalent ownership process for sensitive paths.
- Pin or review third-party dependencies; scan for vulnerable dependencies, exposed secrets and code security issues.
- Require signed commits or verified identity for sensitive repositories where practicable.
- Use separate development, test and production environments. Production deployment requires authorised approval and a traceable release.
- Do not place personal data, customer financial records, identity documents, authentication secrets or live production datasets in GitHub. Use synthetic or properly anonymised test data.
- Review GitHub Apps, OAuth grants, deploy keys, webhooks and CI/CD permissions periodically. Apply least privilege to automation tokens.
- Maintain a documented backup and recovery approach for critical repositories and configuration.
- Public release requires owner approval, legal/IP review, secret scanning and privacy review.

## 5. Privacy and data-protection policy

- Identify the purpose and lawful basis before collecting or using personal data.
- Collect only information necessary for a specified, legitimate purpose; do not repurpose data without a lawful basis and appropriate notice.
- Provide clear privacy notices describing purposes, disclosures, retention, rights and contact channels.
- Restrict access by job role and maintain access logs for sensitive datasets.
- Use written data-processing and confidentiality terms with vendors and service providers.
- Assess cross-border transfers, hosting locations and onward disclosures under applicable law.
- Establish retention schedules and securely delete or anonymise information when no longer required, subject to legal holds and statutory retention duties.
- Provide a process for access, correction and other applicable data-subject requests.
- Assess suspected personal-data breaches promptly, preserve evidence and make notifications to regulators and affected persons when required by applicable law.
- Do not sell personal data or disclose it to unrelated parties without a lawful basis and required consent or authorisation.

## 6. Legal, regulatory and corporate compliance policy

- Maintain a legal obligations register for each entity, activity and jurisdiction.
- Obtain legal advice and all required licences, registrations, approvals and permits before commencing regulated or restricted activities.
- Do not imply that a private organisation has sovereign, governmental, judicial, enforcement, regulatory or central-bank authority.
- Ensure contracts identify the correct legal parties, authority to sign, scope, fees, governing law, dispute resolution and termination rights.
- Maintain accurate statutory registers, corporate records, board minutes, filings and beneficial-ownership information as required by law.
- Screen counterparties, beneficial owners and relevant transactions where legally required and proportionate.
- Maintain a documented process for complaints, investigations, regulatory correspondence and litigation holds.
- Never destroy, alter, conceal or fabricate records relevant to an inquiry, audit, dispute or legal proceeding.

## 7. Anti-bribery, anti-corruption and AML/CFT policy

- Prohibit bribery, kickbacks, facilitation payments where unlawful, secret commissions, embezzlement, fraud, corruption and improper influence.
- Prohibit the concealment, conversion, transfer or use of proceeds of crime.
- Apply risk-based customer, supplier, intermediary and beneficial-owner due diligence where required.
- Identify politically exposed persons and sanctions exposure where legally required; apply enhanced review proportionate to risk.
- Document source-of-funds and source-of-wealth checks where required by the activity and applicable law.
- Maintain transaction monitoring and escalation controls appropriate to the entity's lawful business.
- Reject anonymous or opaque arrangements where required checks cannot be completed.
- Escalate suspicious activity to the designated compliance officer. Make external reports only through legally authorised channels and within applicable legal requirements.
- Prohibit tipping-off where the law restricts disclosure of a report or investigation.
- Maintain accurate books and records; prohibit off-book accounts and false invoices.
- Provide confidential reporting channels and protect good-faith reporters from retaliation.
- No policy or internal instruction may obstruct a lawful investigation or override statutory reporting duties.

## 8. Financial, credit and investment information policy

- Clearly distinguish research, proposals, indicative figures, forecasts, commitments, approved budgets and completed transactions.
- Mark unverified amounts, counterparties, assets, ownership claims and funding sources as **UNVERIFIED / SUBJECT TO DOCUMENTARY DUE DILIGENCE**.
- No employee or representative may promise loans, refinancing, deposits, returns, guarantees, custody, banking services, securities dealing or investment performance without the relevant legal authority and documented approvals.
- Credit decisions must be made by the properly authorised lender or credit committee under its own policies, not presumed from a proposal or platform label.
- Client funds and company funds must be segregated as required by law and contract. Never route funds through personal accounts to avoid controls.
- Apply independent reconciliation, dual authorisation, payment verification and fraud controls.
- Investment research must disclose assumptions, risks, conflicts and data limitations. No statement is a personal recommendation unless lawfully authorised and appropriately documented.
- Maintain audit trails for approvals, valuations, transfers, reconciliations and changes to financial records.
- Obtain independent legal, tax, accounting and regulatory review before launching financial products or cross-border funding structures.

## 9. Confidentiality and information-sharing policy

- Use confidentiality agreements where appropriate, but do not treat an agreement as permission to break the law.
- Share information only with authorised recipients for a defined purpose and minimum necessary scope.
- Verify recipient identity, authority, destination and secure transmission method before disclosure.
- Regulator, court, law-enforcement and statutory disclosures must be handled through verified official channels and in accordance with applicable law.
- Maintain a disclosure register for sensitive information, including recipient, purpose, authority, date and scope.
- Do not disclose another entity's, client's, employee's or partner's confidential information without lawful authority.
- Apply retention, access revocation and secure disposal controls to shared material.

## 10. Records, evidence and audit policy

- Maintain complete, accurate, attributable and tamper-evident business records.
- Record approvals, policy exceptions, access changes, security incidents, financial transactions, contracts and material decisions.
- Preserve original evidence and metadata where practicable; document chain of custody when evidence may be used in an investigation or proceeding.
- Apply legal holds immediately when litigation, investigation, audit or regulatory review is reasonably anticipated.
- Internal audit must be risk-based and sufficiently independent from the activities audited.
- Findings must have an owner, risk rating, corrective action, due date and closure evidence.
- Do not represent an internal audit as an external statutory audit or regulator certification.

## 11. Incident response and business continuity

1. **Prepare:** Maintain contacts, escalation paths, asset inventories, backups and response playbooks.
2. **Identify:** Record the time, systems, data and suspected impact; preserve logs and evidence.
3. **Contain:** Limit further harm without destroying evidence; revoke compromised credentials and isolate affected systems as appropriate.
4. **Eradicate and recover:** Remove the cause, restore from verified backups, validate integrity and monitor for recurrence.
5. **Notify:** Legal, privacy and compliance owners determine notification duties and deadlines under applicable law.
6. **Learn:** Complete a post-incident review, corrective-action plan and board-level escalation for material incidents.

Business continuity plans must identify critical services, recovery time and recovery point objectives, alternate personnel, communication arrangements and periodic test schedules. Objectives remain **PENDING** until approved through a business impact analysis.

## 12. People, suppliers and acceptable use

- Conduct lawful, role-appropriate screening and confidentiality onboarding.
- Provide periodic training on security, privacy, conflicts, anti-bribery, AML/CFT and incident reporting.
- Apply documented disciplinary and access-removal procedures consistent with employment law.
- Conduct supplier due diligence proportionate to criticality, data access and financial exposure.
- Contracts must address security, privacy, subcontractors, breach notification, audit rights, data return/deletion and exit support where appropriate.
- Prohibit unauthorised software, unlicensed content, unlawful surveillance, harassment, retaliation and misuse of organisational systems.

## 13. Exceptions, enforcement and reporting

Exceptions must be time-limited, documented, risk-assessed, approved by the authorised owner and compensating controls recorded. No exception may waive a legal requirement. Material exceptions must be reported to the board or designated committee.

Suspected breaches should be reported through [INTERNAL REPORTING CHANNEL — TO BE CONFIGURED]. Reports must be handled confidentially to the extent lawful. Retaliation against good-faith reporting is prohibited.

Violations may result in access suspension, investigation, contractual remedies or disciplinary action, subject to due process and applicable law. Referral to authorities must be made where legally required or otherwise authorised.

## 14. Implementation and review

Before this framework is treated as operational, the adopting entity must:
1. Confirm its legal name, jurisdiction, business activities and accountable board.
2. Appoint policy owners for security, privacy, compliance, finance and audit.
3. Complete a legal and regulatory obligations assessment.
4. Complete data mapping, asset inventory and risk assessment.
5. Configure GitHub protections, MFA, secret scanning, dependency scanning and review rules.
6. Approve retention schedules, incident contacts, backup objectives and reporting channels.
7. Train affected personnel and retain acknowledgement records.
8. Approve the final policy and publish its effective date.

Review at least annually and after material changes to law, business activity, systems, incidents or organisational structure.

## 15. Malaysia legal review register — updated 12 December 2026

The detailed, source-linked register is maintained in `policies/CKLG-LEG-008-malaysia-legal-regulatory-register-dec-2026.md` and must be read with this framework.

Priority changes verified against official sources at the review cut-off include:
- Personal Data Protection Act 2010 (Act 709), as amended by Act A1727, with phased commencement on 1 January, 1 April and 1 June 2025.
- AMLA 2001 (Act 613), as amended by Act A1761, in force from 1 March 2026.
- Whistleblower Protection Act 2010 (Act 711), as amended by Act A1777, in force from 15 January 2026.
- Cyber Security Act 2024 (Act 854), in force from 26 August 2024.
- Online Safety Act 2025 (Act 866), in force from 1 January 2026, with subsequent subsidiary instruments listed by AGC.
- Cybercrimes Act 2026 (Act 889), assented to 1 December 2026 and published 11 December 2026, but **not yet in force** as at 12 December 2026. Track its commencement Gazette; do not treat it as operative law before commencement.
- Witness Protection (Amendment) Act 2026 (Act A1797), with commencement recorded for 15 January 2027; track as a future commencement.

The legal register also scopes the Federal Constitution, courts and procedure, AGC/public prosecution boundaries, Companies Act 2016, MACC Act 2009, sector-specific financial legislation, employment, tax and relevant subsidiary legislation. Applicability must be determined entity-by-entity and activity-by-activity.

This is a scoping and change-monitoring list, not a legal opinion or exhaustive statement of applicable law. Qualified Malaysian counsel must verify official Gazette texts, commencement dates, transitional provisions, current regulator guidance and the entity's actual activities. The AGC portal notes that online updated texts are not necessarily authentic printed Gazette copies; obtain authoritative materials for legal proceedings and formal reliance. Other jurisdictions require separate local-law review.

## 16. Document control

| Field | Value |
|---|---|
| Document ID | CKLG-GHSEC-001 |
| Version | 0.1 Draft |
| Prepared date | 12 December 2026 |
| Policy owner | Pending appointment |
| Legal review | Pending |
| Board approval | Pending |
| Effective date | Pending |
| Next review | 12 months after approval |
| Classification | Internal draft |

**Disclaimer:** This document is a governance drafting aid. It is not legal, tax, accounting, investment, banking or regulatory advice; does not establish regulatory compliance; and must not be used as evidence of licence, approval, certification, government endorsement or authority. Obtain qualified professional review before adoption or external reliance.
