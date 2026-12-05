# camod design notes

These design notes explain why camod keeps its branch report report sorted, small and free of runtime dependencies.

Scope: branch report for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Default branch names vary between main, master and others, so the parser treats that case explicitly.
