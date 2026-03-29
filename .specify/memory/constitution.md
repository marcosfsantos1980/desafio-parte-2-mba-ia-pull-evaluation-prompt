<!--
SYNC IMPACT REPORT - Constitution Update
=========================================
Version Change: Initial → 1.0.0
Date: 2026-01-26

PRINCIPLES ESTABLISHED:
1. Stack Tecnológico Estrito (Tech Stack Compliance)
2. Critérios de Aprovação Rígidos (Approval Criteria Enforcement)
3. Integridade dos Dados (Data Integrity)
4. Qualidade e Testes (Quality and Testing)
5. Documentação (Documentation Standards)

ADDED SECTIONS:
- Core Principles (all 5 principles)
- Evaluation Standards
- Development Workflow
- Governance

TEMPLATES REQUIRING ALIGNMENT:
✅ plan-template.md - Constitution Check section updated with all 5 principles as checklist gates
✅ spec-template.md - Success Criteria section updated with Constitution-Based Quality Gates
✅ tasks-template.md - Added prompt optimization foundation tasks and mandatory pytest tests
✅ checklist-template.md - Generic template, no constitution-specific updates needed
✅ agent-file-template.md - Generic template, no constitution-specific updates needed

FOLLOW-UP:
- Monitor compliance with 0.9 threshold across all 4 metrics
- Ensure all future prompts include LangSmith evidence documentation
- Verify test coverage before prompt submissions

RATIONALE:
This is the initial constitution (v1.0.0) establishing foundational principles
for a prompt engineering evaluation project using LangChain and LangSmith.
-->

# MBA-IA Pull Evaluation Prompt Constitution

## Core Principles

### I. Stack Tecnológico Estrito (Tech Stack Compliance)

**NON-NEGOTIABLE**: All code MUST be written in Python 3.9 or higher. The use of LangChain and LangSmith is MANDATORY for prompt management and evaluation. No alternative frameworks or languages are permitted for core functionality.

**Rationale**: Standardization on Python 3.9+ with LangChain/LangSmith ensures consistent evaluation methodologies, reproducible results, and compatibility with the course's learning objectives. This constraint eliminates tooling fragmentation and ensures all team members work within the same technical ecosystem.

**Requirements**:
- Python version >= 3.9 enforced in all environments
- LangChain MUST be used for prompt pull/push operations via hub module
- LangSmith MUST be used for all evaluations via Client and evaluation modules
- Prompt format MUST be YAML
- LLM providers limited to OpenAI (gpt-5-mini for responses, gpt-5 for evaluation) or Google Gemini (gemini-2.5-flash)

### II. Critérios de Aprovação Rígidos (Approval Criteria Enforcement)

**NON-NEGOTIABLE**: Prompt optimization is considered complete ONLY when ALL four evaluation metrics individually achieve a minimum score of 0.9 (90%). Average scores are insufficient; each metric must independently pass the threshold.

**Rationale**: Averaging masks weaknesses in specific dimensions. A prompt with 0.95 in three metrics but 0.65 in one critical metric represents a failure, not a success. Individual thresholds ensure comprehensive quality across all evaluation dimensions.

**Requirements**:
- Tone Score >= 0.9 (individually validated)
- Acceptance Criteria Score >= 0.9 (individually validated)
- User Story Format Score >= 0.9 (individually validated)
- Completeness Score >= 0.9 (individually validated)
- Iteration MUST continue until all four metrics pass
- Evaluation results MUST be recorded in LangSmith with public tracing

### III. Integridade dos Dados (Data Integrity)

**NON-NEGOTIABLE**: Evaluation datasets and metrics files provided in the project skeleton MUST NOT be altered. Only prompt files (`prompts/*.yml`) and automation scripts (`src/pull_prompts.py`, `src/push_prompts.py`, `src/evaluate.py`) may be modified.

**Rationale**: Dataset integrity ensures fair, reproducible evaluations. Modifying evaluation criteria or test cases to achieve passing scores invalidates the learning process and produces unreliable results that cannot be compared across iterations or team members.

**Protected Files**:
- `datasets/bug_to_user_story.jsonl` - Read-only, no modifications permitted
- `src/metrics.py` - Read-only, metric definitions frozen
- Evaluation dataset structure and content - No additions, deletions, or edits

**Permitted Modifications**:
- `prompts/bug_to_user_story_v1.yml` (after pull)
- `prompts/bug_to_user_story_v2.yml` (optimized version)
- `src/pull_prompts.py`, `src/push_prompts.py`, `src/evaluate.py`
- `tests/test_prompts.py` (test implementations)
- `README.md` (documentation)

### IV. Qualidade e Testes (Quality and Testing)

**NON-NEGOTIABLE**: All optimized prompts MUST be validated by unit tests via pytest before submission. Tests MUST verify the presence of system prompts, persona definitions, and few-shot examples. Tests must pass before prompts are pushed to LangSmith.

**Rationale**: Automated validation catches common prompt engineering errors (missing personas, absent examples, incomplete instructions) before deployment. This gate ensures prompts meet baseline structural requirements independent of evaluation metrics.

**Required Tests** (`tests/test_prompts.py`):
1. `test_prompt_has_system_prompt` - Verifies system prompt field exists and is non-empty
2. `test_prompt_has_role_definition` - Confirms persona definition (e.g., "You are a Product Manager")
3. `test_prompt_mentions_format` - Validates format requirements (Markdown, User Story standard)
4. `test_prompt_has_few_shot_examples` - Ensures presence of input/output examples
5. `test_prompt_no_todos` - Guarantees no `[TODO]` placeholders remain
6. `test_minimum_techniques` - Verifies at least 2 prompt engineering techniques documented in YAML metadata

**Test Execution**:
- Run `pytest tests/test_prompts.py` before every push
- All tests MUST pass (no skips, no xfails)
- Failed tests block push operations

### V. Documentação (Documentation Standards)

**NON-NEGOTIABLE**: The README MUST explicitly document the prompt engineering techniques utilized (e.g., Chain of Thought, Few-Shot Learning) and include evidence (links or screenshots) from LangSmith showing evaluation results and tracing.

**Rationale**: Documentation serves dual purposes: (1) demonstrates understanding of applied techniques, and (2) provides evidence of evaluation rigor. Without documentation, the optimization process is opaque and unreviewable.

**Required README Sections**:

**A. "Técnicas Aplicadas (Fase 2)"**:
- List of advanced techniques applied (minimum 2)
- Justification for each technique selection
- Practical examples showing technique application in prompts

**B. "Resultados Finais"**:
- Public LangSmith dashboard link displaying evaluations
- Screenshots of evaluation scores (all 4 metrics >= 0.9)
- Comparative table: v1 (poor) vs v2 (optimized) prompts with metric deltas

**C. "Como Executar"**:
- Clear, step-by-step execution instructions
- Prerequisites and dependencies (Python version, venv setup, API keys)
- Commands for each project phase (pull, optimize, push, evaluate)

**Evidence Requirements**:
- LangSmith links MUST be public or include screenshots
- Tracing MUST show detailed execution for at least 3 examples
- Dataset used MUST be visible (>= 15 examples for bug-to-user-story task)

## Evaluation Standards

**Metrics Implementation**:
- All 4 metrics defined in `src/metrics.py` remain frozen
- Metric calculation logic MUST NOT be modified
- Evaluation runs MUST use LangSmith's `evaluate` function
- Results MUST be logged to LangSmith with public visibility

**Iteration Expectations**:
- Expect 3-5 iterations to achieve all metrics >= 0.9
- Each iteration MUST be documented with metric changes
- Use LangSmith tracing as primary debugging tool
- Failed iterations provide learning opportunities, not penalties

## Development Workflow

**Phase 1: Pull**
1. Configure `.env` with LANGCHAIN_API_KEY and OPENAI_API_KEY (or GOOGLE_API_KEY)
2. Execute `python src/pull_prompts.py` to fetch initial prompts from LangSmith Hub
3. Verify `prompts/bug_to_user_story_v1.yml` exists and is valid YAML

**Phase 2: Optimize**
1. Analyze baseline prompt structure and identify weaknesses
2. Apply minimum 2 prompt engineering techniques (Few-Shot, CoT, Role Prompting, etc.)
3. Create optimized version in `prompts/bug_to_user_story_v2.yml`
4. Document techniques and rationale in README

**Phase 3: Validate**
1. Implement all 6 required tests in `tests/test_prompts.py`
2. Run `pytest tests/test_prompts.py` - all tests MUST pass
3. If tests fail, revise prompt and retest before proceeding

**Phase 4: Push & Evaluate**
1. Execute `python src/push_prompts.py` to upload optimized prompt to LangSmith
2. Run `python src/evaluate.py` to measure performance across all 4 metrics
3. Review LangSmith dashboard for detailed tracing

**Phase 5: Iterate**
1. If ANY metric < 0.9, analyze failures in LangSmith tracing
2. Identify specific prompt weaknesses causing metric failures
3. Refine prompt and repeat from Phase 3
4. Continue until ALL metrics >= 0.9

## Governance

**Amendment Procedure**:
- Constitution changes require documented rationale
- Version increments follow semantic versioning (MAJOR.MINOR.PATCH)
- Amendments MUST propagate to dependent templates (plan, spec, tasks)
- Stakeholder approval required for MAJOR version changes

**Versioning Policy**:
- MAJOR: Backward-incompatible principle removals or redefinitions (e.g., removing tech stack requirement)
- MINOR: New principles added or existing principles materially expanded (e.g., adding security requirements)
- PATCH: Clarifications, wording improvements, typo fixes (e.g., rephrasing rationale)

**Compliance Review**:
- All pull requests MUST reference this constitution in PR description
- Code reviews MUST verify adherence to all 5 core principles
- Non-compliant submissions require revision before merge
- Constitution violations MUST be justified in writing with approval chain

**Tooling & Support**:
- Use `.specify/templates/` for consistent spec/plan/task generation
- Leverage LangSmith tracing for debugging prompt behavior
- Consult `README.md` for execution guidance
- Reference this constitution for all architectural decisions

**Version**: 1.0.0 | **Ratified**: 2026-01-26 | **Last Amended**: 2026-01-26
