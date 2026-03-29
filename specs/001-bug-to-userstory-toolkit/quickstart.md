# Quickstart Guide: Bug-to-User Story Toolkit

**Date**: 2026-01-26  
**Version**: 1.0  
**Estimated Time**: 30-60 minutes for complete pipeline

---

## Overview

This guide walks you through the complete workflow of optimizing bug-to-user-story prompts using automated evaluation. You'll download a baseline prompt, optimize it with prompt engineering techniques, validate it, and evaluate its quality against 4 metrics.

**Pipeline Steps**:
1. Environment Setup (5 min)
2. Pull Baseline Prompt (2 min)
3. Run Initial Evaluation (5 min) - Verify v1 fails
4. Optimize Prompt (20-30 min) - Manual refactoring
5. Validate Structure (1 min) - pytest tests
6. Push Optimized Prompt (2 min)
7. Run Final Evaluation (5 min) - Verify v2 passes

---

## Prerequisites

- **Python**: 3.9 or higher
- **Operating System**: macOS, Linux, or Windows with bash/zsh
- **API Keys**:
  - LangSmith API key (get from https://smith.langchain.com/settings)
  - OpenAI API key (get from https://platform.openai.com/api-keys)
  - OR Google API key for Gemini (get from https://aistudio.google.com/app/apikey)
- **Git**: For cloning the repository
- **Text Editor**: VS Code, Sublime, or any YAML-compatible editor

---

## Step 1: Environment Setup (5 min)

### 1.1 Clone Repository

```bash
git clone https://github.com/yourusername/mba-ia-pull-evaluation-prompt.git
cd mba-ia-pull-evaluation-prompt
```

### 1.2 Verify Python Version

```bash
python3 --version
# Should output: Python 3.9.x or higher
```

If Python 3.9+ is not installed, download from https://python.org

### 1.3 Create Virtual Environment

```bash
# Create venv
python3 -m venv venv

# Activate venv
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate

# Verify activation (prompt should show (venv))
which python
# Should output: /path/to/project/venv/bin/python
```

### 1.4 Install Dependencies

```bash
pip install -r requirements.txt

# Verify installations
pip list | grep langchain
# Should show: langchain, langchain-core, langchain-openai, etc.
```

### 1.5 Configure API Keys

```bash
# Copy example environment file
cp .env.example .env

# Edit .env file with your API keys
nano .env
# OR
code .env
```

**Add your keys to .env**:
```bash
# Required for all operations
LANGCHAIN_API_KEY=lsv2_pt_your_langsmith_key_here

# Required for OpenAI (default)
OPENAI_API_KEY=sk-your_openai_key_here

# OR Required for Gemini (alternative)
GOOGLE_API_KEY=your_gemini_key_here

# Optional: Enable tracing (default: true)
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=bug-to-userstory-eval
```

**Save and verify**:
```bash
# Load environment variables
source .env  # On macOS/Linux
# OR
set -a; source .env; set +a  # Alternative method

# Verify (should NOT show actual key)
echo $LANGCHAIN_API_KEY | head -c 10
# Should output: lsv2_pt_ab (first 10 chars)
```

---

## Step 2: Pull Baseline Prompt (2 min)

Download the baseline low-quality prompt from LangSmith Prompt Hub.

```bash
python src/pull_prompts.py
```

**Expected Output**:
```
Connecting to LangSmith Hub...
Pulling prompt: leonanluppi/bug_to_user_story_v1
✓ Successfully pulled prompt: leonanluppi/bug_to_user_story_v1
Version: 1.0
Saved to: prompts/bug_to_user_story_v1.yml
```

**Verify File Created**:
```bash
ls -lh prompts/
# Should show: bug_to_user_story_v1.yml

cat prompts/bug_to_user_story_v1.yml
# Should display YAML content with system and user sections
```

**Troubleshooting**:
- **Error: LANGCHAIN_API_KEY not found**: Make sure you ran `source .env` or restart terminal
- **Error: Prompt not found**: Verify the prompt identifier is correct
- **Network error**: Check internet connection

---

## Step 3: Run Initial Evaluation (5 min)

Evaluate the baseline v1 prompt to establish a performance benchmark. This should FAIL to demonstrate the need for optimization.

```bash
python src/evaluate.py --prompt-name bug_to_user_story_v1
```

**Expected Output** (metrics should be < 0.9):
```
Executando avaliação dos prompts...
Dataset: datasets/bug_to_user_story.jsonl (15 bugs)
Prompt: bug_to_user_story_v1
LLM: gpt-5-mini (OpenAI)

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

LangSmith Trace: https://smith.langchain.com/projects/p/abc123/r/run789
Tempo de execução: 2m 15s
```

**What This Means**:
- The baseline prompt performs poorly across all 4 metrics
- This establishes the need for optimization
- Click the LangSmith trace link to see detailed outputs

**Troubleshooting**:
- **Error: OPENAI_API_KEY not found**: Add OpenAI key to .env and reload
- **Rate limit error**: Wait 60 seconds or switch to Gemini with `--llm-provider gemini`
- **Timeout errors**: Normal for a few bugs; evaluation continues with partial results

---

## Step 4: Optimize Prompt (20-30 min)

This is the **manual creative step** where you apply prompt engineering techniques.

### 4.1 Copy Baseline to v2

```bash
cp prompts/bug_to_user_story_v1.yml prompts/bug_to_user_story_v2.yml
```

### 4.2 Open v2 in Editor

```bash
code prompts/bug_to_user_story_v2.yml
# OR
nano prompts/bug_to_user_story_v2.yml
```

### 4.3 Apply Prompt Engineering Techniques

**Technique 1: Role Prompting**
```yaml
messages:
  - role: system
    content: |
      You are an experienced Product Manager with 10+ years specializing in 
      agile software development and user story creation. Your expertise is in
      translating technical bug reports into clear, actionable user stories.
```

**Technique 2: Chain of Thought (CoT)**
```yaml
      When converting bugs to user stories, think step by step:
      1. Identify the affected user persona from the bug context
      2. Extract the desired outcome (what should work)
      3. Determine the user benefit (why it matters)
      4. Define specific, testable acceptance criteria
```

**Technique 3: Few-Shot Learning**
```yaml
  - role: user
    content: |
      Here are examples of excellent bug-to-user-story conversions:
      
      Example 1:
      Bug: Login button not responding on mobile Safari
      Severity: High
      
      User Story:
      As a mobile user
      I want to be able to tap the login button on Safari
      So that I can access my account from my iPhone
      
      Acceptance Criteria:
      - Login button responds to touch events on iOS Safari
      - Button provides visual feedback (highlight) when tapped
      - Login process completes within 3 seconds of successful tap
      - Works on iPhone 12+ with iOS 15+
      
      Example 2:
      Bug: Search results show deleted items
      Severity: Medium
      
      User Story:
      As a user searching for items
      I want to see only active, non-deleted items in results
      So that I don't waste time clicking on unavailable items
      
      Acceptance Criteria:
      - Deleted items are excluded from all search results
      - Search results refresh immediately after item deletion
      - "No results found" message shows when all matches are deleted
      
      Now convert this bug to a user story:
      {bug_report}
```

**Technique 4: Output Format Specification**
```yaml
      Output format requirements:
      - Start with "As a [role]"
      - Second line: "I want to [goal]"
      - Third line: "So that [benefit]"
      - Blank line
      - "Acceptance Criteria:" header
      - List 2-5 specific, testable criteria with "- " prefix
```

### 4.4 Update Metadata

```yaml
metadata:
  version: "2.0"
  techniques:
    - role-prompting
    - chain-of-thought
    - few-shot
    - format-specification
  author: "yourusername"
  created: "2026-01-26"
```

### 4.5 Remove TODO Placeholders

Search for `[TODO]` and replace with actual content.

```bash
# Check for TODOs
grep -n "\[TODO\]" prompts/bug_to_user_story_v2.yml
# Should output nothing
```

### 4.6 Save File

Save your changes and verify YAML is valid:

```bash
python -c "import yaml; yaml.safe_load(open('prompts/bug_to_user_story_v2.yml'))"
# No output = valid YAML
```

---

## Step 5: Validate Structure (1 min)

Run the 6 structural validation tests to ensure your prompt meets baseline requirements.

```bash
pytest tests/test_prompts.py -v
```

**Expected Output** (all tests pass):
```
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

**If Tests Fail**:
1. Read the failure messages carefully
2. Fix the identified issues in the YAML file
3. Re-run pytest until all tests pass

**Example Failure**:
```
FAILED tests/test_prompts.py::test_prompt_has_few_shot_examples
AssertionError: Prompt missing few-shot examples. Add examples in user message.
```

**Fix**: Add example conversions to the user message section.

---

## Step 6: Push Optimized Prompt (2 min)

Upload your optimized prompt to LangSmith Prompt Hub.

```bash
python src/push_prompts.py
```

**Expected Output**:
```
Running validation tests...
✓ All tests passed (6/6)

Pushing prompt to LangSmith Hub...
✓ Successfully pushed prompt: yourusername/bug_to_user_story_v2
View in Hub: https://smith.langchain.com/hub/yourusername/bug_to_user_story_v2

Metadata:
- Version: 2.0
- Techniques: role-prompting, chain-of-thought, few-shot, format-specification
- Author: yourusername
```

**Verify in LangSmith**:
1. Click the Hub URL in the output
2. Confirm your prompt is visible with metadata
3. Make it public if needed (Settings → Visibility → Public)

**Troubleshooting**:
- **Tests failed**: Re-run pytest and fix issues before pushing
- **Authentication error**: Verify LANGCHAIN_API_KEY in .env
- **Overwrite existing prompt**: Add `--force` flag (use with caution)

---

## Step 7: Run Final Evaluation (5 min)

Evaluate the optimized v2 prompt. All 4 metrics should now be >= 0.9.

```bash
python src/evaluate.py --prompt-name bug_to_user_story_v2
```

**Expected Output** (all metrics >= 0.9):
```
Executando avaliação dos prompts...
Dataset: datasets/bug_to_user_story.jsonl (15 bugs)
Prompt: bug_to_user_story_v2
LLM: gpt-5-mini (OpenAI)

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
Tempo de execução: 2m 34s
```

**Success!** 🎉

If any metric is < 0.9, iterate:
1. Analyze which metric failed
2. Review LangSmith traces to see problematic outputs
3. Refine prompt to address specific weaknesses
4. Re-run from Step 5 (validation)

---

## Iteration Workflow

If evaluation fails, follow this iteration loop:

```
┌─────────────────────────────────────┐
│ 1. Identify failing metrics         │
│    - Which metric(s) < 0.9?         │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ 2. Analyze LangSmith traces         │
│    - Click trace URL                │
│    - Review failed conversions      │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ 3. Refine prompt (Step 4)           │
│    - Strengthen weak areas          │
│    - Add relevant examples          │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ 4. Validate (Step 5)                │
│    - pytest tests/test_prompts.py   │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ 5. Push (Step 6)                    │
│    - python src/push_prompts.py     │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ 6. Evaluate (Step 7)                │
│    - python src/evaluate.py         │
└────────────┬────────────────────────┘
             ↓
         All >= 0.9? ─No─┐
             │            │
            Yes           │
             ↓            │
         SUCCESS!    ─────┘
                    (Iterate)
```

**Expected Iterations**: 3-5 cycles to reach all metrics >= 0.9

---

## Common Issues & Solutions

### Issue: "LANGCHAIN_API_KEY not found"
**Solution**:
```bash
# Check .env file exists
cat .env | grep LANGCHAIN_API_KEY

# Reload environment
source .env

# Verify
echo $LANGCHAIN_API_KEY | head -c 10
```

### Issue: "OpenAI rate limit exceeded"
**Solution**:
```bash
# Option 1: Wait 60 seconds
sleep 60 && python src/evaluate.py

# Option 2: Switch to Gemini
python src/evaluate.py --llm-provider gemini
```

### Issue: "Prompt validation failed"
**Solution**:
```bash
# Run tests to see details
pytest tests/test_prompts.py -v

# Fix issues and re-test
# Then re-run push
```

### Issue: "Some metrics still < 0.9 after 5 iterations"
**Solution**:
1. Focus on the lowest metric first
2. Review LangSmith traces for that specific metric
3. Add targeted examples or instructions
4. Consider consulting prompt engineering guides
5. Ask for peer review of your prompt

---

## Documentation Checklist

After completing the pipeline, update your README.md:

### Section: "Técnicas Aplicadas (Fase 2)"
- [ ] List all techniques used (minimum 2)
- [ ] Explain why each technique was chosen
- [ ] Provide examples from your prompt

### Section: "Resultados Finais"
- [ ] Include LangSmith dashboard link (make it public)
- [ ] Add screenshots of evaluation with scores >= 0.9
- [ ] Create comparison table: v1 vs v2 metrics

### Section: "Como Executar"
- [ ] Step-by-step instructions
- [ ] Prerequisites and dependencies
- [ ] Commands for each phase

---

## Next Steps

1. **Document Your Process**: Update README.md with techniques and results
2. **Capture Evidence**: Screenshot LangSmith dashboard showing:
   - Evaluation runs for v1 and v2
   - All 4 metrics >= 0.9 for v2
   - Detailed traces (at least 3 examples)
3. **Share Your Work**: Make LangSmith project public and share the link
4. **Reflect**: Write a brief retrospective on what worked and what didn't

---

## Quick Command Reference

```bash
# Setup
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env && nano .env

# Pipeline
python src/pull_prompts.py
python src/evaluate.py --prompt-name bug_to_user_story_v1
# [Edit prompts/bug_to_user_story_v2.yml]
pytest tests/test_prompts.py -v
python src/push_prompts.py
python src/evaluate.py

# Iteration
# [Edit prompt]
pytest tests/test_prompts.py -v && python src/push_prompts.py && python src/evaluate.py
```

---

## Support & Resources

- **LangSmith Docs**: https://docs.smith.langchain.com/
- **LangChain Docs**: https://python.langchain.com/docs/
- **Prompt Engineering Guide**: https://www.promptingguide.ai/
- **Constitution**: `.specify/memory/constitution.md`

**Estimated Total Time**:
- First-time setup: 30 minutes
- Initial evaluation: 5 minutes
- Optimization & iteration: 30-60 minutes (3-5 cycles)
- **Total**: 60-90 minutes

✅ You're ready to start! Begin with Step 1.
