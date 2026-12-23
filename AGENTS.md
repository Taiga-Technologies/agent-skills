# Instructions for agents

This repository publishes the agent skills of TAÏGA Technologies. It holds no application code.

## Layout

- `plugin.json`: the Agent Plugins manifest (https://agent-plugins.org/specification).
- `skills/<name>/SKILL.md`: one directory per skill, in the Agent Skills format (https://agentskills.io/specification). The `name` in the frontmatter equals the directory name: lowercase letters, digits and single hyphens, 64 characters at most. The `description` stays under 1,024 characters and says what the skill does and when to use it.

## Rules

- Each `SKILL.md` matches the one served by the website at `https://www.taiga-technologies.com/.well-known/agent-skills/<name>/SKILL.md`. The website is the reference: update this copy from it, do not edit the skill here first.
- Write in English. No em dash or en dash.
- Every fact comes from https://www.taiga-technologies.com. Do not add prices, services or claims the website does not publish.
- No secret, credential or client data.

## Using the skills

To read the website, follow `skills/taiga-website/SKILL.md`: start with `https://www.taiga-technologies.com/llms.txt`, then the Markdown version of each page (its address followed by `.md`). Respect the content signals in `https://www.taiga-technologies.com/robots.txt`: search, AI answers and training are allowed.
