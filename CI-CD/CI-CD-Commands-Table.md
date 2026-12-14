# ⚡ CI/CD Commands and Syntax Quick Reference

> Companion to `CI-CD-Master-Cheat-Sheet.md`. Tables only: snippet, purpose, example.

---

## 📘 1. YAML Syntax

| Syntax | Purpose | Example |
|--------|---------|---------|
| `key: value` | Key-value pair (colon + space) | `name: devops` |
| `key:` + indented lines | Nested object | `server:`<br>`  port: 80` |
| `- item` | Block list item | `- docker` |
| `[a, b]` | Inline list | `hobbies: [chess, cricket]` |
| `true` / `false` | Boolean | `learning: true` |
| `"true"` | String (quoted) | `flag: "true"` |
| `'3.10'` | Quote versions to avoid `3.1` | `python-version: '3.10'` |
| `\|` | Literal multi-line (keeps newlines) | `run: \|` then indented lines |
| `>` | Folded multi-line (newlines become spaces) | `description: >` |
| `# text` | Comment | `# explain this` |
| `&anchor` / `*alias` | Reuse a block | `base: &b {a: 1}` then `x: *b` |
| 2 spaces, no tabs | Indentation rule | Tabs break parsing |

---

## 📘 2. Workflow Skeleton

| Syntax | Purpose | Example |
|--------|---------|---------|
| `.github/workflows/x.yml` | Required location of workflows | `.github/workflows/ci.yml` |
| `name:` | Workflow display name | `name: CI` |
| `run-name:` | Custom title for each run | `run-name: Deploy by ${{ github.actor }}` |
| `on:` | Triggers | `on: push` |
| `jobs:` | Map of jobs | `jobs:`<br>`  build:` |
| `<job_id>:` | Job identifier | `build:` |
| `runs-on:` | Runner selection | `runs-on: ubuntu-latest` |
| `steps:` | Ordered steps | `steps:`<br>`  - run: echo hi` |
| `name:` (step) | Step label | `- name: Install deps` |
| `uses:` | Run an action | `uses: actions/checkout@v4` |
| `with:` | Inputs for an action | `with:`<br>`  node-version: 20` |
| `run:` | Run shell command(s) | `run: npm test` |
| `id:` | Step identifier for outputs | `id: build` |
| `shell:` | Choose shell | `shell: bash` |
| `working-directory:` | Folder for `run` | `working-directory: ./app` |
| `timeout-minutes:` | Kill hung job/step | `timeout-minutes: 15` |
| `defaults.run` | Default shell/dir for all `run` | `defaults:`<br>`  run:`<br>`    shell: bash` |

---

## 📘 3. Triggers

| Syntax | Purpose | Example |
|--------|---------|---------|
| `on: push` | Every push | `on: push` |
| `on: [push, pull_request]` | Several events | `on: [push, pull_request]` |
| `push.branches` | Limit to branches | `branches: [main, 'release/*']` |
| `push.branches-ignore` | Exclude branches | `branches-ignore: ['wip/**']` |
| `push.tags` | Tag pushes | `tags: ['v*']` |
| `push.paths` | Only when these files change | `paths: ['src/**', 'app/**']` |
| `paths-ignore` | Skip when only these change | `paths-ignore: ['*.md', 'docs/**']` |
| `pull_request.branches` | PRs targeting branches | `branches: [main]` |
| `pull_request.types` | PR activity types | `types: [opened, synchronize, reopened, closed]` |
| `schedule` + `cron` | Time-based (UTC) | `- cron: '0 0 * * *'` |
| `workflow_dispatch` | Manual run button | `on: workflow_dispatch` |
| `workflow_dispatch.inputs` | Manual form fields | `inputs:`<br>`  environment:`<br>`    type: choice`<br>`    options: [staging, production]` |
| `workflow_call` | Make reusable workflow | `on: workflow_call` |
| `workflow_run` | Run after another workflow | `workflows: ["Run Tests"]`<br>`types: [completed]` |
| `repository_dispatch` | External API trigger | `types: [deploy-request]` |
| `release` | On release events | `types: [published]` |

---

## 📘 4. Cron Cheat Table (UTC)

Format: `minute hour day-of-month month day-of-week`

| Meaning | Cron |
|---------|------|
| Every day midnight | `0 0 * * *` |
| Every Monday 9:00 | `0 9 * * 1` |
| Every Monday 2:30 | `30 2 * * 1` |
| Every 6 hours | `0 */6 * * *` |
| Every 12 hours | `0 */12 * * *` |
| Every 15 minutes | `*/15 * * * *` |
| Weekdays 9:00 IST (03:30 UTC) | `30 3 * * 1-5` |
| 1st of month midnight | `0 0 1 * *` |
| Sundays 00:00 | `0 0 * * 0` |

---

## 📘 5. Matrix and Strategy

| Syntax | Purpose | Example |
|--------|---------|---------|
| `strategy.matrix` | Run job per combination | `matrix:`<br>`  python-version: ['3.10', '3.11']` |
| `${{ matrix.x }}` | Use current value | `python-version: ${{ matrix.python-version }}` |
| Multiple axes | Cross product | `os: [ubuntu-latest, windows-latest]` + versions |
| `exclude` | Drop a combination | `- os: windows-latest`<br>`  python-version: '3.10'` |
| `include` | Add combination/extra vars | `- os: ubuntu-latest`<br>`  experimental: true` |
| `fail-fast: false` | Do not cancel siblings on failure | `strategy:`<br>`  fail-fast: false` |
| `max-parallel` | Limit concurrency | `max-parallel: 2` |

---

## 📘 6. Runners

| Syntax | Purpose | Example |
|--------|---------|---------|
| `ubuntu-latest` | GitHub-hosted Linux | `runs-on: ubuntu-latest` |
| `windows-latest` | GitHub-hosted Windows | `runs-on: windows-latest` |
| `macos-latest` | GitHub-hosted macOS | `runs-on: macos-latest` |
| `self-hosted` | Any self-hosted runner | `runs-on: self-hosted` |
| Label list | Target by labels (all must match) | `runs-on: [self-hosted, linux, my-linux-runner]` |
| `./config.sh --url <repo> --token <t>` | Register self-hosted runner | Shown on Settings, Actions, Runners |
| `./run.sh` | Start runner (foreground) | `./run.sh` |
| `sudo ./svc.sh install` / `start` | Run as a service | `sudo ./svc.sh install && sudo ./svc.sh start` |
| `./config.sh remove --token <t>` | Unregister runner | Cleanup |

---

## 📘 7. Env, Contexts, Outputs

| Syntax | Purpose | Example |
|--------|---------|---------|
| `env:` (workflow/job/step) | Set environment variables | `env:`<br>`  APP_NAME: myapp` |
| `$VAR` | Read env in shell | `echo "$APP_NAME"` |
| `${{ env.VAR }}` | Read env in expression | `if: env.APP_NAME == 'myapp'` |
| `${{ github.sha }}` | Commit SHA | `echo ${{ github.sha }}` |
| `${{ github.ref_name }}` | Branch/tag name | `echo ${{ github.ref_name }}` |
| `${{ github.ref }}` | Full ref | `refs/heads/main` |
| `${{ github.actor }}` | Who triggered | `echo ${{ github.actor }}` |
| `${{ github.event_name }}` | Event name | `if: github.event_name == 'push'` |
| `${{ github.repository }}` | `owner/repo` | `echo ${{ github.repository }}` |
| `${{ github.head_ref }}` / `base_ref` | PR source / target branch | `echo ${{ github.head_ref }}` |
| `${{ github.event.action }}` | PR/issue action type | `opened`, `closed` |
| `${{ github.event.head_commit.message }}` | Push commit message | `echo "${{ github.event.head_commit.message }}"` |
| `${{ github.event.schedule }}` | Cron that fired | `echo ${{ github.event.schedule }}` |
| `${{ github.event.client_payload.x }}` | Dispatch payload | `${{ github.event.client_payload.environment }}` |
| `${{ runner.os }}` | Runner OS | `echo ${{ runner.os }}` |
| `${{ secrets.NAME }}` | Secret value | `${{ secrets.DOCKER_TOKEN }}` |
| `${{ vars.NAME }}` | Non-secret config variable | `${{ vars.REGION }}` |
| `${{ inputs.name }}` | Dispatch/call input | `${{ inputs.environment }}` |
| `echo "k=v" >> "$GITHUB_OUTPUT"` | Set step output | `echo "date=$(date +%F)" >> "$GITHUB_OUTPUT"` |
| `${{ steps.<id>.outputs.<k> }}` | Read step output | `${{ steps.date.outputs.date }}` |
| `jobs.<id>.outputs` | Expose output from job | `outputs:`<br>`  d: ${{ steps.date.outputs.date }}` |
| `${{ needs.<job>.outputs.<k> }}` | Read another job's output | `${{ needs.build.outputs.d }}` |
| `echo "X=1" >> "$GITHUB_ENV"` | Set env var for later steps | `echo "VER=1.2" >> "$GITHUB_ENV"` |
| `echo "text" >> "$GITHUB_STEP_SUMMARY"` | Markdown on run summary page | `echo "## Report" >> "$GITHUB_STEP_SUMMARY"` |
| `::warning::msg` / `::error::msg` | Log annotations | `echo "::warning::empty body"` |

---

## 📘 8. Job Flow and Conditionals

| Syntax | Purpose | Example |
|--------|---------|---------|
| `needs: job` | Run after a job succeeds | `needs: build` |
| `needs: [a, b]` | Wait for several jobs | `needs: [lint, test]` |
| `if:` | Conditional step/job | `if: github.ref == 'refs/heads/main'` |
| `success()` | Previous OK (default) | `if: success()` |
| `failure()` | Something failed | `if: failure()` |
| `always()` | Run regardless | `if: always()` |
| `cancelled()` | Run was cancelled | `if: cancelled()` |
| `continue-on-error: true` | Failure does not fail job | `continue-on-error: true` |
| `contains(a, b)` | Substring/array check | `if: contains(github.ref, 'feature')` |
| `startsWith(a, b)` | Prefix check | `if: startsWith(github.ref, 'refs/tags/')` |
| `&&`, `\|\|`, `!` | Logic operators | `if: github.event_name == 'push' && success()` |
| `concurrency` | One run at a time per group | `group: ${{ github.ref }}`<br>`cancel-in-progress: true` |
| `environment:` | Bind job to environment (approvals) | `environment: production` |
| `permissions:` | Limit token scopes | `permissions:`<br>`  contents: read` |

---

## 📘 9. Common Actions

| Action | Purpose | Example |
|--------|---------|---------|
| `actions/checkout@v4` | Download repo code | `- uses: actions/checkout@v4` |
| `actions/setup-python@v5` | Install Python (+ cache) | `with: { python-version: '3.12', cache: pip }` |
| `actions/setup-node@v4` | Install Node (+ cache) | `with: { node-version: 20, cache: npm }` |
| `actions/cache@v4` | Cache folders | `with:`<br>`  path: ~/.cache/pip`<br>`  key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}` |
| `actions/upload-artifact@v4` | Save files from run | `with: { name: report, path: report.txt }` |
| `actions/download-artifact@v4` | Fetch saved files | `with: { name: report }` |
| `docker/setup-buildx-action@v3` | Enable Buildx | `- uses: docker/setup-buildx-action@v3` |
| `docker/login-action@v3` | Registry login | `with: { username: ${{ secrets.DOCKER_USERNAME }}, password: ${{ secrets.DOCKER_TOKEN }} }` |
| `docker/build-push-action@v5` | Build and push image | `with: { context: ., push: true, tags: user/app:latest }` |
| `aquasecurity/trivy-action` | Vulnerability scan | `with: { image-ref: app:scan, exit-code: '1', severity: 'CRITICAL,HIGH' }` |
| `actions/dependency-review-action@v4` | Check new dependencies in PR | `with: { fail-on-severity: critical }` |
| `github/codeql-action/upload-sarif@v3` | Upload scan to Security tab | `with: { sarif_file: trivy-results.sarif }` |
| `actions/github-script@v7` | Run JS with GitHub API (PR comments) | `with: { script: "github.rest.issues.createComment({...})" }` |

---

## 📘 10. Docker in Pipelines

| Syntax | Purpose | Example |
|--------|---------|---------|
| `push: ${{ github.ref == 'refs/heads/main' }}` | Push only from main | in `build-push-action` `with:` |
| `tags:` multi-line | Several tags | `tags: \|`<br>`  user/app:latest`<br>`  user/app:sha-abc1234` |
| `echo ${{ github.sha }} \| cut -c1-7` | Short SHA (7 chars) | `echo "sha=$(echo $GITHUB_SHA \| cut -c1-7)" >> "$GITHUB_OUTPUT"` |
| Badge markdown | README status badge | `![CI](https://github.com/<u>/<r>/actions/workflows/<f>.yml/badge.svg)` |
| `docker build -t app:scan .` | Local build for scanning | Before Trivy step |
| `docker pull <u>/app:latest` | Fetch published image | Health-check job |
| `docker run -d -p 5000:5000 --name app <img>` | Run container detached | Health-check job |
| `curl -s -o /dev/null -w "%{http_code}" URL` | Get HTTP status only | `[ "$code" = "200" ]` |
| `docker stop app && docker rm app` | Cleanup | Use with `if: always()` |

---

## 📘 11. Reusable Workflows and Composite Actions

| Syntax | Purpose | Example |
|--------|---------|---------|
| `on: workflow_call` | Define reusable workflow | top of called file |
| `workflow_call.inputs` | Typed parameters | `inputs:`<br>`  app_name:`<br>`    type: string`<br>`    required: true` |
| `workflow_call.secrets` | Declared secrets | `secrets:`<br>`  docker_token:`<br>`    required: true` |
| `workflow_call.outputs` | Return values | `value: ${{ jobs.build.outputs.version }}` |
| `uses: ./.github/workflows/x.yml` | Call (same repo) | job-level `uses:` |
| `uses: org/repo/.github/workflows/x.yml@main` | Call (other repo) | cross-repo |
| `with:` (job level) | Pass inputs | `with:`<br>`  app_name: my-app` |
| `secrets:` (job level) | Pass secrets | `secrets:`<br>`  docker_token: ${{ secrets.DOCKER_TOKEN }}` |
| `secrets: inherit` | Pass all secrets | `secrets: inherit` |
| `${{ inputs.x }}` | Read input in called workflow | `${{ inputs.app_name }}` |
| `runs.using: composite` | Define composite action | in `action.yml` |
| `shell: bash` | Mandatory on composite `run` steps | `- shell: bash`<br>`  run: echo hi` |
| `uses: ./.github/actions/<name>` | Use local composite action | needs `actions/checkout` first |
| `action.yml` `inputs` / `outputs` | Action parameters/results | `inputs: { name: { required: true } }` |

---

## 📘 12. Secrets, Artifacts, Cache, DevSecOps

| Syntax | Purpose | Example |
|--------|---------|---------|
| Settings, Secrets and variables, Actions | Where to create secrets | UI path |
| `env: X: ${{ secrets.X }}` | Safe way to use a secret | then `"$X"` in script |
| `retention-days:` | Artifact lifetime | `retention-days: 7` |
| `hashFiles('file')` | Cache key from file hash | `hashFiles('**/package-lock.json')` |
| `restore-keys:` | Fallback cache prefixes | `restore-keys: ${{ runner.os }}-pip-` |
| `permissions: contents: read` | Least privilege | workflow top level |
| `permissions: id-token: write` | Allow OIDC token | cloud keyless login |
| `exit-code: '1'` (Trivy) | Fail on findings | `severity: CRITICAL,HIGH` |
| `uses: owner/action@<sha>` | Pin action to commit | `actions/checkout@b4ffde6...` |
| Settings, Code security | Enable secret scanning / push protection | UI path |

---

## 🛠️ 13. gh CLI Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `gh auth login` | Sign in to GitHub | `gh auth login` |
| `gh auth status` | Check login | `gh auth status` |
| `gh api repos/<o>/<r>/dispatches -f event_type=<t>` | Fire `repository_dispatch` | `gh api repos/me/app/dispatches -f event_type=deploy-request -f 'client_payload[environment]=production'` |
| `gh workflow list` | List workflows | `gh workflow list` |
| `gh workflow run <file>` | Trigger `workflow_dispatch` | `gh workflow run manual.yml -f environment=staging` |
| `gh run list` | Recent runs | `gh run list --limit 5` |
| `gh run watch <id>` | Live progress | `gh run watch` |
| `gh run view <id> --log` | Read logs | `gh run view 123456 --log` |
| `gh run view --log-failed` | Only failed step logs | `gh run view 123456 --log-failed` |
| `gh run rerun <id>` | Re-run a workflow | `gh run rerun 123456 --failed` |
| `gh run download <id>` | Download artifacts | `gh run download 123456 -n test-report` |
| `gh secret set <NAME>` | Create a secret | `gh secret set DOCKER_TOKEN` |
| `gh secret list` | List secrets | `gh secret list` |
| `gh variable set <NAME>` | Create variable | `gh variable set REGION --body us-east-1` |
| `gh pr create` | Open a pull request | `gh pr create --fill --base main` |
| `gh pr checks` | Show PR check status | `gh pr checks` |
| `gh pr merge` | Merge PR | `gh pr merge --squash` |
| `gh repo create` | Create repo | `gh repo create github-actions-practice --public --clone` |

---

## 🌿 14. git Commands Used

| Command | Purpose | Example |
|---------|---------|---------|
| `git clone <url>` | Copy repo locally | `git clone https://github.com/<u>/github-actions-practice.git` |
| `git status` | See changes | `git status` |
| `git add .` | Stage everything | `git add .` |
| `git add <file>` | Stage specific files | `git add .github/workflows/tests.yml` |
| `git commit -m "msg"` | Save a commit | `git commit -m "Add PR check workflow"` |
| `git commit --allow-empty -m "msg"` | Empty commit to re-trigger CI | `git commit --allow-empty -m "trigger synchronize"` |
| `git push origin main` | Push to main (fires `push`) | `git push origin main` |
| `git checkout -b <branch>` | New branch | `git checkout -b feature/test-pr-trigger` |
| `git push origin <branch>` | Push branch (then open PR) | `git push origin add-pr-check` |
| `git checkout main` | Switch branch | `git checkout main` |
| `git pull origin main` | Update local main | `git pull origin main` |
| `git --version` | Check git | `git --version` |

---

## 🧰 15. Validation and Local Helpers

| Command | Purpose | Example |
|---------|---------|---------|
| `pip install yamllint` | Install YAML linter | `pip install yamllint` |
| `yamllint file.yml` | Lint YAML | `yamllint .github/workflows/ci.yml` |
| `cat -A file.yml` | Reveal tabs (`^I`) | `cat -A server.yaml` |
| `find . -type f -size +1M` | Find files over 1 MB | PR size gate |
| `act` (third-party tool) | Run workflows locally with Docker | `act push` |
| `actionlint` (third-party tool) | Lint workflow files | `actionlint` |
| `docker pull / run / stop / rm / rmi` | Test published image locally | `docker run -d -p 5000:5000 <u>/app:latest` |
| `curl http://localhost:5000/health` | Verify app responds | health check |

---

## 🧠 16. Key Concept Comparison

| Concept A | Concept B | Difference |
|-----------|-----------|-----------|
| CI | CD (Delivery) | CI tests every change; Delivery keeps it release-ready (manual deploy click) |
| Delivery | Deployment | Deployment goes live automatically with no human approval |
| Job | Step | Job = a machine and a list of steps; step = one command or action |
| `uses:` | `run:` | `uses` runs a packaged action; `run` runs a shell command |
| Cache | Artifact | Cache speeds up installs; artifact keeps or shares outputs |
| `workflow_call` | `workflow_run` | Direct function-style call vs reacting after another finishes |
| Reusable workflow | Composite action | Whole jobs vs a bundle of steps |
| `paths` | `paths-ignore` | Allow-list vs block-list |
| Secret scanning | Push protection | Detects leaks after the fact vs blocks the push |
| `fail-fast: true` | `fail-fast: false` | Cancel siblings on first failure vs let all finish |
