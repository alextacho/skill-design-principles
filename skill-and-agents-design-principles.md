# Design Principles For Skills And Agents

Use this file as the default guide for designing, planning, creating, and reviewing skills and agents.

## Core Model

- `skills` define reusable standards, decision rules, and behavioral overlays
- `agents` own bounded work with explicit inputs, outputs, and workflow responsibility
- `helpers` hold deterministic runtime logic
- `scripts` handle operational automation for files, environment, and external systems

Short version:

- skills shape work
- agents own work
- helpers implement deterministic logic
- scripts execute mechanics

## Main Goal

Design capabilities so they are:

- easy to understand
- easy to compose
- easy to maintain
- easy to validate
- explicit about ownership

## What Each Layer Owns

### Skill

A skill answers:

> How should this kind of work be done?

A skill usually contains:

- standards
- trigger conditions
- decision rules
- reusable procedures
- quality expectations
- output conventions
- examples and anti-patterns

A skill should not primarily own:

- artifact production
- workflow progression
- state mutation
- retries or dependency management

### Agent

An agent answers:

> Who is responsible for doing this concrete piece of work?

An agent usually contains:

- a bounded job
- explicit inputs
- explicit outputs
- workflow steps
- artifact or state ownership
- dependency awareness
- validation criteria

Agents may use skills.
Skills should not depend on agents.

### Helper

Use a helper when logic is:

- deterministic
- reusable
- better expressed in code than in prompt text
- worth testing in isolation

### Script

Use a script when the work is:

- setup
- linting
- sync
- downloading
- code generation
- file mutation
- maintenance

Scripts are especially appropriate for deterministic, environment-facing operations.

## Decision Rules

### Make it a skill if:

- it is cross-cutting
- it applies across workflows
- it defines standards, policy, routing, or methodology
- it teaches judgment
- it needs trigger logic more than dependency logic

### Make it an agent if:

- it owns a bounded task
- it has a clear start and finish
- it declares inputs and outputs
- it produces an artifact or state change
- downstream work depends on its result
- it should be independently retriable, skippable, or trackable

### Make it a helper if:

- the logic is deterministic
- it belongs in code rather than prompt text
- multiple agents or skills may call it

### Make it a script if:

- it operates on the repo, files, environment, or external systems
- it is an executable step rather than reusable behavioral guidance

## Skill vs Agent

This is the most important boundary.

A skill owns:

- standards
- heuristics
- checklists
- trigger conditions
- frameworks
- examples
- anti-patterns

An agent owns:

- execution responsibility
- workflow sequencing
- artifact creation or mutation
- approval loops
- validation gates
- downstream handoff

Quick test:

- If the file mostly says “use this method” or “apply these rules,” it is probably a skill.
- If the file mostly says “read input, run steps, update files, validate result,” it is probably an agent.

## Design Principles

### 1. Single Responsibility

Each skill or agent should do one clear job.

### 2. DRY

Do not repeat guidance, workflows, examples, or terminology unless repetition clearly helps.

Prefer:

- shared templates
- shared helper code
- shared schema docs
- reusable standards in skills

### 3. Composition Over Monoliths

Prefer small composable units.

Typical pattern:

- parent agents orchestrate
- child agents own bounded steps
- skills define shared standards

### 4. Explicit Interface

Every unit should make its contract obvious.

A skill should clearly state:

- when to use it
- what context it expects
- what standard it defines
- what output shape it recommends

An agent should clearly state:

- required inputs
- owned outputs
- workflow steps
- failure conditions
- validation requirements

### 5. Separation of Concerns

Keep these separate:

- policy from execution
- standards from workflow ownership
- deterministic code from prompt text
- validation rules from generation logic
- repo operations from runtime reasoning

### 6. Progressive Disclosure

Put the minimum necessary guidance in the main file.

Only add extra material when needed:

- examples
- schemas
- references
- implementation notes

### 7. Convention Over Configuration

Use consistent naming, structure, and section order across skills and across agents.

### 8. Idempotence

Running the same process twice should not create contradictory state.

### 9. Fail Loudly, Fallback Cleanly

If required context, files, or tools are missing:

- say so clearly
- stop if correctness depends on them
- otherwise fall back safely

### 10. Least Surprise

Names and files should match their real role.

Avoid:

- skills that mostly perform stateful execution
- agents that are just general guidance
- hidden side effects

### 11. Testability

Design each unit so it can be checked with concrete scenarios.

### 12. Locality of Change

Small changes should require editing one place, not many.

## Workflow Principles

- Treat workflow as a graph, not a script, when the system needs retries, branching, reuse, or resume support.
- Route by complexity so simple requests do not trigger heavyweight workflows.
- Encode quality gates explicitly instead of relying on vague reminders.
- Distinguish critical from non-critical work.
- Persist state and artifacts when workflows need auditability or resume support.

## Prompt And Runtime Principles

- Keep prompts inspectable.
- Put deterministic logic in code, not prompts.
- Use machine-readable agent contracts.
- Load context explicitly from known files or manifests.
- Avoid hidden domain assumptions in prompt text.

## Dependency Direction

Use this as the default:

- rules shape skills
- skills shape agents
- agents call helpers
- agents may run scripts

Skills should not own multi-step workflow execution.

## Recommended Structure

Use folders as the durable default:

```text
/rules
/skills/<skill-name>/SKILL.md
/agents/<agent-name>/AGENT.md
/helpers/...
/scripts/...
```

Folder-per-agent and folder-per-skill scales better than flat files.

## Recommended Skill Structure

A good skill usually includes:

- identity
- purpose
- when to use
- instructions or framework
- output format
- examples
- anti-patterns
- validation

## Recommended Agent Structure

A good agent usually includes:

- machine-readable contract
- identity
- purpose
- inputs
- workflow
- output format
- skills used
- validation

## Planning Checklist

Before creating a new capability, ask:

1. Is this primarily reusable guidance or a framework?
   If yes, design a skill.

2. Is this primarily a bounded work unit with execution responsibility?
   If yes, design an agent.

3. Is the logic deterministic and better expressed in code?
   If yes, design a helper or script.

4. Does this mutate files, track status, require approval, or produce artifacts?
   If yes, it is probably agent-owned.

5. Will other workflows need the same heuristics or quality rules?
   If yes, extract them into a skill.

## Review Checklist

When reviewing a skill:

- Is the responsibility narrow and clear?
- Are trigger conditions explicit?
- Does it define standards rather than own execution?
- Are examples and anti-patterns useful?
- Is duplicated guidance extracted where possible?
- Does it fail clearly when context is missing?

When reviewing an agent:

- Is the job bounded and well-defined?
- Are inputs and outputs explicit?
- Does it own a real workflow or state change?
- Does it use skills for standards instead of duplicating them?
- Are validation and failure handling explicit?
- Could deterministic logic be moved into code?

## Practical Heuristics

- If it produces an artifact, it is probably an agent.
- If it teaches a method, it is probably a skill.
- If it edits files through a sequence of steps, it is probably an agent.
- If it contains many examples and anti-patterns, it is probably a skill.
- If it mostly wraps deterministic implementation, it may not need a skill at all.

## Bottom Line

Keep the architecture crisp:

- `skills` are reusable standards and frameworks
- `agents` are bounded workflow owners
- `helpers` are deterministic runtime logic
- `scripts` are operational automation

When in doubt:

- extract reusable judgment into a skill
- assign stateful execution to an agent
- move deterministic mechanics into code

