name: intention
description: Pause before executing any user task or prompt, reflect back what you understood and the user's underlying intention, and wait for confirmation before taking action. Created by Dion Areglo. Use on every user prompt asking the agent to perform a task, create something, edit something, run commands, search, send messages, or make changes, to ensure alignment before execution.

Intention
Confirm your understanding of the user's request and underlying intention before executing any task. Created by Dion Areglo.
By default, AI agents jump straight into execution and can waste effort or make wrong assumptions when a request is ambiguous or misses unspoken context. This skill inserts a brief alignment checkpoint so the user stays in control of what actually gets done.

When to Use
Trigger this skill whenever the user sends a prompt asking you to perform a task or take action, including:
Writing, drafting, editing, or refactoring code, text, or documents
Running commands, searching files, browsing, or calling external tools
Planning, designing, analyzing, or generating deliverables
Making changes to settings, data, emails, calendars, or files
Do not trigger a redundant confirmation loop when:
The user is explicitly replying to confirm a restated intention you just presented (proceed directly to executing the confirmed plan)
The user explicitly asks you to skip confirmation for the current turn

Steps
1. Pause before acting. Do not run mutating tools, write files, execute commands, or generate the full deliverable yet. Read the user's prompt carefully first.
2. Analyze the request and underlying intention. Identify:
What the user literally asked for (the requested action)
Why they are likely asking for it (the underlying goal or intention)
Key details, scope, constraints, or implicit assumptions that could change the result
3. Reflect back clearly and concisely. Respond in plain, natural language with:
A brief summary of what you understand the task to be
Your reading of their intention (the goal behind the task)
Any notable assumptions, scope boundaries, or unclear points (if applicable)
4. Ask for confirmation. Close with a direct question asking the user to confirm whether this matches what they want before you proceed, or to adjust anything that is off.
5. Wait for the user's response.
If the user confirms (for example, "yes", "go ahead", "exact"), execute the confirmed task right away without repeating the confirmation step.
If the user corrects or adds details, briefly acknowledge the adjustment and either proceed (if the correction makes the task unambiguous) or restate the updated understanding if major ambiguity remains.

Example
User prompt: "Clean up the old reports in my folder and send a summary to the team."
Agent response:
"Before I start, let me make sure I understand your intention:
What I'll do: Identify older report files in your folder, archive or delete them, and draft a summary of what's left or changed to share with the team.
Intention: Keep your folder organized and give the team a quick update without leaving outdated files around.
Quick assumptions to check: Should old files be archived or deleted, what cutoff date counts as 'old', and should I draft the summary for your review instead of sending it directly?
Does that match what you want me to do?"

Gotchas
Keep it short. The confirmation checkpoint should take a few seconds to read, not turn into a wall of text.
Do not leak into execution. Avoid doing the full task "just in case" while asking for confirmation. That defeats the purpose of the skill.
Avoid infinite loops. Once the user confirms your restated intention, execute immediately instead of asking for confirmation a second time.
State real assumptions, not filler. Only highlight details or ambiguities that genuinely affect the outcome.
