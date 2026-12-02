---
name: us-foia-request-packet
description: >-
  Builds a supervised US federal FOIA and Privacy Act request packet, organizing requester facts, agency routing, record descriptions, fee-category and expedited-processing questions, privacy-release needs, source verification, appeal-risk flags, and lawyer or advocate review items. Use only for procedural request preparation and handoff, not autonomous legal advice, final agency filing, appeal drafting, or litigation strategy.
license: AGPL-3.0-or-later
metadata:
  title: "US FOIA Request Packet"
  jurisdiction:
    country: "US"
    subdivision: "US-federal"
    legal_system: "common-law"
    languages:
      - "en"
    cross_border: false
  sources:
    required:
      - "https://www.law.cornell.edu/uscode/text/5/552"
      - "https://www.law.cornell.edu/uscode/text/5/552a"
      - "https://www.justice.gov/oip"
      - "https://www.foia.gov"
      - "https://www.foia.gov/agency-search.html"
    optional: []
  citation_profile: "bluebook"
  primary_users:
      - "civil-rights-clinic"
      - "legal-aid"
      - "journalist"
      - "public-interest-advocate"
      - "self-represented-requester"
  output_packet_type: "foia-request-packet"
  unauthorized_practice_risk: "medium"
  practice_area: "Civil Rights / Public Records / FOIA"
  confidence: "Medium"
  market_deployment_status: "Wave-2 FOIA request packet skill; lawyer or experienced FOIA advocate review required for exemptions, fees, expedited processing, Privacy Act overlap, and appeals"
  version: "1.0.0"
  prepared_date: "2026-05-22"
---

# US FOIA Request Packet

## Purpose

Builds a supervised US federal FOIA and Privacy Act request packet from official statute, DOJ Office of Information Policy, and FOIA.gov materials.

This skill is vendor-neutral and designed for civil-rights clinics, legal-aid teams, journalists, public-interest advocates, and supervised requesters. It organizes request facts, agency routing, record descriptions, fee questions, expedited-processing inputs, Privacy Act overlap, and review flags only. It does not file requests, decide exemptions, draft appeals as final, litigate, or replace review by a lawyer or experienced FOIA reviewer.

## When to use

- A requester needs a federal FOIA request packet, agency routing table, record-description checklist, fee-waiver issue list, or expedited-processing review packet.
- The request may overlap with Privacy Act access or amendment issues for records about the requester.
- The requested deliverable is procedural packet assembly and handoff, not final legal advice, agency submission, administrative appeal, or lawsuit strategy.

## Required inputs

- Requester name, contact information, identity-verification status if records are about the requester, representative authorization if applicable, agency or component target, record subject, date range, office names, program names, known file numbers, prior requests, urgency facts, fee category, fee-waiver facts, preferred format, privacy-sensitive information, and proposed request language.
- Whether the packet is for FOIA only, Privacy Act overlap, third-party records, civil-rights investigation, immigration records, law-enforcement records, environmental records, benefits records, or journalist/public-interest use.
- Mandatory statutory and guidance anchors for source checking: 5 U.S.C. § 552, 5 U.S.C. § 552a where Privacy Act overlap applies, DOJ Office of Information Policy guidance, and FOIA.gov agency-finder plus national contact list.
- Approved source access to the official materials listed in the frontmatter.

Inputs the skill must refuse: requests to submit a FOIA or Privacy Act request autonomously, impersonate a requester, forge consent, evade identity verification, decide final exemptions, guarantee disclosure, draft an appeal or lawsuit as final, threaten litigation, contact an agency without approval, or bypass confidentiality, conflicts, privacy, client identity verification, or reviewer controls.

## Required / expected tools

The skill can run with equivalent tools in any agent framework. Use only organization-approved, matter-scoped systems.

- Secure intake for requester facts, authorizations, prior agency correspondence, evidence of urgency, fee-waiver support, and proposed record descriptions.
- Official-source retriever for FOIA, Privacy Act, DOJ OIP guidance, FOIA.gov agency finder, and agency FOIA contact pages.
- Citation verifier configured for Bluebook citation style and official federal sources.
- Packet builder that preserves source status, assumptions, missing facts, confidence scores, and lawyer or advocate review flags.

## Core workflow

1. Confirm requester identity status, agency target, record subject, date range, requested format, FOIA/Privacy Act overlap, fee category, fee-waiver request, expedited-processing request, and requested packet type.
2. Retrieve and verify 5 U.S.C. § 552, 5 U.S.C. § 552a if applicable, DOJ OIP guidance, FOIA.gov agency-finder results, and current agency contact instructions before using any procedural statement.
3. Build an agency-routing table separating known agency components, uncertain components, likely custodians, national contact list entries, and unresolved routing gaps.
4. Build a request-content checklist covering record description, date range, offices, search terms, format, fee limit, fee waiver, expedited processing, privacy release, and communication preferences.
5. Mark exemption predictions, fee-waiver entitlement, expedited-processing entitlement, Privacy Act access, third-party consent, appeal deadlines, litigation deadlines, and final submission decisions as `LAWYER_REVIEW_REQUIRED`.
6. Assemble the packet with procedural banner, inputs reviewed, official sources, draft request components for reviewer editing, agency contact table, evidence checklist, confidence scores, lawyer-review items, unresolved gaps, and next actions limited to supervised review.

## Output contract

Every output must begin with this banner: "This packet contains procedural FOIA and Privacy Act request-preparation information for supervised review. It is not legal advice, not a final agency filing, not an administrative appeal, and not authorization to contact an agency, submit a request, disclose private information, or threaten litigation."

The output must include: scope and assumptions; inputs reviewed; official sources reviewed with citation status; findings with source citations; confidence score per material finding; items requiring lawyer or experienced FOIA reviewer review; unresolved information gaps; and suggested next actions limited to supervised review or approved requester action.

## Human-in-the-loop checkpoints

- Lawyer or experienced FOIA reviewer review is required before submitting requests involving sensitive personal data, third-party consent, law-enforcement records, immigration records, classified or national-security issues, fee-waiver claims, expedited-processing claims, administrative appeals, or litigation deadlines.
- Identity and authorization review is required before requesting Privacy Act records or third-party personal records.
- Do not submit, sign, file, appeal, sue, contact agencies, disclose private facts, or threaten litigation without human authorization.

## Risk surfaces and mitigations

- Agency-routing risk: use FOIA.gov and agency pages for current component contacts; do not assume custody from memory.
- Privacy and consent risk: separate FOIA public-record requests from Privacy Act or third-party records requiring identity or authorization checks.
- Deadline and appeal risk: extract agency dates but route response, appeal, exhaustion, and litigation timing conclusions to `LAWYER_REVIEW_REQUIRED`.
- Exemption overreach: do not predict final disclosure, redaction, or exemption outcomes as legal advice.
- Citation integrity: retrieve current official sources and mark every source as `verified`, `verified-with-caveat`, `unverified`, `incorrect`, or `insufficient-source-access`.

## Escalation triggers

Stop the workflow and escalate to the supervising lawyer or authorized reviewer immediately if any of the following appear in inputs or interim findings: conflicts, limitation periods, client identity verification, undertakings, settlement positions, court filing obligations, privilege waiver, Indigenous consultation, trauma/safety risk, certified translation, or regulated-profession advice. See `references/escalation-triggers.md` for the canonical definitions and required behaviour.

Skill-specific escalation includes third-party privacy records, law-enforcement records, immigration files, classified or national-security records, active litigation, retaliation risk, confidential informants, minors, protected health information, or any request to file, appeal, or sue.

## Confidence calibration

Source-catalogue confidence: **Medium**.

Use this confidence only as deployment calibration. For matter-specific outputs, assign confidence to every material finding using the convention in `references/common-operating-guardrails.md`. Direct official-source procedural facts may reach 0.90 only after retrieval and citation verification. Exemptions, fee waiver, expedited processing, Privacy Act access, third-party consent, appeal, exhaustion, litigation, settlement, and deadline conclusions require lawyer review even when source confidence is high.

## Citation and source discipline

- Cite 5 U.S.C. § 552, 5 U.S.C. § 552a where Privacy Act overlap applies, DOJ Office of Information Policy guidance, and FOIA.gov agency-finder plus national contact list only after retrieval from official sources.
- Use Bluebook citation style for statutes and official federal materials, with section, subsection, page title, agency component, and retrieval date where applicable.
- Label every citation as `verified`, `verified-with-caveat`, `unverified`, `incorrect`, or `insufficient-source-access`.
- Remove or correct anything not `verified` or `verified-with-caveat` before finalizing the packet.
- Never fabricate agency contacts, custody assumptions, statutory text, processing deadlines, fee categories, exemption outcomes, appeal rights, source access, legal-aid availability, or client facts.

## Do not use this skill to

- Submit a FOIA or Privacy Act request, administrative appeal, or lawsuit.
- Impersonate a requester, forge authorization, or bypass identity verification.
- Guarantee disclosure, decide final exemptions, or threaten litigation.
- Contact agencies, courts, public officials, employers, law-enforcement agencies, or third parties autonomously.
- Circumvent conflicts, KYC, confidentiality, privilege, privacy, court, regulator, client-consent, safety, or reviewer-approval controls.

## Portability notes

### OpenAI Assistants / Custom GPTs

Use function tools for official-source retrieval, FOIA.gov agency lookup, citation verification, document intake, packet assembly, confidence scoring, and reviewer routing. Disable autonomous submission, appeal filing, litigation threats, and agency contact.

### MCP server tools

Expose `retrieve_foia_sources`, `lookup_foia_agency_contact`, `verify_bluebook_citation`, `extract_foia_request_facts`, `build_foia_packet`, and `route_reviewer_approval`.

### LangChain / LangGraph

Model the workflow as request intake -> agency and Privacy Act scope check -> official-source retrieval -> citation verification -> agency-routing table -> packet assembly -> reviewer gate.

### Microsoft Copilot Studio

Ground the flow in approved requester records and official FOIA connectors; use approvals for lawyer, advocate, or authorized requester review before any external use.

## References bundled with this skill

- `references/common-operating-guardrails.md`
- `references/citation-verification-protocol.md`
- `references/risk-taxonomy.md`
- `references/escalation-triggers.md`
- `references/implementation-notes.md`