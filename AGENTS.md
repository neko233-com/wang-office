# wang-office agent guidance

- Load [the repository skill](.agents/skills/wang-office/SKILL.md) before changing or consuming this library. It contains exact API routing, known bounds, source pin and targeted validation.
- Follow Wang canonical `const` / `var`, `@Test`, PascalCase names and exact import paths where the current compiler supports them.
- Prefer local incremental checks; reuse the configured shared dependency cache. Keep logs, temporary fixtures and generated build data out of commits. Do not assume authority to contact an external service or push unrelated files.
- Update the skill when public APIs, failure semantics, dependencies, or verification commands change.
