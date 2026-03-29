# Data Model: Bug-to-User Story Automated Toolkit

**Date**: 2026-01-26  
**Phase**: 1 - Design  
**Purpose**: Define core entities, their structure, and relationships

---

## Entity Diagrams

```
┌─────────────────┐
│     Prompt      │
├─────────────────┤
│ - version       │
│ - messages[]    │
│ - metadata      │
│ - input_vars[]  │
└─────────────────┘
        │
        │ transforms
        ▼
┌─────────────────┐       ┌──────────────────┐
│   Bug Report    │──────▶│   User Story     │
├─────────────────┤       ├──────────────────┤
│ - title         │       │ - role           │
│ - description   │       │ - goal           │
│ - severity      │       │ - benefit        │
│ - context       │       │ - criteria[]     │
└─────────────────┘       └──────────────────┘
                                  │
                                  │ evaluated by
                                  ▼
                          ┌──────────────────┐
                          │ Evaluation Result│
                          ├──────────────────┤
                          │ - metrics[]      │
                          │ - passed         │
                          │ - run_id         │
                          └──────────────────┘
                                  │
                                  │ contains
                                  ▼
                          ┌──────────────────┐
                          │ Evaluation Metric│
                          ├──────────────────┤
                          │ - name           │
                          │ - score          │
                          │ - threshold      │
                          │ - passed         │
                          └──────────────────┘
```

---

## 1. Prompt

**Description**: A YAML document containing instructions for converting bug reports to user stories. Exists in two versions: v1 (baseline, low quality) and v2 (optimized).

**Structure** (YAML):
```yaml
_type: prompt
input_variables:
  - bug_report
metadata:
  version: string              # "1.0" or "2.0"
  techniques: list[string]     # ["few-shot", "chain-of-thought", "role-prompting"]
  author: string               # LangSmith username
  created: string              # ISO date
messages:
  - role: string               # "system" or "user"
    content: string            # Prompt text with optional {bug_report} placeholder
```

**Fields**:
- **_type**: Always "prompt" (LangChain convention)
- **input_variables**: List of placeholder names used in content (always ["bug_report"])
- **metadata.version**: Semantic version (v1 = "1.0", v2 = "2.0")
- **metadata.techniques**: Prompt engineering techniques applied (minimum 2 for v2)
- **metadata.author**: LangSmith username for attribution
- **messages**: Array of message objects with role and content

**Validation Rules**:
- v2 prompts MUST have at least 2 techniques in metadata
- System message MUST contain role definition (e.g., "You are a Product Manager")
- User message SHOULD contain few-shot examples
- Content MUST NOT contain [TODO] placeholders
- YAML MUST be valid and parseable by PyYAML

**State Transitions**:
1. **Nonexistent** → **Downloaded** (via pull_prompts.py from LangSmith Hub)
2. **Downloaded** → **Optimized** (manual editing by user)
3. **Optimized** → **Validated** (pytest tests pass)
4. **Validated** → **Published** (via push_prompts.py to LangSmith Hub)

**File Locations**:
- v1 baseline: `prompts/bug_to_user_story_v1.yml`
- v2 optimized: `prompts/bug_to_user_story_v2.yml`

---

## 2. Bug Report

**Description**: Input data representing a software defect requiring conversion to a user story. Sourced from frozen evaluation dataset.

**Structure** (JSONL):
```json
{
  "id": "string",              // Unique identifier (e.g., "BUG-001")
  "title": "string",           // Brief bug description
  "description": "string",     // Detailed explanation
  "severity": "string",        // "low" | "medium" | "high" | "critical"
  "context": "string",         // Additional context (browser, OS, steps to reproduce)
  "complexity": "string"       // "simple" | "medium" | "complex"
}
```

**Fields**:
- **id**: Unique identifier for traceability
- **title**: One-line summary (e.g., "Login button not working on mobile")
- **description**: Detailed explanation of the issue
- **severity**: Impact level (informational only, not used in evaluation)
- **context**: Environmental details (browser, OS, user actions)
- **complexity**: Dataset categorization (5 simple, 7 medium, 3 complex)

**Dataset Composition**:
- Total: 15 bug reports
- Simple: 5 (straightforward issues, single component)
- Medium: 7 (moderate complexity, multiple components)
- Complex: 3 (intricate issues, system-wide impact)

**Validation Rules**:
- File MUST NOT be modified (constitution principle III)
- File location: `datasets/bug_to_user_story.jsonl`
- Each line MUST be valid JSON
- All fields MUST be present and non-empty

---

## 3. User Story

**Description**: Output from prompt execution, representing the bug report in user story format. Evaluated against 4 quality metrics.

**Structure** (Plain Text):
```
As a [role]
I want to [goal]
So that [benefit]

Acceptance Criteria:
- [criterion 1]
- [criterion 2]
- [criterion 3]
```

**Fields**:
- **role**: User persona (e.g., "mobile user", "admin", "customer")
- **goal**: Desired functionality or behavior
- **benefit**: Value or reason for the feature
- **acceptance criteria**: List of testable conditions (minimum 2 recommended)

**Validation Rules** (via metrics):
- **Tone**: Professional, clear language (no jargon overload)
- **Acceptance Criteria**: Specific, testable, actionable statements
- **Format**: Follows "As a... I want... So that..." structure
- **Completeness**: All sections present (role, goal, benefit, criteria)

**Generation Context**:
```python
user_story = prompt.invoke({"bug_report": bug_data})
# Returns string containing formatted user story
```

---

## 4. Evaluation Metric

**Description**: A scored dimension assessing user story quality. Four metrics defined in frozen `src/metrics.py`.

**Structure** (Python dataclass):
```python
@dataclass
class EvaluationMetric:
    name: str                    # "tone" | "acceptance_criteria" | "format" | "completeness"
    score: float                 # 0.0 to 1.0
    threshold: float             # 0.9 (fixed per constitution)
    passed: bool                 # score >= threshold
    feedback: Optional[str]      # Explanation for score
```

**Metrics Definition**:

### 4.1 Tone Score
- **Purpose**: Evaluate professional language and clarity
- **Criteria**: 
  - Avoids technical jargon or overly complex terms
  - Uses clear, concise language
  - Maintains professional tone
- **Scoring**: LLM-based evaluation (0.0-1.0)

### 4.2 Acceptance Criteria Score
- **Purpose**: Assess quality of acceptance criteria
- **Criteria**:
  - Criteria are specific and testable
  - Each criterion is actionable
  - Criteria cover the core functionality
- **Scoring**: LLM-based evaluation (0.0-1.0)

### 4.3 User Story Format Score
- **Purpose**: Validate adherence to standard user story structure
- **Criteria**:
  - Follows "As a... I want... So that..." pattern
  - All three components present
  - Clear separation between sections
- **Scoring**: Pattern matching + LLM evaluation (0.0-1.0)

### 4.4 Completeness Score
- **Purpose**: Ensure all required elements are present
- **Criteria**:
  - Role is defined
  - Goal is stated
  - Benefit is explained
  - At least 2 acceptance criteria provided
- **Scoring**: Structural analysis + LLM validation (0.0-1.0)

**Validation Rules**:
- Metric implementations in `src/metrics.py` MUST NOT be modified
- Each metric MUST independently achieve >= 0.9 threshold
- Averaging metrics is NOT permitted (constitution principle II)

---

## 5. Evaluation Result

**Description**: Aggregate outcome of evaluating a prompt against the 15-bug dataset. Contains 4 metrics and overall pass/fail status.

**Structure** (Python dataclass):
```python
@dataclass
class EvaluationResult:
    prompt_name: str                      # "bug_to_user_story_v1" or "v2"
    run_id: str                           # LangSmith trace ID
    metrics: dict[str, EvaluationMetric]  # 4 metrics keyed by name
    passed: bool                          # all(m.passed for m in metrics)
    timestamp: datetime
    llm_provider: str                     # "openai" or "gemini"
    dataset_size: int                     # Always 15
```

**Fields**:
- **prompt_name**: Identifier for the evaluated prompt version
- **run_id**: LangSmith trace ID for detailed inspection
- **metrics**: Dictionary of 4 EvaluationMetric objects
- **passed**: True only if ALL 4 metrics individually >= 0.9
- **timestamp**: When evaluation completed
- **llm_provider**: Which LLM was used (for reproducibility)
- **dataset_size**: Number of bugs evaluated (always 15)

**Pass/Fail Logic**:
```python
result.passed = all(
    metric.score >= 0.9
    for metric in result.metrics.values()
)
```

**Output Format** (CLI):
```
Executando avaliação dos prompts...
================================
Prompt: bug_to_user_story_v2
- Tone: 0.94 ✓
- Acceptance Criteria: 0.91 ✓
- User Story Format: 0.96 ✓
- Completeness: 0.89 ✗
================================
Status: FALHOU - Completeness abaixo de 0.9

LangSmith Trace: https://smith.langchain.com/runs/abc123
```

---

## Relationships

1. **Prompt transforms Bug Report → User Story**
   - One prompt processes multiple bug reports (1:N)
   - Each bug report generates one user story (1:1)

2. **User Story evaluated by Evaluation Result**
   - One user story produces 4 metrics (1:4)
   - 15 user stories aggregate to 1 evaluation result (15:1)

3. **Evaluation Result contains Evaluation Metrics**
   - One result contains exactly 4 metrics (1:4)
   - Each metric is independent (no cross-dependencies)

4. **Prompt has State Transitions**
   - Nonexistent → Downloaded → Optimized → Validated → Published
   - v1 follows: Nonexistent → Downloaded only
   - v2 follows full cycle: Nonexistent → Downloaded → ... → Published

---

## Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                     PULL PHASE                              │
│  LangSmith Hub → pull_prompts.py → prompts/v1.yml          │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                 OPTIMIZATION PHASE (Manual)                 │
│  prompts/v1.yml → [User Edits] → prompts/v2.yml            │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                  VALIDATION PHASE                           │
│  prompts/v2.yml → test_prompts.py → [6 tests pass]         │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                     PUSH PHASE                              │
│  prompts/v2.yml → push_prompts.py → LangSmith Hub          │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                  EVALUATION PHASE                           │
│  datasets/*.jsonl + prompts/v2.yml → evaluate.py →         │
│  [4 metrics] → EvaluationResult → Console Report           │
└─────────────────────────────────────────────────────────────┘
```

---

## File Persistence

| Entity | Format | Location | Mutability |
|--------|--------|----------|------------|
| Prompt v1 | YAML | `prompts/bug_to_user_story_v1.yml` | Read-only after download |
| Prompt v2 | YAML | `prompts/bug_to_user_story_v2.yml` | User-editable |
| Bug Report | JSONL | `datasets/bug_to_user_story.jsonl` | Read-only (frozen) |
| Metrics | Python | `src/metrics.py` | Read-only (frozen) |
| Evaluation Result | Console | stdout | Ephemeral (logged to LangSmith) |

---

## Constitution Compliance

✅ **Data Integrity** (Principle III):
- Bug Report dataset is read-only
- Metrics implementations are frozen
- Only prompt files are user-editable

✅ **Metrics Enforcement** (Principle II):
- Evaluation Result enforces individual thresholds
- No averaging logic in pass/fail determination

✅ **Testing Requirements** (Principle IV):
- Prompt validation rules defined for 6 pytest tests
- Validation blocks push operations

✅ **Tech Stack** (Principle I):
- All entities compatible with Python 3.9+, LangChain, LangSmith
- YAML format for prompts, JSONL for datasets
