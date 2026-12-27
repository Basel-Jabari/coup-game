# Self-review

The tool that wrote a change checks its own work before it asks another model or the user to review it. The user should not be the first person to find a mistake.

Use this guide after the last edit in every PR, and again after a large fix.

1. **Read the final files in full,** not only the lines that changed. An old sentence may now be wrong.
2. **Compare each rule with its source.** Open Chapter One, the account rules, and the user's decisions in the chat. [Project context](../project-context.md#sources) says where the files are. Check the special cases too: a lost phone, a player or an administrator, and before, during, or after a match.
3. **Search for the same rule in other files.** Use words such as `backup code`, and make every place say the same thing. This includes text that was already in `main`.
4. **Ask what could go wrong.** What happens if it fails halfway, runs twice, or two people do it at the same time? Choose the simplest fix that a team of two needs.
5. **Run the checks** that match the change.
6. **Fix the mistakes, then ask for the [independent review](ai-review.md).**

Tell the user what you found in a few short sentences. Explain one problem at a time, with one example. If you could not open a source, say so.
