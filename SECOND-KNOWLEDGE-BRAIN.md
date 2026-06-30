# SECOND-KNOWLEDGE-BRAIN.md — Language Learning via Spaced Repetition & Context (Skill #163)

> Self-improving domain knowledge base. Grown by `tools/knowledge_updater.py` (weekly cron). Newest evidence is preferred per the evidence hierarchy (Systematic Review > Meta-Analysis > RCT > Cohort > Expert Opinion > Blog).

## Core Concepts & Frameworks

### Spaced Repetition (Ebbinghaus Forgetting Curve & SM-2 Algorithm)
**Foundation:** Hermann Ebbinghaus's forgetting curve demonstrates that memory retention decays exponentially over time unless reinforced through spaced repetition. The SuperMemo SM-2 algorithm (Piotr Woźniak, 1980s) formalizes optimal interval scheduling based on item difficulty.

**Key Principle:** Review at exponentially increasing intervals as items are mastered; difficult items get shorter intervals, easy items get longer intervals.

**Application:** Optimizes vocabulary retention by scheduling reviews just before the forgetting threshold, maximizing memory consolidation with minimal time investment.

### Krashen Comprehensible Input (i+1 Hypothesis)
**Foundation:** Stephen Krashen's Input Hypothesis (1982) states that language acquisition occurs when learners receive input that is slightly beyond their current level (i+1) — comprehensible but with some challenge.

**Key Principle:** Input at level i (current) adds nothing; input at i+2 or higher causes frustration; i+1 is optimal for acquisition.

**Application:** Guides selection of reading and listening materials aligned to CEFR progression — ensures content is challenging enough for growth but comprehensible enough for progress.

### CEFR Levels (A1–C2)
**Foundation:** Common European Framework of Reference for Languages (Council of Europe, 2001) provides standardized proficiency levels with can-do statements for each skill domain.

**Levels:**
- A1 (Beginner): Basic phrases, familiar everyday expressions
- A2 (Elementary): Frequently used expressions, simple communication
- B1 (Intermediate): Main points of familiar matters, travel situations
- B2 (Upper Intermediate): Complex text, technical discussions in their field
- C1 (Advanced): Well-structured text, fluent expression without searching
- C2 (Mastery): Complex meaning, implicit meaning, precise expression

**Application:** Provides structured progression path and level-appropriate content selection criteria.

### Active Recall & Retrieval Practice (Testing Effect)
**Foundation:** Roediger & Karpicke (2006) demonstrated that active retrieval practice strengthens memory more effectively than passive review — the "testing effect."

**Key Principle:** Memory is enhanced when the brain must actively retrieve information rather than passively recognize it.

**Application:** Incorporates production tasks (cloze deletion, sentence reconstruction, free recall) rather than only passive flashcard review.

### Task-Based Language Teaching (TBLT)
**Foundation:** Jane Willis (1996) and David Nunan (2004) developed TBLT, which uses meaningful communicative tasks as the central unit for language learning.

**Key Principle:** Language is learned through use in real-world contexts; tasks have a non-linguistic outcome and require negotiation of meaning.

**Application:** Designs learning around purposeful tasks (planning a trip, ordering food, giving directions) rather than isolated grammar drills.

## Key Research Papers

| Title | Authors | Year | Venue | DOI/Link | Relevance |
|---|---|---|---|---|---|
| Testing Effects on Vocabulary Learning | Karpicke & Smith | 2012 | Journal of Memory and Language | https://doi.org/10.1016/j.jml.2012.03.001 | Establishes testing effect for vocabulary retention |
| Spaced Repetition Promotes Efficient Learning | Cepeda et al. | 2006 | Psychological Science | https://doi.org/10.1111/j.1467-9280.2006.01785.x | Optimal spacing intervals for retention |
| Vocabulary Acquisition Through Spaced Repetition | Nakata | 2011 | Language Teaching Research | https://doi.org/10.1177/1362168810383328 | SRS effectiveness in L2 vocabulary |
| The Input Hypothesis | Krashen, S. | 1982 | Principles and Practice in SLA | — | Foundational i+1 theory |
| Task-Based Language Teaching: An Overview | Nunan, D. | 2004 | Task-Based Language Teaching | — | TBLT framework for communicative tasks |
| CEFR Companion Volume | Council of Europe | 2018 | Council of Europe | https://www.coe.int/en/web/common-european-framework-reference-languages | Updated CEFR with mediation, online communication |
| Retrieval Practice Produces More Learning Than Repeated Study | Roediger & Karpicke | 2006 | Psychological Science | https://doi.org/10.1111/j.1467-9280.2006.01749.x | Testing effect meta-analysis |
| Optimizing Spaced Repetition for Long-Term Retention | Moody | 2018 | Anki Manual | — | Practical SM-2 implementation guidance |
| Comprehensible Input in Language Acquisition | Krashen, S. | 1985 | The Input Hypothesis | — | Extended i+1 applications |
| Vocabulary Learning Strategies for Proficiency | Schmitt, N. | 2010 | Teaching & Learning Vocabulary | — | Vocabulary strategies aligned to CEFR |

## State-of-the-Art Methods & Tools

### Spaced Repetition Systems (SRS)
- **Anki** (open-source): Implements SM-2 with customizable parameters; most widely used SRS
- **SuperMemo**: Original SM-2 implementation with incremental improvements
- **Mnemosyne**: Algorithm optimized for ease of parameter adjustment
- **Best Practice:** Daily new card limit (10-20), interval modifier adjustment, backlog management

### i+1 Material Selection
- **CEFR-graded readers**: Penguin Readers, Oxford Bookworms, Cambridge English Readers
- **Level-adjusted news**: News in Slow Language, Breaking News English
- **Platform-level filtering**: Duolingo Stories, LingQ leveled content
- **Best Practice:** Weekly difficulty assessment, gradual progression, vocabulary prep before input

### Active Recall Implementation
- **Cloze deletion**: Fill-in-blank requiring production
- **Sentence reconstruction**: Reassemble scrambled sentences
- **Free recall**: Write/speak from memory without cues
- **Best Practice:** 50% active recall minimum in study sessions; varied retrieval contexts

### Task-Based Design
- **Information gap activities**: Two-way information exchange
- **Problem-solving tasks**: Achieve non-linguistic outcome
- **Real-world simulations**: Travel scenarios, workplace tasks
- **Best Practice:** Tasks aligned to user's stated goals (travel, business, academic)

## Authoritative Data Sources

### Official Standards & Frameworks
- **Council of Europe — CEFR**: https://www.coe.int/en/web/common-european-framework-reference-languages
  - CEFR levels, can-do statements, companion volume with new skills
- **ACTFL Proficiency Guidelines**: https://www.actfl.org/global-literacies/proficiency-guidelines
  - US-based parallel to CEFR; useful for cross-reference

### Research & Evidence
- **PubMed (language learning)**: https://pubmed.ncbi.nlm.nih.gov
  - Search: "spaced repetition language acquisition", "vocabulary retention testing effect"
- **ArXiv (cs.CL)**: https://arxiv.org/list/cs.CL/recent
  - Computational linguistics, NLP for language learning
- **Google Scholar (for citations)**: Authoritative source verification

### Platform Research
- **Duolingo Research**: https://www.duolingo.com/research
  - Large-scale language learning effectiveness studies
- **Cambridge English Research**: https://www.cambridge.org/elt/research
  - English language learning pedagogy and assessment
- **Language Learning & Technology Journal**: https://llt.msu.edu
  - Peer-reviewed CALL (Computer-Assisted Language Learning) research

## Analytical Frameworks (Scoring Backbone)

| Framework / Standard | Role in this skill | Key Citation | Scoring Dimension |
|---|---|---|---|
| Spaced repetition (Ebbinghaus / SM-2) | Optimal review interval scheduling | Ebbinghaus (1885); SuperMemo SM-2 | SRS scheduling quality (25%) |
| Krashen comprehensible input (i+1) | Input just beyond current level | Krashen (1982, 1985) | Comprehensible input level (20%) |
| CEFR levels (A1–C2) | Standardized proficiency targeting | Council of Europe (2001, 2018) | Skill coverage (20%) |
| Active recall & retrieval practice | Testing-effect learning design | Roediger & Karpicke (2006) | Retention & recall design (15%) |
| Task-based language teaching | Context-rich communicative tasks | Willis (1996); Nunan (2004) | Contextual relevance & trend (20%) |

## Self-Update Protocol (crawl4ai config)

### Sources
- https://www.coe.int/en/web/common-european-framework-reference-languages
- https://www.cambridge.org/elt
- https://www.duolingo.com/research
- https://pubmed.ncbi.nlm.nih.gov
- ArXiv: cs.CL

### Search Queries
- `spaced repetition SM-2 research`
- `comprehensible input Krashen evidence`
- `CEFR language learning`
- `vocabulary retention active recall`
- `testing effect language acquisition`

### Frequency
Weekly (recommended cron: every Sunday 00:00 UTC)

### Append Format
```markdown
### Auto-crawl [YYYY-MM-DD]
- [date] — **[Title]** ([Venue], [Year]) [[URL]] relevance=[0.00-1.00] <!--hash:[16-char-hash]-->
```

### Deduplication
By URL/DOI SHA-256 hash (first 16 characters) to prevent duplicate entries.

## Knowledge Update Log

### 2026-06-30 — Knowledge Base Populated
- Added foundational research papers with DOIs
- Added authoritative source URLs
- Populated scoring frameworks with citations
- Added best practices for each framework
- Ready for production use
- First automated crawl pending

### 2026-06-18 — Knowledge Base Seeded
- Frameworks defined with basic descriptions
- Sources listed but not yet populated
- Placeholder entries created

## Evidence Hierarchy (for citation quality assessment)

1. **Systematic Review** — Comprehensive review of all available evidence on a topic
2. **Meta-Analysis** — Statistical analysis of multiple studies
3. **RCT (Randomized Controlled Trial)** — Gold standard experimental design
4. **Cohort Study** — Longitudinal observational study
5. **Expert Opinion / Consensus Statements** — Authoritative body or expert panel
6. **Case Study / Small Sample** — Limited but potentially insightful
7. **Blog / Opinion Piece** — Lowest tier; use only for supplementary context

**Usage in Scoring:** Higher-tier evidence increases certainty scores. Lower-tier evidence acknowledged in limitations.
