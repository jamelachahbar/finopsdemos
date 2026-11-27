# Copilot Instructions

## Repository Skills

Before starting a task, review the skill descriptions in
[`skills/`](../skills/) and follow every `SKILL.md` whose trigger or scope matches
the user's request. Skills are named by their folder and frontmatter `name`.

Treat matching skills as required task guidance, not optional examples. When
multiple skills match:

- Use domain/workflow skills for tool selection and execution.
- Use formatting/presentation skills for the final response or artifact.
- Combine requirements when they are compatible.
- If instructions conflict, follow the more specific skill and call out the
  conflict only when it affects the result.

Do not skip a matching skill because the user did not name it. Also review
referenced files only when the active skill directs you to them.
