# PROJECT-detail.md — Language Learning via Spaced Repetition & Context (Skill #163)

## Executive Summary
Builds language-learning plans using spaced repetition and contextual, trend-aware lessons aligned to CEFR. This skill is a full Claude harness in the **career-education** cluster. It runs a research-first, framework-grounded workflow that scores the subject against named world-renowned methodologies and returns a prioritized improvement roadmap, while continuously updating its knowledge base.

## Problem Statement
Language learners forget vocabulary and stall because study lacks spaced repetition and real-world context. This skill builds CEFR-aligned plans with optimized SRS scheduling and timely, contextual lessons, then scores retention design.

## Target Users & Use Cases
Practitioners, reviewers, and decision-makers who need an expert-grade, evidence-based assessment in this domain. Trigger examples:
1. **Plan** — User: "Help me reach B2 Spanish in 6 months" -> Skill builds CEFR plan + SRS schedule, scores design.
2. **Vocab** — User: "Schedule my 500 new words" -> Skill sets SRS intervals, scores load balance.
3. **Context** — User: "Make today's lesson about current events" -> Skill builds i+1 contextual lesson, scores relevance.
4. **Speaking** — User: "Improve my conversation skills" -> Skill adds task-based speaking, scores coverage.
5. **Degraded mode** — User: "Plan offline" -> Falls back to brain methods, flags trend-topic data stale.

## Harness Architecture
```
/language-learning-spaced-repetition (main.md)
   ├── sub-intake .................... Intake & Context Gathering
   ├── sub-framework-selector ........ Evaluation Framework Selector
   ├── sub-scoring-engine ............ Scoring Engine
   ├── sub-improvement-roadmap ....... Improvement Roadmap
   ├── [research] WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN
   ├── [challenge] devil's-advocate assumption review
   └── synthesize ................... professional deliverable + quality gates
```

## Full Sub-Skill Catalog
### sub-intake — Intake & Context Gathering
- **Purpose:** Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-framework-selector — Evaluation Framework Selector
- **Purpose:** Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-scoring-engine — Scoring Engine
- **Purpose:** Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-improvement-roadmap — Improvement Roadmap
- **Purpose:** Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.

## Evaluation Frameworks (World-Renowned, Citable)
| Framework / Standard | Role in this skill |
|---|---|
| Spaced repetition (Ebbinghaus / SM-2) | Optimal review interval scheduling. |
| Krashen comprehensible input (i+1) | Input just beyond current level. |
| CEFR levels (A1–C2) | Standardized proficiency targeting. |
| Active recall & retrieval practice | Testing-effect learning design. |
| Task-based language teaching | Context-rich communicative tasks. |

## Scoring Model
| Dimension | Weight | What is assessed |
|---|---|---|
| SRS scheduling quality | 25% | interval design, review load balance |
| Comprehensible input level | 20% | i+1 calibration to CEFR |
| Contextual relevance & trend | 20% | current, useful, non-boring topics |
| Skill coverage (4 skills) | 20% | reading/writing/listening/speaking balance |
| Retention & recall design | 15% | active recall integrated |
Each dimension is scored 0-100 with cited evidence; the weighted total yields an overall grade (A: 90+, B: 75-89, C: 60-74, D: <60).

## Skill File Format Specification
- Frontmatter: `name`, `description`.
- Required sections: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request; if inputs are insufficient, `sub-intake` asks targeted questions.

3. `sub-framework-selector` picks framework(s) and justifies the choice.
4. Research stage gathers highest-tier evidence (see evidence hierarchy); degrade gracefully to SECOND-KNOWLEDGE-BRAIN if offline.
5. `sub-scoring-engine` scores each dimension with citations.
6. Challenge stage stress-tests conclusions.

8. `sub-improvement-roadmap` produces ranked actions.
9. Synthesize deliverable; run Quality Gates; present.

**Error handling:** missing inputs -> ask; conflicting evidence -> present both and grade certainty; tool failure -> fallback + explicit limitation notice.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: https://www.coe.int/en/web/common-european-framework-reference-languages, https://www.cambridge.org/elt, https://www.duolingo.com/research, https://pubmed.ncbi.nlm.nih.gov
- ArXiv categories: cs.CL
- Crawl queries: spaced repetition SM-2 research; comprehensible input Krashen evidence; CEFR language learning; vocabulary retention active recall
- Append format: dated entries with Title, Authors, Year, Venue, DOI/URL, key finding, relevance.

## Supporting Tools Spec
`tools/knowledge_updater.py`: inputs = source list + queries; outputs = appended SECOND-KNOWLEDGE-BRAIN entries; schedule = weekly cron; dedup by URL/DOI hash.

## Quality Gates (must all pass before final output)
- Every score cites at least one source or the chosen framework.
- Challenge stage completed; key assumptions tested.
- Roadmap items are prioritized by effort and impact and traceable to findings.
- Limitations and evidence certainty are stated explicitly.

## Test Scenarios
1. **Plan** — User: "Help me reach B2 Spanish in 6 months" -> Skill builds CEFR plan + SRS schedule, scores design.
2. **Vocab** — User: "Schedule my 500 new words" -> Skill sets SRS intervals, scores load balance.
3. **Context** — User: "Make today's lesson about current events" -> Skill builds i+1 contextual lesson, scores relevance.
4. **Speaking** — User: "Improve my conversation skills" -> Skill adds task-based speaking, scores coverage.
5. **Degraded mode** — User: "Plan offline" -> Falls back to brain methods, flags trend-topic data stale.

## Key Design Decisions
1. Framework-grounded scoring (no ad-hoc criteria).
2. Research-first with graceful degradation to the local knowledge brain.
3. Mandatory challenge stage to counter confirmation bias.
4. standard quality gates enforced before delivery.
5. Self-improving knowledge base via weekly crawl.
