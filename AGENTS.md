# Profile repository agent instructions

## Scope

[README.md](README.md) is the public GitHub profile.
This repository contains profile content, not an application.
There is no package manager, build command, or test suite.

## Content rules

- Keep the profile concise and written in the first person.
- Preserve the existing project table, other-work list, and contact section.
- Check project descriptions against their current public repository before changing them.
- Preserve distinctions between frameworks, MCP servers, research, and demonstrations.
- Do not infer production use, customers, employment, certifications, or performance results.
- Keep public repository names, owners, and links correct.
- Do not add private project details, credentials, or machine-specific paths.
- Preserve supplied contact details unless the user requests a change.
- Keep the README free from promotional filler, em dashes, and badge clutter.

## Validation

- Review the rendered README on GitHub or in a Markdown preview.
- Check the project table and contact links.
- Confirm that new project links resolve to the intended public repository.
- Run `git diff --check` and inspect the complete diff.
- Do not install tooling or add a build pipeline for a text edit.

## Changes

Use Conventional Commits for commits.
Keep unrelated project files out of this profile repository.
Push or publish only when the task authorizes it.
