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

