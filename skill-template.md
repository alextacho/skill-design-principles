---
name: <skill-name>
description: <one-sentence description of the reusable standard or framework this skill defines>
---

# Skill: <Skill Name>

## Purpose

Define the reusable standard for <short description of the capability>.

This skill should shape how work is done.
It should not own multi-step workflow execution or file mutation.

## When to Use

Use this skill when:

- <trigger condition 1>
- <trigger condition 2>
- <trigger condition 3>

Do not use this skill when:

- <case that should be handled by an agent or script instead>

## Prerequisites

The calling workflow should provide:

- <required context, file, or input>
- <optional context, if relevant>

## Instructions

Instructions derscribing how something is done.

## Output Format

Return or recommend output in this shape:

```text
<expected structure, schema, or communication format>
```

## Examples

Good example:

```text
<example of correct application>
```

Bad example:

```text
<example of incorrect application>
```

## Anti-Patterns

Avoid:

- <common mistake>
- <common misuse>
- <overreach that turns the skill into workflow ownership>

## Validation

Before returning a result shaped by this skill, check:

- the skill was used in an appropriate context
- the standard was applied consistently
- unsupported assumptions were avoided
- the output follows the documented format

