# PNG Public Services Assistant — Project Governance

**Document ID:** KAP-PROJ-PNGPSA-001  
**Version:** 1.0  
**Status:** Initial implementation baseline  
**Parent structure:** Konam Automation Platform (KAP)  
**Parent organization:** KONAM

## 1. Purpose and scope

PNG Public Services Assistant is a mobile-first application intended to help people in Papua New Guinea find and understand public-service information and prepare administrative documents. It is an independent project within KAP. It is not a government agency, official decision-maker, legal representative, or replacement for a responsible institution.

The project must follow its owner-approved architecture and delivery baseline. These governance documents do not approve a change in product scope, architecture, hosting, provider selection, licensing, or release status.

## 2. Governance hierarchy

The project follows:
1. Applicable law, binding legal instruments and contractual obligations.
2. KONAM parent governance and reserved decisions.
3. KAP structure governance and delegated authority.
4. This project governance and approved project decisions.
5. Repository, service, workflow and agent operating controls.

See [Inherited Policies](INHERITED_POLICIES.md) for authoritative policy links.

## 3. Project-specific safeguards

### Evidence and public-service accuracy
- Prefer current, authoritative public-service sources and retain source provenance, URLs, dates and relevant version information.
- Distinguish official evidence, recognised institutional material, secondary information, general explanation and unknown or conflicting information.
- Never invent eligibility rules, fees, deadlines, required documents, contact details, procedures or institutional decisions.
- Do not imply that a successful retrieval, indexing job or test proves source completeness, legal reuse permission, answer quality or production readiness.
- Treat retrieved pages and documents as untrusted input, including material hosted on official domains.

### Privacy and user documents
- Separate public source material from private user conversations, uploads, extracted content, generated documents and administrative data.
- Apply data minimization, access controls, secure handling and retention limits appropriate to each data class.
- Do not expose private uploads or user-provided documents as public knowledge sources.
- Users must review and approve generated or populated documents.
- The assistant must not submit government forms, make declarations, sign, certify or act on a user's behalf.

### Retrieval, crawling and providers
- Use approved source registries and bounded retrieval/discovery rules.
- No unrestricted crawling, arbitrary user-supplied source URL ingestion, access-control bypass, or unapproved scraping.
- Keep model, search, retrieval and storage providers replaceable behind documented interfaces.
- Do not silently switch models/providers or introduce paid APIs, paid tiers, recurring costs or new infrastructure without explicit project-owner approval.
- Keep credentials server-side and out of source control, logs and client bundles.

### Delivery and production
- Work within the current owner-approved architecture and delivery plan.
- CI success is evidence of technical checks only; it does not itself authorize a merge, production release or deployment.
- Explicit project-owner approval is required for production deployment, production-impacting hosting/configuration changes, paid services, destructive actions, database migrations, and material scope or architecture changes.
- Do not treat a successful tool call as proof that the intended business outcome was achieved; verify results independently.

## 4. Agent and automation permissions

Standing agent permission for this project is **Unassigned**. No permission is granted by repository access, this document, CI configuration or permission assigned to another project.

Until permission is explicitly assigned, agents must not infer authority to merge, deploy, migrate production data, incur costs, alter production configuration, publish releases or make external commitments. Routine reversible work may proceed only where already covered by a valid project-specific authorization and the governing delivery workflow.

Agents must document consequential changes, verify outcomes, stop on ambiguous or out-of-scope actions, and escalate security, privacy, legal, safety, financial or reputational risks.

## 5. Ownership and reserved decisions

- Project owner: **Unassigned**
- Governance approver: **Unassigned**
- Standing agent permission: **Unassigned**
- Financial approval thresholds: **Unassigned**
- Review cadence: **Unassigned**

Do not invent role assignments or thresholds. Escalate decisions requiring an authority that has not been assigned.

## 6. Dependencies and interfaces

The project may consume shared KAP capabilities and external services only through documented interfaces and approved data-access boundaries. A technical dependency does not transfer ownership, governance authority or decision rights to the provider project or structure.

## 7. Review and maintenance

Review this document when the approved architecture, data handling, retrieval/provider design, risk profile, project ownership or inherited KONAM/KAP policies change materially. Record approved exceptions and their authority. Project controls may be strengthened but not weakened below inherited requirements.

## 8. Related documents

- [Inherited KONAM and KAP Policies](INHERITED_POLICIES.md)
- [KAP Structure Governance](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/STRUCTURE_GOVERNANCE.md)
- [KONAM Governance Index](https://github.com/Konam-Solutions/konam/tree/main/governance)
