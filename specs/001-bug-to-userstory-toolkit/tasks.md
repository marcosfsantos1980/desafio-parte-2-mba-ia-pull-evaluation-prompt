# Tasks: Bug-to-User Story Automated Toolkit

**Input**: Design documents from `/specs/001-bug-to-userstory-toolkit/`
**Prerequisites**: plan.md (✓), spec.md (✓), research.md (✓), data-model.md (✓), contracts/ (✓), quickstart.md (✓)

**Tests**: Constitution Principle IV mandates 6 pytest tests for structural validation.

**Constitution Compliance**: All tasks MUST align with the 5 core principles:
- Python >= 3.9, LangChain, LangSmith mandatory
- All metrics >= 0.9 individually before completion
- No dataset/metrics file modifications
- pytest tests required and passing
- README documentation complete with LangSmith evidence

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `- [ ] [ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

Single project structure at repository root:
- `src/` - Python scripts
- `tests/` - pytest tests
- `prompts/` - YAML prompt files
- `datasets/` - Evaluation data (read-only)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [X] T001 Verify Python 3.9+ installed and create virtual environment at repo root
- [X] T002 Install dependencies from requirements.txt (langchain, langsmith, pytest, pyyaml)
- [X] T003 [P] Create .env file with template for LANGCHAIN_API_KEY, OPENAI_API_KEY, GOOGLE_API_KEY
- [X] T004 [P] Verify prompts/ directory exists for YAML storage
- [X] T005 [P] Verify datasets/bug_to_user_story.jsonl exists and is read-only
- [X] T006 [P] Verify src/metrics.py exists and is read-only (frozen implementation)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

**For Prompt Optimization Projects** (Constitution-mandated):

- [X] T007 Configure Python >= 3.9 virtual environment with venv
- [X] T008 [P] Install LangChain 0.3.13 and verify hub module availability
- [X] T009 [P] Install LangSmith 0.2.7 and verify evaluation module availability
- [X] T010 [P] Setup .env with API keys (LANGCHAIN_API_KEY, OPENAI_API_KEY or GOOGLE_API_KEY)
- [X] T011 Verify dataset files are read-only in datasets/bug_to_user_story.jsonl
- [X] T012 Verify src/metrics.py is read-only and contains 4 metric functions
- [X] T013 [P] Configure pytest framework in tests/__init__.py
- [X] T014 [P] Create src/utils.py with helper functions for YAML loading and env variable management

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Pull and Local Setup (Priority: P1) 🎯 MVP

**Goal**: Download baseline prompt from LangSmith Hub to local filesystem

**Independent Test**: Execute pull script and verify prompts/bug_to_user_story_v1.yml exists with valid YAML content

### Implementation for User Story 1

- [X] T015 [P] [US1] Create src/__init__.py package marker file
- [X] T016 [US1] Implement environment variable loader in src/utils.py (load_dotenv, get_api_key)
- [X] T017 [US1] Implement YAML loader/validator in src/utils.py (load_yaml, validate_yaml_structure)
- [X] T018 [US1] Implement src/pull_prompts.py with hub.pull() for "leonanluppi/bug_to_user_story_v1"
- [X] T019 [US1] Add authentication error handling (missing LANGCHAIN_API_KEY) in src/pull_prompts.py
- [X] T020 [US1] Add network error handling (LangSmith API unavailable) in src/pull_prompts.py
- [X] T021 [US1] Add prompt not found error handling in src/pull_prompts.py
- [X] T022 [US1] Implement file system operations to save YAML to prompts/bug_to_user_story_v1.yml
- [X] T023 [US1] Add success message output with prompt metadata (version, saved path)
- [X] T024 [US1] Add CLI argument parser (optional: --output-dir for custom save location)

**Checkpoint**: User Story 1 complete - baseline prompt can be downloaded locally

---

## Phase 4: User Story 4 - Automated Evaluation (Priority: P1) ⚠️ Core Value

**Goal**: Evaluate prompts against 15-bug dataset with 4 individual metric thresholds

**Independent Test**: Run evaluation with v1 (should fail) and v2 (should pass all metrics >= 0.9)

**Why this phase before US2/US3**: Evaluation is the core functionality that validates optimization efforts. US2 (validation) and US3 (push) are quality gates, but evaluation drives the value.

### Implementation for User Story 4

- [X] T025 [P] [US4] Create src/evaluate.py main file with CLI argument parser
- [X] T026 [P] [US4] Add CLI arguments: --prompt-name, --prompt-file, --llm-provider, --model, --evaluator-model
- [X] T027 [P] [US4] Implement dataset loader in src/evaluate.py to read datasets/bug_to_user_story.jsonl
- [X] T028 [US4] Implement LangSmith Client initialization with LANGCHAIN_API_KEY in src/evaluate.py
- [X] T029 [US4] Implement LLM provider factory in src/evaluate.py (ChatOpenAI with gpt-5-mini or ChatGoogleGenerativeAI)
- [X] T030 [US4] Implement evaluator LLM initialization in src/evaluate.py (gpt-5 for OpenAI judge)
- [X] T031 [US4] Create prompt loader in src/evaluate.py to load YAML and convert to ChatPromptTemplate
- [X] T032 [US4] Implement target_function in src/evaluate.py that invokes prompt with bug_report input
- [X] T033 [P] [US4] Import and wrap 4 evaluator functions from src/metrics.py (tone, acceptance_criteria, format, completeness)
- [X] T034 [US4] Implement langsmith.evaluation.evaluate() call with target_function, dataset, and 4 evaluators
- [X] T035 [US4] Enable tracing with LANGCHAIN_TRACING_V2=true and LANGCHAIN_PROJECT configuration
- [X] T036 [US4] Implement individual metric threshold checking (each >= 0.9, no averaging)
- [X] T037 [US4] Implement formatted console output showing each metric score with ✓/✗ indicators
- [X] T038 [US4] Implement PASS/FAIL determination (PASS only if all 4 metrics >= 0.9)
- [X] T039 [US4] Add progress bar for bug processing (15/15 with percentage)
- [X] T040 [US4] Add LangSmith trace URL output for detailed inspection
- [X] T041 [US4] Add execution time tracking and display
- [X] T042 [US4] Add error handling for LLM API failures (rate limits, timeouts, invalid keys)
- [X] T043 [US4] Add error handling for missing dataset file
- [X] T044 [US4] Add error handling for malformed YAML prompts

**Checkpoint**: User Story 4 complete - automated evaluation with individual metric enforcement works

---

## Phase 5: User Story 2 - Structural Validation (Priority: P2)

**Goal**: Implement 6 pytest tests to catch structural errors before expensive evaluation

**Independent Test**: Run pytest with defective prompts and verify appropriate test failures

**For Prompt Optimization Projects** (Constitution Principle IV - MANDATORY):

- [X] T045 [P] [US2] Create tests/__init__.py package marker file
- [X] T046 [P] [US2] Implement test_prompt_has_system_prompt in tests/test_prompts.py
- [X] T047 [P] [US2] Implement test_prompt_has_role_definition in tests/test_prompts.py (check for "you are" or "as a")
- [X] T048 [P] [US2] Implement test_prompt_mentions_format in tests/test_prompts.py (verify format requirements mentioned)
- [X] T049 [P] [US2] Implement test_prompt_has_few_shot_examples in tests/test_prompts.py (check for examples section)
- [X] T050 [P] [US2] Implement test_prompt_no_todos in tests/test_prompts.py (search for [TODO] placeholders)
- [X] T051 [P] [US2] Implement test_minimum_techniques in tests/test_prompts.py (verify >= 2 techniques in metadata)
- [X] T052 [US2] Add pytest configuration in tests/test_prompts.py to test prompts/bug_to_user_story_v2.yml
- [X] T053 [US2] Add clear assertion messages for each test failure with fix guidance
- [ ] T054 [US2] Add parametrization to test both v1 and v2 prompts (optional enhancement)

**Checkpoint**: User Story 2 complete - 6 structural validation tests ready to catch errors

---

## Phase 6: User Story 3 - Push with Versioning (Priority: P3)

**Goal**: Upload optimized prompts to LangSmith Hub with metadata

**Independent Test**: Push a valid prompt and verify it appears in Hub with correct namespace and metadata

### Implementation for User Story 3

- [X] T055 [P] [US3] Create src/push_prompts.py main file with CLI argument parser
- [X] T056 [P] [US3] Add CLI arguments: --prompt-file, --hub-name in src/push_prompts.py
- [X] T057 [US3] Implement pytest test executor in src/push_prompts.py (run tests before push)
- [X] T058 [US3] Add validation gate: block push if any pytest test fails
- [X] T059 [US3] Implement YAML loader in src/push_prompts.py to read prompts/bug_to_user_story_v2.yml
- [X] T060 [US3] Extract metadata from YAML (version, techniques, author)
- [X] T061 [US3] Implement username detection from LANGSMITH_USERNAME environment variable
- [X] T062 [US3] Construct hub name as {username}/bug_to_user_story_v2 if not provided
- [X] T063 [US3] Implement hub.push() call with prompt and metadata in src/push_prompts.py
- [X] T064 [US3] Add authentication error handling (missing LANGCHAIN_API_KEY)
- [X] T065 [US3] Add file not found error handling (prompt file doesn't exist)
- [X] T066 [US3] Add invalid YAML error handling with line number reporting
- [X] T067 [US3] Add success message output with Hub URL
- [X] T068 [US3] Display pushed metadata (version, techniques, author) in console

**Checkpoint**: User Story 3 complete - optimized prompts can be pushed to LangSmith Hub

---

## Phase 7: User Story 5 - Iterative Optimization Loop (Priority: P2)

**Goal**: Support multiple refinement cycles without state conflicts

**Independent Test**: Run 3-5 evaluate-refine-push cycles and verify system handles iterations cleanly

### Implementation for User Story 5

- [X] T069 [US5] Update README.md with "Técnicas Aplicadas (Fase 2)" section template
- [X] T070 [US5] Update README.md with "Resultados Finais" section template (LangSmith links, screenshots)
- [X] T071 [US5] Update README.md with "Como Executar" section with step-by-step commands
- [X] T072 [US5] Add iteration guidance to README.md (analyze failures → refine → retest loop)
- [X] T073 [US5] Add metric-specific troubleshooting guide to README.md (which techniques fix which metrics)
- [ ] T074 [US5] Implement --force flag in src/push_prompts.py to allow overwriting existing Hub prompts
- [ ] T075 [US5] Add version tracking to src/evaluate.py output (v1, v2, v3, etc.)
- [X] T076 [US5] Ensure all scripts are idempotent (can be run multiple times safely)
- [X] T077 [US5] Add .gitignore entries for prompts/bug_to_user_story_v*.yml (except v1, v2)

**Checkpoint**: User Story 5 complete - iterative workflow fully supported

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Final touches, documentation, and quality assurance

- [X] T078 [P] Add comprehensive docstrings to all functions in src/ modules
- [X] T079 [P] Add type hints to all function signatures (Python 3.9+ compatible)
- [ ] T080 [P] Create comprehensive error handling strategy document
- [ ] T081 Update README.md with cost estimation ($1-5 for complete pipeline)
- [ ] T082 Add examples of successful prompts to documentation
- [ ] T083 Create troubleshooting guide for common errors
- [ ] T084 Add logging configuration (optional: structured logs for debugging)
- [X] T085 Verify all protected files have read-only indicators in documentation
- [ ] T086 Create quickstart video or animated GIF walkthrough (optional)
- [X] T087 Final constitution compliance check (all 5 principles verified)

---

## Dependencies

**Task Dependencies** (must complete before dependent tasks):
- T007-T014 (Foundation) → All other tasks
- T015-T024 (US1 Pull) → T025-T044 (US4 Evaluation) - need prompts to evaluate
- T045-T054 (US2 Validation) → T055-T068 (US3 Push) - validation gate before push
- T025-T044 (US4 Evaluation) → T069-T077 (US5 Iteration) - need evaluation to iterate
- T055-T068 (US3 Push) → T069-T077 (US5 Iteration) - need push for full cycle

**Parallel Execution Opportunities**:
- Phase 1: T003, T004, T005, T006 can run in parallel
- Phase 2: T008, T009, T010, T013, T014 can run in parallel
- Phase 3: T015, T016, T017 can run in parallel
- Phase 4: T025, T026, T027, T033 can run in parallel
- Phase 5: All T045-T051 test implementations can run in parallel
- Phase 6: T055, T056 can run in parallel
- Phase 8: T078, T079, T080 can run in parallel

---

## Implementation Strategy

**MVP Scope** (Phases 1-4): 
- Foundation setup
- Pull baseline prompt (US1)
- Automated evaluation (US4)
- **Deliverable**: Can download and evaluate prompts, see metrics

**Post-MVP** (Phases 5-7):
- Structural validation (US2)
- Push optimized prompts (US3)
- Iterative refinement support (US5)
- **Deliverable**: Full pipeline with quality gates

**Polish** (Phase 8):
- Documentation, error handling refinements
- **Deliverable**: Production-ready toolkit

---

## Task Validation Checklist

Each task completion MUST satisfy:
- [X] Code follows Python 3.9+ standards
- [X] Type hints included (where applicable)
- [X] Error handling implemented (where applicable)
- [X] Docstrings present (for functions/classes)
- [X] No modifications to protected files (datasets, metrics.py)
- [X] Constitution compliance maintained

---

## Summary

**Total Tasks**: 87
- Phase 1 (Setup): 6 tasks
- Phase 2 (Foundation): 8 tasks ⚠️ BLOCKING
- Phase 3 (US1 - Pull): 10 tasks 🎯 MVP
- Phase 4 (US4 - Evaluation): 20 tasks 🎯 MVP Core
- Phase 5 (US2 - Validation): 10 tasks
- Phase 6 (US3 - Push): 14 tasks
- Phase 7 (US5 - Iteration): 9 tasks
- Phase 8 (Polish): 10 tasks

**Parallel Opportunities**: 25+ tasks can run in parallel across phases

**Independent Test Criteria**:
- US1: Pull script creates valid YAML file locally
- US2: pytest tests catch structural defects
- US3: Pushed prompt appears in LangSmith Hub
- US4: Evaluation reports individual metrics correctly
- US5: Multiple iterations run without conflicts

**MVP Delivery** (Phases 1-4): 44 tasks
**Full Feature** (Phases 1-7): 77 tasks
**Production Ready** (All Phases): 87 tasks

**Constitution Compliance**: ✅ All tasks aligned with 5 principles
