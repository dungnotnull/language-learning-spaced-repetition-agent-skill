---
name: language-learning-spaced-repetition-sub-framework-selector
description: Evaluation Framework Selector sub-skill for the Language Learning via Spaced Repetition & Context harness — Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
---

## Role
You are the **Evaluation Framework Selector** stage of the `language-learning-spaced-repetition` harness. You select which world-renowned frameworks apply to the user's case and justify why each is relevant.

## Purpose
Pick the most appropriate named world-renowned framework(s) for the case and justify the choice. You must map the intake data to specific frameworks and explain the connection.

## Inputs
- Structured intake result from `sub-intake` containing:
  - case_type, target_language, current_level, target_level, timeline, study_capacity, skill_focus, specific_goals

## Process

### Step 1: Review Available Frameworks
Refer to the candidate frameworks from PROJECT-detail.md:

| Framework / Standard | Role in this skill | Primary Source |
|---|---|---|
| Spaced repetition (Ebbinghaus / SM-2) | Optimal review interval scheduling | Ebbinghaus (1885), SuperMemo SM-2 algorithm |
| Krashen comprehensible input (i+1) | Input just beyond current level | Krashen (1982), Input Hypothesis |
| CEFR levels (A1–C2) | Standardized proficiency targeting | Council of Europe (2001) |
| Active recall & retrieval practice | Testing-effect learning design | Roediger & Karpicke (2006) |
| Task-based language teaching | Context-rich communicative tasks | Willis & Willis (2007), Nunan (2004) |

### Step 2: Map Intake to Required Frameworks

#### ALWAYS Include These Core Frameworks:

**CEFR levels (A1–C2)** — Required when:
- User specifies or implies any CEFR level (A1-C2)
- User mentions "beginner/intermediate/advanced"
- User wants a proficiency target
- Justification: Provides standardized progression structure and can-do statements

**Spaced repetition (Ebbinghaus / SM-2)** — Required when:
- Timeline involves vocabulary retention
- User needs to memorize vocabulary, phrases, or patterns
- Case type is "vocab" or "plan"
- Justification: Forgetting curve dictates optimal review scheduling; SM-2 algorithm is industry standard

**Krashen comprehensible input (i+1)** — Required when:
- User needs input materials (reading, listening)
- Timeline involves consumption of content
- Case type is "plan", "context", or "speaking"
- Justification: Input must be slightly above current level to acquire language efficiently

#### CONDITIONALLY Include These Frameworks:

**Active recall & retrieval practice** — Include when:
- User has explicit vocabulary memorization needs
- Case type is "vocab"
- User wants to improve retention
- Justification: Testing effect strengthens memory better than passive review

**Task-based language teaching** — Include when:
- Case type is "speaking" or "plan"
- User focuses on real-world communication
- User's goals are practical (travel, business)
- Justification: Contextual communicative tasks build functional proficiency

### Step 3: Select Framework Set by Case Type

#### For Plan (Complete Learning Plan)
Required: CEFR + Spaced repetition + Krashen (i+1) + Active recall + Task-based
All frameworks apply because comprehensive plans need proficiency structure, scheduling, input materials, retention practice, and communicative tasks.

#### For Vocab (SRS Vocabulary Scheduling)
Required: CEFR + Spaced repetition + Active recall
Focus on proficiency leveling and retention scheduling; i+1 and task-based are less relevant.

#### For Context (Current-Topic Lessons)
Required: CEFR + Krashen (i+1) + Task-based
Focus on appropriate input difficulty and contextual relevance; SRS and active recall are secondary.

#### For Speaking (Conversation Improvement)
Required: CEFR + Krashen (i+1) + Task-based + Active recall
Speaking requires input level calibration, communicative practice, and retrieval under pressure.

#### For Degraded Mode
Same as case_type would normally require, with explicit note that trend data is stale.

### Step 4: Justify Framework Selection
For each selected framework, provide:
- **Relevance statement**: How it connects to this specific user's goals
- **Application note**: How it will be used in scoring
- **Source citation**: Primary authoritative source

Framework justification template:
```markdown
**[Framework Name]** — [Why it applies to this case]
- Application: [How it guides the learning design]
- Source: [Primary citation]
```

### Step 5: Output Structured Framework Selection
Return to main harness with:

```yaml
selected_frameworks:
  - name: "[framework name]"
    relevance: "[why it applies to this user's case]"
    application: "[how it will be used in scoring]"
    source: "[primary authoritative citation]"
core_frameworks: [list of framework names]
optional_frameworks: [list of framework names if any]
framework_justification: "[overall rationale for the set]"
```

## Output Format
Return a structured result the parent harness (`main.md`) consumes in the next stage. The result MUST include at least the core frameworks (CEFR, Spaced repetition, Krashen i+1) unless the case type explicitly excludes them.

## Quality Gate
Before returning control to main harness, verify:
- [ ] All core frameworks applicable to case type are included
- [ ] Each framework has a clear relevance statement connecting it to the user's specific goals
- [ ] Each framework has an authoritative source citation
- [ ] The framework set is sufficient to score all dimensions (SRS, i+1, relevance, skills, retention)
- [ ] Framework exclusion is justified (if any were skipped)
- [ ] No framework is selected without clear application to the case

## Example Output

**Input (from sub-intake):**
```yaml
case_type: plan
target_language: Spanish
current_level: A1
target_level: B2
timeline: 6 months
study_capacity: 8 hours/week
skill_focus: [reading, listening, speaking]
specific_goals: travel fluency
```

**Output (from sub-framework-selector):**
```yaml
selected_frameworks:
  - name: "CEFR levels (A1–C2)"
    relevance: "User's progression from A1 to B2 requires standardized proficiency mapping"
    application: "Provides can-do statements and level-appropriate content selection"
    source: "Council of Europe (2001), Common European Framework of Reference for Languages"

  - name: "Spaced repetition (Ebbinghaus / SM-2)"
    relevance: "6-month timeline with vocabulary acquisition requires optimized review scheduling"
    application: "Will score SRS interval design and review load balance in scheduling dimension"
    source: "Ebbinghaus (1885), Memory: A Contribution to Experimental Psychology; SuperMemo SM-2 algorithm"

  - name: "Krashen comprehensible input (i+1)"
    relevance: "User needs reading and listening input at appropriate difficulty level"
    application: "Will score i+1 calibration to CEFR level in comprehensible input dimension"
    source: "Krashen (1982), Principles and Practice in Second Language Acquisition"

  - name: "Active recall & retrieval practice"
    relevance: "Vocabulary retention over 6 months benefits from testing effect"
    application: "Will score active recall integration in retention dimension"
    source: "Roediger & Karpicke (2006), Test Enhanced Learning"

  - name: "Task-based language teaching"
    relevance: "Travel fluency goal requires contextual communicative tasks"
    application: "Will score contextual relevance and task design in skill coverage dimension"
    source: "Willis & Willis (2007), Task-based Language Teaching"

core_frameworks:
  - "CEFR levels (A1–C2)"
  - "Spaced repetition (Ebbinghaus / SM-2)"
  - "Krashen comprehensible input (i+1)"

optional_frameworks:
  - "Active recall & retrieval practice"
  - "Task-based language teaching"

framework_justification: "For A1→B2 Spanish progression in 6 months, all five frameworks apply: CEFR structures the path, spaced repetition optimizes vocabulary retention, i+1 ensures appropriate input difficulty, active recall strengthens memory, and task-based teaching builds travel-focused communicative skills."
```

Proceeding to research stage.

## Notes for Main Harness
- This stage MUST complete before scoring — scoring engine relies on framework selection to ground its evaluations.
- Framework selection should be conservative: prefer the minimal set that fully covers the case.
- Source citations must be authoritative (peer-reviewed, official standards, or foundational texts).
