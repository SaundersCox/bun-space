# Work System

This repository is a durable, portable record of how Saunders works and how agents should help. Its detailed guidance lives in a layered context library rather than one oversized instruction file.

## How the context is organized

`AGENTS.md` is the short entry point. It points agents to [context/INDEX.md](context/INDEX.md), which tells them which topic file to read for the current request. This pattern is called **progressive disclosure**: keep the default context small and load detailed preferences only when they matter.

For example, an agent helping with an editor shortcut reads [references/vscode.md](references/vscode.md); an agent writing a project reads [context/coding/README.md](context/coding/README.md). A calendar task reads the relevant Google Workspace guidance when that file exists. Editor details do not need to shape an unrelated writing or coding request.

## Current direction

- Use cross-platform tools and portable formats where possible.
- Keep active GitHub projects in `~/projects`.
- Use Google Drive and Google Workspace for current cloud collaboration, while keeping future migration possible.
- Use VS Code as the primary development tool, alongside Firefox, Raycast, Gmail, Google Calendar, and Spotify.
- Use Angular, Spring Boot, and PostgreSQL as the comfortable starting stack.
- Use Codex now, with room to add Claude Code and other collaborators later.

## Start here

- [Agent role and working agreement](context/agent-role.md)
- [Environment and file organization](context/environment.md)
- [File naming conventions](context/conventions/file-naming.md)
- [Context library index](context/INDEX.md)
- [Improvement backlog](context/improvement-backlog.md)
