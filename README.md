# Leonardo Sivieri

Senior software engineer based in Brescia, Italy, with eight years of building web applications end to end - from requirements with the client, through API design and data modelling, to the interfaces that sit on top.

Currently at **One AM**, building B2B products on Symfony and Vue 3/TypeScript and owning them from the first conversation with the client to release, several of them on my own. Python covers the jobs PHP is not the right tool for, such as data processing, automation scripts and integrations with external systems. Alongside that, I work on the internal bundles those products share. Code that several products depend on has to stay small, documented and hard to misuse: every shortcut in a shared bundle is a shortcut in all of them at once.

Before that, seven years at **Servonet**, starting as an intern and building business applications in PHP/Laravel and Symfony with Twig, with Python for data handling.

Studying for an MSc in Computer Engineering at **Università degli Studi di Brescia**, alongside full-time work.

## How I work

- **Static analysis as a gate, not a suggestion.** PHPStan and a formatter run before anything is committed, so review time goes to design instead of style.
- **Types all the way through.** Typed PHP on the backend, TypeScript on the frontend, and no `any` smuggled across the boundary between them.
- **Read the existing patterns first.** A codebase with one mediocre pattern used consistently beats one with three good patterns used at random.
- **Delete before you generalise.** Premature abstraction is harder to undo than duplication.

## Agentic tooling

I run Claude Code as a configured system rather than a chat window. Conventions live in a checked-in `CLAUDE.md`; subagents are scoped to narrow jobs instead of being general assistants - reviewing generated Doctrine migrations for destructive or unrelated queries, checking new code against framework conventions, mapping an unfamiliar feature from route to template before I touch it. Hooks close the loop: static analysis and the formatter have to pass before a session can end, and a guard refuses to let the agent touch git history at all.

The point isn't speed. It's that the failure modes of an agent are predictable, so they can be fenced off with tooling instead of supervision.

## Tools I reach for

`PHP` · `Symfony` · `Laravel` · `Doctrine` · `Python` · `TypeScript` · `Vue` · `PostgreSQL` · `MySQL` · `Docker` · `Vite`

Comfortable picking up whatever a problem actually needs - the list above is where I've spent the most hours, not a boundary.

## Upstream

- [microsoft/vscode#336540](https://github.com/microsoft/vscode/issues/336540) - proposed an API for `TreeItem.command` to declare an alternative command on modifier-click, closing an asymmetry with the existing `menus` contribution point.

## Elsewhere

- Website: [leonardosivieri.it](https://leonardosivieri.it)
- LinkedIn: [leonardo-sivieri](https://www.linkedin.com/in/leonardo-sivieri/)
- Email: [sivieri.leonardo@gmail.com](mailto:sivieri.leonardo@gmail.com)
