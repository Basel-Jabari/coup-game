# AI tool setup

## Shared instructions

- `AGENTS.md` holds the shared project rules. Codex reads this file. `backend/AGENTS.md` and `frontend/AGENTS.md` add rules for those folders.
- `CLAUDE.md` imports `@AGENTS.md`. The backend and frontend folders have the same small entry file. This keeps one copy of each rule and supports Claude Code sessions that do not read `AGENTS.md` directly.
- `docs/ai/` holds shared task guides. The old root `SKILLS.md` has been removed; the guides now have skill entry files in the tool-specific locations below.

Open this repository's `coup-game` folder in the coding tool. In a plain ChatGPT or Claude chat without repository access, share `AGENTS.md` and the guide for the task. Repository files alone do not give a chat access to the local disk.

## Skills

| Skill | Use |
| --- | --- |
| `coup-backend-feature` | Backend file placement, APIs, game actions, and tests. |
| `coup-backend-data` | Queries, transactions, models, and migrations. |
| `coup-frontend-feature` | Frontend file placement, design matching, and frontend checks. |
| `coup-explain-code` | A simple explanation of the code for the user, with its syntax. |
| `coup-self-review` | The writer checks its own work before another model reviews it. |
| `coup-ai-review` | A read-only review by a model that did not write the change. |
| `coup-security-docs` | Security documents, their PDFs and references, and shared security rules. |
| `coup-pull-request` | Numbered PR titles, clear descriptions, checks, and docs. |

Codex entry files are under `.agents/skills/<name>/SKILL.md`. Claude Code entry files are under `.claude/skills/<name>/SKILL.md`. Each pair has the same small entry file and links to one shared guide. Resolve its relative links from the entry file's folder.

Edit procedures in `docs/ai/`. If a skill name or description changes, update both entry files. Keep the shared rules in `AGENTS.md`, with folder rules in `backend/AGENTS.md` and `frontend/AGENTS.md`. Reopen the repository session if a newly added skill does not appear. The current session's skill list may still reflect the files available when it started.

### Skills from other projects

Do not install a full skill collection. Read it first, then copy only what we need into our own guides. For example, the MySQL part of the [data guide](backend-data.md#avoid-common-mysql-mistakes) started from [ECC](https://github.com/affaan-m/ECC), also called Everything Claude Code. We did not install the rest: its FastAPI guide uses bcrypt and login tokens instead of Argon2id and server sessions, and its default setup adds scripts that run by themselves.

## Security reviewer

An agent is a separate AI helper with its own instructions and a limited set of tools. This project has one: `security-reviewer`, in `.claude/agents/security-reviewer.md`. It can read and search files, but it cannot edit them or run commands. Claude Code uses it directly. Other tools follow the same [security review guide](security-review.md) in a new session.

## Independent reviews

Every PR is reviewed by a model that did not write it. On the user's PC, Codex and Claude Code review each other's work: `scripts/ai-review.mjs` gives the reviewer read-only access, sends the current changes and notes, and saves the answer under the ignored `.review/` folder. Both tools must be installed and signed in on this PC. See the [AI review guide](ai-review.md).

## Official references

- [OpenAI: project instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md).
- [OpenAI: local skill locations](https://learn.chatgpt.com/docs/build-skills).
- [Claude Code: shared instructions and imports](https://code.claude.com/docs/en/memory).
- [Claude Code: skill locations](https://code.claude.com/docs/en/skills).
- [Claude Code: agents](https://code.claude.com/docs/en/sub-agents).
