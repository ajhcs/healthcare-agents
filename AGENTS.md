# Healthcare Agents

Use Node 18.14.1+ and the npm lockfile. See `README.md`, `INSTALL.md` and `CONTRIBUTING.md`. Keep `skills/healthcare-agents/SKILL.md` and router indexes aligned with routing data. Refresh beta briefs and workflow skills after prompt or contract changes.

Keep specialist terminology, checks, source hierarchy and templates. For [evaluations](.claude/commands/eval.md), edit only the requested slug's prompt. Leave the rubric and baselines unchanged, append scores to `eval/results.tsv` and use `eval/run-logs/` for disposable output.

Test affected packages. `npm test` covers release packaging and installation. Separate model evaluation, domain review and release evidence.

For authorized GitHub work use a feature branch and PR, then align local `main` with `origin/main` after merge. For scoped tracker work use `bd`, `bd-agent-sync pull` before writes and `bd-agent-sync push` afterward. Use `bd import` and `bd export` for JSONL.
