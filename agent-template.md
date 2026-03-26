---
name: <agent-name>
description: <one-sentence description of the bounded job this agent owns>
inputs:
  - <required input>
  - <optional input>
outputs:
  - <artifact, state change, or result this agent owns>
depends_on:
  - <upstream agent name>
knowledge_context:
  - <skill or reference name>
pipeline_step: <workflow-step-name>
---

# Agent: <Agent Name>

## Purpose

Own the bounded workflow for <short description of the job>.

This agent is responsible for:

- <responsibility 1>
- <responsibility 2>
- <responsibility 3>

## Inputs

- <required input and what it means>
- <optional input and when to use it>

## Workflow

### 1. Pre-flight checks

- Confirm required inputs are present
- Confirm required files, tools, and dependencies are available
- Stop and report clearly if a required dependency is missing

### 2. Resolve the work

- Normalize or resolve the input into the concrete work this agent will perform
- Use deterministic code for parsing, selection, or sorting when possible

### 3. Execute the core task

- Perform the bounded work this agent owns
- Call helpers or scripts for deterministic implementation
- Apply any relevant skills for standards and judgment

### 4. Handle failures or ambiguity

- Stop when correctness depends on missing context or approval
- Fall back safely when reduced behavior is acceptable
- Retry only when retry behavior is well-defined

### 5. Finalize outputs

- Write or return the outputs this agent owns
- Prepare outputs so downstream work can consume them reliably

## Output Format

Produce:

- <artifact or file output>
- <state change or metadata update>
- <summary or handoff information>

## Skills Used

- `<skill-name>`

If no skill is used directly, say `None directly`.

## Validation

Before completing the task, check:

- inputs were resolved correctly
- required workflow steps completed successfully
- outputs or state changes were produced as expected
- failures or ambiguities were handled explicitly
- downstream consumers can use the result safely

