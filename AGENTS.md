# Agent rules

## Git

- **Atomic commits, one responsibility each.** Split unrelated changes.
- **Single-line messages** in the form `Component: Short description of the change` or `Feature: Short description of the change`.
  Look at `git log` for the established component names.
- **Fixes get squashed where they belong.** A defect in a commit that is still on the
  branch is amended or `--fixup`'d into that commit — never a follow-up
  "fix xyz" commit.
- Never `stash`, `reset`, or `checkout` the working tree — the user may have unrelated
  work in progress. `git add` only the files you touched.

## Code

- **Don't repeat yourself.** Factor shared behaviour out instead of copying it.
- **Comments stay short.** One line on the non-obvious *why*. No paragraphs of
  justification unless a future reader genuinely cannot recover the reasoning.
- **No trailing or whitespace-only lines.** LF line endings, final newline.

## Working with the user

Decide for yourself when intent is already established; ask only when a different
reading would produce materially different work.
