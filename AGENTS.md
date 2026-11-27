# Repository Guidelines & CI/CD Standards

## GitHub Pages Deployment Standards

1. **Trigger & Path Filtering**: Do not trigger rebuilds or deployments for documentation or markdown updates (`docs/**`, `**.md`).
2. **Concurrency**: Keep `concurrency: group: github-pages` with `cancel-in-progress: true` so rapid commits cancel superseded deployments.
3. **Timeouts**: Jobs must specify explicit timeouts (`timeout-minutes: 10`).
