# Project context

## Sources

Project title: **Design and Security Evaluation of a Multiplayer Coup Platform**.

This note follows the user's decisions up to 27 December 2026. The sources are outside this repository. Paths are relative to the `coup-game` folder:

- `../Ready/ChapterOne/`: Chapter One, version 2.0. It holds the current scope and security rules.
- `../output/pdf/account-rules/Coup_Login_and_Account_Rules.pdf`: the exact account numbers, such as session times, code lifetimes, and waiting times.
- `../Ready/ChapterTwo/`: Chapter Two, version 2.5. It explains how players choose actions on the screen.
- `../Ready/Proposal/Proposal.tex`: the first proposal. Chapter One and later decisions replace it where they differ.

Old drafts and temporary build files are not requirements. This note describes planned work; it does not mean the backend or these controls already exist. Add the exact account numbers to `integration/contracts/` with the backend work that uses them.

## Purpose

Build and evaluate a website dedicated to multiplayer Coup. The physical game requires players to meet in person, which inspired our browser prototype. Online versions of Coup already exist; creating the first online version is not our claim.

The project covers Coup only. Do not add a shared platform for several games, support for future games, or a marketplace for outside developers.

## Scope

- Registration with a confirmed Gmail address, sign-in, sign-out, password protection, and sessions. Cloudflare Turnstile helps block automated registration.
- Player and administrator roles. Administrators cannot play matches.
- Complete Coup rules: turns, challenges, legal bluffing, hidden information, and confirmed results.
- Private rooms and live updates. Hosts share room codes outside the website. There are no friends lists or invitations.
- One Gold balance and one Gems balance for each account, with a record of every change.
- Cosmetic card and table skins, purchases, inventory, and ownership checks. Players can see the host's table skin without owning it.
- Fixed Gold rewards based on confirmed final ranks, paid only when a match ends normally. There is no entry stake or prize pool.
- Email confirmation and password recovery with expiring, single-use codes. The user reads the code in the email and enters it on the website.
- Two-step verification (2FA) with an authenticator app: required for administrators and optional for players.
- Administrator actions: ban an account, cancel a match, give Gems, and read match audits after the match ends.

Gold cannot be bought with Gems or real money. Gems are a test currency that administrators give to players, and the server records each gift. Buying Gems with real money is future work, so there is no payment step. A skin may have a Gold price, a Gems price, or a price in each currency.

Docker runs the application and MySQL on the team's laptop. Public demonstrations use a Cloudflare tunnel, and Brevo sends the email codes. Rented hosting is outside the scope. The technical stack is described in the [repository rules](../AGENTS.md): React, TypeScript, Vite, and Tailwind CSS, with one modular FastAPI backend, Python Coup game logic, MySQL with InnoDB, and WebSockets. FastAPI handles APIs and live messages; the Python game logic applies Coup's rules. InnoDB transactions keep related wallet and inventory changes together.

## Accounts and sessions

**Sign-up.** Each Gmail inbox can have one account. Ignore dots and anything after a plus sign in the Gmail name when checking for duplicates. The email must be confirmed before the player can play.

**Passwords.** Store passwords only as salted Argon2id hashes. Administrator passwords must be Strong and never used before on that account.

**Sign-in.** Users sign in with their email and password. With 2FA on, they also enter a code from the authenticator app. At sign-in, an email code is needed only together with a backup code.

**Backup code.** A player who turns on 2FA gets one backup code for a lost phone. It replaces the app code once, only together with an email code, and the server then gives a new one. After signing in this way, the player must choose before playing or using the shop: turn 2FA off, connect a new app, or keep the old app by entering one app code.

**Email codes.** Each code works once, for one account and one purpose. The server deletes it when it is used, replaced, or a few minutes old. Do not replace codes with emailed links.

**Changes in the settings.** Changing the password, the email, or 2FA needs the current password and one code: an app code if 2FA is on, or an email code if it is off. A new email must be a Gmail address, and it replaces the old one only after the player enters a code sent to it. After a password or email change, the server signs out all other devices and sends a notice by email. It also sends a notice when 2FA is turned off or the app changes. Administrators cannot turn 2FA off.

**Forgotten password.** A player needs an email code, and also an app code if 2FA is on. If 2FA is off, purchases and account changes are blocked for 7 days after the reset, but the player can still play. Nothing removes this block early, and another reset starts the 7 days again. Administrator passwords and 2FA are reset only on the server, never on the website.

**Wrong passwords and codes.** The device that failed must wait before it can try again. Do not lock the account, because a stranger could then lock a player out on purpose. After too many wrong passwords from unknown browsers, password sign-in stops for all unknown browsers until the password is reset. Browsers where the user has signed in before still work.

**Sessions.** Each device has its own session, with an inactivity limit and a maximum lifetime. Both are shorter for administrators. Only the user's own actions restart the inactivity limit; automatic messages from an open tab do not. The maximum lifetime never restarts. The browser keeps a random session identifier in a Secure, HttpOnly, SameSite cookie, and MySQL stores only its hash. If a session expires during a match, the player can finish that match but must sign in again for anything else. If it expires at another time, or the player signs out, the server closes the live connection. Signing out during a match means leaving it. A “Sign out all devices” button ends every session. One account can be in only one match at a time, and another tab or device cannot take over that match.

**Bans.** An administrator bans an account with a recorded reason. A ban without an end date is permanent. The ban ends all sessions of the account, and the account cannot sign in or use its Gold while the ban is active. If the player is in a match, they leave it like a disconnected player. The banned Gmail inbox cannot register again.

## Timeouts, disconnections, and match endings

- **Slow player:** if a player does not decide in time, the server makes a random legal choice.
- **Disconnection:** the player leaves that match and cannot rejoin it, but can join a new one. The other players continue under the normal rules.
- **Gold after leaving:** a player who leaves or disconnects while still in the game gets no Gold from that match, whatever their place. A player who was already eliminated keeps their rank and gets its Gold when the match ends normally, even if they left or disconnected after losing.
- **Match time limit:** if time runs out before anyone wins, all players lose and nobody gets Gold. Players eliminated earlier keep their loss.
- **Server failure:** the match ends without results or Gold and is never restored. Accounts, balances, and skins stay saved.
- **Cancelled by an administrator:** the administrator writes a reason and confirms, and the server records who cancelled which match, when, and why. This record cannot be edited or deleted on the website. Nobody wins, loses, or gets a rank or Gold, including players already eliminated. Players see that the match was cancelled, but not the reason.

## Security and logs

Hosted communication uses HTTPS and WSS (WebSocket Secure). For live messages, the server checks the origin, session, room membership, message format, permission, player status, and the current turn and phase for each action.

The deck stays on the server. Shuffle it with the Fisher–Yates method and Python's `secrets.randbelow`. Protect requests against cross-site request forgery (CSRF), use parameterized queries, and show names as plain text.

The server refuses invalid actions. Limits cover requests, messages, connections, and message size, and they count valid and invalid requests equally. Invalid game requests have no extra penalty. Legal bluffs are valid actions.

| Record | Contents | Who can read it |
| --- | --- | --- |
| Match history | Earlier moves, without hidden cards | Players in that match, until they leave, disconnect, or it ends |
| Match audit | Time, match and player IDs, action, target, result, reason, eliminations, and all cards, including hidden ones | Administrators, only after the match ends |
| Technical log | Errors and system events, without hidden cards | Not decided yet |
| Sign-in log | Time, the account if it exists, and whether the sign-in succeeded | Not decided yet |

- **During a match,** the audit is locked on the website, even for administrators. They see only the match ID, player names, start and elapsed time, each player's state, and the number of refused requests for each player. They do not see why a request was refused, because the reason could hint at a card.
- **After the match ends** for any reason, administrators can open the audit. The server records who opened it, which match, and when.
- **Audits are deleted after 90 days,** unless they are evidence for an active ban.
- **No log contains** passwords, session tokens, or email, app, or backup codes.

Known limit: logs stay on the same laptop as the website, and the project team can read the database directly.

## Boundaries to keep

The server checks permissions, actions, stored prices, ownership, balances, match results, and rewards. It sends each player only the information that player may see. The Coup game logic confirms results, and the Coup reward service applies the agreed Gold amounts once per player per match. Use transactions and unique operation records to prevent partial updates, repeated effects, and double spending.

Players choose an action by clicking or tapping another player, the shared coins, or the deck. Animations show who acted, who was affected, and the result. The frontend shows clear turn information, available actions, loading and waiting states, validation feedback, and connection problems. Disabled buttons help the user, but the server enforces the rules.

## Security design and evaluation

An acceptable security level means passing the stated checks for the agreed threats and test environment. It is not a claim of protection against every attack.

Use STRIDE in Chapter Three's existing threat model section. Mark trust boundaries on its data flow diagram and describe Coup's match states in the system design. Chapter Four explains implementation and security mechanisms. Chapter Five records the test setup, expected and actual outcomes, and Pass or Fail results. Keep details in those existing Palestine Polytechnic University (PPU) report sections rather than adding new deliverables.

Examples of passing conditions:

- Requests for another player's private view return zero forbidden card values.
- Unauthorized actions cause zero protected changes.
- Repeating the same accepted action or valid reward request causes exactly one effect.
- Two purchases competing for funds sufficient for only one produce exactly one purchase, one stored-price deduction, and one inventory addition.
- Expired or used email codes are rejected without changing email status or passwords. Required codes cannot be skipped, and administrators cannot turn 2FA off.
- A player disconnection allows the remaining players to finish the same match.
- An administrator cannot open a match audit before the match ends.

## Not decided yet

Ask the user before building something that needs one of these:

- the match time limit and the decision timers;
- the maximum number of players in a room;
- the Gold amount for each rank, and the skin prices;
- the maximum number of Gems in one gift, and a rule that administrators can never give Gold;
- the limits for the email code used with a backup code;
- who can read the technical log and the sign-in log on the website;
- how administrator accounts are created. The suggestion is only on the server, never on the register page.

## Team and current implementation

Basel owns backend development, Coup game logic, and all frontend–backend integration. Noor owns frontend development, UI design, layout, and styling. Both contribute to security, testing, and documentation.

The existing login and register screens are desktop frontend previews in English. They check fields locally and do not connect to a backend. The agreed account, game, and security behavior above is planned work.
