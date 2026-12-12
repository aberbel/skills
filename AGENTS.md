# Repository guide

- This is a source-only collection of reusable agent skills, not an application. There is no README, build, test, lint, or codegen pipeline to run.
- The skill entrypoint is `*/skills/<name>/SKILL.md` under either `.agents/` or `.opencode/`. Keep the frontmatter `name` aligned with the directory name; all current skills intentionally use `disable-model-invocation: true`.
- `.agents/skills/` and `.opencode/skills/` are separate skill sets. Do not assume similarly named or related behavior is shared, and do not move or duplicate files between them without an explicit request.
- `spec` and `spec-impl` form one workflow: edits to spec structure, status terms, branch names, or `specs/.spec-config.yml` must be reconciled between `.agents/skills/spec/SKILL.md`, `.agents/skills/spec/template.md`, and `.agents/skills/spec-impl/SKILL.md`.
- These skills run in the user's target project. Paths such as `specs/` and `CLAUDE.md` are intentionally runtime references; their absence here is not a missing repository artifact.
- `.opencode/package.json`, its lockfile, `.gitignore`, and `node_modules/` are local OpenCode bootstrap files excluded by `.opencode/.gitignore`; the editable OpenCode source is `.opencode/skills/`.
- For changes, validate the exact Markdown contract by reviewing the full `SKILL.md` and any referenced sibling file. Preserve explicit phases, stop/wait points, output formats, and out-of-scope rules; they are behavior, not prose.
