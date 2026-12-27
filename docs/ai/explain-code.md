# Explain code to the user

Basel must understand every part of the backend: what it does, why it is there, and the syntax. Use this guide after each backend PR, and when the user asks about any code. The explanation belongs in the chat. Do not add long comments to the code or long lessons to the PR for this.

## Before the code

Put these in your first opinion on the task, so one go from the user is enough: the list of files, one sentence on what each file does, and the new ideas that the user will meet, such as "a decorator" or "a database transaction".

## After the code

1. **Start with one real example.** Follow one request from start to end, such as "a player registers", and name each file it passes through.
2. **Go through the files in that order.** For each file, say what it is for. Then show small parts of the real code, a few lines at a time, and explain what they do.
3. **Explain new syntax once.** When something appears for the first time, such as `@router.post(...)`, `async def`, `yield`, or `str | None`, say what it means in plain words and what would happen without it.
4. **Give the reason for each choice,** mainly for security. For example, say why the server gives the same message for a wrong email and a wrong password.
5. **Show how the tests prove it.** Explain at least one test for a normal case and one for an attack or a mistake.
6. **End with two or three short questions** about the code, so the user can check their understanding. Answer the user's own questions before moving on.

## How to write it

- Use short sentences and common words. Explain a technical word the first time you use it.
- Quote the real code, with the file path. Do not invent a simpler version and present it as the project's code.
- Split a long explanation by file. Ask before continuing, instead of sending everything at once.
- Say honestly when a part is complex, and whether a simpler way exists.
- The PR is ready to merge only when the user says they understand it.
