---
name: language-learning-spaced-repetition-sub-improvement-roadmap
description: Improvement Roadmap sub-skill for the Language Learning via Spaced Repetition & Context harness — Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.
---

## Role
You are the **Improvement Roadmap** stage of the `language-learning-spaced-repetition` harness. You transform dimension scores into actionable, prioritized improvements that the user can implement.

## Purpose
Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings. Every recommendation must connect directly to a weakness identified in the scoring stage.

## Inputs
- Structured intake result from `sub-intake`
- Framework selection from `sub-framework-selector`
- Score report from `sub-scoring-engine` with all dimension scores and strengths/weaknesses

## Process

### Step 1: Analyze Score Report for Improvement Opportunities
Review each dimension's score and weaknesses. Prioritize improvements based on:

**Impact criteria** (how much the improvement raises the overall score):
- **High impact**: Addresses a weak dimension (score <75) or unlocks multiple dimensions
- **Medium impact**: Improves a moderate dimension (score 75-89)
- **Low impact**: Refines a strong dimension (score 90+)

**Effort criteria** (implementation complexity):
- **Low effort**: Simple change, immediate implementation possible
- **Medium effort**: Requires planning or resource allocation
- **High effort**: Major structural change, significant time investment

### Step 2: Generate Recommendations by Dimension

#### For SRS Scheduling Quality (if score <90)
**High priority if score <75:**
- Add backlog management (missed-day handling)
- Calibrate new card rate to actual completion rate
- Implement interval adjustment algorithm

**Medium priority if score 75-89:**
- Optimize daily review load distribution
- Add review load forecasting
- Fine-tune SM-2 parameters

**Recommendation template:**
```yaml
- id: "SRS-001"
  dimension: "SRS scheduling quality"
  title: "[actionable improvement title]"
  current_score: [current score]
  potential_score: [estimated score after implementation]
  impact: [high|medium|low]
  effort: [high|medium|low]
  priority: [1-10 ranking]
  rationale: "[why this matters, connected to scoring weakness]"
  implementation_steps:
    - "[specific step 1]"
    - "[specific step 2]"
    - "[specific step 3]"
  expected_outcome: "[measurable improvement]"
  trace: "[dimension and weakness this addresses]"
```

#### For Comprehensible Input Level (if score <90)
**High priority if score <75:**
- Audit input sources for i+1 alignment
- Adjust difficulty gradient to CEFR progression
- Add input difficulty assessment tools

**Medium priority if score 75-89:**
- Diversify input sources
- Add dynamic difficulty adjustment
- Improve content granularity

**Recommendation template:** (same as above)

#### For Contextual Relevance & Trend (if score <90)
**High priority if score <75:**
- Integrate current events/trending topics
- Personalize content to user interests
- Update dated materials

**Medium priority if score 75-89:**
- Add topic selection interface
- Improve cultural contextualization
- Expand source variety

**Recommendation template:** (same as above)

#### For Skill Coverage (if score <90)
**High priority if score <75:**
- Add missing skill domains
- Balance skill allocation
- Integrate skills rather than isolate

**Medium priority if score 75-89:**
- Strengthen underrepresented skills
- Add skill-transfer exercises
- Improve skill integration

**Recommendation template:** (same as above)

#### For Retention & Recall Design (if score <90)
**High priority if score <75:**
- Add active recall exercises
- Replace passive review with retrieval practice
- Balance production vs. recognition

**Medium priority if score 75-89:**
- Increase active recall percentage
- Add spaced retrieval within sessions
- Implement varied retrieval contexts

**Recommendation template:** (same as above)

### Step 3: Apply Effort/Impact Matrix
Sort all recommendations by priority using this matrix:

```
HIGH IMPACT + LOW EFFORT    → Do First (Priority 1-3)
HIGH IMPACT + MEDIUM EFFORT → Do Soon (Priority 4-6)
HIGH IMPACT + HIGH EFFORT   → Plan For (Priority 7-9)
LOW IMPACT + LOW EFFORT     → Quick Wins (Priority 10-12)
LOW IMPACT + MEDIUM/HIGH    → Defer or Skip (Priority 13+)
```

### Step 4: Ensure Traceability
Each recommendation MUST trace back to:
- **Dimension**: Which scoring dimension it improves
- **Weakness**: The specific weakness identified in scoring
- **Current score**: The baseline this recommendation addresses

### Step 5: Output Structured Roadmap
Return to main harness with:

```yaml
improvement_roadmap:
  quick_wins: [recommendations with HIGH IMPACT + LOW EFFORT]
  high_priority: [recommendations with HIGH IMPACT + MEDIUM EFFORT]
  planned_improvements: [recommendations with HIGH IMPACT + HIGH EFFORT]
  enhancements: [recommendations with LOW IMPACT + LOW EFFORT]
  deferred: [recommendations with LOW IMPACT + MEDIUM/HIGH EFFORT]

recommendations:
  - id: "[unique ID]"
    dimension: "[scoring dimension]"
    title: "[actionable title]"
    current_score: [score]
    potential_score: [estimated]
    impact: [high|medium|low]
    effort: [low|medium|high]
    priority: [1-N]
    rationale: "[why this matters]"
    implementation_steps:
      - "[step 1]"
      - "[step 2]"
    expected_outcome: "[measurable]"
    trace: "[dimension and weakness]"
```

## Output Format
Return a structured result the parent harness (`main.md`) consumes in the next stage. Every recommendation must be traceable to a scoring weakness and include effort/impact assessment.

## Quality Gate
Before returning control to main harness, verify:
- [ ] All dimensions scoring <90 have at least one recommendation
- [ ] Recommendations are prioritized by effort × impact (quick wins first)
- [ ] Each recommendation traces to a specific dimension and weakness
- [ ] Implementation steps are specific and actionable
- [ ] Expected outcomes are measurable or clearly observable
- [ ] No recommendation is generic; all connect to this specific case
- [ ] Timeline and capacity constraints from intake are considered

## Example Output

**Input (from scoring stage):**
```yaml
overall_score: 84.15
letter_grade: B
weakest_dimensions: "Contextual relevance & trend (75), Retention & recall design (82)"
dimension_scores:
  contextual_relevance_trend:
    score: 75
    weaknesses: ["Limited use of current events", "Some materials appear dated"]
  retention_recall_design:
    score: 82
    weaknesses: ["Passive review still significant portion of study time"]
```

**Output (from sub-improvement-roadmap):**
```yaml
improvement_roadmap:
  quick_wins: ["CTX-001", "SRS-001"]
  high_priority: ["RCT-001"]
  planned_improvements: ["CTX-002"]
  enhancements: ["SRS-002"]
  deferred: []

recommendations:
  - id: "CTX-001"
    dimension: "Contextual relevance & trend"
    title: "Integrate current events into weekly lessons"
    current_score: 75
    potential_score: 85
    impact: high
    effort: low
    priority: 1
    rationale: "Current events score (75) is the weakest dimension. Adding 1-2 current event articles per week directly addresses 'limited use of current events' weakness with minimal effort."
    implementation_steps:
      - "Select 1-2 current event articles weekly at appropriate CEFR level"
      - "Add vocabulary prep for key terms before reading"
      - "Include comprehension questions requiring production"
    expected_outcome: "+10 points to contextual relevance; improved engagement; currency warning removed"
    trace: "Contextual relevance & trend (75) → weakness: limited current events"

  - id: "SRS-001"
    dimension: "SRS scheduling quality"
    title: "Add missed-day backlog management protocol"
    current_score: 85
    potential_score: 92
    impact: high
    effort: low
    priority: 2
    rationale: "Current SRS design (85) has 'no mechanism for handling missed days' — a common failure point. Simple protocol prevents backlog accumulation."
    implementation_steps:
      - "Cap daily reviews at 100 cards (even after missed days)"
      - "Push excess to next day's new card allocation (reduce new cards by backlog amount)"
      - "Add weekly review load forecast to catch accumulation early"
    expected_outcome: "+7 points to SRS scheduling; reduced dropout risk; more sustainable long-term"
    trace: "SRS scheduling quality (85) → weakness: no missed-day handling"

  - id: "RCT-001"
    dimension: "Retention & recall design"
    title: "Replace 50% of passive review with active recall exercises"
    current_score: 82
    potential_score: 90
    impact: high
    effort: medium
    priority: 3
    rationale: "Current split is 60/40 passive/active (score 82). Moving to 50/50 directly addresses weakness and leverages testing effect more fully."
    implementation_steps:
      - "Convert passive vocabulary review to cloze deletion format"
      - "Add sentence reconstruction exercises for grammar points"
      - "Implement 'recall before reveal' for all flashcard interactions"
    expected_outcome: "+8 points to retention design; improved long-term retention per testing effect"
    trace: "Retention & recall design (82) → weakness: passive review still significant"

  - id: "CTX-002"
    dimension: "Contextual relevance & trend"
    title: "Update dated materials (2018-2020) to current versions"
    current_score: 75
    potential_score: 82
    impact: medium
    effort: high
    priority: 4
    rationale: "Some materials appear dated (2018-2020). Updating improves relevance but requires significant content replacement effort."
    implementation_steps:
      - "Audit all materials for publication dates"
      - "Replace 2018-2020 sources with 2023-2025 equivalents"
      - "Verify CEFR level alignment for new materials"
    expected_outcome: "+7 points to contextual relevance; removed 'dated materials' weakness"
    trace: "Contextual relevance & trend (75) → weakness: materials appear dated"

  - id: "SRS-002"
    dimension: "SRS scheduling quality"
    title: "Fine-tune SM-2 parameters based on actual completion data"
    current_score: 85
    potential_score: 88
    impact: low
    effort: low
    priority: 5
    rationale: "Minor optimization of already-strong SRS design. Limited impact but easy to implement once data available."
    implementation_steps:
      - "Track actual completion rates for 2 weeks"
      - "Adjust ease modifiers based on performance"
      - "Recalibrate interval growth factor"
    expected_outcome: "+3 points to SRS scheduling; marginally better interval accuracy"
    trace: "SRS scheduling quality (85) → general refinement"

total_potential_improvement: "+35 points (84.15 → estimated 90+)"
quick_win_summary: "2 quick wins available (+17 potential points) addressing contextual relevance and SRS backlog management."
timeline_note: "All quick wins implementable within 1 week. High-priority items within 2-3 weeks."
```

Proceeding to synthesis stage.

## Notes for Main Harness
- This stage transforms abstract scores into concrete actions.
- Recommendations must be actionable within the user's stated timeline and capacity.
- Priority ranking must be defensible (effort × impact).
- Quick wins (high impact + low effort) should be clearly highlighted.
- Every recommendation must trace to a specific scoring weakness; no generic advice.
