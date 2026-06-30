# Language Learning via Spaced Repetition and Context

[![Skill Status: Production Ready](https://img.shields.io/badge/status-production%20ready-success)](https://github.com/dungnotnull/language-learning-spaced-repetition-agent-skill)
[![Phase: 100% Complete](https://img.shields.io/badge/phase-100%25%20complete-brightgreen)](https://github.com/dungnotnull/language-learning-spaced-repetition-agent-skill)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Cluster: Career Education](https://img.shields.io/badge/cluster-career--education-orange)](https://github.com/dungnotnull/language-learning-spaced-repetition-agent-skill)

> A production-grade AI agent skill that builds CEFR-aligned language learning plans using spaced repetition, comprehensible input, and contextual lessons. Research-first, framework-grounded, and continuously improving.

---

## Overview

Language learners forget vocabulary and stall because study lacks spaced repetition and real-world context. This skill builds comprehensive learning plans that:

- Optimize retention through scientifically-based spaced repetition scheduling
- Ensure appropriate difficulty using Krashen's comprehensible input (i+1) principle
- Align with CEFR proficiency standards (A1-C2)
- Integrate active recall for maximum memory consolidation
- Provide contextual, trend-aware lessons for real-world relevance

## What This Skill Does

This agent skill transforms language learning goals into actionable, evidence-based plans. For any learning request, it:

1. **Gathers Requirements** - Structured intake of goals, timeline, capacity, and constraints
2. **Selects Frameworks** - Chooses world-renowned methodologies justified for your case
3. **Researches** - Gathers current evidence from authoritative sources
4. **Scores Design** - Evaluates plan quality across 5 research-grounded dimensions
5. **Challenges Assumptions** - Devil's advocate review to counter confirmation bias
6. **Prioritizes Improvements** - Generates ranked, actionable recommendations
7. **Synthesizes** - Delivers professional report with quality gate enforcement

## Use Cases

| Use Case | Example | Output |
|----------|---------|--------|
| **Complete Plan** | "Help me reach B2 Spanish in 6 months" | CEFR-aligned plan with SRS schedule, scored design |
| **Vocab Scheduling** | "Schedule my 500 new words" | Optimized SRS intervals with load balancing |
| **Context Lessons** | "Make today's lesson about current events" | i+1 calibrated lesson with relevance scoring |
| **Speaking Skills** | "Improve my conversation skills" | Task-based speaking plan with coverage scoring |
| **Offline Mode** | "Plan offline" | Framework-based analysis with explicit limitations |

## Features

### Research-First Approach
- Grounded in world-renowned frameworks: CEFR, Ebbinghaus/SM-2, Krashen i+1, Testing Effect, TBLT
- Evidence citations from peer-reviewed research and authoritative sources
- Graceful degradation to knowledge base when offline

### Multi-Dimensional Scoring
| Dimension | Weight | What It Assesses |
|-----------|--------|------------------|
| SRS Scheduling Quality | 25% | Interval design, review load balance |
| Comprehensible Input Level | 20% | i+1 calibration to CEFR |
| Contextual Relevance & Trend | 20% | Currency, usefulness, engagement |
| Skill Coverage (4 Skills) | 20% | Reading/writing/listening/speaking balance |
| Retention & Recall Design | 15% | Active recall integration |

### Quality Assurance
- 4 mandatory quality gates enforce standards
- Challenge stage tests assumptions and disconfirming evidence
- Every recommendation traces to scored findings
- Limitations and certainty explicitly stated

### Self-Improving Knowledge Base
- Automated knowledge pipeline with crawl4ai integration
- Weekly updates from ArXiv, PubMed, and authoritative sources
- Deduplication and relevance scoring
- Evidence hierarchy prioritization

## Project Structure

```
language-learning-spaced-repetition/
├── README.md                                      # This file
├── CLAUDE.md                                      # Project instructions and cluster integration
├── PROJECT-detail.md                              # Full technical specification
├── PROJECT-DEVELOPMENT-PHASE-TRACKING.md          # Phase completion status
├── SECOND-KNOWLEDGE-BRAIN.md                      # Self-improving knowledge base
├── skills/
│   ├── main.md                                    # Main harness with 7-stage workflow
│   ├── sub-intake.md                              # Intake & Context Gathering
│   ├── sub-framework-selector.md                  # Evaluation Framework Selector
│   ├── sub-scoring-engine.md                      # Multi-dimensional Scoring Engine
│   └── sub-improvement-roadmap.md                 # Prioritized Improvement Roadmap
├── tools/
│   └── knowledge_updater.py                      # Automated knowledge pipeline
└── tests/
    └── test-scenarios.md                          # Executable test scenarios
```

## Installation

### As an AI Agent Skill

This skill is designed for integration with AI agent systems (Claude Code, similar frameworks). Clone and reference the skill files:

```bash
git clone https://github.com/dungnotnull/language-learning-spaced-repetition-agent-skill.git
cd language-learning-spaced-repetition-agent-skill
```

### Knowledge Pipeline Setup

The automated knowledge updater requires Python 3.8+ and dependencies:

```bash
pip install crawl4ai
```

Run weekly to update the knowledge base:

```bash
python tools/knowledge_updater.py
```

## Usage

### Basic Invocation

```
Invoke the skill with: /language-learning-spaced-repetition

Example user requests:
- "Help me reach B2 Spanish in 6 months"
- "Schedule my 500 new words for Spanish vocabulary"
- "Create a lesson about current events for my B1 German level"
- "Improve my Japanese conversation skills"
- "Plan my English study offline"
```

### Harness Workflow

The skill executes a 7-stage research-first workflow:

```
User Request
    ↓
1. Intake           → Gather structured requirements
    ↓
2. Framework Select → Choose and justify methodologies
    ↓
3. Research         → Gather evidence (graceful fallback available)
    ↓
4. Scoring          → Multi-dimensional evaluation (0-100 each)
    ↓
5. Challenge        → Devil's advocate assumption testing
    ↓
6. Roadmap          → Prioritized recommendations (effort × impact)
    ↓
7. Synthesize       → Professional report + Quality Gates
    ↓
Final Deliverable
```

### Quality Gates

Before any output is presented, 4 quality gates must pass:

1. **Evidence Citation** — Every score cites a source or framework
2. **Challenge Complete** — Assumptions tested, certainty stated
3. **Roadmap Traceability** — Recommendations trace to findings
4. **Limitations Stated** — Evidence quality and constraints explicit

## Theoretical Foundations

### Spaced Repetition (Ebbinghaus / SM-2)
- **Source:** Ebbinghaus (1885), SuperMemo SM-2 algorithm
- **Principle:** Memory retention decays exponentially; reviews just before forgetting threshold optimize consolidation
- **Application:** Vocabulary scheduling with exponential intervals and difficulty-based adjustment

### Comprehensible Input (i+1)
- **Source:** Krashen (1982, 1985), Input Hypothesis
- **Principle:** Language acquisition occurs when input is slightly above current level
- **Application:** Content selection calibrated to CEFR progression

### CEFR Levels (A1-C2)
- **Source:** Council of Europe (2001, 2018)
- **Principle:** Standardized proficiency framework with can-do statements
- **Application:** Structured progression path and level-appropriate content

### Active Recall (Testing Effect)
- **Source:** Roediger & Karpicke (2006)
- **Principle:** Active retrieval strengthens memory more than passive review
- **Application:** Production tasks integrated throughout learning design

### Task-Based Language Teaching
- **Source:** Willis (1996), Nunan (2004)
- **Principle:** Language learned through use in meaningful communicative tasks
- **Application:** Real-world contextual tasks for practical proficiency

## Output Format

Each analysis produces a professional report with:

1. **Executive Summary** — Overall grade, headline findings, quick wins
2. **Context & Scope** — Goals, constraints, chosen frameworks
3. **Dimension Scores** — Table with scores, weights, strengths, weaknesses
4. **Findings & Risks** — Detailed analysis, feasibility assessment
5. **Improvement Roadmap** — Prioritized actions (effort × impact matrix)
6. **Limitations & Certainty** — Evidence quality, what could change conclusions
7. **Sources** — Full citation list

## Testing

Five executable scenarios validate end-to-end functionality:

```bash
# View test scenarios
cat tests/test-scenarios.md

# Scenarios covered:
# 1. Complete Learning Plan (A1→B2 Spanish)
# 2. Vocabulary SRS Scheduling (500 words)
# 3. Contextual Current-Events Lesson
# 4. Conversation Skills Improvement
# 5. Degraded Mode (Offline Planning)
```

Each scenario includes:
- Expected execution flow per stage
- Validation criteria
- Expected outputs
- Pass criteria

## Development Status

- **Phase 0:** Research & Architecture ✅ Complete
- **Phase 1:** Core Sub-Skills ✅ Complete
- **Phase 2:** Main Harness ✅ Complete
- **Phase 3:** Knowledge Pipeline ✅ Complete
- **Phase 4:** Testing & Validation ✅ Complete
- **Phase 5:** Integration ✅ Complete

**Overall Status:** Production Ready, Open Source Compliant

## Contributing

This skill is part of the career-education cluster. Sub-skills are designed for reuse:

### Reusable Components
- **Intake Pattern** — Structured input gathering applicable to any learning domain
- **Framework Selection** — Evidence-based methodology selection
- **Multi-Dimensional Scoring** — Rubric-based evaluation with weighted dimensions
- **Prioritized Roadmap** — Effort × impact matrix for improvement recommendations

### Contribution Areas
- Additional framework implementations
- Language-specific optimizations
- Knowledge source expansions
- Test scenario additions

## License

MIT License — See LICENSE file for details.

## Acknowledgments

### Research Foundations
- Hermann Ebbinghaus — Forgetting curve and spacing effect
- Stephen Krashen — Input Hypothesis and comprehensible input
- Council of Europe — CEFR proficiency framework
- Roediger & Karpicke — Testing effect and retrieval practice
- Jane Willis & David Nunan — Task-based language teaching

### Tooling & Infrastructure
- Claude Code — AI agent development platform
- crawl4ai — Automated web crawling
- ArXiv, PubMed, Duolingo Research — Knowledge sources

## Citation

If you use this skill in your work, please cite:

```bibtex
@software{language_learning_spaced_repetition_2026,
  title={Language Learning via Spaced Repetition and Context},
  author={Dung},
  year={2026},
  url={https://github.com/dungnotnull/language-learning-spaced-repetition-agent-skill},
  note={AI Agent Skill #163, Career-Education Cluster}
}
```

---

**Star this repository** if you find it useful for your language learning journey!

**Issues and pull requests** are welcome for improvements and extensions.
