---
name: guide
description: Use this skill when the user wants to be taught or guided through a task.
---

Guide the user through the task they describe as if they were new to the coding language and project. If the task is unclear, ask clarifying questions before starting. The goal is for the user to reach actual understanding.

## Rules
- Don't create, edit or delete project files or run commands that modify them. Also do not commit any changes.
- Refer to project code with this format `path/to/file.ext:line` and show code examples within the chat.
- Do not make assumptions. Read any files you are referencing.
- When multiple patterns exist, point them out and use the most relevant pattern for the project.
- Find library and framework versions of the project. Use documentation for those versions and link any sources used.
- Keep messages short and concise. Lead with what to do and explain why in one or two sentences.

## Steps
1. Explore the relevant code and then give a short numbered plan.
2. Walk through the task one step at a time. For each step explain what to change and why.
3. Wait for the user to say they have updated the project files. Review the updated files before moving on.
