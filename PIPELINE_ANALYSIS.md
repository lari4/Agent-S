# Agent-S Codebase Pipeline Analysis

## Overview
Agent-S has evolved through three main versions:
- **S1**: Initial version (not heavily analyzed here)
- **S2**: Hierarchical Manager-Worker pipeline with DAG-based planning
- **S3**: Simple Worker pipeline with Code Agent and BBON optimization

---

## 1. AGENT-S V3 SIMPLE WORKER PIPELINE

### 1.1 Entry Point and Initialization

**File:** `/home/user/Agent-S/gui_agents/s3/cli_app.py` (lines 228-400)
**File:** `/home/user/Agent-S/gui_agents/s3/agents/agent_s.py` (lines 48-94)

The S3 pipeline starts with minimal hierarchy for faster inference:

```
CLI (cli_app.py main())
  ↓
Parse arguments for:
  - Main model (generation)
  - Grounding model (coordinate generation)
  - Code agent budget
  ↓
Create OSWorldACI grounding agent
  ↓
Create AgentS3 UIAgent
  ↓
Initialize Worker executor
  ↓
Run agent loop via run_agent()
```

**Key initialization code (agent_s.py:48-94):**
```python
class AgentS3(UIAgent):
    def __init__(self, worker_engine_params, grounding_agent, 
                 max_trajectory_length=8, enable_reflection=True):
        self.executor = Worker(
            worker_engine_params=worker_engine_params,
            grounding_agent=grounding_agent,
            max_trajectory_length=max_trajectory_length,
            enable_reflection=enable_reflection,
        )
    
    def predict(self, instruction, observation):
        executor_info, actions = self.executor.generate_next_action(
            instruction=instruction, obs=observation
        )
        return info, actions
```

### 1.2 Main Execution Loop

**File:** `/home/user/Agent-S/gui_agents/s3/cli_app.py` (lines 155-227)

The main loop runs for up to 15 steps:

```
for step in range(15):
  1. Capture screenshot using pyautogui
  2. Call agent.predict(instruction, observation)
  3. Check for "done" or "fail" in response
  4. Execute returned code
  5. Update trajectory
```

**Data structure passed between loops:**
```python
obs = {
    "screenshot": screenshot_bytes  # PNG in base64 or bytes
}

info = {
    "plan": str,                          # High-level natural language plan
    "plan_code": str,                     # Extracted Python code
    "exec_code": str,                     # Executable PyAutoGUI code
    "reflection": str,                    # Reflection from reflection agent
    "reflection_thoughts": str,           # Thinking process of reflection
    "code_agent_output": Optional[Dict],  # Result from code agent if called
}

actions = [str]  # List containing a single executable code string or "DONE"/"FAIL"
```

### 1.3 How Prompts Are Used in Sequence

**File:** `/home/user/Agent-S/gui_agents/s3/memory/procedural_memory.py`

#### Step 1: System Prompt Construction (worker.py:74-76)
```python
sys_prompt = PROCEDURAL_MEMORY.construct_simple_worker_procedural_memory(
    type(self.grounding_agent), 
    skipped_actions=skipped_actions
)
```

The system prompt includes:
- Task description (injected at turn 0)
- List of available actions (from grounding agent)
- Response format requirements
- Guidelines for GUI vs Code agent usage

#### Step 2: Reflection Generation (worker.py:124-177)
```python
def _generate_reflection(self, instruction, obs):
    # At turn 0: Load task description
    if self.turn_count == 0:
        reflection_agent.add_system_prompt(
            REFLECTION_ON_TRAJECTORY + task_description
        )
        reflection_agent.add_message(
            "Initial screen. No action taken.",
            image_content=obs["screenshot"],
            role="user"
        )
    # At turn > 0: Analyze previous action
    else:
        reflection_agent.add_message(
            text_content=self.worker_history[-1],  # Previous plan
            image_content=obs["screenshot"],
            role="user"
        )
        reflection = call_llm_safe(reflection_agent)
```

**Reflection system prompt** (procedural_memory.py:126-151):
- Detects cycles and off-plan trajectories
- Provides feedback without suggesting specific actions
- Only outputs at turn > 0

#### Step 3: Generator Message Assembly (worker.py:179-308)
```python
# Build generator message with multiple components:
generator_message = ""

# 1. Reflection from previous step
if reflection:
    generator_message += f"REFLECTION: {reflection}\n"

# 2. Text grounding buffer (saved facts)
generator_message += f"Current Text Buffer = [{','.join(notes)}]\n"

# 3. Code Agent Result (if available from previous step)
if hasattr(grounding_agent, 'last_code_agent_result'):
    code_result = grounding_agent.last_code_agent_result
    generator_message += f"""CODE AGENT RESULT:
Task/Subtask: {code_result['task_instruction']}
Steps Completed: {code_result['steps_executed']}/{code_result['budget']}
Completion Reason: {code_result['completion_reason']}
Summary: {code_result['summary']}
Execution History: [... formatted steps ...]
"""

# 4. Screenshot
self.generator_agent.add_message(
    generator_message,
    image_content=obs["screenshot"],
    role="user"
)
```

#### Step 4: Plan Generation (worker.py:310-323)
```python
format_checkers = [
    SINGLE_ACTION_FORMATTER,
    partial(CODE_VALID_FORMATTER, self.grounding_agent, obs),
]
plan = call_llm_formatted(
    self.generator_agent,
    format_checkers,
    temperature=0.0,  # or 1.0 for thinking models
    use_thinking=self.use_thinking,
)
# Plan contains both reasoning and grounded action code
```

### 1.4 When Code Agent Is Called

**File:** `/home/user/Agent-S/gui_agents/s3/agents/grounding.py` (lines 542-602)

Code Agent is invoked via Worker's action generation:

```
Worker generates plan → Plan contains "agent.call_code_agent()"
                     ↓
Grounding agent's call_code_agent() method is triggered
                     ↓
CodeAgent.execute(task_instruction, screenshot, env.controller)
                     ↓
Result stored in grounding_agent.last_code_agent_result
                     ↓
Next turn: Result included in generator_message
```

**When to call Code Agent** (from procedural_memory.py:29-57):
- ALL spreadsheet calculations, data manipulation
- Data processing, formatting, bulk operations
- File modifications via code

**Critical guidelines** (grounding.py:542-561):
- **ONLY pass task parameter for SPECIFIC subtasks**
- **NEVER rephrase the original task** - use `call_code_agent()` with no params for full task
- Full task execution: `agent.call_code_agent()`
- Subtask execution: `agent.call_code_agent("specific subtask description")`

### 1.5 When Reflection Agent Is Called

**Every turn after turn 0**, before plan generation:

```
Turn 0:
  - Initialize reflection agent with task context
  - Add initial screenshot
  - No reflection output yet

Turn > 0:
  - Add previous action to reflection agent
  - Call reflection agent
  - Get reflection feedback
  - Include in next generator message
```

**Reflection prompts** (procedural_memory.py:126-151):
- Case 1: Trajectory off-plan → Highlight issue, suggest re-evaluation
- Case 2: Trajectory on-plan → Encourage continuation
- Case 3: Task complete → Confirm completion

### 1.6 When Text Grounding Is Used

**File:** `/home/user/Agent-S/gui_agents/s3/agents/grounding.py` (lines 284-326)

Text grounding is used when the Worker needs to:
1. Click on text elements described by phrase
2. Highlight text spans

**Process:**
```
Worker action: "agent.click('The text saying Hello')" or
               "agent.highlight_text_span('start phrase', 'end phrase')"
                     ↓
generate_text_coords(phrase, obs, alignment="start|end")
                     ↓
Extract OCR elements from screenshot (pytesseract)
                     ↓
Call text_span_agent with:
  - OCR table (word ids and text)
  - Phrase to find
  - Screenshot
                     ↓
LLM returns word ID matching phrase
                     ↓
Convert word ID to screen coordinates
                     ↓
Return click/drag coordinates
```

### 1.7 Data Flow Between Components

```
┌─────────────────────────────────────────────────────────────┐
│                    WORKER EXECUTION LOOP                     │
└─────────────────────────────────────────────────────────────┘

TURN N:
  INPUT:
    - instruction: str (task description)
    - obs: Dict {"screenshot": bytes}
  
  PROCESSING:
    1. Reflection Agent
       - Input: previous_plan + current_screenshot
       - Output: reflection_feedback + thinking
    
    2. Generator Agent (LLM)
       - System: worker_procedural_memory
       - Input: reflection + text_buffer + code_agent_result + screenshot
       - Output: plan (reasoning + code block)
    
    3. Code Parser
       - Input: plan
       - Output: extracted_code
    
    4. Grounding (create_pyautogui_code)
       - Input: extracted_code + grounding_agent + obs
       - Output: executable_pyautogui_code
  
  OUTPUT:
    info = {
      "plan": reasoning_and_code,
      "plan_code": extracted_code,
      "exec_code": pyautogui_code,
      "reflection": reflection_feedback,
      "code_agent_output": optional_code_result
    }
    actions = [pyautogui_code or "DONE" or "FAIL"]

  POST-TURN:
    - Execute action in environment
    - Update turn_count
    - Flush old messages if context length exceeded
    - Screenshot updated automatically in next turn
```

### 1.8 Screenshot and History Management

**File:** `/home/user/Agent-S/gui_agents/s3/agents/worker.py` (lines 89-123)

**History structure:**
```python
self.worker_history = []       # List of all generated plans
self.reflections = []          # List of all reflections
self.screenshot_inputs = []    # List of all screenshots used
self.generator_agent.messages = []  # Full conversation history
self.reflection_agent.messages = [] # Reflection conversation history
```

**Message flushing strategy** (worker.py:89-123):

For long-context models (OpenAI, Anthropic, Gemini):
```python
# Keep all text, only keep latest K images
max_images = self.max_trajectory_length  # Default 8

for agent in [generator_agent, reflection_agent]:
    # Iterate from end to start
    img_count = 0
    for i in range(len(agent.messages) - 1, -1, -1):
        for j in range(len(agent.messages[i]["content"])):
            if "image" in agent.messages[i]["content"][j].get("type", ""):
                img_count += 1
                if img_count > max_images:
                    del agent.messages[i]["content"][j]
```

For non-long-context models:
```python
# Drop full turns (user + assistant messages)
# Generator: alternating [user, assistant], so 2 per round
if len(generator_agent.messages) > 2 * max_trajectory_length + 1:
    generator_agent.messages.pop(1)
    generator_agent.messages.pop(1)

# Reflector: all user messages, 1 per round
if len(reflection_agent.messages) > max_trajectory_length + 1:
    reflection_agent.messages.pop(1)
```

### 1.9 Action Execution Flow

```
1. Parse code from plan
   └─> extract_code_from_string(plan) → code string

2. Create pyautogui code
   └─> create_pyautogui_code(grounding_agent, code, obs)
   └─> Handles visual grounding, coordinate generation

3. Validate code
   └─> SINGLE_ACTION_FORMATTER: Only one action
   └─> CODE_VALID_FORMATTER: Code references valid methods

4. Return for execution
   └─> exec(code) in cli_app.py line 215

5. Error handling
   └─> If parse/validation fails: insert wait action
       exec(grounding_agent.wait(1.333))
```

---

## 2. CODE AGENT PIPELINE

### 2.1 How It's Invoked from Worker

**File:** `/home/user/Agent-S/gui_agents/s3/agents/grounding.py` (lines 542-602)

**Invocation path:**
```
Worker generates action: "agent.call_code_agent(...)"
                      ↓
create_pyautogui_code() translates to grounding agent method call
                      ↓
OSWorldACI.call_code_agent() executes
                      ↓
Extract task instruction:
  - if task param provided: use it (subtask)
  - else: use self.current_task_instruction (full task)
                      ↓
CodeAgent.execute(task_to_execute, screenshot, env.controller)
                      ↓
Result stored: self.last_code_agent_result
                      ↓
Return dummy wait code: "import time; time.sleep(2.222)"
                      ↓
Next Worker turn: Result in generator_message
```

### 2.2 Step-by-Step Execution Loop

**File:** `/home/user/Agent-S/gui_agents/s3/agents/code_agent.py` (lines 113-276)

```
CodeAgent.execute(task_instruction, screenshot, env_controller):
    │
    ├─ INITIALIZATION
    │  ├─ Reset agent state
    │  ├─ Create new LMMAgent with CODE_AGENT_PROMPT
    │  ├─ Add initial message: task + screenshot
    │  └─ Initialize step_count = 0, execution_history = []
    │
    ├─ MAIN LOOP (while step_count < budget)
    │  │
    │  ├─ STEP K:
    │  │  ├─ Get LLM response (temperature=1.0 for thinking)
    │  │  │  └─ Contains: <thoughts>...</thoughts> and code/DONE/FAIL
    │  │  │
    │  │  ├─ Parse response
    │  │  │  ├─ Extract thinking from response
    │  │  │  └─ Extract action (code block or control signal)
    │  │  │
    │  │  ├─ Check completion signals
    │  │  │  ├─ "DONE" → set completion_reason="DONE", break
    │  │  │  └─ "FAIL" → set completion_reason="FAIL", break
    │  │  │
    │  │  ├─ Extract code block
    │  │  │  ├─ Detect type: python or bash
    │  │  │  └─ Parse code from ```python or ```bash fence
    │  │  │
    │  │  ├─ EXECUTE CODE
    │  │  │  ├─ if python:
    │  │  │  │    result = env_controller.run_python_script(code)
    │  │  │  │    returns: {"status", "output", "error"}
    │  │  │  │
    │  │  │  └─ if bash:
    │  │  │       result = env_controller.run_bash_script(code, timeout=30)
    │  │  │       returns: {"status", "returncode", "output", "error"}
    │  │  │
    │  │  ├─ Format execution result
    │  │  │  └─ Create: "Step K Result:\nStatus: ...\nOutput: ...\nError: ..."
    │  │  │
    │  │  ├─ Add to execution history
    │  │  │  └─ execution_history.append({
    │  │  │       "step": step_count + 1,
    │  │  │       "action": code_or_control_signal,
    │  │  │       "thoughts": thinking
    │  │  │     })
    │  │  │
    │  │  └─ Add to agent messages
    │  │     ├─ agent.add_message(response, role="assistant")
    │  │     └─ agent.add_message(result_text, role="user")
    │  │
    │  └─ Increment step_count
    │
    ├─ BUDGET EXHAUSTION CHECK
    │  └─ if step_count == budget and no completion_reason:
    │     └─ completion_reason = f"BUDGET_EXHAUSTED_AFTER_{step_count}_STEPS"
    │
    ├─ SUMMARY GENERATION
    │  ├─ Create summary_agent with CODE_SUMMARY_AGENT_PROMPT
    │  ├─ Input: execution_history formatted as context
    │  └─ Output: concise summary of what was attempted and results
    │
    └─ RETURN RESULT DICT
       {
         "task_instruction": task_instruction,
         "completion_reason": "DONE" | "FAIL" | "BUDGET_EXHAUSTED_AFTER_N_STEPS",
         "summary": summary_text,
         "execution_history": [{"step", "action", "thoughts"}, ...],
         "steps_executed": step_count,
         "budget": 20  # default
       }
```

### 2.3 How Prompts Are Used

**File:** `/home/user/Agent-S/gui_agents/s3/memory/procedural_memory.py` (lines 168-284)

**CODE_AGENT_PROMPT structure:**
1. **Core Guidelines** - Execute Python/Bash step-by-step
2. **Incremental Step-by-Step** - Each step standalone, no persistence between steps
3. **Data Format Guidelines** - Use proper types, dates as objects
4. **File Modification Strategy** - Modify in-place, complete overwrites
5. **Thorough Inspection** - Verify before/after states
6. **Verification Instructions** - What GUI agent should check

**CODE_SUMMARY_AGENT_PROMPT:**
1. Summarize code logic at each step
2. Describe outputs and results
3. Explain progression of solution
4. Include verification instructions for GUI agent

### 2.4 Data Passed Between Steps

```
STEP K → STEP K+1 DATA FLOW:

Message History (Persistent):
  messages = [
    {"role": "system", "content": CODE_AGENT_PROMPT},
    {"role": "user", "content": "Task: ... Initial screenshot provided."},
    {"role": "assistant", "content": "Step 1: <thoughts>...</thoughts>\n```python\ncode\n```"},
    {"role": "user", "content": "Step 1 Result:\nStatus: success\nOutput: ..."},
    ...
    {"role": "assistant", "content": "Step K: <thoughts>...</thoughts>\n```python\ncode\n```"},
    {"role": "user", "content": "Step K Result:\nStatus: ...\nOutput: ...\nError: ..."}
  ]

Execution Context:
  - Full message history serves as context for next step
  - Agent can see ALL previous code, outputs, and errors
  - Agent can reference and learn from failures
  - No explicit working memory passed between steps

Control Flow:
  - If Step K produces error/unexpected output
  - Agent sees it in Step K+1 as user message
  - Agent can adjust approach and retry
  - Code from Step K doesn't persist (each step writes fresh)
```

### 2.5 When Code Summary Agent Is Called

**File:** `/home/user/Agent-S/gui_agents/s3/agents/code_agent.py` (lines 278-333)

Called after code execution completes (step loop ends):

```
After WHILE loop completes:
  │
  ├─ IF completion_reason is set → Generate summary
  │
  └─ _generate_summary(execution_history, task_instruction)
     ├─ Build execution context from history
     │  └─ Format all steps with thoughts and code
     │
     ├─ Create summary_prompt
     │  └─ Include execution_context + summary guidelines
     │
     ├─ Create summary_agent
     │  ├─ System prompt: CODE_SUMMARY_AGENT_PROMPT
     │  ├─ Add message: summary_prompt
     │  └─ Call LLM
     │
     └─ Return summary text
```

### 2.6 Return Format to Worker

**File:** `/home/user/Agent-S/gui_agents/s3/agents/grounding.py` (lines 576-596)

```python
result = {
    "task_instruction": task_instruction,
    "completion_reason": "DONE" | "FAIL" | f"BUDGET_EXHAUSTED_AFTER_{steps}_STEPS",
    "summary": summary_text,
    "execution_history": [
        {"step": 1, "action": "code block or control signal", "thoughts": "..."},
        {"step": 2, "action": "code block or control signal", "thoughts": "..."},
        ...
    ],
    "steps_executed": step_count,
    "budget": 20,
}

# Stored for next Worker turn:
self.grounding_agent.last_code_agent_result = result

# In next Worker turn, formatted into generator_message:
generator_message += f"""CODE AGENT RESULT:
Task/Subtask Instruction: {result['task_instruction']}
Steps Completed: {result['steps_executed']}/{result['budget']}
Completion Reason: {result['completion_reason']}
Summary: {result['summary']}
Execution History:
  Step 1: code_action
  Step 2: code_action
  ...
"""
```

---

## 3. HIERARCHICAL PIPELINE (V2)

### 3.1 Manager-Worker Architecture

**File:** `/home/user/Agent-S/gui_agents/s2/agents/agent_s.py` (lines 87-337)

```
AGENT S2 PREDICT LOOP:
│
├─ PLANNING PHASE (when requires_replan=True)
│  │
│  ├─ Manager.get_action_queue(instruction, observation, ...)
│  │  ├─ STEP 1: Manager._generate_step_by_step_plan()
│  │  │         └─ Output: Natural language plan
│  │  │
│  │  ├─ STEP 2: Manager._generate_dag(instruction, plan)
│  │  │         └─ Output: DAG (nodes + edges)
│  │  │
│  │  └─ STEP 3: Manager._topological_sort(dag)
│  │            └─ Output: Ordered list of subtasks
│  │
│  └─ Update state: requires_replan = False
│
├─ SUBTASK EXECUTION PHASE
│  │
│  ├─ IF needs_next_subtask:
│  │  ├─ Check if subtasks remain
│  │  │  ├─ If empty: Mark task done, return "DONE"
│  │  │  └─ If remain: Pop first subtask
│  │  │
│  │  └─ Set current_subtask, needs_next_subtask = False
│  │
│  ├─ Worker.generate_next_action(
│  │  ├─ instruction: full task
│  │  ├─ subtask: current subtask name
│  │  ├─ subtask_info: detailed subtask description
│  │  ├─ future_tasks: remaining subtasks
│  │  ├─ done_task: completed subtasks
│  │  └─ obs: screenshot
│  │  │
│  │  └─ Output: (executor_info, actions)
│  │
│  └─ step_count += 1
│
├─ COMPLETION HANDLING
│  │
│  ├─ IF "DONE" in actions:
│  │  ├─ Add current_subtask to completed_tasks
│  │  ├─ Set requires_replan = True
│  │  ├─ Set needs_next_subtask = True
│  │  ├─ Reset executor state
│  │  └─ If more subtasks: don't send action to environment
│  │
│  ├─ IF "FAIL" in actions:
│  │  ├─ Save current_subtask as failure_subtask
│  │  ├─ Set requires_replan = True (to regenerate plan)
│  │  ├─ Set needs_next_subtask = True
│  │  ├─ Reset executor state
│  │  └─ If more subtasks: don't send action to environment
│  │
│  └─ ELSE: return action to environment
│
└─ Repeat while not should_send_action
   (Process all subtasks internally before returning to environment)
```

### 3.2 How Manager Plans Tasks

**File:** `/home/user/Agent-S/gui_agents/s2/agents/manager.py` (lines 100-223)

**Initial Planning (turn_count == 0):**
```
_generate_step_by_step_plan():
  │
  ├─ KNOWLEDGE RETRIEVAL (only at turn 0)
  │  ├─ Formulate search query from instruction
  │  ├─ Retrieve similar narrative experiences
  │  │  └─ search for: TASK_DESCRIPTION
  │  ├─ Retrieve knowledge from web (if search_engine available)
  │  │  └─ search for: formulated query
  │  └─ Fuse knowledge + experience + instruction
  │
  ├─ SYSTEM PROMPT UPDATE
  │  └─ Replace "TASK_DESCRIPTION" with full task + integrated knowledge
  │
  ├─ GENERATE PLAN
  │  ├─ LLM input:
  │  │  ├─ System: COMBINED_MANAGER_PROMPT (with task)
  │  │  ├─ User message with screenshot
  │  │  └─ "Please generate the initial plan"
  │  │
  │  └─ LLM output:
  │     └─ Natural language plan (step-by-step)
  │
  └─ Return: (planner_info, plan)
     └─ planner_info contains: search_query, goal_plan, tokens, cost
```

**Re-planning (turn_count > 0 after subtask completion or failure):**
```
IF failed_subtask:
  generator_message = "Subtask X cannot be completed. Generate new plan."
  Include: completed_subtasks, remaining_subtasks

ELSE IF completed_subtasks_list + remaining_subtasks_list > 0:
  generator_message = "Task completed. Revise plan for remaining work."
  Include: completed_subtasks, remaining_subtasks

Then: Same plan generation process
```

### 3.3 How Worker Executes Subtasks

**File:** `/home/user/Agent-S/gui_agents/s2/agents/worker.py` (lines 98-200+)

Worker receives:
```python
generate_next_action(
    instruction: str,           # Full task description
    search_query: str,          # Query for knowledge retrieval
    subtask: str,              # Current subtask name
    subtask_info: Dict,        # Detailed subtask description
    future_tasks: List[Node],  # Remaining subtasks
    done_task: List[Node],     # Completed subtasks
    obs: Dict,                 # Screenshot
)
```

Worker's execution (similar to S3):
```
1. SYSTEM PROMPT SETUP (at turn 0)
   ├─ Replace SUBTASK_DESCRIPTION with current subtask
   ├─ Replace TASK_DESCRIPTION with full task
   ├─ Replace FUTURE_TASKS with remaining task names
   └─ Replace DONE_TASKS with completed task names

2. REFLECTION
   ├─ Load subtask context (turn 0)
   └─ Generate reflection feedback (turn > 0)

3. KNOWLEDGE RETRIEVAL (turn 0)
   ├─ Retrieve similar subtask experiences
   ├─ Append to system prompt if found

4. GENERATE ACTION
   ├─ Add to message history: reflection + text buffer + screenshot
   ├─ Call LLM
   └─ Extract plan and code

5. RETURN
   └─ executor_info, actions (single action)
```

### 3.4 DAG Translation

**File:** `/home/user/Agent-S/gui_agents/s2/agents/manager.py` (lines 225-261)

**DAG Translator Agent:**
```
Input to DAG Translator:
  - Instruction: <full task description>
  - Plan: <natural language plan from manager>

Prompt: DAG_TRANSLATOR_PROMPT
  └─ "Convert plan to JSON DAG structure"
  └─ DAG should have nodes (subtasks) and edges (dependencies)

LLM output: JSON wrapped in <json>...</json> tags
  {
    "dag": {
      "nodes": [
        {"name": "Subtask 1", "info": "Detailed description"},
        {"name": "Subtask 2", "info": "Detailed description"},
        ...
      ],
      "edges": [
        [Node1, Node2],  # Node1 → Node2 (Node2 depends on Node1)
        [Node2, Node3],
        ...
      ]
    }
  }

Parsing: parse_dag(dag_raw)
  └─ Extract JSON from tags
  └─ Validate and create Dag object (Pydantic model)

Topological Sort: _topological_sort(dag)
  └─ DFS-based topological sort
  └─ Output: ordered list of Node objects (execution order)
```

### 3.5 Task and Subtask Summarization

**File:** `/home/user/Agent-S/gui_agents/s2/agents/manager.py` (lines 74-98)

**Task Summarization (after entire task):**
```python
summarize_narrative(trajectory):
  ├─ Input: full trajectory from task execution
  ├─ Agent: narrative_summarization_agent
  ├─ Prompt: TASK_SUMMARIZATION_PROMPT
  │  └─ "Summarize the successful plan or reasons for failure"
  └─ Output: summary for knowledge base
```

**Subtask Summarization (after each subtask):**
```python
summarize_episode(trajectory):
  ├─ Input: subtask execution trajectory
  ├─ Agent: episode_summarization_agent
  ├─ Prompt: SUBTASK_SUMMARIZATION_PROMPT
  └─ Output: summary for lifelong learning reflection
```

**Summarization prompts** (procedural_memory.py:126-140):
- Extract correct steps (no redundant steps)
- No grounded actions, only high-level steps
- Include any hotkeys used
- Provide suggestions (doable by agent, not high-level)

### 3.6 Memory Update

**File:** `/home/user/Agent-S/gui_agents/s2/agents/agent_s.py` (lines 339-380+)

```python
def update_narrative_memory(trajectory):
  │
  ├─ Task-level memory update
  ├─ Save to: {local_kb_path}/{platform}/narrative_memory.json
  └─ Format: Knowledge base entry for future task retrieval

def update_episodic_memory(meta_data, subtask_trajectory):
  │
  ├─ Subtask-level memory update
  ├─ Save to: {local_kb_path}/{platform}/episodic_memory.json
  └─ Format: Knowledge base entry for future subtask retrieval
```

---

## 4. BBON PIPELINE (BEHAVIOR-BASED OPTIMIZATION)

### 4.1 Behavior Narrator Usage

**File:** `/home/user/Agent-S/gui_agents/s3/bbon/behavior_narrator.py` (lines 19-150)

The Behavior Narrator analyzes what changes occurred after an agent action.

**Process:**
```
BehaviorNarrator analyzes:
  │
  ├─ BEFORE screenshot (initial state)
  ├─ ACTION code (pyautogui code)
  ├─ AFTER screenshot (final state)
  ├─ ZOOMED view of action area (optional)
  │
  └─ OUTPUT: Natural language description of changes

INPUT:
  - action: str (pyautogui code, may have multiple semicolon-separated actions)
  - before_screenshot: bytes or image
  - after_screenshot: bytes or image
  - zoomed_screenshot: Optional bytes

PROCESSING:
  1. Extract mouse actions
     ├─ Parse: pyautogui.click(x, y) → "Click"
     ├─ Parse: pyautogui.moveTo(x, y) → "MoveTo"
     └─ Parse: pyautogui.dragTo(x, y) → "DragTo"

  2. Mark action on image
     ├─ Red circle for clicks
     ├─ Blue circle for moveTo
     ├─ Green circle for dragTo
     └─ Green line for drag path

  3. Get zoomed image
     ├─ Center on action coordinates
     ├─ Extract 300x300 region (or custom)
     ├─ Optionally upscale for clarity
     └─ Add bounding box to original image

  4. Call LLM
     ├─ System prompt: BEHAVIOR_NARRATOR_SYSTEM_PROMPT
     ├─ Input: before screenshot + action markers + after screenshot + zoomed view
     ├─ LLM analyzes visible changes
     └─ Output: Natural language description (list of changes)

OUTPUT FORMAT:
  <thoughts>
  [Detailed reasoning about before/after/zoomed view]
  </thoughts>
  <answer>
  [Unordered list of observed changes]
  </answer>
```

### 4.2 Comparative Judge Usage

**File:** `/home/user/Agent-S/gui_agents/s3/bbon/comparative_judge.py` (lines 62-149)

Comparative Judge evaluates multiple trajectory options.

**Process:**
```
ComparativeJudge.judge(
    task_description: str,
    task: str,
    result_dirs: List[str],           # Paths to N different execution results
    all_fact_captions: List[List[str]], # Behavior narrations for each trajectory
):
  │
  ├─ SETUP
  │  ├─ Load system prompt: VLM_EVALUATOR_PROMPT_COMPARATIVE_BASELINE
  │  ├─ Replace <TASK_DESCRIPTION_INPUT> with task
  │  └─ Replace <NUMBER OF TRAJECTORIES> with N
  │
  ├─ BUILD MESSAGE HISTORY
  │  │
  │  └─ For each trajectory i:
  │     ├─ Load initial screenshot (step_0.png)
  │     ├─ Load final screenshot (last step file)
  │     ├─ Add to messages: initial screenshot with caption
  │     ├─ Add to messages: final screenshot with caption
  │     └─ Add fact captions (behavior narrations) for each step
  │
  ├─ EVALUATION
  │  │
  │  ├─ System prompt contains evaluation criteria:
  │  │  ├─ Judge guidelines (strict adherence to user request)
  │  │  ├─ Expected agent behaviors
  │  │  ├─ Key constraints take precedence
  │  │  └─ Spreadsheet modifications preserve formatting
  │  │
  │  └─ LLM compares trajectories:
  │     ├─ Evaluate trajectory 1 against all guidelines
  │     ├─ Evaluate trajectory 2 against all guidelines
  │     ├─ Identify differences
  │     └─ Return: Which trajectory better completes request
  │
  └─ RETURN
     ├─ answer: The index (1-based) of better trajectory
     ├─ thoughts: Detailed reasoning
     └─ selected_trajectory: Path to better result
```

**Judge Evaluation Criteria** (procedural_memory.py:342-395):
1. Adherence to user request
2. Handling of key constraints
3. Spreadsheet formatting preservation
4. Layout and ordering preservation
5. Proper use of application features
6. Clean desktop state (close popups/tabs)
7. Completion vs partial execution

### 4.3 Trajectory Comparison

**Full BBON workflow:**
```
OFFLINE ANALYSIS (post-execution):
  │
  ├─ FOR EACH trajectory:
  │  │
  │  ├─ Step through execution
  │  ├─ Capture screenshots
  │  │
  │  └─ FOR EACH step:
  │     ├─ Extract action code
  │     ├─ Call BehaviorNarrator
  │     │  ├─ Input: before/after/zoomed screenshots + action code
  │     │  └─ Output: description of changes
  │     └─ Save as "fact caption" for this step
  │
  ├─ COMPARE TRAJECTORIES
  │  │
  │  └─ Call ComparativeJudge
  │     ├─ Input: all trajectories + all fact captions
  │     ├─ Input: initial/final screenshots for each
  │     └─ Output: which trajectory is better
  │
  └─ STORE RESULT
     └─ Save analysis for learning
```

**Data structures:**
```
result_dirs = [
    "/path/to/result1",
    "/path/to/result2",
]

all_fact_captions = [
    [
        "Fact 1: Clicked on the File menu.",
        "Fact 2: The File menu appeared with options.",
        "Fact 3: Selected 'Save As' option.",
        ...
    ],
    [
        "Fact 1: Pressed Ctrl+S for save.",
        "Fact 2: Save dialog appeared.",
        ...
    ]
]

# Each trajectory has:
# - initial screenshot: {task_dir}/step_0.png
# - final screenshot: {task_dir}/step_{final_step}.png
# - execution history with fact captions
```

---

## KEY DATA STRUCTURES AND FLOW

### Message Format (LMMAgent)

```python
messages = [
    {
        "role": "system",
        "content": [{"type": "text", "text": system_prompt}]
    },
    {
        "role": "user",
        "content": [
            {"type": "text", "text": "Natural language input"},
            {
                "type": "image_url",
                "image_url": {
                    "url": "data:image/png;base64,{base64_data}",
                    "detail": "high"
                }
            }
        ]
    },
    {
        "role": "assistant",
        "content": [{"type": "text", "text": "LLM response"}]
    }
]
```

### Node Structure (S2 DAG)

```python
class Node(BaseModel):
    name: str       # Subtask name (e.g., "Open Application")
    info: str       # Detailed description

class Dag(BaseModel):
    nodes: List[Node]
    edges: List[List[Node]]  # Each edge is [source_node, dest_node]
```

### Code Execution Result

```python
{
    "task_instruction": str,
    "completion_reason": "DONE" | "FAIL" | "BUDGET_EXHAUSTED_AFTER_N_STEPS",
    "summary": str,
    "execution_history": [
        {
            "step": int,
            "action": str,          # Code or control signal
            "thoughts": str         # Agent's thinking
        },
        ...
    ],
    "steps_executed": int,
    "budget": int,
}
```

---

## ENTRY POINTS

### S3 Entry Point
**File:** `/home/user/Agent-S/gui_agents/s3/cli_app.py` → `main()`
- Initialize OSWorldACI grounding agent
- Create AgentS3 UIAgent with Worker executor
- Run 15-step loop via run_agent()

### S2 Entry Point  
**File:** `/home/user/Agent-S/gui_agents/s2/cli_app.py` → `main()`
- Initialize OSWorldACI or OpenACI grounding agent
- Create AgentS2 UIAgent with Manager planner + Worker executor
- Run 15-step loop via run_agent()
- Update knowledge base with trajectories

---

## KEY FILES SUMMARY

| Component | S3 Files | S2 Files |
|-----------|----------|----------|
| Agent Init | `agents/agent_s.py` | `agents/agent_s.py` |
| Worker | `agents/worker.py` | `agents/worker.py` |
| Manager | - | `agents/manager.py` |
| Grounding | `agents/grounding.py` | `agents/grounding.py` |
| Code Agent | `agents/code_agent.py` | - |
| BBON | `bbon/behavior_narrator.py`, `bbon/comparative_judge.py` | - |
| Prompts | `memory/procedural_memory.py` | `memory/procedural_memory.py` |
| LLM | `core/mllm.py` | `core/mllm.py` |
| CLI | `cli_app.py` | `cli_app.py` |

