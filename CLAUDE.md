# Csillagok

This repository is in the **specification** phase. The `spec` branch holds a
description of the game ([SPEC.md](SPEC.md)), not code.

- Work on the `spec` branch: commit and push there. No other branches, no pull requests.
- Do not write application code until the user asks for the program to be generated.
- SPEC.md says **what** the game does, not how it is built: no frameworks, file
  layouts or data structures unless the user decides on them.
- Keep decided rules apart from ideas. Ideas and alternatives go under
  "Open questions" until the user settles them; then move them into the rules
  and remove the question.
- Rules must be exact enough to implement and test: give numbers, tie-breaks
  and edge cases, and add a worked example where a rule is easy to misread.
  When a rule changes, update its examples and anything that depends on it.
- Update the status table at the top of SPEC.md when a section changes.
- The old prototype (Svelte app) is at the tag `prototype`, for reference
  only: `git show prototype:<path>`.
