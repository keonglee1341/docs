# CKLG-GHSEC-001 — Independent Review Checklist
**Related document:** `policies/CKLG-GHSEC-001-integrated-policy-framework.md`  
**Related pull request:** #1  
**Status:** Review template — all sign-offs pending

> Complete this checklist before approval or merge. Reviewers must be suitably qualified, independent where required, and authorised by the adopting legal entity. Do not enter personal data, confidential client records or privileged legal advice in public issue comments.

## 1. Legal counsel review

- [ ] Confirm the adopting legal entity's exact registered name, registration status, jurisdiction and business activities.
- [ ] Identify applicable Malaysian laws, subsidiary legislation, commencement dates, regulator guidelines and licence conditions as at the proposed effective date.
- [ ] Assess the Competition (Amendment) Act 2026 (Act A1800) and Competition Commission (Amendment) Act 2026 (Act A1801), recorded by AGC as commencing 1 December 2026, where the entity's activities may be affected.
- [ ] Re-check the AGC status and commencement instrument for the Cybercrimes Act 2026 (Act 889); do not infer commencement from publication or an unrelated generic Gazette listing.
- [ ] Determine whether any proposed activity is regulated (including banking, lending, payment services, deposit-taking, securities, investment advice, remittance, digital assets or credit reporting).
- [ ] Confirm required licences, registrations, approvals, contractual permissions and cross-border restrictions before any regulated activity begins.
- [ ] Review privacy notices, lawful bases, data-subject rights, retention, breach notification and cross-border transfers.
- [ ] Review anti-bribery, AML/CFT, sanctions, beneficial-ownership and suspicious-transaction escalation obligations relevant to the actual business.
- [ ] Review employment, whistleblowing, evidence preservation, litigation hold, records retention and contract provisions.
- [ ] Record legal qualifications, gaps, required amendments and the jurisdictions covered.
- [ ] Confirm the document does not imply government endorsement, statutory authority, licence or regulatory approval.
- [ ] Verify the current AGC Federal Legislation portal and Gazette for amendments, commencement notifications and subsidiary legislation as at the review date.
- [ ] Specifically assess Act A1727 (PDPA amendments), Act A1761 (AMLA amendment; in force 1 March 2026), Act A1777 (Whistleblower Protection amendment; in force 15 January 2026), Act 854 (Cyber Security Act), Act 866 (Online Safety Act; in force 1 January 2026), Act 889 (Cybercrimes Act 2026; not yet in force as at 12 December 2026), and Act A1797 (Witness Protection amendment; scheduled 15 January 2027).
- [ ] Distinguish enacted, gazetted, commenced and not-yet-in-force provisions; record the relevant P.U. (B) commencement notice.
- [ ] Confirm court venue, standing, procedural rules, limitation periods and authorised representation before any court filing.
- [ ] Confirm AGC / public-authority communications use verified official channels and do not purport to direct prosecutorial or judicial decisions.
- [ ] Record source URLs, access date, counsel interpretation, entity applicability and implementation owner in CKLG-LEG-008.

**Reviewer / firm:** [PENDING]  
**Scope and jurisdictions:** [PENDING]  
**Review date:** [PENDING]  
**Outcome:** [PENDING — Approved / Approved with changes / Not approved]  
**Evidence or reference:** [PENDING]

## 2. Information security review

- [ ] Confirm repository visibility and organisation ownership are appropriate for the document classification.
- [ ] Enforce MFA and least-privilege access for members, collaborators, GitHub Apps and automation.
- [ ] Protect default and release branches; require pull requests, independent review and required status checks.
- [ ] Configure secret scanning, push protection (where available), dependency review and code scanning appropriate to the repository.
- [ ] Review Actions permissions, workflow token permissions, third-party actions and deployment credentials.
- [ ] Confirm production secrets and personal/customer data are excluded from source control.
- [ ] Define backup, recovery, logging, alerting and access-review responsibilities.
- [ ] Test incident escalation, credential revocation and repository recovery.
- [ ] Document control limitations imposed by the GitHub plan or connected tooling.

**Reviewer / team:** [PENDING]  
**Review date:** [PENDING]  
**Outcome:** [PENDING — Approved / Approved with changes / Not approved]  
**Exceptions / remediation:** [PENDING]

## 3. Privacy and data governance review

- [ ] Complete a data inventory and data-flow map.
- [ ] Identify data controller/processor roles and vendor responsibilities where applicable.
- [ ] Confirm purposes, lawful bases, notices, access restrictions and retention periods.
- [ ] Assess sensitive data, cross-border transfers and third-party processing.
- [ ] Confirm breach triage, notification and data-subject request procedures.
- [ ] Verify that no personal data is unnecessarily committed to GitHub or test environments.

**Reviewer:** [PENDING]  
**Review date:** [PENDING]  
**Outcome:** [PENDING]

## 4. Compliance, finance and AML/CFT review

- [ ] Map the policy to the actual products, customers, counterparties, funds flows and jurisdictions.
- [ ] Confirm customer/counterparty due diligence, beneficial ownership, sanctions and PEP screening requirements.
- [ ] Define escalation and legally required external reporting routes.
- [ ] Verify segregation of duties, payment authorisations, reconciliations and financial record controls.
- [ ] Ensure proposals, forecasts and unverified assets/funding are clearly distinguished from approved commitments.
- [ ] Confirm no financial service is offered before required authorisation.

**Reviewer:** [PENDING]  
**Review date:** [PENDING]  
**Outcome:** [PENDING]

## 5. Independent audit and board approval

- [ ] Confirm reviewer independence and manage conflicts of interest.
- [ ] Assign owners and target dates to all material findings.
- [ ] Confirm management responses and evidence for remediation.
- [ ] Record the board or authorised governing body's resolution and approval date.
- [ ] Record policy owner, effective date, training plan and review cycle.
- [ ] Confirm the final approved version is archived with its approval record.

**Committee / board:** [PENDING]  
**Resolution reference:** [PENDING]  
**Approval date:** [PENDING]  
**Effective date:** [PENDING]

## 6. Pull request completion gate

Do not merge until:
- [ ] All mandatory legal, security, privacy and compliance reviews are complete.
- [ ] Material findings are resolved or formally accepted by an authorised risk owner.
- [ ] Required CI/security checks pass.
- [ ] Required approvals and branch protection rules are satisfied.
- [ ] The final document version and approval record are identified.

**Final decision:** [PENDING — Merge / Request changes / Close]  
**Decision-maker:** [PENDING]  
**Date:** [PENDING]

---
This checklist is a governance aid, not a legal opinion, audit certification, regulatory approval or substitute for professional review.
