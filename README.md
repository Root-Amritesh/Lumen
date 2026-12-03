<div align="center">

<img src="docs/assets/lumen-banner.svg" alt="LUMEN — evidence graph illuminated by a refracted beam" width="100%">

# LUMEN

## Intelligence as a Service

**You ask the question. We investigate reality.**

LUMEN is a proposed autonomous investigation service: you commission an evidence-backed
investigation, and receive a verified intelligence dossier — not a dashboard to operate.

[![Status](https://img.shields.io/badge/Status-Research_%26_Design-2a6fbb)](#01-project-identity)
[![Stage](https://img.shields.io/badge/Stage-Pre--prototype-f0a02c)](#14-development-roadmap)
[![Implementation](https://img.shields.io/badge/Implementation-Documentation--only-lightgrey)](#18-getting-started)
[![Domain](https://img.shields.io/badge/Domain-Multi--domain_investigation-4a5568)](#09-real-world-applications)
[![Ethics](https://img.shields.io/badge/Responsible-Scoped_%26_Authorised-2f855a)](#12-security-privacy-and-responsible-intelligence)

**This repository currently contains documentation only. No operational system exists yet.**
[How it works](#05-how-it-works) · [Architecture](#07-system-architecture) · [First MVP](#15-first-demonstrable-product) · [FAQ](#21-faq)

</div>

---

## Table of Contents

<details>
<summary><b>Expand contents</b></summary>

- [01. Project Identity](#01-project-identity)
- [02. Vision](#02-vision)
- [03. The Problem](#03-the-problem)
- [04. The Proposed Solution](#04-the-proposed-solution)
- [05. How It Works](#05-how-it-works)
- [06. Core Intelligence Engines](#06-core-intelligence-engines)
- [07. System Architecture](#07-system-architecture)
- [08. Signature Capabilities](#08-signature-capabilities)
- [09. Real-World Applications](#09-real-world-applications)
- [10. Service Delivery Model](#10-service-delivery-model)
- [11. Why LUMEN Is Different](#11-why-lumen-is-different)
- [12. Security, Privacy and Responsible Intelligence](#12-security-privacy-and-responsible-intelligence)
- [13. Technical Stack](#13-technical-stack)
- [14. Development Roadmap](#14-development-roadmap)
- [15. First Demonstrable Product](#15-first-demonstrable-product)
- [16. Research and Unsolved Challenges](#16-research-and-unsolved-challenges)
- [17. Business and Long-Term Vision](#17-business-and-long-term-vision)
- [18. Getting Started](#18-getting-started)
- [19. Contribution and Future Development](#19-contribution-and-future-development)
- [20. References and Further Research](#20-references-and-further-research)
- [21. FAQ](#21-faq)
- [22. Explain It Like I'm Five](#22-explain-it-like-im-five)

</details>

---

## 01. Project Identity

| | |
| --- | --- |
| **Name** | LUMEN |
| **Category** | Autonomous intelligence / investigation service (proposed) |
| **Positioning** | The deliverable is the *investigation*, not the software |
| **Tagline** | *You ask the question. We investigate reality.* |
| **Status** | Research & design phase — documentation exists; implementation does not |
| **Repository** | [github.com/Root-Amritesh/Lumen](https://github.com/Root-Amritesh/Lumen) |

**LUMEN in one paragraph:** a customer states a question, an objective, a timeframe, and an
authorised scope. LUMEN decomposes the mission into investigable questions, plans collection
across authorised sources, gathers and structures evidence, correlates it across domains,
actively hunts for gaps and contradictions, acquires further evidence where permitted, tests
competing explanations, and delivers a written assessment in which every claim is traceable
to the evidence that supports it.

**What it is not:** not a SIEM, not a SOC platform, not a vulnerability scanner, not an EDR,
not a cybersecurity copilot, not a chatbot wired to web search, not a generic agent framework,
and not a dashboard product. Cybersecurity investigations are one of several domains it can
serve — see [§09](#09-real-world-applications).

> **Honesty note.** Every capability described in this README beyond the text itself is
> *proposed*. Nothing here has been built, benchmarked, or validated. Claims about what
> competitors can or cannot do are drawn from public sources cited inline and collected in
> [§20](#20-references-and-further-research).

---

## 02. Vision

The long-term ambition is to build an intelligence organisation whose proprietary
investigation infrastructure can serve defence organisations, governments, multinational
enterprises, critical infrastructure operators, and financial institutions — as a *service*.

Today, organisations that need an answer to a hard question have two options: hire analysts
and give them tools, or buy platforms and operate them themselves. Both options sell labour
or software. Neither sells the outcome.

The vision inverts the model. The customer commissions an investigation the way they would
commission a forensic audit or a private inquiry: they define the question and the boundary,
and they receive a finished, defensible product — an intelligence assessment with its full
evidence base attached, its uncertainties stated, and its reasoning open to inspection.

The technical ambition underneath that commercial idea is a system that behaves like a
disciplined analyst rather than a search engine: one that plans before it collects, knows
what it does not know, goes back for more evidence when the first pass is insufficient,
records everything it did, and can be audited line by line after the fact.

---

## 03. The Problem

Five concrete gaps motivate LUMEN. Each is supported by public evidence, not speculation.

**1. Investigation labour does not scale.**
All-source intelligence analysis is bottlenecked on trained humans reading documents.
Commercial platforms address this by giving analysts better tools — link analysis, entity
resolution, saved searches — but the analyst still drives every step. IBM's i2 Analyst's
Notebook, Maltego, and comparable suites are explicitly *analyst-operated* visual analysis
environments ([i2](https://i2group.com/solutions/i2-analysts-notebook),
[Maltego](https://www.maltego.com/)). Nothing is commissioned; everything is operated.

**2. AI research agents produce reports, not verified findings.**
Deep-research systems from OpenAI, Anthropic, Google, and open-source projects such as
GPT-Researcher now plan queries, search in parallel, and return cited reports
([OpenAI Deep Research](https://openai.com/index/introducing-deep-research/),
[Anthropic's multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system),
[GPT-Researcher](https://github.com/assafelovic/gpt-researcher)). OpenAI itself documents
that its system "can sometimes hallucinate facts" and may struggle with source credibility.
Anthropic documents that its multi-agent research system costs roughly **15× the tokens of a
chat interaction** and that domains with heavy inter-agent dependencies are a poor fit.
These systems optimise for *report generation*, not for evidentiary discipline: there is no
chain of custody, no source-reliability grading, no contradiction adjudication, and no
explicit stopping rule.

**3. The research literature says verification is the missing layer.**
A 2026 systematic survey of 74 studies on agentic AI for open-source intelligence and cyber
investigations ([arXiv:2607.03233](https://arxiv.org/abs/2607.03233)) finds that collection
and analysis are well served while **verification, reporting, dissemination, and decision
support remain systematically underexplored**, and that end-to-end hallucination has been
empirically measured in only *one* OSINT-specific system in the entire corpus. The survey
concludes that a human–AI co-pilot model is the most defensible near-term deployment
architecture. In other words: the field knows its weakest point, and the weakest point is
exactly where LUMEN intends to compete.

**4. Adaptive collection — deciding what evidence to fetch next — is recognised as hard and
is funded, but unsolved.**
DARPA's 2026 SBIR topic *Autonomous Metacognitive Collection Orchestration for Multi-Domain
Intelligence* seeks a system that "decides what evidence to collect, when, and why," weighing
**expected information gain** against operational constraints, with traceable decision
records ([DARPA AMCOM-DI](https://www.darpa.mil/research/programs/amcom-di)). IARPA's COSMIC
programme likewise funds agentic analytic systems that answer intelligence questions over
commercial geospatial data ([IARPA COSMIC](https://www.iarpa.gov/research-programs/cosmic)).
The fact that these agencies are still soliciting the capability indicates it is not a solved
product feature — and that whoever solves it credibly addresses a real defence-market need.

**5. AI-generated claims are entering consequential workflows without provenance.**
Regulation is converging on provenance: the EU AI Act's Article 50 transparency obligations
became enforceable in August 2026, with the C2PA content-credentials specification cited as a
technical means of compliance ([EU AI Act Art. 50](https://artificialintelligenceact.eu/article/50/),
[C2PA](https://c2pa.org/)). Meanwhile forensic practice already treats AI-generated evidence
as requiring chain-of-custody records that include model and prompt metadata. An
investigation service whose output may inform procurement, compliance, or defence decisions
cannot treat provenance as an optional feature.

**The synthesis:** tools exist to *search*, *visualise*, and *summarise*. What does not exist
as a coherent, commissioned service is a system that *investigates* — plans, collects within
a lawful scope, verifies, admits uncertainty, and delivers a defensible product. That is the
gap LUMEN is designed around.

---

## 04. The Proposed Solution

LUMEN accepts an **investigation commission**:

```yaml
question:     "Does our prospective logistics supplier have undisclosed ownership links
               to sanctioned entities?"
objective:    "Produce an evidence-backed assessment we can defend to our board and regulator."
timeframe:    "Last 10 years of public record."
scope:        "Public corporate registries, sanctions lists, licensed news archives,
               corporate filings, court records. No private data. No covert collection.
               Jurisdictions: EU, UK, US."
delivery:     "Dossier with full evidence pack within the agreed window."
```

It then runs an **iterative investigation loop** rather than a linear pipeline:

1. **Plan** — decompose the mission into measurable, investigable questions.
2. **Strategy** — decide which authorised sources could answer each question, and at what cost.
3. **Collect** — acquire permitted information; structure it; stamp it with provenance.
4. **Correlate** — connect entities, events, documents, and timelines across sources.
5. **Interrogate** — identify missing evidence, contradictions, and weak inferences.
6. **Adapt** — decide which *next* collection action would most reduce the remaining
   uncertainty, and perform it if it is in scope (this is the
   [Adaptive Collection Engine](#c--adaptive-collection-engine-core-differentiator), the core differentiator).
7. **Compete** — hold multiple explanations against the evidence; discard what fails.
8. **Verify** — grade source reliability, corroboration, and evidence quality; state what is
   known, what is inferred, and what is unknown.
9. **Deliver** — produce the dossier: findings, confidence-graded judgments, contradictions,
   open questions, and the complete evidence pack.
10. **Review** — a human approves, rejects, or narrows the product before release.

The customer never operates the underlying technology. They state the mission, approve the
scope, review the product.

---

## 05. How It Works

### 5.1 End-to-end investigation lifecycle

```mermaid
flowchart TD
    A["Customer commission<br/>question · objective · timeframe · scope"] --> B["Mission Architect<br/>investigable questions + collection plan"]
    B --> C{"Scope & authorisation guard"}
    C -->|"in scope"| D["Collection wave<br/>authorised sources only"]
    C -->|"out of scope"| B
    D --> E[("Evidence Ledger<br/>SHA-256 hashed · provenance stamped")]
    E --> F["Correlation Engine<br/>entities · events · timelines · links"]
    F --> G["Verification Engine<br/>corroboration · contradictions · competing hypotheses"]
    G --> H{"Evidence sufficient<br/>for judgment?"}
    H -->|"gap or contradiction"| I["Adaptive Collection<br/>value-of-information ranking of next actions"]
    I --> D
    H -->|"sufficient"| J["Synthesis Engine<br/>confidence-graded assessment"]
    J --> K{"Human review"}
    K -->|"approved"| L["Deliver dossier + evidence pack + audit trail"]
    K -->|"revisions"| J
    L --> M["Feedback & evaluation<br/>measured against acceptance criteria"]
    M -.->|"lessons inform next plan"| B
```

*Figure 1 — the normal workflow. The loop from **H → I → D** is what separates an
investigation from a one-shot research report: the system returns to collection when the
evidence is insufficient, rather than writing around the gap.*

### 5.2 The adaptive feedback loop in detail

```mermaid
sequenceDiagram
    participant MA as Mission Architect
    participant CO as Collection Orchestrator
    participant SR as Source & Access Registry
    participant EL as Evidence Ledger
    participant VE as Verification Engine
    participant HR as Human Reviewer

    MA->>CO: approved plan (questions, scope, budget)
    CO->>SR: query authorised sources
    SR-->>CO: candidate evidence with provenance
    CO->>EL: store evidence (hash, source, licence class, timestamp)
    EL->>VE: evidence set for each question
    VE-->>CO: gaps · contradictions · value-of-information ranking
    CO->>SR: targeted follow-up collection (still in scope)
    SR-->>CO: new evidence
    CO->>EL: append to ledger (audit entry written)
    VE-->>MA: sufficient / not sufficient, with reasons
    MA->>HR: assessment draft + evidence pack
    HR-->>MA: approve · revise · reject
```

*Figure 2 — one adaptive cycle. The Verification Engine, not the generator, decides whether
another collection round is warranted; every action is written to the ledger before it can
influence the assessment.*

### 5.3 What the customer receives

| Artefact | Contents |
| --- | --- |
| **Intelligence dossier** | Findings, confidence-graded judgments, contradictions found, alternative explanations considered and rejected, open questions |
| **Evidence pack** | Every source item: identifier, hash, retrieval timestamp, licence class, reliability grade, and which claims cite it |
| **Audit trail** | Complete ordered record of planning, collection, and verification actions — replayable |
| **Scope certificate** | Machine-checkable statement that no action fell outside the authorised scope |

---

## 06. Core Intelligence Engines

The architecture comprises seven components plus two cross-cutting guards. The seven map to
the original six proposed engines, with two additions justified below: the **Evidence
Ledger** (the original design lacked an explicit provenance substrate) and the
**Evaluation Harness** (without it, claims of improvement cannot be tested).

### A · Mission Architect

| | |
| --- | --- |
| **Responsibility** | Convert a customer objective into a structured, measurable investigation plan |
| **Input** | Question, objective, timeframe, scope, jurisdiction, budget/effort ceiling |
| **Processing** | Decompose into investigable questions; assign success criteria per question; identify required evidence classes; flag scope ambiguities back to the customer |
| **Output** | Investigation plan: questions, priorities, evidence requirements, stopping criteria, scope envelope |
| **Dependencies** | LLM planning with schema-constrained output; scope taxonomy; customer clarification interface |
| **Proposed implementation** | Structured plan object (typed schema) generated by a planning model, validated deterministically, human-approved before any collection begins |
| **Technical challenges** | Ambiguous objectives; over-decomposition producing unanswerable sub-questions; scope statements that are legally interpretable but not machine-checkable |
| **Value** | Every downstream action inherits an explicit, approved purpose — the opposite of an agent that wanders the web until it feels finished |

### B · Source & Access Registry

| | |
| --- | --- |
| **Responsibility** | Know which authorised sources exist, what they contain, what they cost, and under which licence they may be used |
| **Input** | Source catalogue (public APIs, licensed feeds, customer-provided data, archives), licence terms, rate limits, credentials, jurisdictional rules |
| **Processing** | Maintain source metadata and reliability priors; match sources to evidence requirements; enforce licence and access policy at request time |
| **Output** | Ranked, *permitted* source options per evidence requirement, with cost estimates |
| **Dependencies** | Connector framework; licence/entitlement registry; secret management |
| **Proposed implementation** | Declarative connector registry (one adapter per source class), with licence tags enforced by the Scope Guard before any request executes |
| **Technical challenges** | Source quality drift; silent API changes; sources that become unavailable mid-investigation; correctly encoding what a licence does and does not permit |
| **Value** | Turns "we searched the internet" into "we collected from these twelve authorised sources under these licences" — the difference between research and evidence |

### C · Adaptive Collection Engine *(core differentiator)*

| | |
| --- | --- |
| **Responsibility** | Decide which additional evidence would most improve the investigation, and acquire it if permitted |
| **Input** | Current evidence state, open questions, competing hypotheses, source options, cost/constraint envelope |
| **Processing** | Rank candidate collection actions by expected information gain against the remaining questions; select the highest-value in-scope action; execute; re-assess. Repeat until sufficiency criteria are met or the budget is exhausted |
| **Output** | Next-action decisions (with written rationale), new evidence, updated gap analysis |
| **Dependencies** | Verification Engine (produces the gap analysis); Source Registry (produces options); Evidence Ledger (current state) |
| **Proposed implementation** | Explicit VOI scoring over candidate actions — a structured, logged decision, not free-form agent wander. First implementation: heuristic scoring (question criticality × expected source yield ÷ cost); later: learned policy evaluated against the LUMEN benchmark (see [§16](#16-research-and-unsolved-challenges)) |
| **Technical challenges** | Estimating information gain without ground truth; avoiding loops that re-collect redundantly; honest accounting when *no* available source can close a gap |
| **Value** | This is what DARPA is currently soliciting ([AMCOM-DI](https://www.darpa.mil/research/programs/amcom-di)) and what one-shot research agents cannot do: they stop when the model feels finished, not when the evidence is sufficient |

> **Is this genuinely novel?** Partially. Agentic retrieval — letting a model decide what to
> fetch next — is established research ([agentic RAG survey, arXiv:2501.09136](https://arxiv.org/abs/2501.09136)).
> What is *not* established is VOI-ranked collection wrapped in an auditable evidence ledger
> with licence enforcement and explicit stopping criteria. LUMEN's claim is integration and
> evidentiary discipline, not a new theorem. That claim must be proven empirically; see
> [§16](#16-research-and-unsolved-challenges).

### D · Evidence Ledger *(added — provenance backbone)*

| | |
| --- | --- |
| **Responsibility** | Be the single source of truth for every item of evidence and every action taken |
| **Input** | Collected artefacts, source metadata, actions performed by all other components |
| **Processing** | Hash content (SHA-256), stamp provenance (source, licence class, retrieval time, collector), append action records, expose claim→evidence links |
| **Output** | Immutable, replayable evidence store; audit trail; scope certificate |
| **Dependencies** | Object storage + relational store; W3C PROV-style provenance model; STIX 2.1 export for threat-intel interchange |
| **Proposed implementation** | Append-only ledger; content-addressed object store for raw artefacts; PostgreSQL for structured metadata and claim links |
| **Technical challenges** | Correct provenance at ingestion time (garbage stamped in is garbage forever); redaction/retention obligations; proving non-tampering to a third party |
| **Value** | Every other engine's output becomes defensible because it can be traced. This is the layer that makes the service auditable rather than merely confident |

### E · Evidence Correlation Engine

| | |
| --- | --- |
| **Responsibility** | Connect observations across sources into entities, relationships, events, and timelines |
| **Input** | Structured and unstructured evidence from the ledger |
| **Processing** | Entity resolution and deduplication; relationship and temporal extraction; cross-domain linkage; conflict marking (same claim, different values) |
| **Output** | Evidence graph: entities, edges, events, timelines, flagged conflicts |
| **Dependencies** | Entity-resolution models; knowledge-graph store; the ledger |
| **Proposed implementation** | Hybrid retrieval (vector + keyword + graph traversal) over a property graph; deterministic dedup rules first, model-assisted resolution second, always recording the merge rationale |
| **Technical challenges** | Entity resolution errors cascade into wrong conclusions; homonyms; cross-language and transliteration variants; scale |
| **Value** | Correlation across domains (corporate registry ↔ sanctions list ↔ news timeline) is where investigations actually break in practice — and where single-source tools stop |

### F · Reality Verification Engine

| | |
| --- | --- |
| **Responsibility** | Determine what the evidence actually supports — and what it does not |
| **Input** | Evidence graph, candidate judgments, competing hypotheses |
| **Processing** | Source-reliability grading; corroboration counting; contradiction detection and adjudication; analysis of competing hypotheses (ACH); independence checking (are two sources really one source?); claim-evidence coverage check |
| **Output** | Per-claim status: *supported / partially supported / contradicted / unsupported*; confidence grade with reasons; ranked hypotheses; explicit gap list |
| **Dependencies** | Evidence Ledger; correlation output; structured analytic techniques (ICD 203-style likelihood/confidence language) |
| **Proposed implementation** | Deterministic checks (coverage, corroboration counts, source independence) plus model-assisted ACH, with every verification decision written to the ledger |
| **Technical challenges** | Verification of *provenance* (was this source authentic?) differs from verification of *content*; circular corroboration (five outlets citing one wire report); model grading of model output risks shared blind spots |
| **Value** | This is the layer the research literature identifies as missing ([arXiv:2607.03233](https://arxiv.org/abs/2607.03233)). It is also the layer that decides *when to stop collecting* |

### G · Intelligence Synthesis Engine

| | |
| --- | --- |
| **Responsibility** | Produce the finished product: a readable, decision-ready assessment |
| **Input** | Verified judgments, confidence grades, contradictions, open questions |
| **Processing** | Structure the dossier; separate information from inference from assumption; apply standardised likelihood and confidence vocabulary; attach evidence citations to every claim; run a final claim→evidence audit |
| **Output** | Intelligence dossier, evidence pack index, executive summary |
| **Dependencies** | Verification Engine; Evidence Ledger; report schema |
| **Proposed implementation** | Template-constrained generation; post-generation citation audit that fails the draft if any claim lacks a ledger reference |
| **Technical challenges** | Fluent prose that quietly overstates certainty; summaries that drop caveats; length pressure burying open questions |
| **Value** | The customer buys this artefact. Its quality — precise, calibrated, fully cited — is the product's observable contract |

### Cross-cutting: Scope Guard & Evaluation Harness

- **Scope Guard** — a policy layer every component must pass through. It enforces the
  authorised source list, licence terms, jurisdiction, data-minimisation rules, and prohibited
  actions *before* any collection request executes. It writes its decisions to the audit
  trail. It exists so that "autonomous" never means "unconstrained."
- **Evaluation Harness** — replays known investigations against the system and scores it on
  claim-evidence coverage, contradiction recall, calibration, and cost. Without this
  component, every claim about improvement is anecdote. It is also the foundation of the
  proposed open benchmark described in [§16](#16-research-and-unsolved-challenges).

---

## 07. System Architecture

### 7.1 Logical architecture

```mermaid
flowchart TB
    subgraph INTAKE["Intake & Planning"]
        MA["Mission Architect"]
        SG["Scope Guard<br/>authorisation · licence · jurisdiction"]
    end

    subgraph COLLECT["Collection"]
        CO["Adaptive Collection Orchestrator<br/>value-of-information ranking"]
        CS["Source & Access Registry<br/>connectors · licence metadata"]
    end

    subgraph SUBSTRATE["Evidence Substrate"]
        EL[("Evidence Ledger<br/>append-only · SHA-256 · provenance")]
        EG[("Evidence Graph<br/>entities · events · timelines")]
    end

    subgraph ANALYSIS["Analysis & Verification"]
        CE["Correlation Engine"]
        VE["Verification Engine<br/>ACH · corroboration · gaps"]
        SE["Synthesis Engine"]
    end

    subgraph DELIVERY["Delivery & Oversight"]
        HR["Human Review Gate"]
        DV["Dossier + Evidence Pack + Audit Trail"]
        EH["Evaluation Harness"]
    end

    MA --> SG
    SG --> CO
    CO --> CS
    CS --> EL
    EL --> CE
    CE --> EG
    EG --> VE
    VE -->|"gap → next action"| CO
    VE --> SE
    SE --> HR
    HR --> DV
    DV --> EH
    EH -.->|"scores & regression"| MA

    SG -.->|"every action logged"| EL
    CO -.-> EL
    VE -.-> EL

    style EL fill:#1a365d,stroke:#90cdf4,color:#ffffff
    style SG fill:#744210,stroke:#f6ad55,color:#ffffff
    style VE fill:#22543d,stroke:#68d391,color:#ffffff
```

*Figure 3 — conceptual logical architecture. **Blue** = the evidence substrate everything
depends on; **amber** = the constraint layer; **green** = the verification layer. Solid
arrows are data flow; dotted arrows are logging/feedback.*

### 7.2 Component mapping

| Layer | Components | Status |
| --- | --- | --- |
| Intake & planning | Mission Architect, Scope Guard | Conceptual |
| Collection | Adaptive Collection Engine, Source & Access Registry | Conceptual |
| Evidence processing | Evidence Ledger, Correlation Engine | Conceptual |
| Knowledge representation | Evidence Graph (property graph + vector index) | Conceptual |
| Analysis | Verification Engine, Synthesis Engine | Conceptual |
| AI models | Provider-agnostic model gateway (frontier models for planning/verification, smaller models for extraction) | Conceptual |
| Storage | Content-addressed object store + relational metadata + graph | Conceptual |
| Delivery | Dossier renderer (Markdown/PDF/HTML), API | Conceptual |
| Oversight | Human review gate, audit trail, scope certificate | Conceptual |
| Quality | Evaluation Harness, benchmark suite | Conceptual |
| **Everything above** | — | **Not implemented. This repository contains documentation only.** |

### 7.3 Data ingestion and security boundaries

Three data classes are kept distinct by design:

1. **Public evidence** — collected from authorised open sources; retained per policy.
2. **Licensed evidence** — retained only per licence terms; never pooled across customers.
3. **Customer-provided data** — stays inside the customer's boundary (deployed or VPC
   deployment); never used to train shared models.

Model calls are made through a gateway that can route sensitive workloads to
customer-controlled or local models in sovereign deployments. Raw collected content is
treated as *untrusted input* to models — a prompt-injection posture, not a trusted-context
posture ([trustworthy agentic AI survey, arXiv:2605.23989](https://arxiv.org/abs/2605.23989)).

---

## 08. Signature Capabilities

Distinctive capabilities, prioritised by how much they separate LUMEN from what already
exists. All are **proposed**; none is built.

| # | Capability | Why it is distinctive |
| --- | --- | --- |
| 1 | **Claim-level evidence binding** | Every sentence of the assessment links to hashed evidence in the ledger. Reports without this are essays; with it, they are defensible products |
| 2 | **Value-of-information adaptive collection** | The system returns to collection because the *evidence* demands it, with a logged rationale — not because the model felt unfinished ([DARPA is still soliciting this class of capability](https://www.darpa.mil/research/programs/amcom-di)) |
| 3 | **Contradiction-first analysis** | Contradictions between sources are surfaced and adjudicated explicitly, rather than smoothed over by a summariser |
| 4 | **Calibrated confidence with abstention** | Judgments carry likelihood and confidence grades, and the system can return "insufficient evidence" — a capability frontier models measurably lack ([AbstentionBench, arXiv:2506.09038](https://arxiv.org/abs/2506.09038)) |
| 5 | **Replayable investigations** | The full action history can be re-executed and inspected; two runs can be compared, and an auditor can reconstruct how any conclusion was reached |
| 6 | **Machine-checkable scope compliance** | The Scope Guard's log becomes a certificate that collection stayed inside the authorised boundary |
| 7 | **Commissioned delivery, not operated tooling** | The product is a finished assessment with SLA, not seats and dashboards |

---

## 09. Real-World Applications

No customers or deployments exist. These are application *classes*, each with a different
scope, source mix, and delivery profile.

| Domain | Example commissioned question | How the service differs per customer |
| --- | --- | --- |
| **Defence** | "Reconstruct the supply route and ownership network behind this procurement lead" | Sovereign deployment, classified connectors where authorised, doctrine-aligned product formats, human-command review gates |
| **Government & regulation** | "What is the evidence base on this entity's cross-border exposure?" | Jurisdiction-strict scope, formal source citation (ICD 203-style), retention schedules |
| **Enterprise & supply chain** | "Does this supplier have undisclosed sanctioned-ownership links?" | Registry/licence-heavy source mix, board-ready dossier format, continuous re-runs on change |
| **Critical infrastructure** | "Which third parties depend on this substation's operator, and where are the single points of failure?" | Mix of public records and customer-supplied asset data; customer boundary enforced |
| **Finance & insurance** | "What does the public record support about this counterparty's beneficial ownership?" | Audit-grade provenance; regulator-readable evidence packs |
| **Disaster response** | "Reconstruct what is publicly known about infrastructure status in this region, hour by hour" | Time-critical mode: lower depth, faster delivery, explicit freshness stamps |
| **Corporate investigations** | "What do filings, litigation records, and reporting show about this transaction?" | Legal-hold compatible ledger, strict retention, counsel-directed scope |

Cybersecurity investigations (breach reconstruction, third-party incident exposure) fit here
too — as one domain with its own source class, not as the product's identity.

---

## 10. Service Delivery Model

The customer purchases **investigations**, not software seats.

| Offering | What the customer receives | Typical shape |
| --- | --- | --- |
| **Investigation on demand** | One commissioned dossier + evidence pack, scoped and delivered to an agreed window | Fixed-scope engagement |
| **Continuous intelligence** | Standing watches on entities/questions; re-investigation triggered by material change; delta reports | Subscription |
| **Special investigation** | Higher-depth, human-directed engagement with counsel or security oversight | Retainer |
| **Enterprise contract** | Portfolio of investigations, integration with internal systems via API, custom source connectors | Annual agreement |
| **Government / sovereign deployment** | Deployed in the customer's environment; customer-controlled models and data; formal product formats | Procurement contract |
| **Licensed integration** | Evidence Ledger + Verification Engine exposed as API for embedding into a customer's own workflow | Platform licence |
| **Managed intelligence** | Human–AI joint team: LUMEN investigates, customer analysts review and direct | Hybrid service |

What every offering has in common: the unit of value is a **verifiable deliverable**, and
the audit trail ships with it.

---

## 11. Why LUMEN Is Different

### 11.1 Competitive landscape

Honest positioning: incumbents are strong, mature, and in many cases enormous. The table
describes *what each class does*, from public sources — not a claim of superiority.

| Player / class | What it does (public evidence) | What it is not | LUMEN's proposed distinction |
| --- | --- | --- | --- |
| **Palantir (Gotham / AIP)** | Data-fusion and ontology platforms with LLM agents over customer data; deep government integration ([gotham](https://www.palantir.com/platforms/gotham), [aip](https://www.palantir.com/platforms/aip/)) | Not a commissioned investigation service; requires customer data integration and operator skill; analyst-in-the-loop by design | LUMEN delivers an outcome without requiring the customer to build an ontology or operate agents |
| **Microsoft Security Copilot agents** | Autonomous triage and multi-step investigation agents over Microsoft telemetry; Security Analyst Agent in public preview ([Microsoft](https://learn.microsoft.com/en-us/copilot/security/whats-new-copilot-security), [announcement](https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/security-copilot-in-defender-empowering-the-soc-with-assistive-and-autonomous-ai/4503047)) | Scoped to Microsoft's security estate; SOC-centric; vendor-stated metrics (e.g. "6.5× more malicious alerts") are not independent evaluations | Multi-domain by design, source-agnostic, delivers a dossier rather than augmenting an alert queue |
| **Recorded Future** | Massive automated collection + intelligence graph + analyst research ([press release](https://www.recordedfuture.com/newsroom/press-releases/041123)) | Sells data and platform access; risk scores "require analyst validation" per published reviews; not autonomous end-to-end investigation | LUMEN consumes feeds like Recorded Future as *sources*; its output is the investigation, not the feed |
| **Google Threat Intelligence / Mandiant** | Frontline-derived threat intelligence with Gemini assistance ([Google Cloud](https://cloud.google.com/blog/topics/threat-intelligence)) | Deep but cyber-specific; research and feeds rather than commissioned general investigations | Broader domain coverage; commissioned scope; evidence-pack deliverable |
| **Deep research assistants** (OpenAI, Anthropic, GPT-Researcher) | Plan → search → cited report in minutes ([OpenAI](https://openai.com/index/introducing-deep-research/), [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system), [GPT-Researcher](https://github.com/assafelovic/gpt-researcher)) | Report generators: no chain of custody, no source-reliability grading, no contradiction adjudication, acknowledged hallucination and uncertainty-calibration limits | LUMEN's product *is* the verification layer these systems lack |
| **OSINT / link-analysis platforms** (Maltego, OpenCTI, MISP, i2) | Excellent analyst-operated tooling for graph exploration and intel management ([Maltego](https://www.maltego.com/), [OpenCTI](https://www.opencti.io/), [MISP](https://github.com/MISP/MISP)) | Tools, not investigations; the human does the correlating and the concluding | LUMEN performs the investigation and hands over the conclusion with its evidence |
| **Risk & corporate-intelligence data** (Sayari, Kharon, Babel Street) | Deep curated datasets on ownership, sanctions, multilingual risk ([Sayari](https://sayari.com/), [Kharon](https://www.kharon.com/), [Babel Street](https://www.babelstreet.com/)) | Data products requiring customer analysis; advisory reports by their analyst teams | LUMEN treats these as source classes it can be pointed at; the adaptive loop and evidence ledger are the product |
| **Defence autonomy** (Anduril Lattice, Helsing) | Sensor fusion and C2 autonomy for military operations ([Anduril](https://www.anduril.com/lattice/)) | Operational command systems, not investigative intelligence production over open/licensed records | Different layer of the stack: LUMEN produces the assessment, not the battle management picture |

### 11.2 What is established, what is proposed, what is unvalidated

- **Already available:** link analysis, entity resolution, large-scale source collection,
  cited report generation, agent orchestration frameworks, STIX-based intel sharing.
- **Partially addressed by existing research:** adaptive retrieval (agentic RAG), iterative
  deep research, structured analytic techniques in software, knowledge-graph RAG,
  provenance models (W3C PROV, C2PA).
- **Proposed as LUMEN's differentiator:** the *integration* — commissioned scope +
  VOI-ranked adaptive collection + immutable evidence ledger + verification-first design +
  calibrated abstention, delivered as a finished product.
- **Not yet validated:** everything above. No benchmark, no prototype, no customer. If the
  integration does not measurably beat a well-built deep-research baseline on
  claim-evidence coverage and contradiction recall, the thesis fails — and the evaluation
  harness exists precisely to test that.

### 11.3 What Palantir or Microsoft would say about this proposition

A fair objection: *"Platforms with real data integration, real deployments, and real
distribution will ship 'autonomous investigation' features long before a pre-prototype
project."* This is likely true, and it is the central commercial risk. The counter-position
is narrow but real: incumbents sell **platforms that customers operate**; LUMEN proposes to
sell **investigations that LUMEN operates**, with evidentiary discipline as the product.
Those are different businesses with different buyers. Whether that distinction survives
contact with the market is an open question, honestly stated in
[§16](#16-research-and-unsolved-challenges).

---

## 12. Security, Privacy and Responsible Intelligence

Responsible deployment is a design constraint, not an appendix. The service operates under
the following binding principles.

**Authorised collection only.**
Every collection action passes the Scope Guard before execution. Sources must appear on the
commission's authorised list. No covert collection, no unauthorised access, no credential
abuse, no scraping that violates a source's terms where those terms bind the customer's use.
Scope violations are prevented where possible and logged always.

**Data licensing and consent.**
Licensed sources are used strictly within licence terms; licensed evidence is never pooled
across customers. Customer-provided data stays in the customer's boundary. Personal data is
processed only where there is a lawful basis and only within the commissioned scope.

**Access control and minimisation.**
Role-based access, least privilege, per-investigation isolation. The system collects *what
the questions require* — not everything available. Retention follows the commission's
schedule and the applicable jurisdiction; deletion is a first-class, audited operation.

**Encryption and secure deployment.**
Encryption in transit and at rest; secrets isolated from model context; customer-controlled
keys available for enterprise and sovereign deployments. Sensitive workloads can be routed
to customer-controlled models ([§7.3](#73-data-ingestion-and-security-boundaries)).

**Evidence provenance and chain of custody.**
Every artefact is hashed and stamped at ingestion; the ledger is append-only; the audit
trail is exportable. This mirrors digital-forensics practice for AI-generated evidence, where
custody records must extend to inputs, model artifacts, and logs.

**Human review.**
No dossier is released without a human review gate ([§05](#05-how-it-works)). The system
recommends; a person approves. Consequential judgments — anything that could inform
enforcement, targeting, employment, credit, or public accusation — require named human
sign-off.

**Analytic standards.**
Output follows ICD 203-style discipline: source quality described, uncertainty explained,
likelihood stated separately from confidence, information distinguished from assumption
([ICD 203](https://archive.dni.gov/files/documents/ICD/ICD-203.pdf)).
Standards for US Intelligence Community products do not bind this project, but they are the
public benchmark for what a serious intelligence product looks like.

**Governance alignment.**
Design references the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework),
[ISO/IEC 42001](https://www.iso.org/standard/81230.html) for AI management systems, and
content-provenance practice ([C2PA](https://c2pa.org/)) where AI-generated artefacts are
published.

**Explicitly out of scope, by policy:**
mass surveillance of civilians; indiscriminate tracking of individuals; unrestricted
personal-data aggregation; targeting assistance; unauthorized access to any system or
network; and any investigation commissioned without a lawful basis. These are not
"future features we will consider" — they are exclusions.

---

## 13. Technical Stack

No code exists, so this is a **recommendation with reasoning**, not a description. Choices
are provisional and gated on the proof-of-concept stage.

| Layer | Recommended choice | Why | Rejected / deferred alternatives |
| --- | --- | --- | --- |
| Language | **Python 3.12+** | Dominant agent/ML ecosystem; strong async and schema tooling (Pydantic); fastest path to a credible PoC | TypeScript (weaker ML ecosystem); Rust (premature optimisation at PoC stage) |
| Orchestration | **Explicit state machine** (LangGraph-style graph or custom) over durable execution (Temporal-class engine) | Investigations are long-running and must be replayable; a durable, inspectable state machine matches the audit requirement better than free-running agent loops | Fully autonomous single-agent loops (unreproducible); heavyweight workflow suites before the loop shape is proven |
| Evidence store | **PostgreSQL + pgvector**, raw artefacts in **S3-compatible content-addressed storage** | One transactional system for ledger integrity; vector+SQL hybrid retrieval covers most needs at PoC scale | Neo4j-first (graph DB justified only when traversal workloads prove it); pure vector DB (no integrity guarantees for a ledger) |
| Knowledge graph | **Property graph via SQL edges first**, evaluate Apache AGE / Neo4j at Stage 2 | Avoid premature infra; evidence graphs start small | Starting with a graph cluster a two-person team must operate |
| Provenance model | **W3C PROV-aligned** internal schema; **STIX 2.1** export for threat-intel interchange | Interoperability without inventing a private dialect ([STIX/TAXII 2.1 are OASIS standards](https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html)) | Proprietary-only formats (lock-in, no ecosystem) |
| Model layer | **Provider-agnostic gateway** with schema-constrained outputs and per-claim verification passes | Avoids single-vendor lock-in; allows local models for sovereign deployments; smaller models for extraction, frontier models for planning/verification | Fine-tuning proprietary models early (cost, no evidence it is needed) |
| API & delivery | **FastAPI**; dossiers rendered to Markdown/PDF/HTML; REST + webhook delivery | Boring, well-understood, fast | Custom protocol work (no justification) |
| Observability | **OpenTelemetry** traces as the audit backbone | One pipeline serves both operations and the chain-of-custody requirement | Separate ad-hoc logging for audit (drifts from reality) |
| Evaluation | **pytest + custom replay harness**, LLM-as-judge calibrated against human ratings | Anthropic's public guidance: start evals immediately with small samples; judge outputs, not paths | Waiting for a large benchmark before measuring anything |
| Frontend | **Minimal dossier viewer** only | The product is the deliverable; a large UI would re-create the dashboard trap this project is defined against | Building a SOC-style console (explicit non-goal) |
| Infrastructure | Containers, infrastructure-as-code, deployable to customer VPC | Sovereign and enterprise deployments are requirements from day one of commercial work | Cloud-only SaaS (excludes government buyers) |

**Sequencing rule:** no infrastructure choice above is irreversible before Stage 2. The
PoC should run on the smallest stack that can demonstrate the loop, then harden.

---

## 14. Development Roadmap

Staged, with measurable acceptance criteria. **No dates are claimed** — only Stage 0 is
underway, and it consists of this documentation.

| Stage | Goal | Measurable acceptance criteria | Status |
| --- | --- | --- | --- |
| **0 · Research & architecture** | Establish problem definition, competitive position, architecture, evaluation plan | README + QA report reviewed; architecture reviewable by an external engineer; benchmark design drafted | **In progress** |
| **1 · Proof of concept** | One scripted investigation runs end-to-end on public sources | ≥1 dossier produced; ≥95% of claims in the draft carry a ledger reference; full action log captured; single human reviewer can trace every claim in ≤2 min each | Planned |
| **2 · Functional prototype** | Evidence ledger + correlation + first adaptive round | ≥1 documented gap → VOI-ranked follow-up → new evidence cycle; audit replay reproduces the run byte-for-byte on ledger state | Planned |
| **3 · First autonomous investigation** | The full loop without per-step scripting | All acceptance criteria of the [§15 MVP scenario](#15-first-demonstrable-product) met | Planned |
| **4 · Evidence verification** | Verification Engine at production quality | On an annotated test set: ≥90% claim-status accuracy; contradiction recall ≥80%; measured calibration curve published (even if poor) | Planned |
| **5 · Multi-source integrations** | ≥8 source connectors across ≥3 source classes | Licence enforcement tested (negative tests prove out-of-scope requests are blocked); connector failures degrade gracefully mid-run | Planned |
| **6 · Enterprise readiness** | Security review, RBAC, retention/deletion, VPC deployment | Third-party security review findings addressed; deletion audited end-to-end; SOC 2 / ISO 42001 path started (not claimed as done) | Planned |
| **7 · Production deployment** | First authorised customer engagement | Customer-accepted dossier against pre-agreed acceptance criteria; incident-free audit | Planned |
| **8 · Advanced capabilities** | Multimodal evidence, geospatial/temporal intelligence, federated collaboration between customers' deployments | Each gated on Stage 4 metrics holding at scale | Planned |

---

## 15. First Demonstrable Product

The MVP must prove the *idea* — commissioned, adaptive, verified investigation — not a UI.

### Scenario: "Operation Glasshouse" — supplier ownership assessment

A mid-size manufacturer is considering a logistics supplier. It commissions LUMEN to answer:

> *"Does this supplier have undisclosed ownership or control links to sanctioned entities,
> and how strong is the evidence?"*

**Scope (authorised):** public corporate registries, sanctions and watchlists, corporate
filings, court records, licensed news archives. Jurisdictions: EU, UK, US. Timeframe: 10
years. No private data. No covert collection.

**The run must demonstrate the complete loop:**

1. **Plan** — ≥12 investigable questions produced and customer-approved (e.g. "who are the
   ultimate beneficial owners of entity X and its subsidiaries?"; "do any directors appear
   on any sanctions list under any name variant?").
2. **Collect** — evidence gathered from ≥5 distinct source classes, every item hashed and
   provenance-stamped in the ledger.
3. **Correlate** — an evidence graph linking the supplier's corporate family, officers, and
   timeline; at least one cross-source entity merge with recorded rationale.
4. **Identify gaps** — the Verification Engine flags at least one substantive gap (e.g. a
   subsidiary registry with no public officer records).
5. **Adapt** — the Adaptive Collection Engine ranks and executes at least one follow-up
   collection action *because of that gap*, with the rationale written to the ledger.
6. **Verify** — at least one contradiction between sources detected and adjudicated;
   ≥2 competing explanations (e.g. "nominee director vs. genuine officer") tested and one
   downgraded on evidence.
7. **Calibrate** — judgments carry likelihood + confidence grades; at least one question
   answered "insufficient evidence in authorised scope" rather than guessed.
8. **Deliver** — dossier with 100% claim→evidence linkage (machine-checked; a draft with an
   uncited claim fails), plus evidence pack, audit trail, and scope certificate.
9. **Review** — a human reviewer approves; spot-check: any sampled claim traceable to its
   source in ≤2 minutes.

### Measurable demonstration scorecard

| Metric | Target | Why it matters |
| --- | --- | --- |
| Claim→evidence coverage | 100% (machine-checked) | The core product promise |
| Source classes used | ≥5 | Proves multi-source, not web-search |
| Gap→adaptive-action cycles | ≥1 documented | Proves the loop is real |
| Contradictions surfaced & adjudicated | ≥1 | Proves verification, not summarisation |
| Explicit abstentions ("insufficient evidence") | ≥1 | Proves calibration |
| Scope violations | 0 | Proves the guard works (plus negative tests) |
| Audit replay fidelity | Exact ledger-state reproduction | Proves defensibility |
| Reviewer trace time per sampled claim | ≤2 minutes | Proves usability of the evidence pack |

If the run cannot meet these criteria, the correct response is to report failure honestly —
that result itself feeds the evaluation harness.

---

## 16. Research and Unsolved Challenges

Stated without sanitisation. These are the reasons this project might fail.

**The hardest unsolved technical problem: calibrated evidence sufficiency.**
Knowing *when the evidence is enough* — when to stop collecting, when to abstain, when a
confidence grade is honest — is the core research risk. Frontier models are demonstrably
poor at this: reasoning fine-tuning degrades abstention performance by ~24% on average
across 20 datasets ([AbstentionBench, NeurIPS 2025, arXiv:2506.09038](https://arxiv.org/abs/2506.09038)),
and LLM self-reported uncertainty is known to be overconfident. The entire Adaptive
Collection Engine is a bet that structured VOI scoring plus deterministic coverage checks
can compensate. That bet is testable, but it is not proven.

**Other technical risks:**

- **Hallucination under long-horizon tool use.** The OSINT literature has measured
  end-to-end hallucination in exactly one system ([arXiv:2607.03233](https://arxiv.org/abs/2607.03233));
  we have no reliable base rate for what an investigation loop like this would produce.
- **Adversarial sources.** OSINT environments are hostile: poisoned documents, fabricated
  corroboration, and generated "reporting" designed to mislead. Published evaluations run
  almost exclusively under benign conditions; LUMEN would operate in non-benign ones.
- **Entity-resolution errors cascade.** A wrong merge is not a cosmetic bug — it becomes a
  wrong judgment, cited confidently, with full provenance.
- **Circular corroboration.** Ten articles citing one wire story are one source. Detecting
  true independence across sources is genuinely hard and mostly unsolved in production systems.
- **Cost.** Multi-agent research runs at ~15× chat token cost (Anthropic's published
  figure). Deep investigations are long. Unit economics must be modelled before commercial
  claims are made.
- **Evaluation vacuum.** No standardised, community-adopted benchmark exists for comparing
  OSINT/AI investigation systems (again, [arXiv:2607.03233](https://arxiv.org/abs/2607.03233)).
  Building one is an opportunity *and* an unbounded research project.

**Non-technical risks:**

- **Source availability and licensing.** The best evidence often sits behind licences that
  are expensive, restrictive, or unavailable in some jurisdictions.
- **Legal constraints.** Data-protection regimes (GDPR and successors), sector rules, and
  cross-border transfer restrictions bound what any such service may do — legitimately.
- **Procurement.** Defence and government sales cycles are long and require security
  clearances, accreditations, and reference customers that do not yet exist.
- **Competition.** Incumbents ([§11](#11-why-lumen-is-different)) have data, distribution,
  and engineering scale. LUMEN's window, if any, is narrow.
- **Security of the system itself.** An agent that fetches external content and reasons over
  it is an attack surface: prompt injection through collected material, connector abuse,
  and ledger tampering all require defensive engineering from the start.

**What must not be claimed:** that adaptive collection is novel in the abstract; that any
capability in this README works; that verification rates are known; or that the service can
operate without human review. None of those statements would survive scrutiny today.

---

## 17. Business and Long-Term Vision

**How value compounds (if the technology works):**

1. **The evidence ledger becomes proprietary infrastructure.** Every completed
   investigation enriches source-reliability priors, entity-resolution patterns, and
   connector behaviour — accumulated operational data, not just model weights.
2. **Verification is the defensible layer.** Models are commodity; a *calibrated, audited
   verification pipeline* with measured performance is not trivially replicable, because it
   requires the evaluation harness and the failure history behind it.
3. **Standards position.** Producing STIX-native, provenance-correct, doctrine-formatted
   products makes LUMEN embeddable in existing defence and intelligence workflows rather
   than competing with them.
4. **Recurring revenue by design.** Continuous watches and re-investigations are naturally
   subscription-shaped; one-off dossiers are the entry product, not the endpoint.
5. **Licensing the layer, not just the service.** The Ledger + Verification Engine as an API
   is the form factor in which a larger platform would most plausibly integrate or acquire
   the technology.

**Deliberate non-goals for the foreseeable future:** building foundation models, operating
sensor networks, offering a SOC platform, or competing on source-data scale against
recorded-intelligence companies with petabyte collections.

**Honest constraints:** no revenue, no customers, no funding assumption, and no valuation
claim of any kind belongs to this project at its current stage. The business case is a
hypothesis contingent on passing Stage 4 of the roadmap.

---

## 18. Getting Started

**There is no software to install.** This repository contains documentation only. Stating
anything else would be false.

| | |
| --- | --- |
| **What works today** | This README, the QA report (`README_QA_REPORT.md`), and the referenced public research |
| **What is under development** | Nothing in this repository — no code has been written |
| **What is planned** | Everything in [§14](#14-development-roadmap), beginning with the Stage 1 proof of concept |
| **What is purely conceptual** | All engines, the service model, and all performance claims |

**Planned repository layout** *(not yet created — shown so contributors know where things
will go):*

```text
Lumen/
├── README.md                  # this document
├── README_QA_REPORT.md        # independent assessment of this proposal
├── docs/
│   └── assets/                # banner and mark (SVG, created)
├── src/                       # Stage 1+ : engines, ledger, connectors   (planned)
├── benchmarks/                # evaluation harness and test investigations (planned)
└── examples/                  # sample commissions and dossier templates   (planned)
```

If you want to follow the project, watch the repository. If you want to help build it, see
[§19](#19-contribution-and-future-development).

---

## 19. Contribution and Future Development

The project is pre-implementation, so contribution right now means *rigour*, not pull
requests against code that does not exist.

**Useful contributions at this stage:**

- **Research review** — challenge the claims in [§16](#16-research-and-unsolved-challenges);
  submit corrections with citations to `README.md`.
- **Benchmark design** — help specify test investigations with ground truth: what questions,
  what sources, what a correct dossier looks like, how to score it.
- **Domain packs** — propose scoped investigation templates for a domain you know
  (finance, procurement, disaster response), including lawful source lists.
- **Connector feasibility reviews** — assess licence terms and API stability of candidate
  sources; document what may and may not be collected.
- **Verification methods** — propose and critique approaches to source-independence
  detection, contradiction adjudication, and calibration measurement.

**When code exists (Stage 1+):** conventional contributions — connectors with tests,
replayable benchmark cases, dossier template improvements — will be welcomed with a
contributor guide and review requirements appropriate to a project whose whole thesis is
auditability.

Every substantive contribution must carry its sources. Claims without citations will be
politefully declined; that rule is the project in miniature.

---

## 20. References and Further Research

All links were reachable when checked during preparation of this document; several
government and standards-body sites (ODNI, ISO) block automated clients but resolve
normally in a browser.

### Surveys & research

1. Palmieri et al., *Agentic and Generative AI for Open-Source Intelligence and Cyber
   Investigations: Taxonomy, Evaluation, Challenges, and Future Directions* (2026) —
   [arXiv:2607.03233](https://arxiv.org/abs/2607.03233)
2. Singh et al., *Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG* —
   [arXiv:2501.09136](https://arxiv.org/abs/2501.09136)
3. Kirichenko et al., *AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions*,
   NeurIPS 2025 — [arXiv:2506.09038](https://arxiv.org/abs/2506.09038) ·
   [code](https://github.com/facebookresearch/AbstentionBench)
4. *Trustworthy agentic AI: safety, robustness, privacy, and system security* —
   [arXiv:2605.23989](https://arxiv.org/abs/2605.23989)
5. *DEER: A Benchmark for Evaluating Deep Research Agents on Expert Report Generation* —
   [arXiv:2512.17776](https://arxiv.org/abs/2512.17776)
6. Yao et al., *STORM: Assisting in Writing Wikipedia-like Articles* —
   [arXiv:2402.14207](https://arxiv.org/abs/2402.14207)
7. Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models* —
   [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
8. Mialon et al., *GAIA: a benchmark for General AI Assistants* —
   [arXiv:2311.12983](https://arxiv.org/abs/2311.12983)

### Engineering accounts from labs

9. Anthropic, *How we built our multi-agent research system* (2025) —
   [engineering blog](https://www.anthropic.com/engineering/multi-agent-research-system)
10. OpenAI, *Introducing deep research* —
    [openai.com](https://openai.com/index/introducing-deep-research/)
11. GPT-Researcher (open source) — [github.com/assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher)

### Doctrine & analytic standards

12. ODNI, *ICD 203: Analytic Standards* (PDF) —
    [archive.dni.gov](https://archive.dni.gov/files/documents/ICD/ICD-203.pdf)
13. Fugelsang et al., *The "analysis of competing hypotheses" in intelligence analysis*
    (empirical evaluation, mixed results) —
    [University of Strathclyde](https://pureportal.strath.ac.uk/en/publications/the-analysis-of-competing-hypotheses-in-intelligence-analysis)
14. Heuer, *Psychology of Intelligence Analysis* (CIA Center for the Study of Intelligence,
    classic treatment of ACH and cognitive bias)

### Standards & governance

15. OASIS, *STIX Version 2.1* / *TAXII Version 2.1* (OASIS Standards, 2021) —
    [STIX](https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html) ·
    [TAXII](https://docs.oasis-open.org/cti/taxii/v2.1/os/taxii-v2.1-os.html)
16. NIST, *AI Risk Management Framework* — [nist.gov](https://www.nist.gov/itl/ai-risk-management-framework)
17. ISO/IEC 42001, *AI management systems* — [iso.org](https://www.iso.org/standard/81230.html)
18. C2PA, content provenance standard — [c2pa.org](https://c2pa.org/) ·
    [Specification 2.2](https://www.c2pa.org/specifications/specifications/2.2/specs/C2PA_Specification.html)
19. EU AI Act, Article 50 (transparency obligations) —
    [artificialintelligenceact.eu](https://artificialintelligenceact.eu/article/50/)

### Government programmes validating the problem space

20. DARPA, *AMCOM-DI: Autonomous Metacognitive Collection Orchestration for Multi-Domain
    Intelligence* (SBIR topic, 2026) — [darpa.mil](https://www.darpa.mil/research/programs/amcom-di)
21. IARPA, *COSMIC* (agentic analytic systems over commercial geospatial data) —
    [iarpa.gov](https://www.iarpa.gov/research-programs/cosmic)

### Competitors and adjacent systems (all cited inline above)

22. [Palantir Gotham](https://www.palantir.com/platforms/gotham) ·
    [Palantir AIP](https://www.palantir.com/platforms/aip/) ·
    [Microsoft Security Copilot what's new](https://learn.microsoft.com/en-us/copilot/security/whats-new-copilot-security) ·
    [Microsoft Security Copilot agents announcement](https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/security-copilot-in-defender-empowering-the-soc-with-assistive-and-autonomous-ai/4503047)
23. [Recorded Future AI press release](https://www.recordedfuture.com/newsroom/press-releases/041123) ·
    [Google Threat Intelligence blog](https://cloud.google.com/blog/topics/threat-intelligence)
24. [Maltego](https://www.maltego.com/) · [OpenCTI](https://www.opencti.io/) ·
    [MISP](https://github.com/MISP/MISP) · [i2 Analyst's Notebook](https://i2group.com/solutions/i2-analysts-notebook)
25. [Sayari](https://sayari.com) · [Kharon](https://www.kharon.com) ·
    [Babel Street](https://www.babelstreet.com/) · [Primer](https://www.primer.ai)
26. [Anduril Lattice](https://www.anduril.com/lattice/) · [Relativity on investigations
    vs e-discovery](https://www.relativity.com/blog/why-separating-investigations-tech-from-e-discovery-is-no-longer-sustainable/)

---

## 21. FAQ

**What is LUMEN?**
A proposed autonomous intelligence service. You commission an investigation — a question,
objective, timeframe, and authorised scope — and receive a written assessment whose every
claim is traceable to hashed, provenance-stamped evidence, together with the complete
evidence pack and audit trail. See [§01](#01-project-identity).

**Is it a cybersecurity tool?**
Cybersecurity is one domain it can serve (breach reconstruction, third-party incident
exposure), but LUMEN is not a SIEM, SOC platform, scanner, EDR, or security copilot. It
works over public and licensed records across corporate, financial, defence, and
infrastructure questions alike ([§09](#09-real-world-applications)).

**Is it an autonomous intelligence service?**
That is the intent: plan, collect, correlate, verify, adapt, deliver — with a human
approval gate before release. "Autonomous" here means the customer does not operate the
tools; it does not mean unconstrained. Every action passes a scope guard
([§12](#12-security-privacy-and-responsible-intelligence)).

**Does it use AI agents?**
Yes — planning, collection, and verification are agent-based, using the orchestrator/worker
patterns described publicly by labs such as Anthropic. The difference from a generic agent
harness is the surrounding discipline: an evidence ledger, licence enforcement, verification
before synthesis, and an evaluation harness ([§06](#06-core-intelligence-engines)).

**Does it access private information?**
Only information the commission authorises: public sources, licensed feeds the customer
holds rights to, and data the customer explicitly provides. No covert collection, no
unauthorised access, no mass personal-data aggregation — excluded by policy
([§12](#12-security-privacy-and-responsible-intelligence)).

**Can organisations deploy it privately?**
That is a planned offering: sovereign and VPC deployments with customer-controlled models
and data ([§10](#10-service-delivery-model)). Nothing is deployable today because nothing
is implemented.

**What makes it different from existing products?**
Three claimed distinctions: (1) the deliverable is a verified investigation, not software
to operate; (2) an immutable evidence ledger with claim-level provenance underpins every
output; (3) adaptive collection is driven by explicit value-of-information ranking with
logged rationale and stopping criteria ([§11](#11-why-lumen-is-different)). All three are
proposed and unvalidated.

**Is the project currently operational?**
No. The repository contains this documentation and a QA report. There is no code, no
prototype, no benchmark result, and no customer. Status badges and
[§18](#18-getting-started) reflect this honestly.

**What are its limitations?**
The hardest unsolved problem is calibrated evidence sufficiency — knowing when to stop and
when to abstain ([§16](#16-research-and-unsolved-challenges)). Beyond that: unknown
hallucination rates in long-horizon investigation loops, adversarial sources, entity
resolution error cascades, source licensing limits, high inference cost, and severe
procurement barriers in the defence and government markets. Anyone claiming those risks are
resolved today is selling something.

---

## 22. Explain It Like I'm Five

Imagine your bike goes missing from outside your school.

You could ask one person. *"Did you see my bike?"* One person looked the other way. Another
was inside. A third person says they saw it — but they saw *two* bikes, and they might mean
a different one. Now you don't know who to believe, and you're no closer.

Or you could do it properly:

- **First, you make a plan.** Who should I ask? What would each person know? What am I
  actually trying to find out?
- **Then you go and look** — at the bike rack, at the gate, at the lost-property box — but
  *only* where you're allowed to look. You don't sneak into the teachers' office.
- **You write everything down.** Where you looked, what you found, and exactly where each
  clue came from — so you can show your work later.
- **You notice when clues disagree.** One person says the bike went left, the camera says
  it went right. That's not something to gloss over — that's exactly when you need to dig
  more.
- **You notice what's missing.** Nobody checked the camera behind the gym. So you go back
  and check, instead of pretending you already know.
- **Then you say what you actually know:** *"Here's what most likely happened. Here's the
  proof for each piece. Here's where I'm not sure. And here's the one thing nobody has been
  able to explain yet."*

LUMEN is that, but as a whole team that never gets tired, never skips a step, and never
says "probably" without showing you why.

You tell it the question and where it's allowed to look. It does the digging, keeps the
notes, checks itself, and comes back with the answer **and** the evidence — so you don't
have to take its word for anything.

---

<div align="center">

<img src="docs/assets/lumen-mark.svg" alt="LUMEN mark" width="96">

**LUMEN — You ask the question. We investigate reality.**

Research & design phase · Documentation only · No operational system exists yet

[Repository](https://github.com/Root-Amritesh/Lumen) · [QA Report](README_QA_REPORT.md)

</div>
