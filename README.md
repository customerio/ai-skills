# ai-skills

A collection of AI agent skills for various use cases, following the [agentskills.io](https://agentskills.io) standard.

## Install

```bash
npx skills add customerio/ai-skills
```

Install one skill:

```bash
npx skills add customerio/ai-skills --skill customerio-send-transactional
```

Or copy a folder from `skills/` into your agent's skills directory, such as
`.claude/skills/` for Claude Code.

## Skills

| Skill | Use it to |
|-------|-----------|
| `customerio-integrate` | Plan a Customer.io integration and choose which keys go where |
| `customerio-track-events` | Send `identify`, `track` and `page` calls from a browser app or a Node, Python or Go backend |
| `customerio-send-transactional` | Send transactional email, push and SMS from backend code |
| `customerio-webhooks` | Receive and verify reporting webhooks and webhook-action requests |
| `customerio-email-best-practices` | Get email delivered: sending domains, unsubscribes, bounces and testing |
| `email-accessibility-checker` | Review email HTML for accessibility issues |

These skills teach an agent to write code that uses Customer.io. To let an
agent work in a Customer.io account (build segments, edit emails, read
metrics), use the Customer.io plugin for your agent, such as
[customerio/claude-plugin](https://github.com/customerio/claude-plugin), or
the [`cio` CLI](https://github.com/customerio/cli).

`SOURCES.md` lists where each skill's facts come from, so they can be
checked when the product changes.

## Structure

- `skills/` — published skills, one directory per skill.
- `template/` — starter skill to copy when authoring a new one.

## What is a skill?

A skill is a directory containing a `SKILL.md` file with YAML frontmatter
(`name`, `description`) and Markdown instructions. Claude loads the `description`
to decide when the skill applies, then reads the body on demand. Skills may
bundle extra files (scripts, references, assets) alongside `SKILL.md`.

## Authoring a skill

1. Copy `template/` to `skills/<your-skill-name>/`.
2. Edit `SKILL.md` frontmatter and body.
3. Keep the `description` specific — it is the only text used for triggering.

## Frontmatter fields

| Field | Required | Notes |
|-------|----------|-------|
| `name` | yes | kebab-case, matches directory name |
| `description` | yes | when to use the skill + what it does |
| `license` | no | SPDX identifier |
| `allowed-tools` | no | restrict tools the skill may call |
