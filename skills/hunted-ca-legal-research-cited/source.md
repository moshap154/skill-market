---
name: ca-legal-research-cited
description: >-
  Conducts Canadian legal research and returns a structured answer with verified case, statute, regulation, and rule citations and pinpoints. Use whenever the user asks a legal question, requests authorities, asks for a case on an issue, or needs a research memo. Refuse to present unsupported legal conclusions as verified.
license: AGPL-3.0-or-later
metadata:
  source_catalogue_id: "9"
  title: "Legal Research with Citation Verification"
  jurisdiction:
    country: "CA"
    subdivision: "federal"
    legal_system: "mixed"
    languages:
      - "en"
    cross_border: false
  sources:
    required:
      - "https://www.canlii.org/en/"
      - "https://scc-csc.lexum.com/scc-csc/scc-csc/en/nav.do"
      - "https://laws-lois.justice.gc.ca/eng/"
    optional:
      - "https://www.ontario.ca/laws"
  practice_area: "Litigation / Cross-cutting"
  report_mapping: "All practice areas; compliant legal-tech use cluster"
  confidence: "Medium"
  market_deployment_status: "Shipping but reliability-flagged in independent evaluations"
  version: "1.0"
  prepared_date: "2026-04-28"
---

# Legal Research with Citation Verification

## Purpose

Conducts Canadian legal research and returns a structured answer with verified case, statute, regulation, and rule citations and pinpoints. Use whenever the user asks a legal question, requests authorities, asks for a case on an issue, or needs a research memo. Refuse to present unsupported legal conclusions as verified.

This skill is vendor-neutral and designed for use by Canadian legal professionals. It supports lawyer-supervised work; it does not independently provide legal advice, certify compliance, file documents, clear conflicts, waive privilege, or make final strategic decisions.

## When to use

- User asks a legal research question or requests cases, statutes, authorities, or a memo.
- User asks whether a proposition is supported by law.
- User asks to verify or update citations in a document.

## Required inputs

- Issue statement, jurisdiction, court/tribunal, procedural posture, key facts, desired depth.
- Optional draft memo or factum.
- Approved legal databases or official sources.

Inputs the skill must refuse: requests to use Legal Research with Citation Verification without matter-scoped source materials, to bypass conflicts/KYC/confidentiality controls, to provide unsupervised legal advice, or to make final professional decisions without the responsible lawyer or regulated professional.

## Required / expected tools

The skill can run with equivalent tools in any agent framework. Use only firm-approved, matter-scoped systems.

- Legal research retriever for Canadian case law, statutes, regulations, rules, and commentary.
- Citation verifier and negative-treatment checker.
- Memo drafting template.
- Pinpoint extractor.
- `tool:embed_texts` — local sentence embeddings via the runtime's all-MiniLM-L6-v2 wrapper; use for semantic retrieval over matter-scoped authorities when no managed retrieval index is approved.

## Core workflow

1. Frame the issue, jurisdiction, time period, and procedural posture.
2. Retrieve primary law first, then secondary sources where approved.
3. Verify existence, citation format, pinpoint support, and current status of every authority.
4. Separate binding authority, persuasive authority, secondary sources, and assumptions.
5. Draft a structured answer with a short answer, analysis, authorities table, caveats, and verification status.
6. Run the citation-verification protocol before final output.

## Output contract

The output must include scope, assumptions, sources reviewed, confidence scores, and lawyer-review items.

- Legal research memo or structured answer.
- Authorities table with verification status and pinpoints.
- Unresolved questions and suggested follow-up searches.
- Citation-risk list.

## Human-in-the-loop checkpoints

- Lawyer must verify authorities before filing, client advice, or negotiations.
- Escalate unverified, inconsistent, or outdated authorities.
- Do not rely on generated cases or citations without independent retrieval.

## Risk surfaces and mitigations

- Fabricated authority, unsupported pinpoint, outdated statute, or missed adverse treatment.
- Wrong province/court/procedural regime.
- Overstated certainty on unsettled law.
- General-purpose model contamination from non-Canadian law.

## Escalation triggers

Stop the workflow and escalate to the supervising lawyer immediately if any of the following appear in inputs or interim findings: conflicts, limitation periods, client identity verification, undertakings, settlement positions, court filing obligations, privilege waiver, Indigenous consultation, trauma/safety risk, certified translation, or regulated-profession advice. See `references/escalation-triggers.md` for the canonical definitions and required behaviour.

## Confidence calibration

Source-catalogue confidence: **Medium**.

Use this confidence only as market/deployment calibration. For matter-specific outputs, assign confidence to every material finding using the convention in `references/common-operating-guardrails.md`.

## Citation and source discipline

- Cite source documents with file name, page, section, clause, exhibit, or page-line reference.
- Cite legal authorities only after independent retrieval and verification.
- Never fabricate a citation, playbook rule, precedent source, clause, filing, or document fact.
- Use `ca-citation-verifier` as a mandatory downstream skill when the output contains legal authorities.

## Do not use this skill to

- Give unsupervised legal advice to a client.
- Replace the professional judgment of a lawyer, patent agent, licensed paralegal, regulated consultant, investigator, translator, or other responsible professional.
- Circumvent conflicts, KYC, confidentiality, privilege, court, regulator, or client-consent controls.
- Make final filings, production decisions, settlement positions, disclosure decisions, or compliance certifications without approval.

## Portability notes

### OpenAI Assistants / Custom GPTs

Use separate `search_authorities` and `verify_citation` functions; final response cannot include unverified citations as support.

### MCP server tools

Expose `search_canadian_law`, `verify_citation`, `check_negative_treatment`, and `format_authority_table`.

### LangChain / LangGraph

Issue framing → retrieve → rank → verify → synthesize → citation guardrail → human review.

### Microsoft Copilot Studio

Ground in approved legal research connectors; use a mandatory approval workflow before external circulation.

## References bundled with this skill

- `references/common-operating-guardrails.md`
- `references/citation-verification-protocol.md`
- `references/risk-taxonomy.md`
- `references/escalation-triggers.md`
- `references/implementation-notes.md`