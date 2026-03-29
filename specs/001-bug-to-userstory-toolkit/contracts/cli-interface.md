# CLI Interface Contracts

**Date**: 2026-01-26  
**Phase**: 1 - Design  
**Purpose**: Define command-line interfaces for all executable scripts

---

## 1. pull_prompts.py

**Purpose**: Download baseline prompt from LangSmith Prompt Hub to local filesystem.

### Usage

```bash
python src/pull_prompts.py
```

### Arguments

None. All configuration via environment variables.

### Environment Variables (Required)

- `LANGCHAIN_API_KEY`: LangSmith API key for authentication

### Output

- **File**: `prompts/bug_to_user_story_v1.yml`
- **Stdout**: Success message with prompt metadata
  ```
  ✓ Successfully pulled prompt: leonanluppi/bug_to_user_story_v1
  Version: 1.0
  Saved to: prompts/bug_to_user_story_v1.yml
  ```

### Exit Codes

- `0`: Success
- `1`: Authentication error (missing or invalid LANGCHAIN_API_KEY)
- `2`: Network error (LangSmith API unavailable)
- `3`: Not found error (prompt doesn't exist in hub)
- `4`: File system error (cannot write to prompts/ directory)

### Error Messages

```bash
# Missing API key
Error: LANGCHAIN_API_KEY not found in environment
Please set it in your .env file or export it:
  export LANGCHAIN_API_KEY=your_key_here

# Prompt not found
Error: Prompt 'leonanluppi/bug_to_user_story_v1' not found in LangSmith Hub
Please check the prompt identifier and try again.

# Network error
Error: Failed to connect to LangSmith API
Please check your internet connection and try again.
```

### Example Session

```bash
$ python src/pull_prompts.py
Connecting to LangSmith Hub...
Pulling prompt: leonanluppi/bug_to_user_story_v1
✓ Successfully pulled prompt: leonanluppi/bug_to_user_story_v1
Version: 1.0
Saved to: prompts/bug_to_user_story_v1.yml

$ ls prompts/
bug_to_user_story_v1.yml
```

---

## 2. push_prompts.py

**Purpose**: Upload optimized prompt to LangSmith Prompt Hub with versioning and metadata.

### Usage

```bash
# Default: push prompts/bug_to_user_story_v2.yml
python src/push_prompts.py

# Custom prompt file
python src/push_prompts.py --prompt-file prompts/custom_prompt.yml

# Specify custom hub name
python src/push_prompts.py --hub-name myusername/bug_to_user_story_v3
```

### Arguments

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--prompt-file` | str | No | `prompts/bug_to_user_story_v2.yml` | Path to YAML prompt file |
| `--hub-name` | str | No | `{username}/bug_to_user_story_v2` | LangSmith Hub identifier |

### Environment Variables (Required)

- `LANGCHAIN_API_KEY`: LangSmith API key for authentication
- `LANGSMITH_USERNAME`: Username for hub namespace (used in default --hub-name)

### Preconditions

- Prompt file MUST exist and contain valid YAML
- Prompt MUST pass all 6 pytest validation tests
- Metadata MUST include at least 2 techniques

### Output

- **Stdout**: Success message with Hub URL
  ```
  Running validation tests...
  ✓ All tests passed (6/6)
  
  Pushing prompt to LangSmith Hub...
  ✓ Successfully pushed prompt: username/bug_to_user_story_v2
  View in Hub: https://smith.langchain.com/hub/username/bug_to_user_story_v2
  
  Metadata:
  - Version: 2.0
  - Techniques: few-shot, chain-of-thought, role-prompting
  - Author: username
  ```

### Exit Codes

- `0`: Success
- `1`: Validation tests failed (pytest errors)
- `2`: Authentication error (missing or invalid LANGCHAIN_API_KEY)
- `3`: File not found error (prompt file doesn't exist)
- `4`: Invalid YAML error (malformed prompt file)
- `5`: Network error (LangSmith API unavailable)

### Error Messages

```bash
# Validation failure
Error: Prompt validation failed (3/6 tests passed)
Failed tests:
  - test_prompt_has_few_shot_examples
  - test_prompt_has_role_definition
  - test_minimum_techniques

Please fix the prompt and run pytest tests/test_prompts.py for details.

# Missing metadata
Error: Prompt metadata missing required 'techniques' field
Add at least 2 techniques to metadata section in YAML.

# Invalid YAML
Error: Failed to parse YAML file: prompts/bug_to_user_story_v2.yml
Line 12: unexpected indent
Please fix YAML syntax and try again.
```

### Example Session

```bash
$ python src/push_prompts.py
Running validation tests...
✓ All tests passed (6/6)

Pushing prompt to LangSmith Hub...
✓ Successfully pushed prompt: mfs-dev-mba/bug_to_user_story_v2
View in Hub: https://smith.langchain.com/hub/mfs-dev-mba/bug_to_user_story_v2

Metadata:
- Version: 2.0
- Techniques: few-shot, chain-of-thought, role-prompting
- Author: mfs-dev-mba
```

---

## 3. evaluate.py

**Purpose**: Run automated evaluation of prompt against 15-bug dataset with 4 quality metrics.

### Usage

```bash
# Default: evaluate prompts/bug_to_user_story_v2.yml with OpenAI
python src/evaluate.py

# Evaluate v1 baseline
python src/evaluate.py --prompt-name bug_to_user_story_v1

# Use Gemini instead of OpenAI
python src/evaluate.py --llm-provider gemini

# Custom prompt file
python src/evaluate.py --prompt-file prompts/custom_prompt.yml

# Specify LLM model
python src/evaluate.py --model gpt-4o
```

### Arguments

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--prompt-name` | str | No | `bug_to_user_story_v2` | Base name (without .yml) |
| `--prompt-file` | str | No | `prompts/{prompt-name}.yml` | Full path to prompt file |
| `--llm-provider` | str | No | `openai` | LLM provider: `openai` or `gemini` |
| `--model` | str | No | `gpt-5-mini` (OpenAI)<br>`gemini-2.5-flash` (Gemini) | Specific model name for responses |
| `--evaluator-model` | str | No | `gpt-5` (OpenAI)<br>`gemini-2.5-flash` (Gemini) | Model for evaluation (judge) |

### Environment Variables (Required)

- `LANGCHAIN_API_KEY`: LangSmith API key for tracing
- `OPENAI_API_KEY`: Required if `--llm-provider openai` (default)
- `GOOGLE_API_KEY`: Required if `--llm-provider gemini`

### Optional Environment Variables

- `LANGCHAIN_TRACING_V2=true`: Enable tracing (default: true)
- `LANGCHAIN_PROJECT`: Project name in LangSmith (default: "bug-to-userstory-eval")

### Output

**Stdout**: Formatted evaluation report

```
Executando avaliação dos prompts...
Dataset: datasets/bug_to_user_story.jsonl (15 bugs)
Prompt: bug_to_user_story_v2
LLM: gpt-5-mini (OpenAI)
Evaluator: gpt-5

Processando bugs: [████████████████████] 15/15 (100%)

================================
Resultados da Avaliação
================================
Prompt: bug_to_user_story_v2

Métricas Individuais:
- Tone:                 0.94 ✓ (>= 0.9)
- Acceptance Criteria:  0.91 ✓ (>= 0.9)
- User Story Format:    0.96 ✓ (>= 0.9)
- Completeness:         0.92 ✓ (>= 0.9)

Média Geral: 0.93

================================
Status: APROVADO ✓
Todas as 4 métricas atingiram o limiar mínimo de 0.9
================================

LangSmith Trace: https://smith.langchain.com/projects/p/abc123/r/run456
View detailed traces and outputs in LangSmith dashboard.

Tempo de execução: 2m 34s
```

### Exit Codes

- `0`: Evaluation completed successfully (regardless of pass/fail)
- `1`: File not found error (prompt or dataset missing)
- `2`: Authentication error (missing API keys)
- `3`: LLM API error (rate limit, timeout, invalid key)
- `4`: Invalid YAML error (malformed prompt)

### Error Messages

```bash
# Missing dataset
Error: Dataset file not found: datasets/bug_to_user_story.jsonl
This file should be present in the repository skeleton.

# API key missing
Error: OPENAI_API_KEY not found in environment
Please set it in your .env file or export it:
  export OPENAI_API_KEY=your_key_here

# Rate limit
Error: OpenAI API rate limit exceeded
Please wait 60 seconds and try again, or use --llm-provider gemini

# Evaluation failure
Warning: Some bugs failed to process (3/15 timeouts)
Continuing with partial results...
```

### Example Session (Pass)

```bash
$ python src/evaluate.py
Executando avaliação dos prompts...
Dataset: datasets/bug_to_user_story.jsonl (15 bugs)
Prompt: bug_to_user_story_v2
LLM: gpt-4o-mini (OpenAI)

Processando bugs: [████████████████████] 15/15 (100%)

================================
Resultados da Avaliação
================================
Prompt: bug_to_user_story_v2

Métricas Individuais:
- Tone:                 0.94 ✓
- Acceptance Criteria:  0.91 ✓
- User Story Format:    0.96 ✓
- Completeness:         0.92 ✓

================================
Status: APROVADO ✓
Todas as 4 métricas atingiram o limiar mínimo de 0.9
================================

LangSmith: https://smith.langchain.com/projects/p/abc123/r/run456
```

### Example Session (Fail)

```bash
$ python src/evaluate.py --prompt-name bug_to_user_story_v1
Executando avaliação dos prompts...
Dataset: datasets/bug_to_user_story.jsonl (15 bugs)
Prompt: bug_to_user_story_v1

Processando bugs: [████████████████████] 15/15 (100%)

================================
Resultados da Avaliação
================================
Prompt: bug_to_user_story_v1

Métricas Individuais:
- Tone:                 0.45 ✗ (< 0.9)
- Acceptance Criteria:  0.52 ✗ (< 0.9)
- User Story Format:    0.83 ✗ (< 0.9)
- Completeness:         0.67 ✗ (< 0.9)

================================
Status: FALHOU ✗
4 métricas abaixo do limiar de 0.9
================================

Próximos passos:
1. Revise o prompt aplicando técnicas de prompt engineering
2. Execute pytest tests/test_prompts.py para validação estrutural
3. Execute python src/push_prompts.py para atualizar no Hub
4. Execute python src/evaluate.py novamente

LangSmith: https://smith.langchain.com/projects/p/abc123/r/run789
```

---

## 4. pytest tests/test_prompts.py

**Purpose**: Run structural validation tests on prompt YAML files.

### Usage

```bash
# Run all 6 tests
pytest tests/test_prompts.py

# Run with verbose output
pytest tests/test_prompts.py -v

# Run specific test
pytest tests/test_prompts.py::test_prompt_has_system_prompt

# Run with output capture disabled (see print statements)
pytest tests/test_prompts.py -s
```

### Arguments

Standard pytest arguments apply. No custom arguments.

### Environment Variables

None required.

### Test Cases

1. `test_prompt_has_system_prompt`: Verifies system section exists and is non-empty
2. `test_prompt_has_role_definition`: Confirms persona (e.g., "You are a Product Manager")
3. `test_prompt_mentions_format`: Validates format requirements mentioned in prompt
4. `test_prompt_has_few_shot_examples`: Ensures presence of input/output examples
5. `test_prompt_no_todos`: Guarantees no `[TODO]` placeholders
6. `test_minimum_techniques`: Verifies at least 2 techniques in metadata

### Output

**All tests pass**:
```bash
$ pytest tests/test_prompts.py -v
========================= test session starts ==========================
collected 6 items

tests/test_prompts.py::test_prompt_has_system_prompt PASSED      [ 16%]
tests/test_prompts.py::test_prompt_has_role_definition PASSED    [ 33%]
tests/test_prompts.py::test_prompt_mentions_format PASSED        [ 50%]
tests/test_prompts.py::test_prompt_has_few_shot_examples PASSED  [ 66%]
tests/test_prompts.py::test_prompt_no_todos PASSED               [ 83%]
tests/test_prompts.py::test_minimum_techniques PASSED            [100%]

========================== 6 passed in 0.12s ===========================
```

**Some tests fail**:
```bash
$ pytest tests/test_prompts.py -v
========================= test session starts ==========================
collected 6 items

tests/test_prompts.py::test_prompt_has_system_prompt PASSED      [ 16%]
tests/test_prompts.py::test_prompt_has_role_definition FAILED    [ 33%]
tests/test_prompts.py::test_prompt_mentions_format PASSED        [ 50%]
tests/test_prompts.py::test_prompt_has_few_shot_examples FAILED  [ 66%]
tests/test_prompts.py::test_prompt_no_todos PASSED               [ 83%]
tests/test_prompts.py::test_minimum_techniques FAILED            [100%]

=========================== FAILURES ===================================
______________ test_prompt_has_role_definition _________________________

    def test_prompt_has_role_definition():
        with open("prompts/bug_to_user_story_v2.yml", "r") as f:
            prompt = yaml.safe_load(f)
        
        system_text = prompt.get("messages", [{}])[0].get("content", "")
>       assert "you are" in system_text.lower() or "as a" in system_text.lower(), \
            "System prompt missing role definition (e.g., 'You are a Product Manager')"
E       AssertionError: System prompt missing role definition

______________ test_prompt_has_few_shot_examples ______________________
...

======================== 3 failed, 3 passed in 0.24s ===================
```

### Exit Codes

- `0`: All tests passed
- `1`: One or more tests failed

---

## Contract Summary

| Script | Primary Purpose | Key Input | Key Output | Success Indicator |
|--------|----------------|-----------|------------|-------------------|
| pull_prompts.py | Download baseline | LangSmith Hub | prompts/v1.yml | Exit code 0 |
| push_prompts.py | Upload optimized | prompts/v2.yml | LangSmith Hub URL | Exit code 0 + pytest pass |
| evaluate.py | Quality assessment | prompts/*.yml + dataset | Metrics report | All 4 metrics >= 0.9 |
| pytest | Structural validation | prompts/v2.yml | Test results | 6/6 tests passed |

---

## Integration Flow

```bash
# 1. Pull baseline
$ python src/pull_prompts.py
✓ Downloaded prompts/bug_to_user_story_v1.yml

# 2. [Manual] Edit prompts/bug_to_user_story_v2.yml

# 3. Validate structure
$ pytest tests/test_prompts.py
✓ 6/6 tests passed

# 4. Push optimized
$ python src/push_prompts.py
✓ Pushed to LangSmith Hub

# 5. Evaluate quality
$ python src/evaluate.py
✓ APROVADO - All metrics >= 0.9
```

---

## Constitution Compliance

✅ **Stack Compliance** (Principle I):
- All scripts use Python 3.9+
- LangChain hub operations in pull/push
- LangSmith evaluate in evaluate.py
- YAML format enforced

✅ **Metrics Enforcement** (Principle II):
- evaluate.py reports individual metrics
- Pass requires ALL 4 >= 0.9

✅ **Data Integrity** (Principle III):
- No scripts modify datasets or metrics.py
- Only prompts/*.yml are writable

✅ **Testing** (Principle IV):
- pytest execution required before push
- 6 structural validation tests defined

✅ **Documentation** (Principle V):
- Clear usage examples
- Error messages guide user actions
