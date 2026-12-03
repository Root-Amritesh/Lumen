# README QA Report — LUMEN

**Repository:** [github.com/Root-Amritesh/Lumen](https://github.com/Root-Amritesh/Lumen)
**Artifact reviewed:** `README.md` (final revision, 1,071 lines, 22 numbered sections)
**Report date:** 2026-12-03
**Method:** six independent QA passes (A–F), automated validation (markdown lint, Mermaid
rendering, link checking, anchor checking, asset resolution), and 12-category scoring.
**Repository state:** nothing has been committed or pushed. Only working-tree files were
created or modified (listed in §11).

---

## 1. QA passes performed

| Pass | Name | Question it answers |
| --- | --- | --- |
| **A** | Structure & completeness | Are all 22 required sections present, correctly ordered, and navigable? Is ELI5 last? |
| **B** | Factual accuracy & citation integrity | Is every external factual claim traceable to a real source? Any invented metrics, customers, or capabilities? |
| **C** | Honesty & status integrity | Does the document clearly separate implemented / planned / conceptual — with no fake install commands or functioning-system claims? |
| **D** | Security & responsible intelligence | Does the security section exist and hold up? Any proposal that enables unauthorized access or mass surveillance? |
| **E** | Technical validation | Do lint, Mermaid rendering, internal anchors, external links, and image paths all pass? |
| **F** | Critical / red-team review | What would a hostile expert attack? Trademark, competitive, and commercial weaknesses? |

---

## 2. Pass results

### Pass A — Structure & completeness ✅

- All **22 numbered sections** (01–22) present, verified programmatically.
- **"Explain It Like I'm Five" is the final heading**; no technical section follows it. The
  document ends with a centered footer (logo, tagline, links) containing no technical content.
- Table of contents: 22 entries, each matching its heading anchor (see Pass E).
- Required elements present: badges (5), TOC, 3 Mermaid diagrams (workflow, adaptive loop,
  architecture), 18 tables, references plus inline citations (47 unique external URLs
  checked document-wide), FAQ, ELI5.
- **Fixes applied:** heading-level jump `h1 → h3` (MD001) corrected; 18 table delimiter rows
  normalized from `|---|` to `| --- |` (MD060); a fully-italicized footer line that
  masqueraded as a heading (MD036) converted to plain text.

### Pass B — Factual accuracy & citation integrity ✅

- **9 numeric claims audited.** Every externally-sourced figure carries an inline citation:
  - Anthropic multi-agent cost **~15× chat tokens** → linked to Anthropic's engineering blog.
  - AbstentionBench **~24% abstention degradation** from reasoning fine-tuning → linked to
    arXiv:2506.09038 (NeurIPS 2025).
  - Microsoft **"6.5× more malicious alerts"** → linked *and explicitly labeled
    "vendor-stated … not independent evaluations."*
  - The remaining numbers are **internal targets** (`≥95%`, `≥90%`, `≥80%`, `100%`)
    that appear only inside roadmap/demo tables explicitly marked **"Planned"** — they are
    commitments, not claims about achieved performance.
- **No invented sources, customers, benchmarks, or capabilities found.** Competitor
  descriptions (Palantir, Microsoft, Recorded Future, Google/Mandiant, Maltego, OpenCTI,
  MISP, i2, Sayari, Kharon, Babel Street, Primer, Anduril) are qualitative and link to
  first-party pages.
- **Fix applied:** one dead citation found and replaced — `dni.gov/files/ODNI/documents/
  ICD_203_Analytic_Standards.pdf` returned **404**; both occurrences (§12, §20) now point to
  the live ODNI archive copy (`archive.dni.gov/files/documents/ICD/ICD-203.pdf`), verified to
  serve the PDF.

### Pass C — Honesty & status integrity ✅

- Opening banner states: *"This repository currently contains documentation only. No
  operational system exists yet."*
- §01 carries an explicit **honesty note**: everything beyond the text itself is *proposed*.
- §18 is a four-row status table: *What works today / What is under development (nothing) /
  What is planned / What is purely conceptual.* The planned directory tree is marked
  *"(not yet created)"*.
- **No install commands, no fake code blocks, no `git clone && run` quickstart** — §18 opens
  with *"There is no software to install."*
- §11.2 provides a three-way classification table (established / proposed / unvalidated).
- §14 roadmap rows each carry an explicit status column (Planned).
- **No violations found; no fixes required.**

### Pass D — Security & responsible intelligence ✅

- §12 exists and covers: authorized scope only, licence classes, data minimisation,
  auditability, human approval gates, and misuse cases.
- Architecturally, the **Scope Guard** cross-cutting component enforces that collection stays
  inside the commissioned, authorised scope — the constraint is structural, not advisory.
- **Targeted search found no proposal for unauthorized access, credential theft, exploit
  development, or mass surveillance of individuals.** Use cases are framed as commissioned,
  lawful investigations (e.g. supplier-ownership assessment over public/licensed sources).
- Governance references are real and linked: NIST AI RMF, ISO/IEC 42001, EU AI Act Art. 50,
  STIX/TAXII 2.1, C2PA provenance, ICD 203 analytic standards.
- **No violations found; no fixes required.**

### Pass E — Technical validation ✅

| Check | Tool | Result |
| --- | --- | --- |
| Markdown lint | `markdownlint-cli2 v0.24.2` | **0 issues** (initial run: 416 → all resolved or config-justified, see §7) |
| Internal anchors | `github-slugger` (GitHub's own slug algorithm) | **54/54 fragments valid**, 50 unique heading slugs, 0 broken |
| Mermaid syntax & render | `@mermaid-js/mermaid-cli` + headless Chrome | **3/3 diagrams parse and render to SVG** |
| External links | scripted `fetch` of all 47 unique URLs | **46/47 OK**; the single failure (iso.org) returns 403 to automated clients only — page content confirmed live via a browser-class fetch |
| Image paths | filesystem resolution of every `src="…"` | **2/2 exist** (`docs/assets/lumen-banner.svg`, `docs/assets/lumen-mark.svg`) |
| Encoding | byte-level check of UTF-8 special characters | clean (em-dash, `·`, `≥` intact; no mojibake) |

**Fixes applied during Pass E:**

1. **HTML entities inside Mermaid blocks** — `&amp;` had been written into 8 diagram lines.
   This caused a hard parse failure in the sequence diagram (`participant SR as Source &amp;
   Access Registry`) and would have rendered as literal `&amp;` in flowchart labels.
   Replaced with plain `&`; all three diagrams re-rendered successfully.
2. **Broken fragment** `#d--adaptive-collection-engine` → corrected to
   `#c--adaptive-collection-engine-core-differentiator` (matches heading `### C · Adaptive
   Collection Engine *(core differentiator)*` as GitHub slugs it).
3. **Dead ICD 203 link** replaced (Pass B).
4. **Image extensions** normalized from `.png` to `.svg` (the actual assets are SVG).

### Pass F — Critical / red-team review ⚠️ (no blocking defects; see §6 for weaknesses)

- **Trademark:** "Lumen" collides with **Lumen Technologies** (formerly CenturyLink, NYSE:
  LUMN), a US telecommunications company with an existing brand presence. Risk is real but
  manageable at documentation stage — see §8.
- **Steel-man competitor section:** §11.3 argues what Palantir or Microsoft would say *about
  this proposition*, rather than only presenting LUMEN's side. No obvious rebuttal was left
  unaddressed in the document itself.
- **Overclaiming sweep:** searched for performance language, superlatives, and unattributed
  metrics. All capability statements are hedged as proposed; the only hard numbers are either
  sourced or marked Planned.
- **Dual-use:** the concept is an intelligence-collection system. The README's responsible-
  intelligence section and Scope Guard are the mitigations; they are present and specific.

---

## 3. Scoring — 12 categories (out of 10)

| # | Category | Score | Rationale |
| --- | --- | --- | --- |
| 1 | Structural completeness | **10** | All 22 mandated sections present and ordered; ELI5 correctly last; nothing after it. |
| 2 | Navigation & anchors | **9** | 54/54 internal links resolve; collapsible TOC; badge deep-links work. Loses 1 for TOC being hand-maintained (will drift if headings change). |
| 3 | Readability & prose | **9** | Consistent voice, tight paragraphs, good signposting. Slightly dense in §16 (research challenges). |
| 4 | Technical/architectural soundness | **8** | Coherent component model with clear data flows and two validated diagrams; but nothing is implemented, so soundness is argued, not demonstrated. |
| 5 | Evidence & citation integrity | **9** | 47 sourced links, 46 verified live + 1 browser-verified; every external metric inline-cited; dead link found and fixed during QA. Loses 1 because a dead link shipped into the first draft. |
| 6 | Honesty & status transparency | **10** | Explicit implemented/planned/conceptual taxonomy; "no software to install"; no fabricated commands or results anywhere. |
| 7 | Competitive positioning | **8** | 13 competitors compared with first-party links and a steel-man section; lacks pricing, win/loss evidence, or customer conversations. |
| 8 | Security & responsible intelligence | **9** | Real governance frameworks, structural Scope Guard, misuse addressed; no offensive-capability proposals. Not a substitute for a formal threat model (none exists yet). |
| 9 | Visual assets & diagrams | **8** | 3 Mermaid diagrams validated by actual rendering; two custom SVG assets. No rendered PNG fallbacks, no screenshots (impossible — no product). |
| 10 | Business & service framing | **7** | Service-delivery model and delivery gates are clear; but no pricing, no ICP interviews, no go-to-market validation. |
| 11 | Differentiation clarity | **9** | The adaptive collection loop + evidence ledger vs. "dashboard" framing is stated in the first screen and defended in §11. |
| 12 | Founder-review readiness | **9** | Decision-ready: roadmap with measurable gates, explicit weaknesses, contribution paths. Loses 1 for open commercial questions (§6). |

Mean: 105 / 12 = 8.75 — **README quality score: 8.8 / 10**

---

## 4. Concept assessment: original vs. improved

Final concept name: **LUMEN — "Intelligence as a Service."**

| Dimension | Original LUMEN concept (as first encountered) | Improved concept (this deliverable) |
| --- | --- | --- |
| Repository content | Placeholder: a single line, `# Lumen` | 22-section README + QA report + assets |
| Positioning | Undefined — read as "another AI dashboard" | Commissioned investigation service: *the deliverable is the dossier, not software* |
| Architecture | No defined components | 7 engines + 2 cross-cutting components, with 3 diagrams |
| Evidence handling | Not addressed | **Evidence Ledger** (hash-stamped provenance) as backbone; claim→evidence coverage is a measurable gate |
| Verification | Not addressed | **Reality Verification Engine** + calibrated abstention as the core research bet, grounded in AbstentionBench findings |
| Collection strategy | Not addressed | **Adaptive Collection Engine** with value-of-information scoring and a deterministic stopping rule — the stated differentiator |
| Governance | Not addressed | Scope Guard (structural authorisation boundary) + Evaluation Harness |
| Standards alignment | None | STIX/TAXII 2.1, ICD 203, NIST AI RMF, ISO/IEC 42001, EU AI Act Art. 50, C2PA |
| Competitive context | None | 13 competitors analyzed + steel-man critique section |
| Honesty about status | None | Explicit implemented/planned/conceptual taxonomy throughout |
| Research grounding | None | 47 sourced references incl. peer-reviewed surveys and lab engineering accounts |
| Responsible-intelligence framing | None | Dedicated §12; misuse cases explicitly excluded |

**Concept score: 8.2 / 10** — well-differentiated, research-grounded, and unusually honest
about its stage; held back by having zero implementation, zero validation data, no commercial
discovery, and a name-collision risk.

---

## 5. Architectural improvements made to the concept

1. **Added the Evidence Ledger** — every artefact hash-stamped with source, licence class,
   and timestamp. This turns "traceable claims" from an aspiration into a data structure, and
   gives the dossier an audit trail (the gap the OSINT literature identifies as under-studied).
2. **Added the Reality Verification Engine** — an explicit stage that grades reliability,
   corroboration, and evidence quality and returns *known / inferred / unknown* per claim,
   rather than letting a generator model grade itself.
3. **Made adaptive collection the core differentiator** — a value-of-information loop with a
   deterministic stopping rule, directly addressing the documented weakness that frontier
   models are poor at knowing when evidence is sufficient (~24% abstention degradation,
   AbstentionBench).
4. **Separated Scope Guard as a cross-cutting component** — authorisation is enforced by
   architecture, not by prompt, converting the responsible-intelligence section from policy
   prose into a system constraint.
5. **Added the Evaluation Harness** — acceptance criteria and measurable gates (claim→evidence
   coverage, contradiction recall, calibration curve) are defined *before* any code exists, so
   the project can fail fast and honestly.
6. **Reframed the product** from "platform to operate" to "investigation to receive," which
   is the actual point of differentiation against Palantir/Microsoft/Maltego-class tooling.
7. **Anchored to analytic doctrine** (ICD 203, analysis of competing hypotheses) so the
   synthesis stage is judged by published standards rather than vibes.

---

## 6. Five strengths and five weaknesses

### Strengths

1. **Verification-first design** — the Evidence Ledger + Reality Verification Engine attack
   the exact gap that independent research (OSINT survey arXiv:2607.03233) calls
   under-explored; only one surveyed study measured hallucination rate at all.
2. **Radical status honesty** — no implementation theater anywhere; a reader knows within one
   screen that no system exists. This is rare and builds trust with technical reviewers.
3. **A defensible differentiator** — adaptive VOI-based collection with a stopping rule is a
   concrete, testable mechanism, not a marketing adjective.
4. **Measurable gates from day one** — every roadmap stage has numeric acceptance criteria
   (even though they are currently unmet by definition), so progress cannot be hand-waved.
5. **Research-grounded and standards-aligned** — 47 citations, every one checked for
   reachability, plus named frameworks
   (STIX/TAXII, NIST AI RMF, ISO 42001, EU AI Act, C2PA, ICD 203).

### Weaknesses

1. **No code, no data, no benchmark** — every capability claim is unvalidated by definition;
   the concept lives or dies on whether Stage 1 of the roadmap is ever executed.
2. **Trademark/name collision** — "Lumen" is already Lumen Technologies (NYSE: LUMN); a
   rename or a legal review may be needed before anything public is launched.
3. **No commercial validation** — no pricing, no ideal-customer-profile interviews, no design
   partners; §17 is a hypothesis, not evidence.
4. **The hardest problem is unproven** — calibrated evidence sufficiency (when to stop) is
   explicitly the core research risk, and published results say models are bad at it; the
   entire differentiator is a bet.
5. **Project fragility** — single visible contributor, no LICENSE file (so default copyright
   applies and others cannot legally reuse the material), no governance or CI artifacts.

---

## 7. Markdown lint: what was fixed vs. configured

Initial `markdownlint-cli2` run reported **416 issues**. They were resolved in two groups:

**Genuinely fixed in the document (not configurable):**

- MD001 heading increment (h1 → h3) — tagline heading level corrected.
- MD060 table column style — 18 delimiter rows normalized to `| --- |`.
- MD051 invalid link fragment — corrected to GitHub's actual slug.
- MD036 emphasis-as-heading — footer line de-emphasized.
- Mermaid `&amp;` entities (caught by rendering, not by lint).
- Dead ICD 203 citation; `.png` → `.svg` asset references.

**Disabled in `.markdownlint.json` with rationale:**

| Rule | Why disabled |
| --- | --- |
| MD013 (line length 80) | Prose is hard-wrapped at ~100 chars; 80-col wrapping hurts GitHub rendering and diffs. |
| MD029 (ordered-list numbering) | The references section intentionally numbers 1–26 *continuously* across subsections; restarting at 1 per subsection would break citation stability. |
| MD033 (inline HTML) | The banner, badges, collapsible TOC, and centered footer require HTML by design. |
| MD041 (first-line H1) | The file opens with the banner image, which is standard README practice. |

Result after fixes: **0 issues** on the configured ruleset.

---

## 8. Risk notes for the founder

1. **Trademark (highest-priority non-technical risk).** "Lumen" conflicts with Lumen
   Technologies (NYSE: LUMN). Consider a rename search before public launch, or a
   legal review if the name is kept. Nothing in the document currently claims any
   affiliation — no change to the README is needed today.
2. **Dual-use.** An autonomous collection system can be misused. The mitigations present
   (Scope Guard, authorised-scope-only framing, human approval gates, §12) are appropriate
   for a design document; before any implementation they should become enforced controls and
   be tested adversarially.
3. **Metric provenance.** Vendor-published metrics in §11.1 are labeled as vendor-stated.
   Keep that label if the table is edited — removing it would cross the line from
   sourced to misleading.

---

## 9. Verified facts vs. judgments

**Verified facts** (traceable to a linked source, checked during this QA):

- Anthropic's multi-agent research system costs ~15× a chat interaction in tokens; heavy
  inter-agent dependency domains are a poor fit (Anthropic engineering blog, linked).
- Reasoning fine-tuning degrades abstention by ~24% across 20 datasets (AbstentionBench,
  NeurIPS 2025, arXiv:2506.09038, linked).
- Microsoft states Security Copilot agents produce "6.5× more malicious alerts" (vendor
  claim, linked and labeled).
- The cited standards/guidance documents exist at their linked URLs (STIX 2.1, TAXII 2.1,
  NIST AI RMF, ISO/IEC 42001:2023, EU AI Act Art. 50, C2PA 2.2, ICD 203).
- The linked competitor pages describe the products as characterized (13 checked).

**Judgments** (reasoned positions, not facts):

- That verification is *the* missing layer in OSINT tooling — supported by survey evidence,
  but still an interpretation.
- That LUMEN's adaptive-collection loop can outperform simpler fixed schedules — an
  untested hypothesis, explicitly labeled as a bet in §16.
- That "deliverable over dashboard" is the right commercial position — a strategic view with
  no market data behind it yet.
- All roadmap targets and demo-scorecard numbers are aspirations, labeled **Planned**.

---

## 10. Recommendation

**Status: ready for founder review.** The document passes structural, factual, honesty,
security, and automated-technical QA with no blocking defects. The two issues a reviewer
should act on are strategic, not editorial: **(1) the Lumen trademark conflict**, and
**(2) the absence of any commercial validation** behind §17. Both are flagged in the README
itself; neither requires a rewrite.

Scores to review:

- **Concept score: 8.2 / 10**
- **README quality score: 8.8 / 10** (mean of 12 categories = 8.75)

---

## 11. Files created or modified (nothing committed or pushed)

| File | Action |
| --- | --- |
| `README.md` | Created/replaced — full 22-section document |
| `README_QA_REPORT.md` | Created — this report |
| `docs/assets/lumen-banner.svg` | Created — header banner |
| `docs/assets/lumen-mark.svg` | Created — footer/logo mark |
| `.markdownlint.json` | Created — lint ruleset with documented exceptions (§7) |

Not modified: any other repository or local project (including the unrelated local repo
`D:\03_Projects\Python\scam`, which points at a different remote — reported, untouched).

---

## Appendix — validation commands for re-running

```text
markdownlint-cli2 README.md                       # expect: Summary: 0 issues
node check-anchors.mjs README.md                  # expect: Broken: 0
mmdc -i diagram.mmd -o diagram.svg -p puppeteer-config.json   # expect: no parse error
node check-links.mjs README.md                    # expect: 1 known 403 (iso.org, bot-block only)
```

The anchor and link checkers use `github-slugger` and a browser-class `User-Agent`
respectively; both scripts are throwaway QA tooling and are not part of the repository.
