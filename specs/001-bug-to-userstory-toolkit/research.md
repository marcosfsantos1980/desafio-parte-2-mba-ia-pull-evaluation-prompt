# Research: Bug-to-User Story Automated Toolkit

**Date**: 2026-01-26  
**Phase**: 0 - Research & Discovery  
**Purpose**: Resolve technical unknowns and establish implementation patterns

---

## 1. LangChain Hub API Best Practices

### Decision: Use hub.pull() and hub.push() with environment-based authentication

**Rationale**: LangChain provides a simple API for interacting with LangSmith Prompt Hub. The `hub.pull()` function downloads prompts by their full identifier (owner/name), and `hub.push()` uploads with versioning and metadata support.

**Implementation Pattern**:
```python
from langchain import hub
import os

# Pull requires LANGCHAIN_API_KEY in environment
prompt = hub.pull("leonanluppi/bug_to_user_story_v1")

# Push with metadata
hub.push(
    "username/bug_to_user_story_v2",
    prompt_object,
    metadata={"techniques": ["few-shot", "chain-of-thought"], "version": "2.0"}
)
```

**Error Handling**:
- `AuthenticationError`: Missing or invalid LANGCHAIN_API_KEY
- `ConnectionError`: Network issues or LangSmith API unavailable
- `NotFoundError`: Prompt identifier doesn't exist in hub

**Alternatives Considered**:
- Direct API calls to LangSmith REST API: Rejected due to unnecessary complexity
- Manual file downloads: Rejected due to lack of versioning and metadata

**Sources**:
- LangChain Hub documentation: https://python.langchain.com/docs/langsmith/hub
- LangSmith Python SDK: https://docs.smith.langchain.com/

---

## 2. LangSmith Evaluation Framework

### Decision: Use langsmith.evaluation.evaluate() with custom evaluator functions

**Rationale**: LangSmith's `evaluate()` function provides built-in support for custom metrics, tracing, and result logging. Each of the 4 metrics (Tone, Acceptance Criteria, User Story Format, Completeness) will be implemented as separate evaluator functions.

**Implementation Pattern**:
```python
from langsmith.evaluation import evaluate
from langsmith import Client

client = Client()

def tone_evaluator(run, example):
    """Evaluate tone professionalism (0.0-1.0)"""
    # Implementation from src/metrics.py
    return {"score": score}

# Run evaluation with multiple evaluators
results = evaluate(
    target_function,
    data="bug_to_user_story_dataset",
    evaluators=[tone_evaluator, acceptance_criteria_evaluator, 
                format_evaluator, completeness_evaluator],
    client=client
)
```

**Public Tracing**:
- Set `LANGCHAIN_TRACING_V2=true` in environment
- Set `LANGCHAIN_PROJECT="bug-to-userstory-eval"` for project organization
- Traces automatically published to LangSmith UI

**Individual Metric Enforcement**:
```python
# Check each metric individually (no averaging)
all_pass = all(
    metric["score"] >= 0.9 
    for metric in [tone_score, criteria_score, format_score, completeness_score]
)
```

**Alternatives Considered**:
- Manual evaluation loop: Rejected due to lack of tracing and logging
- Third-party evaluation frameworks: Rejected to maintain LangSmith integration

**Sources**:
- LangSmith Evaluation docs: https://docs.smith.langchain.com/evaluation
- Custom evaluators guide: https://docs.smith.langchain.com/evaluation/custom-evaluators

---

## 3. Prompt Engineering Techniques for Bug-to-User-Story

### Decision: Apply Few-Shot Learning, Chain of Thought, and Role Prompting

**Rationale**: These three techniques are well-suited for structured output generation tasks like bug-to-user-story conversion.

**Few-Shot Learning**:
- Provide 2-3 examples of bug reports converted to user stories
- Format: Input (bug) → Output (user story) pairs
- Improves format consistency and reduces hallucination

**Example**:
```yaml
examples:
  - input: |
      Bug: Login button not responding on mobile Safari
      Severity: High
    output: |
      As a mobile user
      I want to be able to tap the login button on Safari
      So that I can access my account from my iPhone
      
      Acceptance Criteria:
      - Login button responds to touch on iOS Safari
      - Button provides visual feedback on tap
      - Login process completes within 3 seconds
```

**Chain of Thought (CoT)**:
- Instruct the model to "think step by step"
- Break down the conversion process: identify user role → extract goal → determine benefit → define criteria
- Improves reasoning quality and reduces missing elements

**Role Prompting**:
- Define persona: "You are an experienced Product Manager converting bug reports to user stories"
- Establishes context and expected output quality
- Reduces tone inconsistencies

**Alternatives Considered**:
- Tree of Thought: Rejected as overkill for this structured task
- ReAct (Reasoning + Action): Rejected due to lack of external actions needed
- Zero-shot: Rejected due to poor baseline results (v1 prompt demonstrates this)

**Sources**:
- Prompt Engineering Guide: https://www.promptingguide.ai/
- Few-Shot Prompting: https://www.promptingguide.ai/techniques/fewshot
- Chain of Thought: https://www.promptingguide.ai/techniques/cot

---

## 4. Pytest Structural Validation Patterns

### Decision: Use PyYAML for parsing and pytest assertions for validation

**Rationale**: PyYAML provides robust YAML parsing, and pytest's assertion introspection provides clear failure messages.

**Implementation Pattern**:
```python
import yaml
import pytest

def test_prompt_has_system_prompt():
    with open("prompts/bug_to_user_story_v2.yml", "r") as f:
        prompt = yaml.safe_load(f)
    
    assert "system" in prompt, "Prompt missing 'system' section"
    assert prompt["system"].strip(), "System prompt is empty"

def test_prompt_has_role_definition():
    with open("prompts/bug_to_user_story_v2.yml", "r") as f:
        prompt = yaml.safe_load(f)
    
    system_text = prompt.get("system", "")
    assert "you are" in system_text.lower() or "as a" in system_text.lower(), \
        "System prompt missing role definition (e.g., 'You are a Product Manager')"
```

**Parameterized Tests**:
- Use `@pytest.mark.parametrize` to test both v1 and v2 prompts if needed
- Enables testing of multiple prompt files with same validation logic

**Custom Assertion Messages**:
- Include clear descriptions of what failed
- Provide guidance on how to fix (e.g., "Add few-shot examples in 'examples' section")

**Alternatives Considered**:
- JSON Schema validation: Rejected due to difficulty expressing semantic rules (role presence)
- Manual assertions without pytest: Rejected due to poor error reporting

**Sources**:
- Pytest documentation: https://docs.pytest.org/
- PyYAML documentation: https://pyyaml.org/wiki/PyYAMLDocumentation

---

## 5. YAML Prompt Format Standards

### Decision: Use LangChain's ChatPromptTemplate YAML schema

**Rationale**: LangChain expects prompts to follow a specific structure for compatibility with `ChatPromptTemplate.from_messages()`.

**Standard Structure**:
```yaml
_type: prompt
input_variables:
  - bug_report
metadata:
  version: "2.0"
  techniques:
    - few-shot
    - chain-of-thought
    - role-prompting
  author: "username"
messages:
  - role: system
    content: |
      You are an experienced Product Manager...
  
  - role: user
    content: |
      Examples:
      ...
      
      Now convert this bug report to a user story:
      {bug_report}
```

**Metadata Embedding**:
- Use `metadata` top-level key for techniques, version, author
- Enables test_minimum_techniques validation
- Provides context for LangSmith Hub browsing

**System vs User Prompts**:
- `system` message: Role definition, instructions, constraints
- `user` message: Examples, task description, input placeholder
- Separation improves model behavior (system sets context, user provides task)

**Alternatives Considered**:
- Custom YAML structure: Rejected due to LangChain incompatibility
- JSON format: Rejected per constitution requirement (YAML mandatory)
- Plain text with delimiters: Rejected due to lack of metadata support

**Sources**:
- LangChain Prompt Templates: https://python.langchain.com/docs/modules/model_io/prompts/
- YAML specification: https://yaml.org/spec/

---

## Summary of Decisions

| Area | Decision | Rationale |
|------|----------|-----------|
| Hub API | hub.pull() and hub.push() with env auth | Simple, versioned, metadata support |
| Evaluation | evaluate() with 4 custom evaluators | Built-in tracing, individual metric enforcement |
| Techniques | Few-Shot + CoT + Role Prompting | Proven patterns for structured output |
| Testing | PyYAML + pytest assertions | Robust parsing, clear error messages |
| Format | LangChain ChatPromptTemplate YAML | LangChain compatibility, metadata support |

---

## Technology Stack Confirmation

**Language**: Python 3.9+  
**Frameworks**: LangChain 0.3.13, LangSmith 0.2.7  
**LLM Providers**: OpenAI (gpt-5-mini for responses, gpt-5 for evaluation) or Gemini (gemini-2.5-flash)  
**Testing**: pytest 8.3.4  
**Format**: YAML (PyYAML 6.0.2)  
**Environment**: python-dotenv 1.0.1 for .env management

✅ All constitution requirements satisfied in research phase.
