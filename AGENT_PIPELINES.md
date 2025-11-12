# Agent-S Pipelines and Workflows

This document describes the different agent pipelines and workflows in Agent-S, showing how prompts are chained together, what data flows between components, and how the system executes tasks.

## Table of Contents

1. [Simple Worker Pipeline (v3)](#simple-worker-pipeline-v3)
2. [Code Agent Pipeline](#code-agent-pipeline)
3. [Hierarchical Manager-Worker Pipeline (v2)](#hierarchical-manager-worker-pipeline-v2)
4. [BBON Pipeline (Behavior-Based Optimization)](#bbon-pipeline-behavior-based-optimization)
5. [Data Structures Reference](#data-structures-reference)

---

## Simple Worker Pipeline (v3)

**Architecture:** Single-agent with code agent integration (no manager hierarchy)
**Main File:** `gui_agents/s3/agents/worker.py`
**Entry Point:** `gui_agents/s3/cli_app.py:main()`

### Overview

The Simple Worker Pipeline is the fastest and most streamlined architecture in Agent-S v3. It removes the hierarchical manager-worker structure and directly executes tasks through a single worker agent with optional code agent support.

### High-Level Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        INITIALIZATION                            │
│  CLI → Parse Args → Create Grounding Agent → Create Worker      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      MAIN EXECUTION LOOP                         │
│                       (15 steps max)                             │
└─────────────────────────────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  1. Capture Screenshot (pyautogui)     │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  2. Generate Reflection (if turn > 0)  │
         │     Prompt: REFLECTION_ON_TRAJECTORY   │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  3. Assemble Generator Message:        │
         │     - Reflection feedback              │
         │     - Text grounding buffer            │
         │     - Code agent results (if any)      │
         │     - Current screenshot               │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  4. Generate Action Plan               │
         │     Prompt: SIMPLE_WORKER_PROCEDURAL   │
         │     Output: Natural language + code    │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  5. Extract & Validate Code            │
         │     Validators: SINGLE_ACTION_FORMATTER│
         │                 CODE_VALID_FORMATTER   │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  6. Check for Special Actions:         │
         │     - agent.call_code_agent()?         │
         │     - agent.done()?                    │
         │     - agent.fail()?                    │
         └────────────────────────────────────────┘
                              ↓
                    ┌─────────┴──────────┐
                    │                    │
             ┌──────▼──────┐      ┌─────▼──────┐
             │ Code Agent? │      │ GUI Action │
             └──────┬──────┘      └─────┬──────┘
                    │                   │
          ┌─────────▼────────┐          │
          │ Execute Code     │          │
          │ Pipeline (20     │          │
          │ steps max)       │          │
          └─────────┬────────┘          │
                    │                   │
                    └─────────┬─────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  7. Execute Action via PyAutoGUI       │
         │     (click, type, hotkey, etc.)        │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  8. Update Message History             │
         │     (Keep last 8 images)               │
         └────────────────────────────────────────┘
                              ↓
                   ┌──────────────────┐
                   │  Done or Fail?   │
                   └────┬────────┬────┘
                        │        │
                    Yes │        │ No
                        │        │
                   ┌────▼───┐    │
                   │  EXIT  │    │
                   └────────┘    │
                                 │
                    ┌────────────┘
                    │
                    └──► Loop to Step 1 (next iteration)
```

### Detailed Step-by-Step Flow

#### Step 1: Reflection Generation (Turn > 0 only)

**File:** `worker.py:124-177`
**Prompt Used:** `REFLECTION_ON_TRAJECTORY`

```
┌──────────────────────────────────────────────────────────────┐
│                    REFLECTION AGENT                          │
├──────────────────────────────────────────────────────────────┤
│ System Prompt:                                               │
│   REFLECTION_ON_TRAJECTORY + task description                │
│                                                              │
│ Input Message:                                               │
│   - Previous worker plan (text)                              │
│   - Current screenshot (image)                               │
│                                                              │
│ Processing:                                                  │
│   LLM analyzes trajectory for:                               │
│   - Cycle detection (repeated actions)                       │
│   - Off-track behavior                                       │
│   - Task completion                                          │
│                                                              │
│ Output:                                                      │
│   One of 3 cases:                                            │
│   1. "Trajectory off-track" + reason                         │
│   2. "Continue as planned"                                   │
│   3. "Task completed"                                        │
└──────────────────────────────────────────────────────────────┘
                              ↓
                    Reflection text passed
                    to generator message
```

**Data Flow:**
```python
# Turn 0 (initial)
reflection_agent.messages = [
    {"role": "system", "content": REFLECTION_ON_TRAJECTORY + task},
    {"role": "user", "content": [
        {"type": "text", "text": "Initial screen. No action taken."},
        {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
    ]}
]

# Turn N > 0
reflection_agent.messages += [
    {"role": "user", "content": [
        {"type": "text", "text": previous_plan},
        {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
    ]}
]
reflection = call_llm_safe(reflection_agent)
```

#### Step 2: Generator Message Assembly

**File:** `worker.py:179-308`

The generator message combines multiple information sources:

```
┌───────────────────────────────────────────────────────────┐
│              GENERATOR MESSAGE ASSEMBLY                   │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  Component 1: REFLECTION FEEDBACK (if turn > 0)          │
│  ┌─────────────────────────────────────────────────┐     │
│  │ REFLECTION: [reflection from reflection agent]  │     │
│  └─────────────────────────────────────────────────┘     │
│                                                           │
│  Component 2: TEXT GROUNDING BUFFER                      │
│  ┌─────────────────────────────────────────────────┐     │
│  │ Current Text Buffer = [note1, note2, ...]       │     │
│  └─────────────────────────────────────────────────┘     │
│                                                           │
│  Component 3: CODE AGENT RESULT (if available)           │
│  ┌─────────────────────────────────────────────────┐     │
│  │ CODE AGENT RESULT:                               │     │
│  │ Task/Subtask: [task instruction]                │     │
│  │ Steps Completed: 5/20                            │     │
│  │ Completion Reason: DONE/FAIL/BUDGET_EXHAUSTED    │     │
│  │ Summary: [code agent summary]                    │     │
│  │ Execution History:                               │     │
│  │   Step 1: [code] → [output]                      │     │
│  │   Step 2: [code] → [output]                      │     │
│  │   ...                                            │     │
│  └─────────────────────────────────────────────────┘     │
│                                                           │
│  Component 4: SCREENSHOT                                  │
│  ┌─────────────────────────────────────────────────┐     │
│  │ [Current desktop screenshot as base64 image]     │     │
│  └─────────────────────────────────────────────────┘     │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

#### Step 3: Action Plan Generation

**File:** `worker.py:310-323`
**Prompt Used:** `SIMPLE_WORKER_PROCEDURAL_MEMORY`

```
┌─────────────────────────────────────────────────────────────┐
│                    GENERATOR AGENT                          │
├─────────────────────────────────────────────────────────────┤
│ System Prompt:                                              │
│   SIMPLE_WORKER_PROCEDURAL_MEMORY (with dynamic methods)    │
│   - Task description                                        │
│   - GUI vs Code agent guidelines                            │
│   - Available actions (click, type, hotkey, etc.)           │
│   - Response format requirements                            │
│                                                             │
│ Message History:                                            │
│   [Previous turns with screenshots and plans]               │
│   + Current generator message (reflection + code result)    │
│                                                             │
│ Processing:                                                 │
│   LLM generates:                                            │
│   1. Previous action verification                           │
│   2. Screenshot analysis                                    │
│   3. Next action (natural language)                         │
│   4. Grounded action (Python code)                          │
│                                                             │
│ Output Format:                                              │
│   (Previous action verification)                            │
│   [Analysis of whether previous action succeeded]           │
│                                                             │
│   (Screenshot Analysis)                                     │
│   [Description of current desktop state]                    │
│                                                             │
│   (Next Action)                                             │
│   [Natural language description of next action]             │
│                                                             │
│   (Grounded Action)                                         │
│   ```python                                                 │
│   agent.click("element description", bbox_id, "left")       │
│   ```                                                       │
└─────────────────────────────────────────────────────────────┘
                              ↓
                    Extract Python code block
```

**Response Validation:**

```
┌───────────────────────────────────────────┐
│     SINGLE_ACTION_FORMATTER               │
│  Checks:                                  │
│  - Exactly one Python code block          │
│  - No multiple actions                    │
├───────────────────────────────────────────┤
│     CODE_VALID_FORMATTER                  │
│  Checks:                                  │
│  - Valid Python syntax                    │
│  - Uses only available methods            │
│  - Single function call                   │
└───────────────────────────────────────────┘
           ↓ (if invalid)
┌───────────────────────────────────────────┐
│  FORMATTING_FEEDBACK_PROMPT               │
│  Re-prompts with specific error           │
└───────────────────────────────────────────┘
```

#### Step 4: Code Agent Invocation (When Applicable)

**Trigger:** When worker generates `agent.call_code_agent(task_instruction)`

**File:** `grounding.py:542-602`

```
┌────────────────────────────────────────────────────────────┐
│          WORKER DECIDES TO USE CODE AGENT                  │
│  Generated action: agent.call_code_agent("Calculate...")   │
└────────────────────────────────────────────────────────────┘
                           ↓
┌────────────────────────────────────────────────────────────┐
│               CODE AGENT PIPELINE STARTS                   │
│                  (See next section)                        │
│  - 20-step budget for code execution                       │
│  - Iterative Python/Bash code generation                   │
│  - Returns summary and execution history                   │
└────────────────────────────────────────────────────────────┘
                           ↓
┌────────────────────────────────────────────────────────────┐
│     RESULT STORED IN grounding_agent.last_code_agent_result│
│  {                                                         │
│    "task_instruction": "Calculate total...",               │
│    "completion_reason": "DONE",                            │
│    "steps_executed": 5,                                    │
│    "budget": 20,                                           │
│    "summary": "Successfully calculated...",                │
│    "execution_history": [                                  │
│      {"step": 1, "code": "...", "output": "..."},          │
│      ...                                                   │
│    ]                                                       │
│  }                                                         │
└────────────────────────────────────────────────────────────┘
                           ↓
         NEXT TURN: Result included in generator message
```

### Prompts Used in Sequence

| Step | Prompt | Purpose | Input | Output |
|------|--------|---------|-------|--------|
| 1 | `REFLECTION_ON_TRAJECTORY` | Detect cycles, off-track behavior | Previous plan + screenshot | Case 1/2/3 reflection |
| 2 | `SIMPLE_WORKER_PROCEDURAL_MEMORY` | Generate next action | Reflection + code result + screenshot | Natural language plan + Python code |
| 3 | `CODE_AGENT_PROMPT` (if invoked) | Execute code task | Task instruction + screenshot | Code execution result |
| 4 | `CODE_SUMMARY_AGENT_PROMPT` (after code) | Summarize code execution | Code steps + outputs | Human-readable summary |
| 5 | `PHRASE_TO_WORD_COORDS_PROMPT` (if needed) | Ground text elements | Phrase + OCR text table + screenshot | Word ID for clicking |
| 6 | `FORMATTING_FEEDBACK_PROMPT` (if invalid) | Fix format errors | Validation errors | Corrected response |

### Data Structures

#### Worker Message History
```python
generator_agent.messages = [
    {
        "role": "system",
        "content": [{"type": "text", "text": SIMPLE_WORKER_PROCEDURAL_MEMORY}]
    },
    # Turn 0
    {
        "role": "user",
        "content": [
            {"type": "text", "text": "Current Text Buffer = []\n"},
            {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
        ]
    },
    {
        "role": "assistant",
        "content": [{"type": "text", "text": "... action plan with code block ..."}]
    },
    # Turn 1
    {
        "role": "user",
        "content": [
            {"type": "text", "text": "REFLECTION: ...\nCurrent Text Buffer = [...]\n"},
            {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
        ]
    },
    # ... continues
]
```

**Image Management:** Keep only last 8 images to manage context size (worker.py:293-307)

---

## Code Agent Pipeline

**Main File:** `gui_agents/s3/agents/code_agent.py`
**Invocation:** Called by Worker via `agent.call_code_agent()`

### Overview

The Code Agent Pipeline handles programmatic task execution through Python/Bash code. It operates independently with a 20-step budget (configurable), executing code iteratively until completion, failure, or budget exhaustion.

### When Code Agent Is Invoked

**Trigger Conditions:**
- Spreadsheet calculations (sums, totals, averages, formulas)
- ALL data manipulation tasks (filtering, sorting, replacing)
- Bulk operations (filling/transforming ranges)
- Formatting changes (number/date/currency formats)
- File modifications via code
- Large-scale data entry or editing

**Invocation Methods:**
```python
# Full task execution (Worker passes original task unchanged)
agent.call_code_agent()

# Specific subtask execution
agent.call_code_agent("Calculate the sum of column A and put result in B1")
```

### High-Level Flow

```
┌────────────────────────────────────────────────────────────────┐
│              WORKER CALLS CODE AGENT                           │
│   Generated action: agent.call_code_agent(task)                │
└────────────────────────────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  1. Extract Task Instruction           │
         │     - If task param: use it (subtask)  │
         │     - Else: use full task instruction  │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  2. Initialize Code Agent              │
         │     - System: CODE_AGENT_PROMPT        │
         │     - User msg: task + screenshot      │
         │     - Reset: step_count = 0            │
         │     - execution_history = []           │
         └────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│              CODE EXECUTION LOOP (20 steps max)                 │
└─────────────────────────────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  Step K: Generate Code                 │
         │  ┌──────────────────────────────────┐  │
         │  │ LLM Response:                    │  │
         │  │ <thoughts>                       │  │
         │  │ [Step-by-step reasoning]         │  │
         │  │ </thoughts>                      │  │
         │  │                                  │  │
         │  │ <answer>                         │  │
         │  │ ```python                        │  │
         │  │ import openpyxl                  │  │
         │  │ wb = openpyxl.load_workbook(..   │  │
         │  │ ...                              │  │
         │  │ ```                              │  │
         │  │ </answer>                        │  │
         │  └──────────────────────────────────┘  │
         └────────────────────────────────────────┘
                              ↓
         ┌────────────────────────────────────────┐
         │  Parse Response                        │
         │  - Extract thinking                    │
         │  - Detect: python/bash/DONE/FAIL       │
         │  - Extract code block                  │
         └────────────────────────────────────────┘
                              ↓
                    ┌─────────┴──────────┐
                    │                    │
         ┌──────────▼───────┐   ┌───────▼────────┐
         │  DONE or FAIL?   │   │  Code Block?   │
         └──────────┬───────┘   └───────┬────────┘
                    │                   │
               Set reason          Execute Code
               and break            ↓
                                    │
              ┌─────────────────────┴──────────────────────┐
              │                                            │
    ┌─────────▼─────────┐                     ┌───────────▼────────┐
    │  Python Code      │                     │  Bash Code         │
    │  env.run_python_  │                     │  env.run_bash_     │
    │  script(code)     │                     │  script(code, 30s) │
    └─────────┬─────────┘                     └───────────┬────────┘
              │                                           │
              └─────────────────┬─────────────────────────┘
                                ↓
         ┌────────────────────────────────────────┐
         │  Execution Result                      │
         │  {                                     │
         │    "status": "success/error",          │
         │    "output": "...",                    │
         │    "error": "..." (if any)             │
         │  }                                     │
         └────────────────────────────────────────┘
                                ↓
         ┌────────────────────────────────────────┐
         │  Format Result for Agent               │
         │  "Step K Result:                       │
         │   Status: success                      │
         │   Output: [output text]                │
         │   Error: [error text if any]"          │
         └────────────────────────────────────────┘
                                ↓
         ┌────────────────────────────────────────┐
         │  Update Message History                │
         │  - Add LLM response as assistant msg   │
         │  - Add result as user msg              │
         │  - Add to execution_history            │
         └────────────────────────────────────────┘
                                ↓
         ┌────────────────────────────────────────┐
         │  Increment step_count                  │
         └────────────────────────────────────────┘
                                ↓
                    ┌───────────────────────┐
                    │ step_count < budget?  │
                    └───┬───────────────┬───┘
                        │               │
                     Yes│            No │
                        │               │
        ┌───────────────┘               └────────────────┐
        │                                                 │
        │  Loop to Step K+1                              │
        │                                                 │
        │                                    Set reason = │
        │                                    "BUDGET_EXHAUSTED"
        │                                                 │
        └─────────────────┬───────────────────────────────┘
                          ↓
         ┌────────────────────────────────────────┐
         │  3. Generate Summary                   │
         │     Prompt: CODE_SUMMARY_AGENT_PROMPT  │
         │     Input: execution_history           │
         │     Output: Concise summary            │
         └────────────────────────────────────────┘
                          ↓
         ┌────────────────────────────────────────┐
         │  4. Return Result Dictionary           │
         │  {                                     │
         │    "task_instruction": str,            │
         │    "completion_reason": str,           │
         │    "summary": str,                     │
         │    "execution_history": [...],         │
         │    "steps_executed": int,              │
         │    "budget": 20                        │
         │  }                                     │
         └────────────────────────────────────────┘
                          ↓
         ┌────────────────────────────────────────┐
         │  5. Store in Grounding Agent           │
         │     grounding_agent.last_code_agent_   │
         │     result = result                    │
         └────────────────────────────────────────┘
                          ↓
         ┌────────────────────────────────────────┐
         │  6. Return to Worker                   │
         │     Return dummy wait code:            │
         │     "import time; time.sleep(2.222)"   │
         └────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────────┐
│                    NEXT WORKER TURN                             │
│  Result included in generator message as:                       │
│  CODE AGENT RESULT: [formatted result with summary & history]   │
└─────────────────────────────────────────────────────────────────┘
```

### Detailed Code Execution Loop

Each step in the code agent follows this pattern:

```
┌──────────────────────────────────────────────────────────────────┐
│                       STEP K EXECUTION                           │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Current Message History:                                        │
│  [                                                               │
│    {"role": "system", "content": CODE_AGENT_PROMPT},             │
│    {"role": "user", "content": "Task: ... Screenshot provided"}, │
│    {"role": "assistant", "content": "Step 1: <thoughts>...```"}, │
│    {"role": "user", "content": "Step 1 Result: ..."},            │
│    ...                                                           │
│    {"role": "user", "content": "Step K-1 Result: ..."}           │
│  ]                                                               │
│                                                                  │
│  ↓                                                               │
│                                                                  │
│  LLM Generates Step K:                                           │
│  - Reviews ALL previous code and results                         │
│  - Sees any errors from Step K-1                                 │
│  - Decides next action based on full context                     │
│                                                                  │
│  ↓                                                               │
│                                                                  │
│  Response Format:                                                │
│  <thoughts>                                                      │
│    In step K-1, I attempted X but got error Y.                   │
│    Now I will try approach Z instead...                          │
│  </thoughts>                                                     │
│                                                                  │
│  <answer>                                                        │
│  ```python                                                       │
│  # Corrected approach                                            │
│  code_here                                                       │
│  ```                                                             │
│  </answer>                                                       │
│                                                                  │
│  ↓                                                               │
│                                                                  │
│  Code Executed → Result Returned → Added to History             │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Key Properties:**
- **No Code Persistence:** Each step writes standalone code (no saved variables between steps)
- **Full History Visibility:** Agent sees all previous steps, outputs, and errors
- **Self-Correction:** Can learn from failures and adjust approach
- **Verification Loop:** Can inspect → modify → verify → repeat until correct

### Prompts Used in Sequence

| Step | Prompt | Purpose | Input | Output |
|------|--------|---------|-------|--------|
| 1 | `CODE_AGENT_PROMPT` | System instructions for code execution | Task + screenshot | Multi-step code execution |
| Each | (same) | Generate code for current step | All previous steps + results | `<thoughts>` + code block or DONE/FAIL |
| Final | `CODE_SUMMARY_AGENT_PROMPT` | Summarize execution session | Execution history | Concise summary with verification instructions |

### Code Agent Guidelines (from CODE_AGENT_PROMPT)

**Critical Guidelines:**
1. **Incremental Steps:** Break tasks into small, self-contained steps
2. **No Persistence:** Code from each step doesn't persist to next
3. **Data Formats:** Use proper types (dates as objects, numbers as numerics)
4. **In-Place Modifications:** Modify existing files, not create new ones
5. **Complete Overwrites:** Replace all content, don't append
6. **Thorough Inspection:** Always inspect before AND after modifications
7. **Structure Preservation:** Don't modify headers/structure unless requested
8. **Final Verification:** Print modified file contents before DONE
9. **Clear Instructions:** Provide verification guidance for GUI agent

**Example Workflow:**
```
Step 1: Locate target file
  → "import os; print(os.path.exists('/path/to/file.xlsx'))"

Step 2: Inspect file contents
  → "import openpyxl; wb = openpyxl.load_workbook(...); print(wb.sheetnames)"

Step 3: Modify file based on findings
  → "ws = wb['Sheet1']; ws['A1'] = 100; wb.save(...)"

Step 4: Verify changes
  → "wb = openpyxl.load_workbook(...); print(ws['A1'].value)"

Step 5: If verification passed → DONE, else go back to Step 3
```

### Summary Generation

After code execution completes, a summary is generated:

```
┌──────────────────────────────────────────────────────────────┐
│              CODE SUMMARY AGENT                              │
├──────────────────────────────────────────────────────────────┤
│ System Prompt:                                               │
│   CODE_SUMMARY_AGENT_PROMPT                                  │
│                                                              │
│ Input:                                                       │
│   Execution Context:                                         │
│   - Task instruction                                         │
│   - All steps with thoughts and actions                      │
│   - Completion reason                                        │
│                                                              │
│ Output:                                                      │
│   Factual summary including:                                 │
│   - What code approach was used                              │
│   - What results were produced                               │
│   - Progression of solution                                  │
│   - Verification instructions for GUI agent:                 │
│     * Which files were modified                              │
│     * Expected final state                                   │
│     * How to verify changes                                  │
│     * Whether additional GUI actions needed                  │
└──────────────────────────────────────────────────────────────┘
```

### Result Structure

```python
result = {
    "task_instruction": "Calculate sum of column A and put in B1",

    "completion_reason": "DONE" | "FAIL" | "BUDGET_EXHAUSTED_AFTER_5_STEPS",

    "summary": """
    The code agent used openpyxl to:
    1. Load the spreadsheet file
    2. Calculate the sum of column A values
    3. Write the result to cell B1
    4. Save the file

    VERIFICATION: Please close and reopen the spreadsheet application
    to see the changes. Cell B1 should now contain the value 150.
    """,

    "execution_history": [
        {
            "step": 1,
            "action": "```python\nimport openpyxl\n...\n```",
            "thoughts": "First I need to load the file..."
        },
        {
            "step": 2,
            "action": "```python\nsum_val = sum(...)\nws['B1'] = sum_val\n...\n```",
            "thoughts": "Now I'll calculate and write the sum..."
        },
        ...
    ],

    "steps_executed": 5,
    "budget": 20
}
```

### Data Flow to Worker

```
┌──────────────────────────────────────────────────────────────┐
│                      CODE AGENT                              │
│                   (5 steps executed)                         │
└──────────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────────┐
│         Result stored in grounding_agent.last_code_agent_    │
│         result = {task, reason, summary, history, ...}       │
└──────────────────────────────────────────────────────────────┘
                          ↓
         Worker returns dummy wait code to environment
                          ↓
                  (Environment waits 2.222s)
                          ↓
┌──────────────────────────────────────────────────────────────┐
│                    NEXT WORKER TURN                          │
├──────────────────────────────────────────────────────────────┤
│  Generator message includes:                                 │
│                                                              │
│  CODE AGENT RESULT:                                          │
│  Task/Subtask Instruction: Calculate sum...                  │
│  Steps Completed: 5/20                                       │
│  Completion Reason: DONE                                     │
│  Summary: The code agent used openpyxl to... [full summary]  │
│  Execution History:                                          │
│    Step 1: [code action]                                     │
│    Step 2: [code action]                                     │
│    ...                                                       │
└──────────────────────────────────────────────────────────────┘
                          ↓
         Worker uses this information to verify results
         and decide next GUI action
```

### Completion Reasons

| Reason | Meaning | When It Happens |
|--------|---------|-----------------|
| `DONE` | Task completed successfully | Code agent returns DONE before budget exhausted |
| `FAIL` | Task cannot be completed | Code agent determines task impossible and returns FAIL |
| `BUDGET_EXHAUSTED_AFTER_N_STEPS` | Ran out of steps | Used all 20 steps without completion |

---

