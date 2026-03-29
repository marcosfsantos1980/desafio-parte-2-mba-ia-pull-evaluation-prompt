# Implementation Plan: Bug-to-User Story Automated Toolkit

**Branch**: `001-bug-to-userstory-toolkit` | **Date**: 2026-01-26 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-bug-to-userstory-toolkit/spec.md`

## Summary

Develop an automated prompt engineering toolkit for converting bug reports to user stories through a complete pipeline of pull, optimization, validation, push, and evaluation. The system must enforce individual metric thresholds (>=0.9 for all 4 metrics), protect dataset integrity, and provide structural validation gates before expensive LLM evaluations.

## Technical Context

**Language/Version**: Python 3.9+  
**Primary Dependencies**: LangChain 0.3.13, LangSmith 0.2.7, langchain-openai 0.2.14, langchain-google-genai 2.0.8  
**Storage**: Local filesystem (YAML prompts in `prompts/`, JSONL dataset in `datasets/`)  
**Testing**: pytest 8.3.4  
**Target Platform**: Local development environment (macOS/Linux/Windows with Python 3.9+)  
**Project Type**: Single project (CLI scripts)  
**Performance Goals**: Evaluation completes in <3 minutes for 15 bugs; validation tests in <5 seconds  
**Constraints**: Dataset and metrics files are read-only; individual metrics must all be >=0.9 (no averaging)  
**Scale/Scope**: 15-bug evaluation dataset; 6 structural validation tests; 4 evaluation metrics  
**LLM Models**: gpt-5-mini for response generation, gpt-5 for evaluation (judge)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Principle I - Stack Tecnológico Estrito**:
- [x] Python >= 3.9 specified (Python 3.9+)
- [x] LangChain included in dependencies for prompt operations (langchain 0.3.13, hub module)
- [x] LangSmith included in dependencies for evaluations (langsmith 0.2.7)
- [x] YAML format confirmed for prompts (PyYAML 6.0.2)
- [x] LLM provider is OpenAI or Gemini (langchain-openai, langchain-google-genai)

**Principle II - Critérios de Aprovação Rígidos**:
- [x] All 4 evaluation metrics have individual >= 0.9 threshold gates (Tone, Acceptance Criteria, User Story Format, Completeness)
- [x] No metric averaging logic that masks individual failures (evaluation.py checks each metric separately)
- [x] LangSmith public tracing configured (evaluate function logs to LangSmith)

**Principle III - Integridade dos Dados**:
- [x] Dataset files marked read-only (datasets/bug_to_user_story.jsonl frozen)
- [x] Metrics implementation frozen (src/metrics.py no changes permitted)
- [x] Only prompt files and automation scripts in scope for edits (pull_prompts.py, push_prompts.py, evaluate.py, test_prompts.py)

**Principle IV - Qualidade e Testes**:
- [x] pytest configured as test framework (pytest 8.3.4 in requirements.txt)
- [x] All 6 required tests planned (system prompt, persona, format, few-shot, no-todos, techniques)
- [x] Test execution gates defined before push operations (tests run before push_prompts.py)

**Principle V - Documentação**:
- [x] README sections planned: "Técnicas Aplicadas", "Resultados Finais", "Como Executar"
- [x] LangSmith evidence collection strategy documented (public tracing, screenshots)
- [x] Minimum 2 prompt engineering techniques will be documented (Few-Shot, CoT, Role Prompting)

## Project Structure

### Documentation (this feature)

```text
specs/001-bug-to-userstory-toolkit/
├── spec.md              # Feature specification
├── plan.md              # This file
├── research.md          # Phase 0 output (research findings)
├── data-model.md        # Phase 1 output (entities and data structures)
├── quickstart.md        # Phase 1 output (setup and usage guide)
├── contracts/           # Phase 1 output (API/CLI interfaces)
│   └── cli-interface.md
└── checklists/
    └── requirements.md
```

### Source Code (repository root)

```text
mba-ia-pull-evaluation-prompt/
├── prompts/
│   ├── bug_to_user_story_v1.yml       # Downloaded baseline prompt
│   └── bug_to_user_story_v2.yml       # Optimized prompt (user-created)
│
├── src/
│   ├── __init__.py                    # Package initialization
│   ├── pull_prompts.py                # LangChain hub.pull() for baseline prompt
│   ├── push_prompts.py                # LangChain hub.push() with metadata/versioning
│   ├── evaluate.py                    # LangSmith evaluate() with 4 metrics
│   ├── metrics.py                     # FROZEN - 4 metric implementations
│   └── utils.py                       # Helper functions (YAML loading, env vars)
│
├── tests/
│   ├── __init__.py
│   └── test_prompts.py                # 6 pytest validation tests
│
├── datasets/
│   └── bug_to_user_story.jsonl        # FROZEN - 15 bug examples
│
├── .env                               # API keys (LANGCHAIN_API_KEY, OPENAI_API_KEY)
├── .env.example                       # Template for environment variables
├── requirements.txt                   # Python dependencies
└── README.md                          # Documentation with techniques and evidence
```

**Structure Decision**: Single project structure selected because this is a CLI toolkit without frontend/backend separation. All scripts are Python modules in `src/`, tests in `tests/`, prompts stored as YAML files in `prompts/`, and evaluation dataset frozen in `datasets/`. This follows standard Python project layout and aligns with the existing repository structure.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No violations detected. All constitution principles are satisfied by the planned architecture.

---

## Phase 0: Research

**Goal**: Resolve all unknowns from Technical Context and identify best practices for implementation

### Research Tasks

1. **LangChain Hub API Best Practices**
   - Research: How to properly use `hub.pull()` and `hub.push()` with authentication
   - Research: Metadata and tagging conventions for LangSmith Prompt Hub
   - Research: Error handling patterns for hub operations (auth failures, network errors)

2. **LangSmith Evaluation Framework**
   - Research: `langsmith.evaluation.evaluate()` function signature and parameters
   - Research: How to pass custom evaluator functions for the 4 metrics
   - Research: How to enable public tracing and access traces via LangSmith UI

3. **Prompt Engineering Techniques for Bug-to-User-Story**
   - Research: Few-Shot Learning examples for bug-to-user-story conversion
   - Research: Chain of Thought prompting patterns for structured output
   - Research: Role prompting best practices (Product Manager persona)

4. **Pytest Structural Validation Patterns**
   - Research: YAML parsing and validation patterns in pytest
   - Research: Parameterized tests for multiple prompt files
   - Research: Custom assertion messages for clear test failure feedback

5. **YAML Prompt Format Standards**
   - Research: LangChain expected YAML structure for prompts
   - Research: How to embed metadata (techniques, version) in YAML
   - Research: System vs user prompt section conventions

**Output**: research.md consolidating all findings with decisions, rationale, and alternatives considered

---

## Phase 1: Design & Contracts

**Prerequisites**: research.md complete

### Data Model

Define the core entities and their structures:

1. **Prompt**: YAML document structure with system/user sections, metadata, examples
2. **Bug Report**: JSONL entry structure from evaluation dataset
3. **User Story**: Expected output format with role, goal, benefit, acceptance criteria
4. **Evaluation Metric**: Score object (0.0-1.0) with name, value, threshold
5. **Evaluation Result**: Collection of 4 metrics with pass/fail determination

**Output**: data-model.md

### CLI Contracts

Define the command-line interfaces for each script:

1. **pull_prompts.py**: No arguments, uses .env for auth, outputs to prompts/bug_to_user_story_v1.yml
2. **push_prompts.py**: Optional --prompt-file argument, reads v2.yml by default, requires metadata in YAML
3. **evaluate.py**: Optional --prompt-name and --llm-provider arguments, outputs formatted report
4. **pytest tests/test_prompts.py**: Standard pytest invocation, discovers and runs all 6 tests

**Output**: contracts/cli-interface.md

### Quickstart Guide

Step-by-step instructions for:
1. Environment setup (Python 3.9+, venv, requirements.txt)
2. API key configuration (.env file)
3. Pull baseline prompt
4. Run initial evaluation (verify v1 fails)
5. Optimize prompt (manual process with techniques)
6. Run validation tests
7. Push optimized prompt
8. Run final evaluation (verify v2 passes)

**Output**: quickstart.md

### Agent Context Update

Run `.specify/scripts/bash/update-agent-context.sh copilot` to update Copilot-specific context file with:
- Python 3.9+ as language
- LangChain/LangSmith as primary frameworks
- pytest as test framework
- YAML as prompt format

---

## Phase 2: Constitution Re-Check (Post-Design)

**All principles remain satisfied after design phase:**

- Stack compliance: Python, LangChain, LangSmith confirmed in all designs
- Metrics enforcement: Individual thresholds validated in evaluation logic design
- Data integrity: Protected files clearly marked as read-only in structure
- Testing: 6 pytest tests fully specified in contracts
- Documentation: Quickstart guide created with all required sections

**Status**: ✅ Ready to proceed to implementation (Phase 3 - not covered by /speckit.plan)

---

## Dependencies

**External Services**:
- LangSmith Prompt Hub (for pull/push operations)
- OpenAI API (gpt-4o-mini, gpt-4o) or Google Gemini API (gemini-2.5-flash)

**Environment Variables** (.env):
```
LANGCHAIN_API_KEY=<langsmith_api_key>
OPENAI_API_KEY=<openai_api_key>
# OR
GOOGLE_API_KEY=<gemini_api_key>
```

**Python Packages** (requirements.txt):
- langchain==0.3.13
- langchain-core==0.3.28
- langsmith==0.2.7
- langchain-openai==0.2.14
- langchain-google-genai==2.0.8
- pytest==8.3.4
- python-dotenv==1.0.1
- pyyaml==6.0.2
- pydantic==2.10.4

---

## Risk Assessment

**High Risk**:
- LLM non-determinism may cause evaluation score variance across runs (Mitigation: Set temperature=0, use multiple runs for stability)
- LangSmith API rate limits during evaluation (Mitigation: Implement retry logic with exponential backoff)

**Medium Risk**:
- YAML formatting inconsistencies between manual edits and programmatic generation (Mitigation: Schema validation in utils.py)
- User confusion about which metrics failed during evaluation (Mitigation: Clear per-metric reporting in evaluate.py output)

**Low Risk**:
- Python version compatibility issues across environments (Mitigation: Specify >=3.9 in docs, test on multiple Python versions)
- Prompt Hub connectivity issues (Mitigation: Graceful error handling with actionable messages)

---

## Next Steps

1. Execute Phase 0 research to generate research.md
2. Execute Phase 1 design to generate data-model.md, contracts/, quickstart.md
3. Run `/speckit.tasks` to generate detailed implementation task list
4. Begin implementation starting with foundational infrastructure (venv, dependencies, .env setup)
5. Implement user stories in priority order (P1 first)
