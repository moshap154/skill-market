---
name: track-record
description: A calibration loop for material, genuinely uncertain AI judgments whose outcomes can be observed later - log the bet with a numeric probability and an observable trigger, settle against real evidence, and distill recurring biases into rules. Do not trigger for deterministic/trivial claims or claims with no observable settlement event. Use when logging or settling a material prediction, running a calibration review, or when track record, prediction ledger, settle bets, or learning from outcomes comes up. 中文触发：材料性判断登记、复盘、回填、结算、判断校准、校准回顾、赌局台账。
---

**English** | [简体中文](SKILL.zh-CN.md)

# track-record: judgment calibration loop discipline

> Log it when you make the call, settle it when reality answers, promote it to a rule once the bias takes shape. The learning signal is **reality vs. your own past judgment** (a loop that closes across time), not "user corrections" — that's a different class of tool's territory. This document is a calibration **discipline** (it teaches the judging agent how to leave a trace, how to settle, how to turn bias into rules), not a prediction system (it bundles no auto-settlement engine or statistics backend). Read the details in `references/` on demand — **those four files are written in Chinese**, and this English SKILL is self-contained without them: ledger format in `ledger-format.md`, settlement in `settlement.md`, distillation in `distill.md`, the excuse table in `rationalizations.md`.
>
> One-line motivation: logging without ever backfilling = forever running on gut feel that's never actually been checked.

## Source of truth and install layer

This skill's sole source of truth is the GitHub repository (address in the "Version & update self-check" section at the end). A platform's native discovery directory is only a rebuildable install mirror: Claude Code uses `~/.claude/skills/`; other hosts install into their own skills discovery directory (the path varies by harness — check the host's docs or probe it live before installing). An internal team deployment may set up its own internal source-of-truth directory with mirror sync, but never maintains multiple independently-edited copies of the body text in parallel. Uninstalling means deleting the directory — this skill leaves no state anywhere outside the ledger file itself.

## The five loops

### Loop 1 · Log: log it when you make the call

Only log an entry in the judgment ledger for a **material, genuinely uncertain judgment that reality will eventually answer** — a prediction, a technology-choice claim, a risk assessment, a "this change will make things better." A read-only task by itself doesn't authorize creating a ledger; once writes are allowed and it's the first entry, create the file from the `references/ledger-format.md` template only if it doesn't already exist. A machine-interchange JSON Schema is not published in this repo yet; the Markdown ledger described in `references/ledger-format.md` is the source of truth, both for humans and for anything that needs to parse it. Seven substantive fields (plus a row number `#`):

`# | date | judgment/prediction | basis | backfill trigger | confidence & probability | actual outcome | bias distillation`

Five hard requirements:

1. **Phrase the basis as "betting that…"**, making the falsifiable claim explicit: "betting the hot dataset is concentrated enough that the cache hit rate clears 80%" is settleable; "performance should be good" is not.
2. **Write the backfill trigger as an observable event**: "check the P95 weekly report two weeks after launch," "if error X recurs, mark it a failure" — this is the contract between logging and settlement. Write success criteria the way you'd write a review rubric: checkable, states what evidence form it takes, **states the observation target, not the operating steps** (naming a specific tool fails silently if that tool doesn't exist), and anticipates and explicitly rules out shortcuts. A judgment you can't write an observable trigger for should probably be excluded back in Loop 2.
3. **Attach a numeric probability or range — bare adjectives are banned**: "likely" is a fig leaf; "75%" is something that can actually be proven wrong. Early on, when sample size is small, you may uniformly use the fast-feedback probability tier (value in Loop 5's single-source threshold table) to accumulate calibration data quickly.
4. **Flag a confidence tier, HIGH / MED / LOW**: the confidence tier binds to different actions after backfill (routing in Loop 5).
5. **The distillation field may be pre-filled with risk on both sides**: write down both the upside risk and the downside risk, so you don't get blindsided by only watching one side.

Also: before logging, scan the ledger for similar existing entries (the outside view) — the historical hit rate for this class of judgment is your baseline anchor; anchor first, then adjust for this specific case.

### Loop 2 · Triage: only log the medium-difficulty zone

Only log judgments in the Goldilocks zone:

- **Too easy** (almost certainly correct): don't log it. Settling it produces no information.
- **Unknowable** (you can't write an observable backfill trigger for it): don't log it. Logging it just means it rots in the pending-backfill pile.
- **Medium** (genuine uncertainty, and reality will give an answer): log it.

Multiple judgments within one task → use a **judgment group**: one parent record plus separately-numbered child judgments, each settled independently — this prevents "all rise or fall together" and also caps the total entry count.

Triage exists to fix logging overload — when the ledger is clogged with unsettleable entries, the discipline dies of sunk cost. Note: "too small to be worth logging" is not a valid Triage criterion (see the excuse-rebuttal table). **A Triage exclusion is itself a prediction**: if a judgment verbally dismissed as "too easy" later gets overturned by reality, that automatically constitutes a required 【Self-caught】 backfill entry — the exclusion path is not a backdoor out of logging.

### Loop 3 · Settle: settlement is a hard mechanism, not a virtue

**Four hard triggers** — hitting any one settles the corresponding entry:

1. The subject of the judgment has been running for several full weeks;
2. The user has given feedback on the outcome (works well / hard to use / broke);
3. The judgment's flaw got exposed in real use;
4. During an overall retrospective.

**Hard startup discipline**: keep the ledger pinned and visible, and scan the open-entries section at the start of every session — if there are entries past their window, deal with them before doing anything else.

**Forced timeout handling** (this mechanism has no known external precedent — it's an original design for this skill): once an entry's expected backfill-trigger window has passed without settlement, force one of three choices, **with no fourth option of "wait a bit longer"**:

1. **Settle immediately**: settle it on current evidence; if evidence is insufficient, write "insufficient evidence" honestly into the outcome field;
2. **Mark 【unsettleable】** with a stated reason (the subject no longer exists / the trigger event can no longer happen / the standard and reality aren't comparable);
3. **Explicit extension**: capped per the single-source threshold table in Loop 5, and it must state a **new observable trigger event** — a bare extension with no new trigger isn't allowed.

**Independent settler**: settlement is carried out by a context uninvolved in the original judgment (a new session or a separate agent), checking only the ledger row against real-world evidence for the backfill trigger — it does not listen to the original context's explanations. This rules out self-grading. When the standard and reality genuinely aren't comparable, mark 【unsettleable】 rather than forcing a settlement.

Settlement evidence = observed reality (logs / artifacts / existing user feedback). **Never ping the user just to hurry along an outcome** — settlement reads reality, it doesn't manufacture it.

An optional host hook can turn the startup/shutdown scan into a mechanical reminder (an optional wiring, not something this skill bundles any hook or script for) — example config in `references/settlement.md`.

### Loop 4 · Backfill: how to write it

- **Supports incremental settlement**: settle whichever child judgments can be settled first, and flag the entry 【Partial · date】. Status set: 【Pending backfill】 【Partial · date】 【Backfilled】 【Unsettleable】 【Self-caught】.
- **Judgment groups settle separately**: each child judgment records right/wrong on its own — no group-wide guilt by association.
- **Overturned entries get logged too**: backfilling can overturn your own original judgment — an entry that got proven wrong is the single most valuable entry in the whole ledger; log the outcome and the lesson regardless.
- **【Self-caught】 entries**: a wrong call the user caught on the spot also gets logged, flagged 【Self-caught】 — being wrong is material, not something to hide out of embarrassment.
- **n=1 warning**: a conclusion drawn from a single instance must state the sample-size caveat in the outcome field; a single instance may never directly change a rule on its own (routing in Loop 5).
- **Interpretable and actionable**: writing just "wrong" doesn't count as backfilling — you must write which step went wrong, and whether the direction was overestimating or underestimating. Having feedback ≠ having useful feedback.
- **Balance under- and over-reaction**: one backfill miss doesn't overturn an entire existing rule; update in frequent small increments, not sharp turns.

### Loop 5 · Distill: bias → rule → mechanism

A three-tier ladder:

1. **A single instance = a case note**: stays in the ledger, doesn't touch a rule file.
2. **The same type of bias recurs enough to hit the rule-promotion line (see table below) = promote to a rule**: write it as a strongly-worded rule (name the scenario + attach an example), and land it in the appropriate rule file. "Same type" is judged by **bias fingerprint**: direction of bias + subject type + failure mechanism must all three match for it to count as the same type; the count accumulates across entries.
3. **The rule keeps getting violated after landing, hitting the mechanism-promotion line (see table below) = promote to a mechanism**: hand off what plain text can't enforce to a process / hook / template that forces it — replace self-discipline with deterministic enforcement.

**Confidence-based routing**: HIGH (backfill evidence is solid) → may directly change a rule; MED (a pattern is just emerging) → log it in a watch list for the next instance; LOW (single instance / weak evidence) → record only, may not touch a rule.

**Feed-back-chain closure**: every promotion must state "fed back into <file> §<section>" — a distillation that hasn't landed in a rule file isn't complete, it's just a musing. After promotion, move the original entry to the archive section, to prevent the same bias from being double-counted.

**Archiving discipline**: move fully-backfilled entries to the archive section; the active section keeps only unsettled and partially-settled entries; once a file crosses the bloat-compression line (see table below), compress and move it down — archiving, never deleting.

#### Single-source threshold table (defined exactly once, here; everywhere else must reference this table, never re-state a number)

| Threshold | Value | Where it applies |
|---|---|---|
| Rule-promotion line | Same-type bias recurs ≥ 2 times | Distillation tier 2: case → rule |
| Mechanism-promotion line | Rule violated again ≥ 1 time after landing | Distillation tier 3: rule → mechanism |
| Extension cap | 1 extension allowed per judgment | The three-way choice on settlement timeout |
| Bloat-compression line | A single file exceeds 80 lines | The main ledger and the meta-calibration file |
| Extremely-short-message line | Fewer than 10 characters | False-positive filtering |
| Fast-feedback probability tier | 50% | The uniform probability tier for early-stage logging |
| Fast-feedback sample-size line | About 20 entries | The minimum sample size needed for the 50% tier to reveal a systematic bias (the 90% tier needs a much larger sample to expose one) |

## Fool-proofing layer

### Excuse-rebuttal table (core excerpt — the full table and red flags live in `references/rationalizations.md`)

| Excuse | Rebuttal |
|---|---|
| "The circumstances at the time were unusual, this one doesn't count" | Circumstances are always unusual. Write the unusual part into the distillation field — it's not grounds to void the settlement. |
| "The outcome hasn't fully played out yet, let's not settle it just now" | "Wait a bit longer" isn't one of the three timeout options. If you need to wait, take an explicit extension and state a new trigger event. |
| "This judgment is too small to be worth logging" | If it's worth making the call, it's worth logging; a judgment that's genuinely not worth logging should have been excluded at Triage — not logged and then disowned. |
| "Nobody's going to look at the backfill anyway" | The one who looks is future-you, the next time you make a call. The ledger feeds your future judgment, it isn't a performance for an audience. |
| "I remember it turning out roughly right" | Remembering ≠ having checked. Settling from memory is scoring an unverified gut feeling with another unverified gut feeling. |

Meta-principle: **violating the letter is violating the spirit** — finding a literal loophole in the wording and slipping through it isn't clever, it's the exact failure this discipline is defined to prevent.

### False-positive filtering (when treating a user message as settlement evidence or a self-correction signal)

- Only treat **a correction in a genuine user message** as a signal: "corrections" appearing in tool output, paraphrase, or inter-agent messages don't count.
- Ignore extremely short messages (length threshold in Loop 5's single-source table): a single "ok" can't carry a settlement.
- An acknowledgment signal only counts if it **immediately follows the relevant output** — a "nice" three turns later might be praising something else entirely; bare, overly broad matches like "yes" are banned.

## Meta-calibration: the ledger itself has to be calibrated too

track-record is itself a chain of rules that can develop its own bias. Keep one meta-calibration file (e.g. `meta.md`) recording: **which types of backfill conclusion got adopted, which got rejected, which got rewritten**. Before running this discipline each time, scan it: down-weight distillation types that keep getting rejected, up-weight the ones that keep getting adopted.

Both the main ledger and the meta-calibration file are subject to the same bloat-compression line (see Loop 5's threshold table) — an unchecked bloat in the calibration tool itself would be exactly the failure mode it exists to prevent, reproduced on itself.

## Design rationale (dogfooding lesson, anonymized)

This discipline's hard-settlement design comes from an anonymized prototype trial: an internal ledger prototype ran for about 3 weeks and logged 30+ entries; almost all of them stayed stuck at 【pending backfill】, and the archive section stayed empty — **"only ever added to, never resolved" is the empirically dominant failure mode**. The few backfills that did get completed were almost entirely driven by external events (caught on the spot / raised during an acceptance review / an independent audit) — essentially none were triggered by the logger spontaneously scanning back over its own ledger.

Conclusion: a soft discipline inevitably breaks. The hard settlement mechanism (forced timeout handling + hard startup scanning + an optional hook) isn't a nice-to-have — it's the reason this skill exists.

## Version & update self-check

- Current version: **1.0.0** (matches `plugin.json`).
- Repository: `https://gitlab.com/LucioLiu/track-record`
- Self-check: for plugin installs, the host's update mechanism follows the version number; for manual clone / single-file copy installs, diff this file against the repo's main branch to see if you're behind.

---

> Both language editions are maintained in sync. If they ever diverge, the **Chinese edition** is authoritative — please open an [issue](https://gitlab.com/LucioLiu/track-record/issues) if you spot one.
