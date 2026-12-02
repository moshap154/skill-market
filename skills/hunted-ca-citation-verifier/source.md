---
name: ca-citation-verifier
description: >-
  Verifies that every citation in a generated answer or document corresponds to a real, current authority with the correct proposition and pinpoint, by independent retrieval. Use as a mandatory post-processing skill for any output containing legal citations or legal propositions that require authority.
license: AGPL-3.0-or-later
metadata:
  source_catalogue_id: "32"
  title: "Citation Verification & Hallucination Guardrail"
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
  practice_area: "Cross-cutting / Legal Research Quality Control"
  report_mapping: "Compliant AI use cluster; hallucination guardrail"
  confidence: "Medium"
  market_deployment_status: "Shipping but imperfect; must be explicit and mandatory"
  version: "1.0"
  prepared_date: "2026-04-28"
---

# Citation Verification & Hallucination Guardrail

## Purpose

Verifies that every citation in a generated answer or document corresponds to a real, current authority with the correct proposition and pinpoint, by independent retrieval. Use as a mandatory post-processing skill for any output containing legal citations or legal propositions that require authority.

This skill is vendor-neutral and designed for use by Canadian legal professionals. It supports lawyer-supervised work; it does not independently provide legal advice, certify compliance, file documents, clear conflicts, waive privilege, or make final strategic decisions.

## When to use

- Any output contains case, statute, regulation, rule, tribunal decision, practice direction, or legal secondary-source citations.
- User asks to check citations, verify authorities, Bluebook/Canadian Guide style, pinpoints, or whether cases are real.
- Agent is about to produce a legal research memo, factum, opinion, filing, client advice, or negotiation memo.

## Required inputs

- Draft text containing citations or legal propositions.
- Jurisdiction, court/tribunal, applicable date, approved legal databases or official sources.
- Citation style preferences.

Inputs the skill must refuse: requests to use Citation Verification & Hallucination Guardrail without matter-scoped source materials, to bypass conflicts/KYC/confidentiality controls, to provide unsupervised legal advice, or to make final professional decisions without the responsible lawyer or regulated professional.

## Required / expected tools

The skill can run with equivalent tools in any agent framework. Use only firm-approved, matter-scoped systems.

- Citation extractor.
- Legal authority search/retriever.
- Negative-treatment/statutory-currency checker.
- Pinpoint/proposition matcher.
- Report generator.
- `tool:embed_texts` — local sentence embeddings via the runtime's all-MiniLM-L6-v2 wrapper; use for semantic retrieval over matter-scoped authorities when no managed retrieval index is approved.

## Core workflow

1. Extract every authority citation and every uncited proposition that appears to require legal support.
2. Retrieve each authority independently from an approved source.
3. Verify existence, citation format, court/tribunal, year, jurisdiction, pinpoint, and proposition support.
4. Check negative treatment, statutory amendments, currency, and relevance where available.
5. Classify each citation as verified, verified-with-caveat, unverified, incorrect, unsupported-proposition, outdated, or insufficient-source-access.
6. Produce correction suggestions and block final delivery until high-risk issues are resolved or explicitly escalated.

## Output contract

The output must include scope, assumptions, sources reviewed, confidence scores, and lawyer-review items.

- Citation verification report.
- Corrected citation table.
- Unsupported proposition list.
- Negative-treatment/currency caveats.
- Final readiness status.

## Human-in-the-loop checkpoints

- Lawyer/law librarian review required before filing or client deliverable.
- Escalate any unverified, incorrect, unsupported, or outdated authority.
- Do not silently delete problematic authorities; report the issue and provide correction options.

## Risk surfaces and mitigations

- False sense of security from citation existence alone.
- Pinpoint exists but does not support proposition.
- Missed adverse treatment or amendments.
- Database access gaps.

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

Implement as a mandatory function-call post-processor for any legal-citation output.

### MCP server tools

Expose `extract_citations`, `retrieve_authority`, `verify_pinpoint`, `check_treatment`, and `generate_verification_report`.

### LangChain / LangGraph

Citation extraction → independent retrieval → proposition match → treatment/currency check → readiness gate.

### Microsoft Copilot Studio

Use approved research connectors and block publication until verification status is acceptable.

## References bundled with this skill

- `references/common-operating-guardrails.md`
- `references/citation-verification-protocol.md`
- `references/risk-taxonomy.md`
- `references/escalation-triggers.md`
- `references/implementation-notes.md`