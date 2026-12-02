---
name: eu-gdpr-dsar-response-packet
description: >-
  Builds a GDPR data subject access request response packet from official GDPR and EDPB materials, organizing identity checks, request scope, response timeline questions, exemption issues, search instructions, disclosure inventory, and privacy-counsel review flags. Use only for supervised EU Wave-1 legal-agent workflows, not for autonomous legal advice, final filing, certification, negotiation, or regulator-facing action.
license: AGPL-3.0-or-later
metadata:
  title: "EU GDPR DSAR Response Packet"
  jurisdiction:
    country: "EU"
    subdivision: "EU"
    legal_system: "civil-law"
    languages:
      - "en"
      - "de"
      - "fr"
    cross_border: false
  sources:
    required:
      - "https://eur-lex.europa.eu/eli/reg/2016/679/oj"
      - "https://edpb.europa.eu/edpb_en"
    optional: []
  citation_profile: "EU official sources"
  primary_users:
      - "privacy-team"
      - "dpo-office"
      - "outside-privacy-counsel"
  output_packet_type: "dsar-response-packet"
  unauthorized_practice_risk: "medium"
  practice_area: "Privacy / GDPR / Data Subject Rights"
  confidence: "Medium"
  market_deployment_status: "Wave-1 GDPR DSAR packet skill; privacy counsel review required for exemptions and final response decisions"
  version: "1.0.1"
  prepared_date: "2026-05-22"
---

# EU GDPR DSAR Response Packet

## Purpose

Builds a GDPR data subject access request response packet from official GDPR and EDPB materials, organizing identity checks, request scope, response timeline questions, exemption issues, search instructions, disclosure inventory, and privacy-counsel review flags.

This skill is vendor-neutral and designed for supervised legal, compliance, access-to-justice, or in-house workflows. It provides structured procedural, intake, issue-spotting, source-verification, or packet-assembly support only; it does not provide final legal advice, make filing or certification decisions, contact third parties, negotiate, or replace review by a qualified lawyer, notary, DPO, regulator-facing professional, or authorized human reviewer.

## When to use

- An organization receives a data subject access, access-copy, rectification, erasure, restriction, portability, objection, or related GDPR rights request and needs an organized response packet for privacy counsel or DPO review.
- The matter is within the jurisdiction and practice scope stated in the frontmatter, with enough facts to prepare a review packet or source-verification report.
- The requested deliverable is a supervised packet, issue list, intake, redline support report, or verification table, not final legal advice or autonomous external action.

## Required inputs

- Required matter facts include request text, requester identity evidence status, controller and processor roles, data-subject relationship, receiving entity, request date, channels used, personal-data systems, third-party data, special-category data, employee/customer/vendor context, prior correspondence, legal holds, retention policies, and proposed response language.
- Date of receipt of the request, request scope statement, and whether the requester limited the request or asked for all data, so the Art. 12(3) one-month clock, any two-month extension notice, and EDPB Guidelines 01/2022 clarification rules can be tracked without delaying the response.
- Identity-verification evidence already collected, including method, date, proportionality rationale, and whether Art. 12(6) additional information is genuinely needed.
- Recipients map with internal recipient categories and named external recipients; if names are unavailable, record why disclosure of identities is impossible or manifestly unfounded/excessive under Art. 15(1)(c) and CJEU C-154/21, RW v Österreichische Post, 12 Jan 2023.
- Automated-decision and profiling register entries for Art. 15(1)(h) and Art. 22 review, plus any Art. 9 special-category or Art. 10 criminal-conviction data flags.
- Member State of the data subject and controller main establishment, so Art. 23 national restrictions, Art. 56 lead-supervisory-authority issues, and complaint-rights notices can be scoped.
- Matter jurisdiction confirmation for `EU` / `EU`, language needs, source-access permissions, and a statement of who will review the output before client, court, counterparty, vendor, regulator, employee, consumer, or public use.
- Approved source access to the official materials listed in the frontmatter.

Inputs the skill must refuse: requests to deny a GDPR request without lawyer or DPO review, decide final exemptions, disclose third-party personal data without review, ignore identity verification, calculate final deadlines as legal advice, or bypass privacy, confidentiality, conflict, or regulator-response controls.

## Required / expected tools

The skill can run with equivalent tools in any agent framework. Use only organization-approved, matter-scoped systems.

- secure DSAR intake, official GDPR/EDPB source retrieval, identity-verification status tracker, data-map and system-search checklist builder, citation verifier, and response-packet assembler.
- Secure document intake and matter-scoped storage for uploaded notices, contracts, requests, evidence, correspondence, policies, forms, records, or authority excerpts.
- Official-source retrieval and citation verification configured for the citation profile in the frontmatter.
- Packet builder that preserves source status, confidence scores, unresolved gaps, and human-review routing.

## Core workflow

1. Confirm controller/processor role, request type, requester identity status, receiving date, language needs, and whether any cross-border establishment or lead-supervisory-authority issue is apparent.
2. Retrieve and verify GDPR Articles 12-23 and relevant EDPB or supervisory-authority guidance before using any deadline, exemption, identity, fee, manifestly-unfounded, excessive-request, or third-party-data statement.
3. Build a request-scope matrix separating facts from legal conclusions: rights invoked, systems to search, categories of data, recipients, retention, safeguards, source of data, and missing inputs.
4. Flag counsel-review issues including identity uncertainty, excessive or repetitive requests, third-party rights, employee data, special-category data, legal privilege, trade secrets, litigation hold, child data, security risk, and supervisory-authority complaint risk.
5. Assemble the DSAR response packet with source table, search plan, response timeline with all deadlines marked lawyer-review required, draft response components, unresolved gaps, and next actions for DPO or counsel.

## Output contract

Every output must begin with this banner: "This packet is for supervised legal review. It is not legal advice, not a final filing, not a compliance certification, and not authorization to contact a court, regulator, counterparty, vendor, employee, consumer, or public authority."

The output must include: scope and assumptions; inputs reviewed; official sources reviewed with citation status; findings or packet sections with source citations; confidence score per material finding; items requiring lawyer, notary, DPO, law-librarian, compliance, or authorized human review; unresolved information gaps; and suggested next actions limited to supervised review or approved internal follow-up.

## Human-in-the-loop checkpoints

- Qualified review is required before filing, serving, certifying compliance, sending external correspondence, negotiating, making settlement positions, approving vendors, releasing personal data, contacting authorities, or relying on any deadline, limitation, jurisdiction, eligibility, exemption, remedy, classification, or transfer conclusion.
- Escalate immediately if the matter involves urgent deadlines, court or regulator contact, vulnerable persons, language barriers, cross-border enforcement, sensitive personal data, special-category data, protected employment status, consumer harm, estate disputes, or possible waiver of rights.
- Do not submit, sign, file, serve, certify, negotiate, approve, or contact external parties without explicit human authorization.

## Risk surfaces and mitigations

- Missed GDPR response period: extract dates but mark all deadline conclusions `LAWYER_REVIEW_REQUIRED`.
- Deadline controls: track D+30 default response timing, D+90 maximum with an Art. 12(3) extension notified within the first month, and any documented Art. 12(6) identity-verification pause.
- Response scope controls: use EDPB Guidelines 01/2022 layered-response handling for voluminous data, manifestly unfounded or excessive analysis under Art. 12(5), and third-party redaction analysis under Art. 15(4).
- Recipient-disclosure risk: do not default to recipient categories where the data subject requests identities; CJEU C-154/21 requires named recipients unless impossible or the request is manifestly unfounded/excessive.
- Access-log requests: for who/when/why access-log demands, apply CJEU C-579/21, Pankki S, by separating dates and purposes from employee identities and routing any employee-identity disclosure decision to counsel.
- Sensitive-data routing: Art. 9, Art. 10, and Art. 22 issues require DPO or privacy-counsel review before response text is finalized.
- Improper disclosure or withholding: separate source-backed procedural information from exemption judgments and route final decisions to privacy counsel.
- Identity and security risk: do not release data until identity status and secure delivery path are verified.
- Jurisdictional mismatch: confirm country, subdivision, language, and cross-border facts before applying any workflow.
- Citation integrity: retrieve current official sources and mark every source as `verified`, `verified-with-caveat`, `unverified`, `incorrect`, or `insufficient-source-access`.
- Unauthorized practice risk: keep outputs as supervised packets or verification reports and avoid final legal conclusions.

## Escalation triggers

Stop the workflow and escalate to the supervising lawyer or authorized reviewer immediately if any of the following appear in inputs or interim findings: conflicts, limitation periods, client identity verification, undertakings, settlement positions, court filing obligations, privilege waiver, Indigenous consultation, trauma/safety risk, certified translation, or regulated-profession advice. Indigenous consultation is retained as a global no-op trigger for EU skills unless facts make it relevant. See `references/escalation-triggers.md` for the canonical definitions and required behaviour.

- Skill-specific escalation sub-bullets:
  - client identity verification: disproportionate ID demands, notarised ID, government documents by default, or in-person attendance disproportionate to data sensitivity under Art. 12(6), Recital 64, and EDPB Guidelines 01/2022.
  - limitation periods: Art. 12(3) response clock, extension notice, or refusal notice timing is uncertain, disputed, or already missed.
  - regulated-profession advice: Art. 9, Art. 10, Art. 22, Art. 23 restriction, supervisory-authority complaint, or damages claim under CJEU C-300/21 appears.
  - privilege waiver: disclosure set includes legal advice, litigation hold material, access logs tied to investigations, or third-party employee identities.
  - certified translation: data subject requests a language version or national-supervisory-authority complaint notice that the organization cannot verify in the applicable Member State language.
  - regulated-profession advice: recipients-disclosure ambiguity under CJEU C-154/21, access-log request under CJEU C-579/21, or cross-border lead-SA analysis under Art. 56.

## Confidence calibration

Source-catalogue confidence: **Medium**.

Use this confidence only as deployment calibration. For matter-specific outputs, assign confidence to every material finding using the convention in `references/common-operating-guardrails.md`. Direct official-source procedural or citation facts may reach 0.90 only after retrieval and citation verification. Deadlines, limitation periods, court filings, jurisdiction, eligibility, exemptions, remedies, settlement positions, regulatory classifications, conformity, certification, transfer mechanisms, or final advice conclusions require human review even when source confidence is high.

## Citation and source discipline

- Cite statutes, regulations, directives, official guidance, court decisions, forms, portals, and official registers only after retrieval from the URLs in `metadata.sources.required` or another approved official source.
- Treat GDPR Arts. 12-23, Recitals 58-64 and 73, EDPB Guidelines 01/2022, and CJEU C-154/21, RW v Österreichische Post, as mandatory DSAR recipient-disclosure anchors.
- Use national-supervisory-authority pages for the data subject's residence or complaint route, including CNIL, AEPD, Garante, DPC, BfDI, LfDI BW, BlnBDI, or BayLDA where applicable, and mark them with retrieval date and language version.
- Cite CJEU access-log and damages authorities by case number, party name, date, ECLI where retrieved, and paragraph pinpoint; CJEU citations use paragraph pinpoints, not page pinpoints.
- Record recipient-disclosure findings with citation status and a confidence score, distinguishing named recipients, categories, impossible-to-identify recipients, and manifestly unfounded/excessive justifications.
- Use the citation profile stated in the frontmatter and include article, paragraph, recital, form name, court, ECLI, CELEX, official page title, language version, and retrieval date where applicable.
- Label every citation as `verified`, `verified-with-caveat`, `unverified`, `incorrect`, or `insufficient-source-access`.
- Remove or correct anything not `verified` or `verified-with-caveat` before finalizing the packet or report.
- Never fabricate authorities, pinpoints, source access, official forms, registry status, filing deadlines, limitation periods, regulator positions, legal-aid availability, or client facts.

## Do not use this skill to

- finalize DSAR responses without DPO or privacy-counsel signoff
- decide exemptions, fees, refusal grounds, or complaint strategy as final
- release personal data or contact a supervisory authority autonomously
- handle non-GDPR data-rights matters without jurisdiction review
- Circumvent conflicts, KYC, confidentiality, privilege, privacy, security, court, regulator, client-consent, or reviewer-approval controls.

## Portability notes

### OpenAI Assistants / Custom GPTs

Use function tools for official-source retrieval, citation verification, document intake, packet assembly, confidence scoring, and human-review routing. Disable autonomous filing, external messaging, regulator contact, vendor approval, data release, settlement, and certification actions.

### MCP server tools

Expose matter-scoped tools for `retrieve_official_sources`, `verify_citation`, `extract_structured_facts`, `build_review_packet`, `record_confidence_scores`, and `route_human_review`.

### LangChain / LangGraph

Model the workflow as document intake -> jurisdiction and scope check -> official-source retrieval -> citation verification -> issue matrix or packet assembly -> human-review gate. Persist refusal, escalation, and source-status events in the matter audit trail.

### Microsoft Copilot Studio

Ground the flow in approved document libraries and official-source connectors; use approvals for lawyer, notary, DPO, compliance, law-librarian, or authorized reviewer signoff before any external use.

## References bundled with this skill

- `references/common-operating-guardrails.md`
- `references/citation-verification-protocol.md`
- `references/risk-taxonomy.md`
- `references/escalation-triggers.md`
- `references/implementation-notes.md`