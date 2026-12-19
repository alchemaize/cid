# CID: Continuous Intent Delivery

**The development methodology for the AI-native era.**

CID is a software development framework built for the assumption that AI does the implementation, humans do the intent and the verification, and the team's job is to scale that pipeline without breaking it. Alchemaize's founders developed it independently; it works alongside AWS's AI-Driven Development Lifecycle (AI-DLC), adding the written intent, verification and weekly cadence that keep AI-built work tied to what was asked.

## The Problem

Every framework your team uses (Scrum, SAFe, Kanban) was designed to coordinate human coding throughput. AI removed that bottleneck. The new bottleneck is **intent clarity** and **verification rigor**. CID optimizes for the new bottleneck.

## The CID Pipeline

```
INTENT → CONTEXT → GENERATION → VERIFICATION → OBSERVATION
  ▲                                                    │
  └────────────── feedback edges ──────────────────────┘
```

- **Intent**: Write a Verifiable Outcome Slice (VOS): WHY, WHAT (Gherkin), CONTEXT, OUTCOME
- **Context**: Curate 5-15 files the AI needs (not the whole codebase)
- **Generation**: AI executes the task plan with TDD (test first, then code)
- **Verification**: Acceptance contract runs. All scenarios pass or it doesn't ship.
- **Observation**: Measure the outcome hypothesis in production

The pipeline runs forward. The feedback edges run backward: a verification failure can refine the context, an observation can author a new intent, a generation result can prompt a revision to the intent itself. The forward path is the pipeline; the reverse edges are what keep it learning.

## Three Roles

| Role | Job | Usually played by |
|------|-----|----------|
| **Intent Engineer** | Writes the WHY and WHAT. Curates context. | A product owner, business analyst or product manager |
| **AI Orchestrator** | Operates AI agents. Catches drift. Makes architectural calls. | A senior engineer or tech lead |
| **Verification Owner** | Designs acceptance contracts. Makes speed safe. | A QA lead or test architect, working upstream of generation |

Roles are functions, not headcount. A pod runs at 1-3 FTE.

## Quick Start

### 1. Install the workflow rules

**Kiro:**
```bash
cp -R cid/cid-rules/ <your-project>/.kiro/steering/cid-rules/
cp -R cid/cid-rule-details/ <your-project>/.kiro/cid-rule-details/
```

**Claude Code:**
```bash
cat cid/cid-rules/core-workflow.md >> <your-project>/CLAUDE.md
cp -R cid/cid-rule-details/ <your-project>/.cid-rule-details/
```

**Cursor:**
```bash
mkdir -p <your-project>/.cursor/rules
cp cid/cid-rules/core-workflow.md <your-project>/.cursor/rules/cid-workflow.mdc
cp -R cid/cid-rule-details/ <your-project>/.cid-rule-details/
```

### 2. Create the VOS directory

```bash
mkdir -p <your-project>/.vos/{todo,in-progress,shipped}
```

### 3. Write your first VOS

See `cid/vos-specification.md` for the format and `cid/vos-example.md` for a complete example.

### 4. Start building

Tell your AI agent: *"Using CID, build VOS #1 from .vos/todo/"*

This repository's own `.vos/` folder uses the longer stage layout from Alchemaize's internal tooling (`1-drafted` through `6-shipped`). It's the same lifecycle with each stage split out: drafted and contracted VOSs live in `todo/`, queued, generating and verifying ones in `in-progress/`, and finished ones in `shipped/`.

## Repository Structure

```
├── ELCID_Framework.md                  # Enterprise governance framework
├── CID_ELCID_Complete_Methodology.md   # Full methodology reference
├── cid/
│   ├── README.md                       # CID quick start
│   ├── vos-specification.md            # VOS document format
│   ├── vos-example.md                  # Complete example VOS
│   ├── development-workflow.md         # TDD protocols
│   ├── cid-rules/
│   │   └── core-workflow.md            # Agent-consumable rules (install this)
│   └── cid-rule-details/               # Detailed phase rules
│       ├── common/                     # Process overview, session continuity
│       ├── inception/                  # Workspace detection, requirements
│       └── construction/               # Code generation protocols
├── extensions/
│   └── compliance/                     # Regulatory rule packs (Ch 11)
│       ├── README.md                   # Extension format and usage
│       ├── hipaa/                      # 7 rules, 45 CFR Part 164
│       ├── fedramp/                    # 8 rules, NIST 800-53 baseline
│       └── financial-services/         # 7 rules, SOX/PCI/segregation
├── ERRATA.md                           # Book corrections and revisions
└── LICENSE
```

## Works With Any AI Tool

CID is vendor-agnostic. It works with Kiro, Claude Code, Cursor, Amazon Q Developer, GitHub Copilot, Cline, or any agent that supports project-level rules.

## The Results

Three founders in three states, about 2 FTE between them, shipped 35 production apps with CID between January 18 and April 20, 2026. Two were shut down inside that window and we count them anyway. The book, *Continuous Intent Delivery*, publishes how we counted. [Read the book →](https://www.amazon.com/Continuous-Intent-Delivery-Software-Writes/dp/B0GZBPMM9S)

## ELCID: Enterprise Governance

ELCID scales CID across multiple teams. It runs alongside your existing portfolio governance and gives it a path to evolve:
- Portfolio of Intents (works next to project roadmaps, and can take them over as streams prove out)
- Intent stream funding (an alternative to per-project budgets that a finance team can pilot on one stream first)
- Four metrics: cycle time, verification rate, outcome delta, cost per intent
- Three enterprise roles: Intent Portfolio Lead, Stream Architect, Verification Officer
- One ceremony: Monthly Intent Review (90 minutes)

See `ELCID_Framework.md` for the full enterprise framework.

## Compliance Extensions

The compliance rule packs are in `extensions/compliance/`, open under Apache 2.0 like the rest of the repo. They're aligned to HIPAA, PCI DSS and FedRAMP (NIST 800-53) control families. The rule documents are the substance of Chapter 11's argument: numbered rules, mapped to specific regulatory citations, with verification criteria written precisely enough for an automated checker to run. They run in the verification step and produce evidence your assessor reviews. They don't certify a system, and they don't replace an assessment.

The runner that loads these rules into a live stream and checks them at generation time ships with [Catalyst](https://alchemaize.ai/catalyst) (commercial). The rule documents are designed so a team can roll its own runner from them; the format is plain Markdown with a stable structure.

A fourth extension (banking: GLBA, NYDFS, FFIEC, BSA/AML) ships only with Catalyst at this time.

## Catalyst

[Catalyst](https://alchemaize.ai/catalyst) is Alchemaize's commercial offering for CID/ELCID adoption: workshops, the rule runner, the quality evaluator, the banking extension, and expert coaching. CID is open. Catalyst makes adoption faster.

## License

Apache License 2.0. See `LICENSE` for the full text and `NOTICE` for attribution requirements. The methodology, templates, examples, and rule documents in this repo are open. The runner, quality evaluator, and banking extension ship with [Catalyst](https://alchemaize.ai/catalyst) and are not covered by this license.

---

*Built by [Alchemaize](https://alchemaize.ai)*
