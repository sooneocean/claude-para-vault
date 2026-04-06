# dev-vault

A PARA-structured knowledge base for developers, powered by [clausidian](https://github.com/clausidian/clausidian).

Designed for AI-assisted development workflows — journals, project tracking, research, and continuous self-improvement via `/improve` → analyze → propose → apply cycles.

## Structure

```
areas/      # Long-term focus domains (ai-engineering, dev-environment, etc.)
projects/   # Active initiatives with goals and deadlines
resources/  # References, research notes, learnings, configs
journal/    # Daily logs and weekly/monthly reviews
ideas/      # Potential future work and seeds
templates/  # Note templates for each type
```

> **Convention**: Prefix non-vault subdirectories with `_` to exclude them from clausidian scanning.
> Example: `projects/_my-code-project/` won't be scanned; `projects/my-vault-project.md` will.

## Setup

```bash
npm install -g clausidian
export OA_VAULT=/path/to/dev-vault
clausidian health
```

## Key Files

| File | Purpose |
|------|---------|
| `CONVENTIONS.md` | Frontmatter schema, domains, subtypes, naming rules |
| `AGENT.md` | Agent/Claude Code instructions for vault operations |
| `templates/` | Note templates with `{{PLACEHOLDER}}` syntax |

## Workflows

```bash
clausidian journal          # Start daily log
clausidian note "Title" project  # Create a project note
clausidian health           # Vault health score (0-100)
clausidian sync             # Rebuild indices after manual edits
clausidian review           # Weekly review
```

See `AGENT.md` for full workflow documentation.
