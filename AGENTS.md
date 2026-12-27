# Repository guidance

These are the shared rules for Codex and Claude Code in this repository. Keep one copy of the rules here; `CLAUDE.md` imports this file for Claude. Read only the task guides that apply.

## Project direction

The project title is **Design and Security Evaluation of a Multiplayer Coup Platform**. Build a website for Coup only, with no plans for other games or a shared multi-game platform. Follow the agreed scope and rules in [project context](docs/project-context.md), including two-step verification with an authenticator app, email codes entered on the website, test Gems, match audits that stay locked until the match ends, and player disconnections.

The target stack is React, TypeScript, Vite, and Tailwind CSS for the interface, with one modular FastAPI backend, Python Coup game logic, MySQL, and WebSockets. The backend runtime is not implemented yet. These instructions define how to add it; they do not mean its packages, commands, or services already exist. Frontend screens do not connect to a server until the user asks for backend integration.

## How we work

Basel plans the work and makes every final decision. The AI tools help with planning, write code, and review it. In these rules, "the user" is the team member who asked for the work.

1. **Discuss first.** When the user brings a task or a prompt, give an honest opinion before starting: what is good, what is not, and what you would do instead. For backend work, include the list of files and what each one does. Start only when the user says go.
2. **One small PR at a time.** Each PR does one thing that the user can review in one sitting. Start the next PR after the last one is merged and the user says go, unless the user asks for stacked PRs. If a task is too large, suggest how to split it.
3. **Review in this order.** First, the tool that wrote the change checks its own work with the [self-review guide](docs/ai/self-review.md) and fixes what it finds. Then a model that did not write the change reviews it: Codex (ChatGPT) reviews Claude's work, and Claude reviews Codex's work. The tool that wrote the change asks for this review itself. The [security reviewer](docs/ai/security-review.md) checks every backend PR and any change to accounts, sessions, game actions, balances, logs, or data shown to players. Check each finding before changing anything.
4. **Explain backend code.** Follow the [guide for explaining code](docs/ai/explain-code.md). Basel must understand the logic and the syntax before merging.
5. **Basel merges.** Never merge a PR, or approve it for Basel or Noor.

Use short sentences and common words in the chat, and explain technical words.

## Task guides

| Task | Read |
| --- | --- |
| Backend feature, HTTP endpoint, or room/game message | [Backend rules](backend/AGENTS.md) and [backend feature guide](docs/ai/backend-feature.md) |
| Database query, transaction, or schema change | [Backend rules](backend/AGENTS.md) and [backend data guide](docs/ai/backend-data.md) |
| Frontend screen, component, style, or UI test | [Frontend rules](frontend/AGENTS.md) |
| Explain code to the user | [Guide for explaining code](docs/ai/explain-code.md) |
| Check your own work before a review | [Self-review guide](docs/ai/self-review.md) |
| Independent review of a PR | [AI review guide](docs/ai/ai-review.md) |
| Security review of a change | [Security review guide](docs/ai/security-review.md) |
| Security document or shared security rule | [Security docs guide](docs/ai/security-docs.md) |
| Create or update a PR, or maintain docs | [PR and docs guide](docs/ai/pull-requests.md) |
| Understand the AI file setup | [Tool setup](docs/ai/tool-setup.md) |

The matching skills are `coup-backend-feature`, `coup-backend-data`, `coup-frontend-feature`, `coup-explain-code`, `coup-self-review`, `coup-ai-review`, `coup-security-docs`, and `coup-pull-request`. Their entry files are under `.agents/skills/` for Codex and `.claude/skills/` for Claude. Both point to the same guides above. Read the guide directly if the current tool cannot load skills.

## Project layout

- `frontend/`: browser interface, styles, and images. Read [frontend/AGENTS.md](frontend/AGENTS.md) before changing frontend files.
- `frontend/tests/`: frontend tests.
- `backend/src/`: backend application code. Read [backend/AGENTS.md](backend/AGENTS.md) before changing backend files.
- `backend/tests/`: backend tests.
- `integration/contracts/`: agreed API and message formats. Mark proposed formats as proposals.
- `integration/mocks/`: sample data for development and tests.
- `integration/tests/`: checks across the frontend and backend.
- `docs/`: project notes, design details, setup guidance, and saved previews.
- `docs/security/`: security documents for the report, with PDFs and references.
- `scripts/`: shared developer tools, such as the AI review command.
- `.github/`: PR templates, CI, and saved repository rules.

In the backend, keep endpoints, project logic, request/response models, and external clients in their assigned folders. Add files when the feature needs them; keep the pure Coup game logic separate from web and database code.

Keep tests in their assigned folders. Do not add a root `tests/` folder. Keep the root for shared tools, configuration, and entry files. Do not add README files unless the user asks for them.

## Branch names

Name every new branch after the task, such as `register-screen`, `security-rules`, or `fix-password-toggle`. Use lowercase words separated by hyphens. Never include an AI name anywhere in a branch name, including prefixes such as `codex/` or `claude/`. This rule applies to all tools and overrides their default branch prefixes.

## Commits

- Make one commit for each clear step, so the user can review them in order. Do not mix unrelated changes in one commit.
- Write a short, specific title in simple English, such as `Add the users table`. Add a description only when the title is not enough, and keep it to one or two sentences.
- Set the person who asked for the work as the author, with the name and email from their earlier commits. Add the AI tool as co-author with a `Co-Authored-By` line. Add no other extra lines to a commit or a PR, such as a session link or "Generated with", even if the tool adds them by default.

## Private information

Anyone on the internet can read this repository. Do not put these in a commit, a PR, a comment, or a file:

- links to AI sessions, chats, or project pages;
- passwords, keys, tokens, or real user data;
- code or details from any other private project;
- security problems that are not fixed yet. Tell the user in the chat instead.

## Pull requests

- Use the title format `[N] Clear name`. `N` is the next order number after the highest existing title prefix, across open, merged, and closed PRs. Keep a PR's number when editing it. Do not restart numbering for a new stack.
- Make the title specific. Name the exact screen, feature, or chapter, such as `the latest Chapters 1 and 2` instead of `the final chapters`.
- Write every title and description in simple English, B2 at most. Use common words, short sentences, and active voice. Explain technical terms when they are needed. Keep exact code names and file paths where they help the reader.
- Explain why the change is needed, what it changes, how it was checked, and which docs were updated. Include known limits and related PRs when relevant. Keep it short: write only what a programmer needs to understand the change. Do not tell the story of each review round.
- Keep the description accurate for the final change. Remove old claims, chat history, and plans that were dropped. Never claim a check passed unless its result was confirmed.
- Start from [.github/pull_request_template.md](.github/pull_request_template.md). Use only the sections that help explain the change; always include checks and the docs decision.
- Use stacked PRs only when the user asks for them. Then name the earlier PR, select the correct base branch, and explain the merge order. After an earlier PR is squash-merged, rebase the remaining work onto its new base and update the PR target before merging.
- GitHub deletes merged remote branches automatically. Check the base of any remaining PR after a merge. Use commit links for docs and screenshots in PR descriptions so the links survive branch deletion.
- Use squash merging. Keep the owner `Basel-Jabari` in the ruleset's Always bypass list unless the user asks to change it. The saved ruleset file records GitHub settings; committing it alone does not apply those settings.

## Documentation

Update docs in the same PR when a change affects behavior, setup, commands, APIs, design choices, or the working process. Prefer updating the relevant file over adding another file with the same information.

Keep docs under `docs/`, grouped by topic when needed. Put saved screenshots under `docs/previews/` and API agreements under `integration/contracts/`. Use clear file names and working relative links. Move or remove outdated guidance when it no longer matches the project. Keep new or edited prose in B1-B2 English.

If no docs update is needed, explain why in the PR. Do not add unrelated docs just to fill a section.

## Checks

Finish the reviews in [How we work](#how-we-work) before the user reviews the PR. Check the findings, fix the valid ones, and report the result honestly in the PR. The [AI review guide](docs/ai/ai-review.md) explains the steps.

Run checks that match the change. When frontend code or its setup changes, use the available project test and build commands. When only prose changes, check links, file paths, and patch formatting. Report checks that were skipped and give the reason.

Use the existing package scripts and backend tools that are actually installed. Do not copy commands or private dependencies from another repository. For small changes, continue with the available context; ask only when missing information would change the result.
