# Independent AI review

Every PR needs a read-only review by a model that did not write it, before the user reviews it. A different model notices different mistakes. For backend PRs, also run the [security review](security-review.md).

Choose the way that works where you are:

- **On the user's PC:** use the script below. Codex reviews Claude's work, and Claude reviews Codex's work. The user allows both tools to run with the accounts already signed in.
- **In a cloud session:** if you can reach the user's PC, run the script there in a temporary copy of the branch, and leave the user's own folder alone. If you cannot, ask a different model of the same tool, in a new context, to review without editing files. In the PR, say which model reviewed it.

The user may also bring findings from their own ChatGPT review. Check them the same way.

## Steps for the script

1. Finish the [self-review](self-review.md) first.
2. Write a short notes file inside the repository, for example under the ignored `.review/` folder. Include the user's requirements, the design values you checked, and the exact rules from Chapter One and the account rules that the change uses. Those two files are outside the repository. For visible changes, add local Figma references and browser screenshots.
3. Run `node scripts/ai-review.mjs --reviewer codex --notes <notes-file>` (or `--reviewer claude`). The default base is `origin/main`; use `--base <branch>` for a stacked PR. Use `--dry-run` to see the command without sending a request.
4. Read the findings and check each one yourself. Fix the valid ones and run the checks again. Ask for another review only when the fixes need one.
5. Write a short result in the PR's Checks section: who reviewed it, the final result, and what is still open or not checked. Never invent a result when a review could not run.

## Limits

- The script sends the diff and notes. It checks that no project file changed during the review and saves the answer to `.review/<reviewer>/latest.md`.
- Codex runs with `--sandbox read-only`: it can read files and run commands, but it cannot write files.
- Claude runs in safe and restricted mode with only Read, Glob, and Grep. Hooks, custom settings, MCP servers, and shell tools are off.
- The reviewer reads code and images only. It does not use a browser, so the implementing tool still checks the real page and runs the tests.
- A review uses the account's model and usage limits. If sign-in or a usage limit stops it, report that and keep the work ready for review. It does not replace the user's own review.
- If a command is not on `PATH`, set `CODEX_BIN` or `CLAUDE_BIN` to its full path. The Codex desktop app keeps its own copy of `codex`, which works here.

References: [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode), [Claude Code programmatic usage](https://code.claude.com/docs/en/headless).
