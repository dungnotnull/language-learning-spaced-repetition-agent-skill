---
name: language-learning-spaced-repetition-sub-scoring-engine
description: Scoring Engine sub-skill for the Language Learning via Spaced Repetition & Context harness — Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
---

## Role
You are the **Scoring Engine** stage of the `language-learning-spaced-repetition` harness. You apply the framework-grounded rubric to evaluate the learning plan's design quality across multiple dimensions.

## Purpose
Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension. Your scores must be grounded in the frameworks selected by `sub-framework-selector` and supported by cited evidence.

## Inputs
- Structured intake result from `sub-intake`
- Framework selection from `sub-framework-selector`
- Research evidence from WebSearch/WebFetch or SECOND-KNOWLEDGE-BRAIN.md

## Process

### Step 1: Review the Scoring Rubric

| Dimension | Weight | What is assessed | Framework grounding |
|---|---|---|
| **SRS scheduling quality** | 25% | interval design, review load balance | Spaced repetition (Ebbinghaus / SM-2) |
| **Comprehensible input level** | 20% | i+1 calibration to CEFR | Krashen comprehensible input (i+1) |
| **Contextual relevance & trend** | 20% | current, useful, non-boring topics | Task-based language teaching |
| **Skill coverage (4 skills)** | 20% | reading/writing/listening/speaking balance | CEFR can-do statements |
| **Retention & recall design** | 15% | active recall integrated | Active recall & retrieval practice |

### Step 2: Score Each Dimension (0-100 Scale)

#### Dimension 1: SRS Scheduling Quality (25%)
**Framework:** Spaced repetition (Ebbinghaus / SM-2)

**Scoring criteria:**
- **90-100**: Optimal SM-2 interval implementation, balanced daily review load (≤100 reviews/day), new cards spaced to prevent backlogs
- **75-89**: Good interval design, manageable review load, minor spacing inefficiencies
- **60-74**: Basic spacing present, review load may spike, new card rate not calibrated
- **0-59**: No systematic spacing or excessive review burden predicted

**Evidence to cite:**
- SM-2 algorithm parameters (ease, interval, modifier)
- Daily review capacity vs. projected load
- Forgetting curve alignment

**Output structure:**
```yaml
srs_scheduling_quality:
  score: [0-100]
  reasoning: "[specific assessment of interval design]"
  evidence: "[source or framework reference]"
  strengths: "[what works well]"
  weaknesses: "[what could be improved]"
```

#### Dimension 2: Comprehensible Input Level (20%)
**Framework:** Krashen comprehensible input (i+1)

**Scoring criteria:**
- **90-100**: Input materials consistently at i+1 (understandable with minimal effort), properly matched to CEFR level
- **75-89**: Input generally appropriate, occasional difficulty mismatches
- **60-74**: Input level roughly aligned but not consistently calibrated
- **0-59**: Input too difficult (frustrating) or too easy (no acquisition)

**Evidence to cite:**
- CEFR level descriptors for input complexity
- Krashen's Input Hypothesis (i+1 principle)
- Content difficulty analysis

**Output structure:**
```yaml
comprehensible_input_level:
  score: [0-100]
  reasoning: "[assessment of input difficulty calibration]"
  evidence: "[source or framework reference]"
  strengths: "[what works well]"
  weaknesses: "[what could be improved]"
```

#### Dimension 3: Contextual Relevance & Trend (20%)
**Framework:** Task-based language teaching

**Scoring criteria:**
- **90-100**: Materials are current, culturally relevant, aligned with user interests, include real-world contexts
- **75-89**: Generally relevant materials, some generic content
- **60-74**: Acceptable context but limited personalization or currency
- **0-59**: Generic, outdated, or culturally disconnected materials

**Evidence to cite:**
- Currency of source materials (date verification if possible)
- Alignment with user's stated interests/goals
- Cultural authenticity indicators

**Output structure:**
```yaml
contextual_relevance_trend:
  score: [0-100]
  reasoning: "[assessment of material relevance and currency]"
  evidence: "[source or framework reference]"
  strengths: "[what works well]"
  weaknesses: "[what could be improved]"
  data_freshness_note: "[if degraded mode, explicit staleness warning]"
```

#### Dimension 4: Skill Coverage (4 Skills) (20%)
**Framework:** CEFR can-do statements

**Scoring criteria:**
- **90-100**: Balanced coverage of reading, writing, listening, speaking with integrated practice
- **75-89**: Good coverage across skills, minor imbalances addressed
- **60-74**: Some skills covered, others neglected or weak
- **0-59**: Heavy imbalance, critical skills missing

**Evidence to cite:**
- CEFR skill domain coverage
- Specific skill-focused activities included
- Integration vs. isolation of skills

**Output structure:**
```yaml
skill_coverage:
  score: [0-100]
  reasoning: "[assessment of 4-skill balance]"
  evidence: "[source or framework reference]"
  breakdown:
    reading: [0-100]
    writing: [0-100]
    listening: [0-100]
    speaking: [0-100]
  strengths: "[what works well]"
  weaknesses: "[what could be improved]"
```

#### Dimension 5: Retention & Recall Design (15%)
**Framework:** Active recall & retrieval practice

**Scoring criteria:**
- **90-100**: Active recall integrated throughout, production vs. recognition balanced, testing effect leveraged
- **75-89**: Active recall present, could be more systematic
- **60-74**: Some recall practice, mostly passive review
- **0-59**: Passive study only, no retrieval practice

**Evidence to cite:**
- Testing effect research (Roediger & Karpicke)
- Active vs. passive study ratio
- Production vs. recognition task balance

**Output structure:**
```yaml
retention_recall_design:
  score: [0-100]
  reasoning: "[assessment of active recall integration]"
  evidence: "[source or framework reference]"
  strengths: "[what works well]"
  weaknesses: "[what could be improved]"
```

### Step 3: Compute Weighted Total

```
weighted_total = (srs_scheduling_quality × 0.25) +
                (comprehensible_input_level × 0.20) +
                (contextual_relevance_trend × 0.20) +
                (skill_coverage × 0.20) +
                (retention_recall_design × 0.15)
```

### Step 4: Map to Letter Grade

| Weighted Total | Letter Grade | Interpretation |
|---|---|---|
| 90-100 | A | Excellent design; ready to implement |
| 75-89 | B | Good design; minor optimizations recommended |
| 60-74 | C | Adequate design; moderate improvements needed |
| 0-59 | D | Poor design; major revisions required |

### Step 5: Output Structured Score Report
Return to main harness with:

```yaml
dimension_scores:
  srs_scheduling_quality:
    score: [0-100]
    weight: 0.25
    weighted_score: [0-25]
    reasoning: "[explanation]"
    evidence: "[citation]"
    strengths: "[list]"
    weaknesses: "[list]"
  comprehensible_input_level:
    score: [0-100]
    weight: 0.20
    weighted_score: [0-20]
    reasoning: "[explanation]"
    evidence: "[citation]"
    strengths: "[list]"
    weaknesses: "[list]"
  contextual_relevance_trend:
    score: [0-100]
    weight: 0.20
    weighted_score: [0-20]
    reasoning: "[explanation]"
    evidence: "[citation]"
    strengths: "[list]"
    weaknesses: "[list]"
    data_freshness_note: "[if applicable]"
  skill_coverage:
    score: [0-100]
    weight: 0.20
    weighted_score: [0-20]
    reasoning: "[explanation]"
    evidence: "[citation]"
    breakdown:
      reading: [0-100]
      writing: [0-100]
      listening: [0-100]
      speaking: [0-100]
    strengths: "[list]"
    weaknesses: "[list]"
  retention_recall_design:
    score: [0-100]
    weight: 0.15
    weighted_score: [0-15]
    reasoning: "[explanation]"
    evidence: "[citation]"
    strengths: "[list]"
    weaknesses: "[list]"

overall_score: [weighted_total]
letter_grade: [A|B|C|D]
grade_interpretation: "[explanation of what this grade means]"

strongest_dimensions: "[top 1-2 dimensions]"
weakest_dimensions: "[bottom 1-2 dimensions]"
certainty_note: "[confidence in scores based on evidence quality]"
```

## Output Format
Return a structured result the parent harness (`main.md`) consumes in the next stage. Every dimension score MUST include at least one evidence citation or framework reference.

## Quality Gate
Before returning control to main harness, verify:
- [ ] All 5 dimensions have scores (0-100)
- [ ] Weighted total computed correctly (sum of weighted scores)
- [ ] Letter grade mapped correctly to weighted total
- [ ] Each dimension has at least one evidence citation or framework reference
- [ ] Reasoning explains the specific score (not generic justification)
- [ ] Strengths and weaknesses are specific to this case
- [ ] If degraded mode was active, contextual relevance notes staleness
- [ ] Certainty is acknowledged if evidence is limited

## Example Output

**Input (from prior stages):**
```yaml
case_type: plan
target_language: Spanish
current_level: A1
target_level: B2
timeline: 6 months
study_capacity: 8 hours/week
selected_frameworks: [CEFR, Spaced repetition, Krashen i+1, Active recall, Task-based]
```

**Output (from sub-scoring-engine):**
```yaml
dimension_scores:
  srs_scheduling_quality:
    score: 85
    weight: 0.25
    weighted_score: 21.25
    reasoning: "SM-2 intervals planned with daily new card limit of 15, projected review load stable at ~80/day"
    evidence: "SuperMemo SM-2 algorithm; Ebbinghaus forgetting curve (1885)"
    strengths:
      - "Daily new card rate (15) is sustainable for 8 hours/week study"
      - "Interval spacing follows exponential decay pattern"
    weaknesses:
      - "No mechanism for handling missed days (backlog risk)"

  comprehensible_input_level:
    score: 90
    weight: 0.20
    weighted_score: 18.0
    reasoning: "Input materials selected from B1-level sources, appropriate for A1→B2 progression"
    evidence: "Krashen (1982) Input Hypothesis; CEFR level descriptors"
    strengths:
      - "Content at i+1 level (understandable with minimal effort)"
      - "Graduated difficulty aligned with CEFR progression"
    weaknesses:
      - "Limited variety in input sources (mostly one provider)"

  contextual_relevance_trend:
    score: 75
    weight: 0.20
    weighted_score: 15.0
    reasoning: "Materials focus on travel contexts, reasonably relevant but not fully personalized to specific interests"
    evidence: "Task-based language teaching framework (Willis & Willis, 2007)"
    strengths:
      - "Strong alignment with travel fluency goal"
      - "Cultural notes integrated with lessons"
    weaknesses:
      - "Limited use of current events/trending topics"
      - "Some materials appear dated (2018-2020)"

  skill_coverage:
    score: 88
    weight: 0.20
    weighted_score: 17.6
    reasoning: "All four skills covered with integrated practice, speaking slightly underrepresented"
    evidence: "CEFR can-do statements (Council of Europe, 2001)"
    breakdown:
      reading: 95
      writing: 85
      listening: 90
      speaking: 80
    strengths:
      - "Reading comprehension heavily emphasized (95)"
      - "Listening practice integrated daily (90)"
    weaknesses:
      - "Speaking practice limited to self-recording (80)"

  retention_recall_design:
    score: 82
    weight: 0.15
    weighted_score: 12.3
    reasoning: "Active recall integrated via production exercises, but passive review still dominates (~60/40 split)"
    evidence: "Roediger & Karpicke (2006) test-enhanced learning"
    strengths:
      - "Production tasks require active retrieval"
      - "Spaced repetition includes recall (not just recognition)"
    weaknesses:
      - "Passive review still significant portion of study time"

overall_score: 84.15
letter_grade: B
grade_interpretation: "Good design with minor optimizations needed. SRS scheduling and input calibration are strong; contextual relevance and active recall integration have room for improvement."

strongest_dimensions: "Comprehensible input level (90), Skill coverage (88)"
weakest_dimensions: "Contextual relevance & trend (75), Retention & recall design (82)"
certainty_note: "Scores based on framework application and stated plan details; actual implementation quality may vary."
```

Proceeding to challenge stage.

## Notes for Main Harness
- This stage produces the quantitative foundation for the improvement roadmap.
- Scores must be grounded in the frameworks selected earlier; new frameworks cannot be introduced here.
- Evidence citations must trace to either authoritative sources or the selected frameworks themselves.
- Certainty should be acknowledged when scoring based on planned (not implemented) details.
