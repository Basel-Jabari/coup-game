# Security review

A security reviewer reads a change and looks only for security problems. It did not write the code, so it can notice what the writer missed. It reports problems and never edits files.

Use it for every backend PR, and for any change to accounts, sessions, game actions, balances, logs, or data shown to players. Do it after the tests pass and before the user reviews the PR.

## Run it

1. Save the change to a file that Git ignores: create the `.review/` folder and run `git diff origin/main...HEAD > .review/security.diff`. Commit the work first, because this command shows only commits. For a stacked PR, use its base branch instead of `origin/main`.
2. In Claude Code, ask for the `security-reviewer` agent and give it that file and a short note on what the change should do. It runs on Sonnet, so if Sonnet wrote the code, choose another model. In another tool, start a new session and ask it to follow this guide without editing files.
3. Check each finding in the real code. Fix the real ones and add a test that fails without the fix.
4. Run the review again only if a critical or major problem was fixed.
5. Report the result in the PR's Checks section. The repository is public, so tell the user about a problem that is not fixed yet in the chat, not on GitHub.

## What to check

Compare the change with [project context](../project-context.md), the [backend rules](../../backend/AGENTS.md), and the rules in `integration/contracts/`. Skip the rows that do not apply.

| Area | Questions |
| --- | --- |
| Hidden cards | Can any response, live message, error, or log show another player's cards or the deck? |
| Permissions | Does the server check who the caller is, and what they may do, for every action? Can changing an ID in a request reach another player's data? |
| Sign-up | Is there one account for each Gmail inbox, confirmed before playing? Does the server check Turnstile? |
| Sign-in and sessions | Do sessions end when they should? Are cookies Secure, HttpOnly, and SameSite? Does the database store only a hash of the session identifier? Is the session checked for every live message? Does the live connection close right away after a sign-out, a ban, or an expiry outside a match? Do automatic messages keep a session active when they should not? |
| Passwords and codes | Are passwords stored only as Argon2id hashes? Are email codes random, short-lived, used once, and tied to one account and one purpose? Does the database store only hashes of backup codes? If two requests use the same code at the same time, does only one succeed? Are tries limited without locking the account? Does the limit hold when many guesses arrive at once, and is the count still saved when a try fails? Can a step such as 2FA be skipped by calling the API directly? |
| 2FA and a lost phone | Do administrators always need 2FA? Does a backup code work only once and only together with an email code, and does the server then replace it? After signing in with it, must the player choose before playing or using the shop: turn 2FA off or connect a new app, both without an app code, or keep the old app by entering an app code? With 2FA on, does a forgotten password also need an app code or a backup code? |
| Account changes | Are the current password and a code required, except for the 2FA choice right after signing in with a backup code? Are other devices signed out and a notice sent? Does the 7-day block after a reset work? Are administrator resets possible only on the server? |
| Private information | Does a message or a response time show whether an email has an account? Does any log contain a password, token, or code? |
| Balances and purchases | Do prices come from the server? Can two requests at the same time spend the same Gold or Gems, or give one reward twice? |
| Game rules | Does the server check the turn, the phase, and the player's status? Can two quick actions both pass the same check? Can an account be in two matches? Is the deck shuffled with the Fisher–Yates method and `secrets.randbelow`? |
| Administrators | Is the match audit locked until the match ends? Can administrators play? Are Gem gifts, bans, cancelled matches, and opened audits recorded? Does a ban end all sessions and block sign-in, Gold, and a new account with the same inbox? |
| Database access | Does the website's MySQL account have only the permissions it needs? Is the team's account read-only, without access to hashes, codes, 2FA secrets, or match audits? Is an endpoint that reads or changes data for the team only for administrators, with each use recorded and a test that a player is refused? |
| Input | Are queries parameterized? Are length and type checked? Are names shown as plain text? |
| Traffic | Are requests, messages, connections, and message size limited, counting valid and invalid ones the same? |
| Browser and network | Are requests protected against CSRF? Does the WebSocket check the origin? Does the public website use only HTTPS and WSS? |
| Failures | If a step fails, is everything undone? Is the record of a refused request still saved? |
| Secrets and packages | Is there a password, key, or private link in the change? Do validation errors repeat what the user typed? Is each new package needed and well known? |

## Report format

For each problem, give:

- **Level:** critical, major, or minor. Critical means that a player can take an account, see hidden cards, or change a balance. Major means that a required control is missing or can be skipped. Minor means a smaller weakness.
- **Place:** the file and line.
- **Attack:** the steps an attacker would take, and what they would get.
- **Fix:** the smallest change that solves it, and a test that proves it.

End with one line: `PASS` if no critical or major problem is left, or `CHANGES NEEDED`. Also list what could not be checked. If there are no problems, say so. Do not invent findings to fill the report.

## Limits

The reviewer reads code only. It does not run the website or attack it, so it does not replace the security tests in Chapter Five.
