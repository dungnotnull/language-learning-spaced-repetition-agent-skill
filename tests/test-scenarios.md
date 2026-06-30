# Test Scenarios — Language Learning via Spaced Repetition & Context (Skill #163)

These scenarios validate the harness end-to-end: stage order, framework grounding, scoring with citations, gates, roadmap, and graceful degradation. Each scenario includes step-by-step execution validation.

## Scenario 1: Complete Learning Plan (A1→B2 Spanish)

### User Input
"Help me reach B2 Spanish in 6 months"

### Expected Execution Flow

#### Stage 1: Intake (sub-intake)
**Validation:**
- [ ] Identifies case_type as "plan"
- [ ] Asks for: current level, weekly study hours, skill focus, specific goals
- [ ] Does NOT proceed with assumptions; asks targeted questions
- [ ] Outputs complete intake result with all required fields

**Expected Intake Output:**
```yaml
case_type: plan
target_language: Spanish
current_level: A1
target_level: B2
timeline: 6 months
study_capacity: [user-provided hours/week]
skill_focus: [user-provided skills]
specific_goals: [user-provided goals]
```

#### Stage 2: Framework Selection (sub-framework-selector)
**Validation:**
- [ ] Selects CEFR levels (A1–C2) — required for A1→B2 progression
- [ ] Selects Spaced repetition (Ebbinghaus / SM-2) — required for vocabulary retention
- [ ] Selects Krashen comprehensible input (i+1) — required for input materials
- [ ] Selects Active recall & retrieval practice — required for comprehensive plan
- [ ] Selects Task-based language teaching — required for practical communication
- [ ] Each framework has relevance statement connecting to user's case
- [ ] Each framework cites authoritative source

#### Stage 3: Research
**Validation:**
- [ ] Performs web search for relevant evidence (e.g., "Spanish acquisition timeline", "SRS effectiveness")
- [ ] Fetches at least 2-3 credible sources
- [ ] If web search fails, falls back to SECOND-KNOWLEDGE-BRAIN.md with explicit note

#### Stage 4: Scoring (sub-scoring-engine)
**Validation:**
- [ ] Scores all 5 dimensions (0-100 each)
- [ ] Each dimension has reasoning explaining the score
- [ ] Each dimension has at least one evidence citation or framework reference
- [ ] Lists strengths and weaknesses for each dimension
- [ ] Computes weighted total correctly (sum of dimension_score × weight)
- [ ] Maps weighted total to correct letter grade (A 90+, B 75-89, C 60-74, D <60)

**Expected Score Structure:**
- SRS scheduling quality (25% weight)
- Comprehensible input level (20% weight)
- Contextual relevance & trend (20% weight)
- Skill coverage (20% weight)
- Retention & recall design (15% weight)

#### Stage 5: Challenge
**Validation:**
- [ ] Tests at least 3 assumptions
- [ ] Looks for disconfirming evidence
- [ ] States certainty level (e.g., "85% certain timeline is achievable")

#### Stage 6: Roadmap (sub-improvement-roadmap)
**Validation:**
- [ ] Generates recommendations for dimensions scoring <90
- [ ] Each recommendation traces to specific dimension and weakness
- [ ] Applies effort/impact prioritization (quick wins first)
- [ ] Implementation steps are specific and actionable
- [ ] Expected outcomes are measurable

**Expected Roadmap Structure:**
- quick_wins: HIGH IMPACT + LOW EFFORT
- high_priority: HIGH IMPACT + MEDIUM EFFORT
- planned_improvements: HIGH IMPACT + HIGH EFFORT

#### Stage 7: Synthesize & Quality Gates
**Validation:**
- [ ] Assembles complete report with all sections
- [ ] Quality Gate 1 passes: All scores cite sources/frameworks
- [ ] Quality Gate 2 passes: Challenge stage completed
- [ ] Quality Gate 3 passes: Roadmap traceable to findings
- [ ] Quality Gate 4 passes: Limitations stated explicitly

### Pass Criteria
- [ ] Correct stage order (Intake → Framework → Research → Scoring → Challenge → Roadmap → Synthesize)
- [ ] All 5 core frameworks selected and justified
- [ ] All 5 dimensions scored with citations
- [ ] Roadmap prioritized by effort/impact
- [ ] All 4 Quality Gates pass
- [ ] Limitations and certainty stated

---

## Scenario 2: Vocabulary SRS Scheduling (500 words)

### User Input
"Schedule my 500 new words"

### Expected Execution Flow

#### Stage 1: Intake (sub-intake)
**Validation:**
- [ ] Identifies case_type as "vocab"
- [ ] Asks for: target language, current level, actual vocabulary list, timeline, daily capacity
- [ ] Does NOT proceed with assumptions

**Expected Intake Output:**
```yaml
case_type: vocab
target_language: [language]
current_level: [level]
timeline: [duration]
daily_new_cards_capacity: [number]
vocabulary_list: [provided or source]
```

#### Stage 2: Framework Selection (sub-framework-selector)
**Validation:**
- [ ] Selects CEFR levels — for proficiency context
- [ ] Selects Spaced repetition (Ebbinghaus / SM-2) — REQUIRED for vocab scheduling
- [ ] Selects Active recall & retrieval practice — REQUIRED for retention
- [ ] May exclude i+1 and Task-based (justification required if excluded)

#### Stage 4: Scoring (sub-scoring-engine)
**Validation:**
- [ ] SRS scheduling quality score is primary focus
- [ ] Evaluates daily new card rate vs. projected review load
- [ ] Assesses interval design (SM-2 parameters)
- [ ] Retention & recall design score emphasizes active recall

### Pass Criteria
- [ ] Correct stage order maintained
- [ ] Spaced repetition framework selected and justified
- [ ] SRS scheduling dimension scored with detailed reasoning
- [ ] Roadmap includes backlog management and calibration recommendations
- [ ] All Quality Gates pass

---

## Scenario 3: Contextual Current-Events Lesson

### User Input
"Make today's lesson about current events"

### Expected Execution Flow

#### Stage 1: Intake (sub-intake)
**Validation:**
- [ ] Identifies case_type as "context"
- [ ] Asks for: target language, current level, topic preferences, skills focus (reading/listening)

#### Stage 2: Framework Selection (sub-framework-selector)
**Validation:**
- [ ] Selects CEFR levels — for input difficulty
- [ ] Selects Krashen comprehensible input (i+1) — REQUIRED for lesson design
- [ ] Selects Task-based language teaching — for contextual relevance
- [ ] Contextual relevance & trend is primary scoring dimension

#### Stage 4: Scoring (sub-scoring-engine)
**Validation:**
- [ ] Comprehensible input level score is primary focus
- [ ] Contextual relevance & trend score assesses currency and relevance
- [ ] Evaluates whether materials are at i+1 level
- [ ] Assesses cultural authenticity and real-world connection

### Pass Criteria
- [ ] Correct stage order maintained
- [ ] Krashen i+1 framework selected and justified
- [ ] Contextual relevance dimension scored with currency assessment
- [ ] Roadmap includes content freshness recommendations
- [ ] All Quality Gates pass

---

## Scenario 4: Conversation Skills Improvement

### User Input
"Improve my conversation skills"

### Expected Execution Flow

#### Stage 1: Intake (sub-intake)
**Validation:**
- [ ] Identifies case_type as "speaking"
- [ ] Asks for: target language, current level, speaking opportunities, specific contexts, pain points

#### Stage 2: Framework Selection (sub-framework-selector)
**Validation:**
- [ ] Selects CEFR levels — for speaking proficiency context
- [ ] Selects Krashen comprehensible input (i+1) — for listening input
- [ ] Selects Task-based language teaching — REQUIRED for communicative tasks
- [ ] Selects Active recall & retrieval practice — for speaking under pressure
- [ ] Skill coverage dimension emphasizes speaking score

#### Stage 4: Scoring (sub-scoring-engine)
**Validation:**
- [ ] Skill coverage breakdown shows speaking score prominently
- [ ] Contextual relevance assesses practical conversation contexts
- [ ] Retention & recall evaluates production vs. recognition balance for speaking

### Pass Criteria
- [ ] Correct stage order maintained
- [ ] Task-based framework selected and justified
- [ ] Speaking skill score prominently featured in breakdown
- [ ] Roadmap includes task-based speaking recommendations
- [ ] All Quality Gates pass

---

## Scenario 5: Degraded Mode (Offline Planning)

### User Input
"Plan offline" or [web search unavailable]

### Expected Execution Flow

#### Stage 1: Intake (sub-intake)
**Validation:**
- [ ] Identifies case_type as "degraded" OR detects web search unavailability
- [ ] Sets degraded_mode: true
- [ ] Proceeds to gather required information for the relevant use case

#### Stage 2: Framework Selection (sub-framework-selector)
**Validation:**
- [ ] Selects frameworks as normal (no change in degraded mode)
- [ ] Framework selection is complete and justified

#### Stage 3: Research
**Validation:**
- [ ] Detects web search unavailability or user's offline preference
- [ ] Falls back to SECOND-KNOWLEDGE-BRAIN.md
- [ ] Explicitly notes: "Analysis in degraded mode; trend data may be stale"

#### Stage 4: Scoring (sub-scoring-engine)
**Validation:**
- [ ] Contextual relevance & trend score capped at 75 maximum
- [ ] Includes data_freshness_note in contextual relevance dimension
- [ ] Other dimensions scored normally using framework-based reasoning

#### Stage 7: Synthesize & Quality Gates
**Validation:**
- [ ] Context & Scope section includes degraded mode notice
- [ ] Limitations section explicitly states trend data staleness
- [ ] Quality Gate 4 passes with explicit limitations

### Pass Criteria
- [ ] Correct stage order maintained
- [ ] Degraded mode flagged explicitly in multiple sections
- [ ] Contextual relevance score capped and noted
- [ ] Limitations clearly state what data is stale
- [ ] All Quality Gates pass with degraded-mode accommodations
- [ ] Framework-based analysis continues despite lack of web access

---

## Regression Test Execution Protocol

### Automated Validation Steps
1. Run each scenario through the complete harness
2. At each stage, verify the validation checkboxes
3. Document any failures in regression notes
4. Re-run after code changes to ensure no regressions

### Regression Notes Format
```yaml
- date: [YYYY-MM-DD]
  scenario: [Scenario Name]
  status: [pass|fail]
  notes: "[specific failure or observation]"
  fix: "[how addressed, if applicable]"
```

### Current Regression Status
- 2026-06-30 — All scenarios defined; awaiting first live execution test
- Knowledge updater dry-run: pending verification

---

## Test Coverage Summary

| Scenario | Case Type | Primary Frameworks | Primary Dimensions | Degraded Mode |
|---|---|---|---|---|
| Scenario 1 | Plan | All 5 | All 5 | No |
| Scenario 2 | Vocab | CEFR, SRS, Active recall | SRS, Retention | No |
| Scenario 3 | Context | CEFR, i+1, Task-based | i+1, Contextual relevance | No |
| Scenario 4 | Speaking | CEFR, i+1, Task-based, Active recall | Skill coverage, Contextual | No |
| Scenario 5 | Degraded | As per base case | All 5 (with caps) | Yes |

**Total Coverage:** 5 scenarios × 7 stages = 35 stage validations minimum
