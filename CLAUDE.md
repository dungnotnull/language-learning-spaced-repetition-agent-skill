# CLAUDE.md — Language Learning via Spaced Repetition & Context (Skill #163)

**Slug:** `language-learning-spaced-repetition`  •  **Cluster:** `career-education`  •  **Source idea:** 163  •  **Phase:** Built (v1)

## Tagline
Builds language-learning plans using spaced repetition and contextual, trend-aware lessons aligned to CEFR.

## Problem This Skill Solves
Language learners forget vocabulary and stall because study lacks spaced repetition and real-world context. This skill builds CEFR-aligned plans with optimized SRS scheduling and timely, contextual lessons, then scores retention design.

## Harness Flow Summary
1. **Intake** (`sub-intake`) — gather structured inputs, scope, goals.

2. **Framework selection** (`sub-framework-selector`) — choose named world-renowned framework(s).
3. **Research** (WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN) — gather highest-tier evidence.
4. **Scoring** (`sub-scoring-engine`) — multi-dimensional weighted scores with citations.
5. **Challenge** — devil's-advocate review of assumptions and weak evidence.

**Roadmap** (`sub-improvement-roadmap`) — prioritized effort/impact recommendations.
**Synthesize** — assemble the professional deliverable; pass Quality Gates.

## Gates
- No mandatory safety/compliance gate for this cluster, but the standard Quality Gates below still apply.

## Sub-skills
- `skills/sub-intake.md` — Intake & Context Gathering: Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- `skills/sub-framework-selector.md` — Evaluation Framework Selector: Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- `skills/sub-scoring-engine.md` — Scoring Engine: Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- `skills/sub-improvement-roadmap.md` — Improvement Roadmap: Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence and standards updates
- `Read`, `Write` — load knowledge base, emit deliverables
- `Bash` — run `tools/knowledge_updater.py`
- Skill tool — invoke sub-skills in sequence

## Knowledge Sources
- ArXiv: cs.CL
- Authoritative domain sources:
  - https://www.coe.int/en/web/common-european-framework-reference-languages
  - https://www.cambridge.org/elt
  - https://www.duolingo.com/research
  - https://pubmed.ncbi.nlm.nih.gov
- Crawl queries: spaced repetition SM-2 research; comprehensible input Krashen evidence; CEFR language learning; vocabulary retention active recall

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (weekly cron recommended).

## Active Development Tasks
- [x] Scaffold full deliverable set
- [x] Define 4 sub-skills with production-grade implementation
- [x] Populate SECOND-KNOWLEDGE-BRAIN with foundational research
- [x] Implement executable test scenarios
- [x] Complete cross-skill integration for career-education cluster
- [ ] First live crawl (pending production deployment)
- [ ] Add regression cases from real user runs

## Cluster Integration (Phase 5)
This skill is part of the `career-education` cluster. Sub-skills are designed for reuse by sibling skills:

### Reusable Sub-Skills
- `sub-intake.md` — Can be adapted for any learning/education case requiring structured input gathering
- `sub-framework-selector.md` — Framework selection logic applicable to any evidence-based domain
- `sub-scoring-engine.md` — Multi-dimensional scoring rubric pattern reusable across assessment skills
- `sub-improvement-roadmap.md` — Effort/impact prioritization framework generalizable to improvement cases

### Cluster-Level Resources
- Shared knowledge base: SECOND-KNOWLEDGE-BRAIN.md (domain-specific but pattern is reusable)
- Shared test framework: tests/test-scenarios.md (5-scenario pattern applicable to other skills)
- Shared quality gates: Evidence citation, challenge stage, roadmap traceability, limitations statement

### Cross-Skill References
For sibling skills in the career-education cluster that need:
- **Structured intake**: Adapt `sub-intake.md` question templates and validation logic
- **Framework-based assessment**: Use `sub-framework-selector.md` selection pattern and justification templates
- **Multi-dimensional scoring**: Adapt `sub-scoring-engine.md` rubric structure and calculation logic
- **Prioritized recommendations**: Use `sub-improvement-roadmap.md` effort/impact matrix and traceability format

## Related Root Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap (all phases complete)
- `SECOND-KNOWLEDGE-BRAIN.md` — self-improving knowledge base (populated with research)
- `tests/test-scenarios.md` — executable test cases with validation criteria
