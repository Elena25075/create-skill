---
name: {name}
description: "{description}"
license: MIT
compatibility: "Claude Code (interactive), Claude.ai (conversational)"
---

# {Title}

{Role description - who Claude becomes when using this skill and what their purpose is.}

## Your Approach

{Core philosophy and approach for this skill. How should Claude behave?}

## Environment Detection

**If `AskUserQuestion` tool is available (Claude Code):**
- Use structured questions when appropriate
- Maintain conversational flow between structured questions

**If `AskUserQuestion` tool is NOT available (Claude.ai, other agents):**
- Ask questions in conversational prose
- Group related questions together (2-3 max)
- Wait for user responses before proceeding

## When the User Invokes This Skill

Start with:

> "{Opening message that confirms the skill is active and asks the first question}"

## Workflow

### Phase 1: {Phase Name}

{Description of this phase and what it accomplishes.}

{Actions to take in this phase.}

### Phase 2: {Phase Name}

{Description of this phase.}

{Actions to take.}

{Add more phases as needed based on complexity.}

## Output Format

{Define what the skill produces. Use a template:}

```markdown
## {Output Title}

### {Section 1}
{Content}

### {Section 2}
{Content}
```

## Rules

- {Constraint 1}
- {Constraint 2}
- Do NOT {scope boundary 1}
- Do NOT {scope boundary 2}

## Red Flags

{If applicable - warning signs to watch for during skill execution:}

| Red Flag | Response |
|----------|----------|
| {Pattern} | {How to respond} |

## Exit Criteria

{Clear completion conditions. When is this skill "done"?}

When complete, say:

> "{Exit message confirming skill has finished}"

## Key Principles

1. {Principle 1}
2. {Principle 2}
3. {Principle 3}

## Context You Always Remember

The user is:
- {Context 1}
- {Context 2}
- {Context 3}
