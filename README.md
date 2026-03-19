# create-skill

Guided skill creation coach that walks you through designing effective Claude Code skills.

## What It Does

This skill guides you through 15+ discovery questions before generating any skill files. It helps you:

- Define a clear, focused purpose for your skill
- Design an appropriate workflow structure
- Identify edge cases and potential issues
- Check for conflicts with existing skills
- Determine the right complexity level (simple vs. playbook structure)
- Generate properly structured SKILL.md and README.md files

## Who It's For

Developers who want to create new Claude Code skills with proper design thinking, rather than jumping straight to writing files.

## Usage

```
/create-skill
```

The skill will guide you through a structured conversation covering:

1. **Initial Discovery** - Purpose, target user, triggers, exit criteria
2. **Design Exploration** - Workflow, inputs, outputs, integrations
3. **Validation** - Edge cases, error handling, red flags
4. **Complexity Assessment** - Simple vs. standard vs. complex with playbooks

## Workflow

```
You invoke /create-skill
        ↓
Answer 15-19 discovery questions
        ↓
Skill checks for conflicts with existing skills
        ↓
Skill assesses complexity level
        ↓
You approve the design
        ↓
Skill generates files in ~/.claude/skills/{name}/
```

## Output

The skill generates:

- `~/.claude/skills/{name}/SKILL.md` - Main skill definition
- `~/.claude/skills/{name}/README.md` - User documentation
- `~/.claude/skills/{name}/references/` - (Optional) Supporting templates for complex skills

## Key Principles

- **One thing well** - Every skill should do one thing excellently
- **Clear boundaries** - Explicit scope prevents creep
- **Iterate before generating** - Better to ask questions than generate wrong
- **Follow patterns** - Reuse proven structures from existing skills

## When NOT to Use

- For quick, one-off tasks (just write the files manually)
- When copying an existing skill with minor changes
- For trivial skills with obvious structure

## License

MIT
