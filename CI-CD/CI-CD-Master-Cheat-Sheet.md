# 🚀 CI/CD Master Cheat Sheet (YAML to DevSecOps with GitHub Actions)

> Beginner-friendly notes built from the 90 Days of DevOps course (Days 38-49).
> Every YAML example below is a complete, working pattern. Every keyword is explained word by word.

---

## 📑 Table of Contents

1. [YAML Basics](#-1-yaml-basics)
2. [CI/CD Concepts](#-2-cicd-concepts)
3. [Your First Workflow and Its Anatomy](#-3-your-first-workflow-and-its-anatomy)
4. [Triggers (events)](#-4-triggers-events)
5. [Matrix Builds](#-5-matrix-builds)
6. [Runners](#-6-runners)
7. [Jobs, Steps, Env Vars, Outputs, Conditionals](#-7-jobs-steps-env-vars-outputs-conditionals)
8. [Secrets, Artifacts, Caching, Running Tests](#-8-secrets-artifacts-caching-running-tests)
9. [Docker Build and Push](#-9-docker-build-and-push)
10. [Reusable Workflows and Composite Actions](#-10-reusable-workflows-and-composite-actions)
11. [Advanced Triggers](#-11-advanced-triggers)
12. [End-to-End Project Pipeline](#-12-end-to-end-project-pipeline)
13. [DevSecOps](#-13-devsecops)
14. [Troubleshooting and Best Practices](#-14-troubleshooting-and-best-practices)

---

## 📘 1. YAML Basics

**YAML** ("YAML Ain't Markup Language") is a human-readable text format for configuration. Every GitHub Actions pipeline is a YAML file, so you must be comfortable with it first.

### 🔑 The golden rules

| Rule | Why it matters |
|------|----------------|
| Use **spaces only, never tabs** | A tab character makes the file invalid. This is the #1 beginner error. |
| Indentation = structure | Indented lines belong to the line above. 2 spaces per level is the standard. |
| Case sensitive | `Name` and `name` are different keys. |
| `#` starts a comment | Everything after it on the line is ignored. |
| File extension | `.yml` or `.yaml` (GitHub Actions workflows accept both). |

### 1.1 Key-value pairs (scalars)

```yaml
name: Rohit            # string (quotes optional)
role: DevOps Engineer
experience_years: 2    # number
learning: true         # boolean (true / false)
version: "3.10"        # quoted so it stays a string, not the number 3.1
```

Word by word:
- `name:` is the **key**. The colon `:` MUST be followed by a space.
- `Rohit` is the **value**.
- `true` (no quotes) is a boolean; `"true"` (quotes) is a plain string.
- Quote values containing special characters such as `:` or `#`, and quote version numbers like `"3.10"` (otherwise YAML reads `3.10` as the number `3.1`).

### 1.2 Lists (two styles, same meaning)

```yaml
# Block style: one dash per item
tools:
  - docker
  - kubernetes
  - terraform

# Inline (flow) style: square brackets
hobbies: [reading, cricket, gaming]
```

- `-` followed by a space = one list item.
- Items in a block list must line up at the same indentation.

### 1.3 Nested objects (maps)

```yaml
server:
  name: web-01
  ip: 10.0.0.5
  port: 8080

database:
  host: db.internal
  name: appdb
  credentials:        # nested one level deeper
    user: admin
    password: change-me
```

Indent a key's children by 2 spaces. Deeper nesting = more indentation.

### 1.4 Multi-line strings

```yaml
# Literal block: keeps every newline exactly as written
startup_script: |
  echo "Starting"
  cd /app
  ./run.sh

# Folded block: newlines become spaces (one long line)
description: >
  This is a long sentence
  written over several lines
  but stored as one line.
```

| Symbol | Name | Result | Use it for |
|--------|------|--------|------------|
| `\|` | Literal | Newlines preserved | Shell scripts, `run:` blocks in workflows |
| `>` | Folded | Newlines turned into spaces | Long descriptions or messages |

### 1.5 Spot the bug

```yaml
# Correct
tools:
  - docker
  - kubernetes

# Broken: first dash is not aligned with the second item
tools:
- docker
  - kubernetes
```

The second block mixes two different indentation levels in one list, so the parser fails.

### 1.6 Validate your YAML

```bash
pip install yamllint        # install the linter
yamllint person.yaml        # report problems
cat -A file.yaml            # show hidden characters (tabs appear as ^I)
```

Online option: yamllint.com. Always lint before you push a workflow.

### 1.7 Useful extras

```yaml
# Anchors and aliases (reuse a block)
defaults: &common
  retries: 3
  timeout: 30
service_a:
  <<: *common
```

- `&name` marks a block, `*name` reuses it, `<<:` merges it in. (GitHub Actions does support anchors in workflow files since 2025.)

---

## 📘 2. CI/CD Concepts

### 2.1 The problem CI/CD solves

Imagine 5 developers pushing code and deploying to production by hand:
- Someone forgets to run tests, so bugs ship.
- Two people deploy at once and overwrite each other.
- "It works on my machine" means code behaves differently on another machine because of different OS, versions, or config. A pipeline runs everything in one clean, known environment.
- Manual deploys are slow and risky, so teams deploy rarely and in huge, scary batches.

### 2.2 CI vs Continuous Delivery vs Continuous Deployment

| Term | What happens | Human approval before production? | Example |
|------|--------------|-----------------------------------|---------|
| **Continuous Integration (CI)** | Every push is automatically built and tested; developers merge small changes often | n/a (no deploy) | A PR runs unit tests and linting automatically |
| **Continuous Delivery (CD)** | CI plus the code is always packaged and ready to release; release is one click | **Yes**, a person presses the button | Docker image built, deployed to staging, manager approves prod |
| **Continuous Deployment (CD)** | Every change that passes all checks goes live automatically | **No** | Merge to `main` auto-deploys to production |

### 2.3 Pipeline anatomy (the vocabulary)

| Term | Meaning | Analogy |
|------|---------|---------|
| **Trigger** | The event that starts the pipeline (push, PR, schedule) | Doorbell |
| **Stage** | A logical phase: build, test, deploy | A chapter |
| **Job** | A unit of work inside a stage, runs on one machine | A task list |
| **Step** | One command or action inside a job | A single line on the list |
| **Runner** | The machine (VM) that executes a job | The worker |
| **Artifact** | A file produced by a job (report, binary, image) | The output box |

### 2.4 Typical pipeline picture

```text
 git push
    |
    v
 [ Trigger ] --> [ Build ] --> [ Test ] --> [ Docker image ] --> [ Deploy to staging ]
                     \______ any failure stops the line and turns it red ______/
```

> A failing pipeline is not a problem. It is CI/CD doing its job.

### 2.5 Tools that implement CI/CD

GitHub Actions, GitLab CI, Jenkins, CircleCI, Azure DevOps. The ideas are the same everywhere; only the syntax differs.

---

## 📘 3. Your First Workflow and Its Anatomy

A **workflow** is a YAML file stored in `.github/workflows/` (exact folder name, must be at the repo root).

### 3.1 Hello workflow

```yaml
name: Hello Workflow            # label shown in the Actions tab

on: push                        # run on every push

jobs:
  greet:                        # job ID (you choose it)
    runs-on: ubuntu-latest      # machine type
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Say hello
        run: echo "Hello from GitHub Actions!"
```

### 3.2 Word-by-word

| Keyword | Meaning |
|---------|---------|
| `name:` (top) | Display name of the workflow. Optional but recommended. |
| `on:` | The trigger(s). Which events start this workflow. |
| `jobs:` | Container for all jobs. Jobs run in parallel unless linked with `needs`. |
| `greet:` | The job ID. Free text, no spaces; used by `needs` to refer to it. |
| `runs-on:` | Which runner (OS/machine) executes the job. |
| `steps:` | Ordered list of things the job does, top to bottom. |
| `name:` (in a step) | Human label for the step in the logs. |
| `uses:` | Run a pre-built **action** (reusable package), e.g. `actions/checkout@v4`. |
| `run:` | Run a **shell command** on the runner. |
| `@v4` | The version (tag) of the action. |

> Why `actions/checkout`? A fresh runner is empty. Checkout downloads your repo's code onto it.

### 3.3 Printing useful info

```yaml
steps:
  - uses: actions/checkout@v4
  - name: Show info
    run: |
      echo "Date: $(date)"
      echo "Branch: ${{ github.ref_name }}"
      echo "Runner OS: ${{ runner.os }}"
      ls -la
```

- `${{ ... }}` is an **expression**; GitHub replaces it with a value before the step runs.
- `github.ref_name` = branch or tag name. `runner.os` = Linux / Windows / macOS.

### 3.4 Breaking it on purpose (learning how failures look)

```yaml
- name: This will fail
  run: exit 1
```

A non-zero exit code marks the step red and stops the job. Open the run, click the red step, and read the log; the error is at the bottom of that step's output. Fix it, push again, and it turns green.

### 3.5 Where to see runs

Repo, then **Actions** tab, then pick the workflow run, then job, then step logs. Every push creates a new run.

---

## 📘 4. Triggers (events)

The `on:` key decides **when** a workflow runs.

### 4.1 Forms of `on:`

```yaml
on: push                       # single event

on: [push, pull_request]       # several events, simple list

on:                            # detailed form (filters, types)
  push:
    branches: [main]
  pull_request:
    branches: [main]
```

### 4.2 Push and branch filters

```yaml
on:
  push:
    branches:
      - main
      - 'release/*'        # wildcard
    tags:
      - 'v*'               # tags like v1.0.0
```

### 4.3 Pull request trigger

```yaml
name: PR Check
on:
  pull_request:
    branches: [main]       # PRs that target main

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "PR check running for branch: ${{ github.head_ref }}"
```

- By default runs when a PR is **opened, synchronize (new commit pushed), or reopened**.
- `github.head_ref` = the PR's source branch. `github.base_ref` = the target branch.
- The check shows up at the bottom of the PR page.

### 4.4 Scheduled trigger (cron)

```yaml
on:
  schedule:
    - cron: '0 0 * * *'    # every day at 00:00 UTC
```

**Cron format** (5 fields, always UTC):

```text
 ┌──────── minute (0-59)
 │ ┌────── hour (0-23)
 │ │ ┌──── day of month (1-31)
 │ │ │ ┌── month (1-12)
 │ │ │ │ ┌ day of week (0-6, Sunday = 0)
 * * * * *
```

| Meaning | Cron |
|---------|------|
| Every day at midnight | `0 0 * * *` |
| Every Monday 9:00 | `0 9 * * 1` |
| Every Monday 2:30 | `30 2 * * 1` |
| Every 6 hours | `0 */6 * * *` |
| Every 12 hours | `0 */12 * * *` |
| Weekdays 9:00 IST (= 03:30 UTC) | `30 3 * * 1-5` |
| 1st of month at midnight | `0 0 1 * *` |

Cautions: schedules run only from the **default branch**, may be delayed at busy times, and GitHub can disable them after 60 days of repo inactivity.

### 4.5 Manual trigger with inputs

```yaml
name: Manual Deploy
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Where to deploy'
        required: true
        default: staging
        type: choice
        options: [staging, production]

jobs:
  show:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to ${{ inputs.environment }}"
```

- `workflow_dispatch` adds a **Run workflow** button on the Actions tab.
- `inputs` define the form fields. Read them with `${{ inputs.name }}`.
- Input types: `string`, `boolean`, `choice`, `environment`, `number`.

### 4.6 Quick event list

| Event | Fires when |
|-------|-----------|
| `push` | Commits pushed |
| `pull_request` | PR opened, updated, etc. |
| `schedule` | Cron time reached |
| `workflow_dispatch` | Run manually (UI, CLI, API) |
| `workflow_call` | Another workflow calls this one |
| `workflow_run` | Another workflow finished |
| `repository_dispatch` | External HTTP call to the API |
| `release`, `issues`, `issue_comment` | Matching GitHub activity |

---

## 📘 5. Matrix Builds

A **matrix** runs the same job many times with different values, in parallel. Perfect for testing several Python/Node versions or operating systems.

```yaml
name: Matrix Test
on: push

jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest]
        python-version: ['3.10', '3.11', '3.12']
        exclude:
          - os: windows-latest
            python-version: '3.10'
        include:
          - os: ubuntu-latest
            python-version: '3.13'
            experimental: true
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: python --version
```

| Key | Meaning |
|-----|---------|
| `strategy:` | Controls how a job is multiplied |
| `matrix:` | The variable lists; every combination becomes a job |
| `${{ matrix.os }}` | Reads the current combination's value |
| `exclude:` | Remove one combination |
| `include:` | Add an extra combination (or extra variables) |
| `fail-fast: true` (default) | One failure cancels all other running matrix jobs |
| `fail-fast: false` | Let every combination finish, so you see all failures |
| `max-parallel:` | Limit how many run at once |

**Counting jobs:** 3 Python versions = 3 jobs. 3 versions x 2 OS = 6 jobs. Minus 1 exclusion = 5. Plus 1 include = 6.

---

## 📘 6. Runners

A **runner** is the machine that runs your job.

### 6.1 GitHub-hosted runners

Fresh VMs managed by GitHub, destroyed after each job.

| Label | OS |
|-------|----|
| `ubuntu-latest` | Linux (most common, cheapest) |
| `windows-latest` | Windows Server |
| `macos-latest` | macOS |

```yaml
jobs:
  linux:
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "OS: $RUNNER_OS"
          hostname
          whoami
          docker --version
          python3 --version
          node --version
          git --version
```

Runners come with Docker, Python, Node, Git, and many more tools pre-installed, so you do not waste time installing them (full list in GitHub docs, "runner-images").

### 6.2 Self-hosted runners

Your own server, VM, or laptop registered with GitHub.

Setup: repo, **Settings, Actions, Runners, New self-hosted runner**, choose OS, then run the commands GitHub shows (download, `./config.sh --url ... --token ...`, `./run.sh`).

```bash
./run.sh                           # run in foreground
sudo ./svc.sh install && sudo ./svc.sh start   # run as a background service
```

```yaml
jobs:
  build:
    runs-on: self-hosted                    # any self-hosted runner
    # runs-on: [self-hosted, linux, my-linux-runner]   # choose by labels
    steps:
      - run: hostname && pwd
```

**Labels** are tags on runners. A job's `runs-on` list must match ALL the labels, so you can route jobs to specific machines (GPU box, ARM box, prod network).

### 6.3 Comparison

| | GitHub-hosted | Self-hosted |
|---|---|---|
| Managed by | GitHub | You (updates, security, uptime) |
| Cost | Free minutes then per-minute billing | Your hardware or cloud cost |
| Tools | Large set pre-installed | Only what you install |
| State | Clean VM every job | Persistent (files can linger) |
| Good for | Most projects, quick start | Special hardware, private network access, heavy builds |
| Security | Isolated per job | Risky on public repos (untrusted PR code runs on your machine) |

---

## 📘 7. Jobs, Steps, Env Vars, Outputs, Conditionals

### 7.1 Multiple jobs with dependencies (`needs`)

```yaml
name: Multi Job
on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building the app"

  test:
    needs: build                 # waits for build to succeed
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running tests"

  deploy:
    needs: [test]                # waits for test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying"
```

- Without `needs`, jobs run **in parallel** on separate machines.
- With `needs`, the job waits; if the needed job fails, this job is **skipped**.
- `needs: [a, b]` waits for both (fan-in).
- Jobs do NOT share files or variables automatically (separate machines). Use outputs or artifacts.

### 7.2 Environment variables at three levels

```yaml
name: Env Demo
on: push

env:                              # workflow level
  APP_NAME: myapp

jobs:
  show:
    runs-on: ubuntu-latest
    env:                          # job level
      ENVIRONMENT: staging
    steps:
      - name: Print all
        env:                      # step level
          VERSION: 1.0.0
        run: |
          echo "App: $APP_NAME"
          echo "Env: $ENVIRONMENT"
          echo "Version: $VERSION"
          echo "SHA: ${{ github.sha }}"
          echo "Actor: ${{ github.actor }}"
```

Narrowest scope wins if the same name is set twice.

Two syntaxes, do not mix them up:
- `$VAR` is read by the **shell** at run time.
- `${{ env.VAR }}` or `${{ github.sha }}` is replaced by **GitHub** before the shell starts.

### 7.3 Useful contexts

| Expression | Value |
|------------|-------|
| `github.sha` | Full commit hash |
| `github.ref` | Full ref, e.g. `refs/heads/main` |
| `github.ref_name` | Short name, e.g. `main` |
| `github.actor` | User who triggered the run |
| `github.event_name` | `push`, `pull_request`, ... |
| `github.repository` | `owner/repo` |
| `github.run_number` | Counter for this workflow |
| `github.head_ref` | PR source branch |
| `runner.os` | Linux / Windows / macOS |
| `secrets.NAME` | A secret |
| `vars.NAME` | A configuration variable |
| `needs.<job>.outputs.<name>` | Output from an earlier job |
| `matrix.<key>` | Current matrix value |

### 7.4 Passing data: step outputs and job outputs

```yaml
jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:                                   # expose to other jobs
      build_date: ${{ steps.date.outputs.today }}
    steps:
      - id: date                               # give the step an id
        run: echo "today=$(date +%F)" >> "$GITHUB_OUTPUT"

  use:
    needs: prepare
    runs-on: ubuntu-latest
    steps:
      - run: echo "Date from prepare is ${{ needs.prepare.outputs.build_date }}"
```

- `echo "key=value" >> "$GITHUB_OUTPUT"` writes an output from a step.
- `id:` lets you refer to the step: `steps.<id>.outputs.<key>`.
- `outputs:` at the job level exports it; other jobs read via `needs`.

### 7.5 Conditionals (`if:`)

```yaml
steps:
  - name: Only on main
    if: github.ref == 'refs/heads/main'
    run: echo "main branch"

  - name: Risky step
    id: risky
    run: ./might-fail.sh
    continue-on-error: true         # failure will not fail the job

  - name: Runs only if something before failed
    if: failure()
    run: echo "Something broke"

  - name: Always cleanup
    if: always()
    run: echo "cleanup"
```

| Status function | Runs when |
|-----------------|-----------|
| `success()` | Default: all previous steps succeeded |
| `failure()` | A previous step failed |
| `always()` | Regardless of result (even cancelled) |
| `cancelled()` | Workflow was cancelled |

Job-level condition (run only on push, not on PRs):

```yaml
jobs:
  deploy:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - run: echo "push only"
```

Other helpers: `contains()`, `startsWith()`, `endsWith()`, `&&`, `||`, `!`. Inside `if:` the `${{ }}` wrapper is optional.

### 7.6 Putting it together: smart pipeline

```yaml
name: Smart Pipeline
on: push

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Linting..."
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing..."
  summary:
    needs: [lint, test]              # runs after both parallel jobs
    runs-on: ubuntu-latest
    steps:
      - name: Branch type
        run: |
          if [ "${{ github.ref_name }}" = "main" ]; then
            echo "Push to main"
          else
            echo "Feature branch push"
          fi
      - run: echo "Commit message: ${{ github.event.head_commit.message }}"
```

### 7.7 Other job/step settings

| Key | Purpose |
|-----|---------|
| `timeout-minutes:` | Kill a job that hangs |
| `working-directory:` (step/`defaults.run`) | Directory for `run` |
| `shell:` | `bash`, `pwsh`, `python`, ... |
| `concurrency:` | Only one run per group at a time (cancel old runs) |
| `environment:` | Link job to an Environment (approvals, env secrets) |

```yaml
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true
```

---

## 📘 8. Secrets, Artifacts, Caching, Running Tests

### 8.1 Secrets

Encrypted values for passwords, tokens, API keys. Create them in repo **Settings, Secrets and variables, Actions, New repository secret**.

```yaml
steps:
  - name: Check secret exists (never print it)
    env:
      MY_SECRET: ${{ secrets.MY_SECRET_MESSAGE }}
    run: |
      if [ -n "$MY_SECRET" ]; then echo "The secret is set: true"; fi
```

Key facts:
- Reference: `${{ secrets.NAME }}`.
- GitHub **masks** secret values in logs, shows `***`. Printing them is still a bad habit (encoded or split values can slip through, and logs are widely readable).
- Pass them through `env:` instead of pasting them inline in scripts (prevents injection and keeps scripts clean).
- Secrets are NOT passed to workflows triggered by PRs from forks.
- Levels: repository, environment, organization.
- Secrets vs variables: use `vars.NAME` for non-sensitive config (visible in logs).

### 8.2 Artifacts (save files from a run)

```yaml
jobs:
  produce:
    runs-on: ubuntu-latest
    steps:
      - run: echo "test report" > report.txt
      - uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: report.txt
          retention-days: 7

  consume:
    needs: produce
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: test-report
      - run: cat report.txt
```

- `upload-artifact` stores files; download them from the run's summary page or in a later job.
- Artifacts are the way to move **files between jobs** (separate machines).
- Real uses: test reports, coverage, compiled binaries, logs, scan results.

### 8.3 Caching dependencies

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-pip-
- run: pip install -r requirements.txt
```

- `path` = folder to save. `key` = unique name; same key = cache hit (restored, faster).
- `hashFiles()` makes the key change when dependencies change.
- Cache is stored by GitHub, scoped to the repo and branch rules.
- Shortcut: `actions/setup-python@v5` with `cache: pip` (also `cache: npm` in setup-node).

| | Cache | Artifact |
|---|-------|----------|
| Purpose | Speed up repeated installs | Keep or share outputs |
| Lifetime | Evicted when unused (about 7 days) / size limits | Retention days you set |
| Typical | `node_modules`, pip cache | Reports, builds |

### 8.4 Running real tests in CI

```yaml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
          cache: pip
      - run: pip install -r requirements.txt
      - run: python -m pytest -q       # non-zero exit => pipeline goes red
```

The golden rule: **a step fails if its command exits non-zero**. Test runners already do that, so CI just works. Break a test on purpose to see red; fix it to see green.

---

## 📘 9. Docker Build and Push

Goal: `git push` automatically builds an image and publishes it to Docker Hub.

### 9.1 Prerequisites

1. A `Dockerfile` in the repo.
2. Secrets `DOCKER_USERNAME` and `DOCKER_TOKEN` (create a Docker Hub **access token**, not your password).

### 9.2 Complete workflow

```yaml
name: Docker Publish
on:
  push:
    branches: [main]

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Short SHA
        id: vars
        run: echo "sha_short=$(echo ${{ github.sha }} | cut -c1-7)" >> "$GITHUB_OUTPUT"

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.ref == 'refs/heads/main' }}
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/myapp:latest
            ${{ secrets.DOCKER_USERNAME }}/myapp:sha-${{ steps.vars.outputs.sha_short }}
```

| Piece | Meaning |
|-------|---------|
| `docker/login-action` | Authenticates to the registry using secrets |
| `docker/build-push-action` | Runs `docker build` and optionally `docker push` |
| `context: .` | Build folder (where the Dockerfile is) |
| `push:` | `true` pushes; the expression above pushes only on `main` |
| `tags:` | Image names:tags; `latest` moves, `sha-xxxxxxx` is permanent and traceable |

### 9.3 Build on every branch but push only on main

Use `on: push` for all branches (or `pull_request`) and keep `push: ${{ github.ref == 'refs/heads/main' }}`. Feature branches then prove the image builds without publishing it.

### 9.4 Status badge for your README

```markdown
![Docker Publish](https://github.com/<user>/<repo>/actions/workflows/docker-publish.yml/badge.svg)
```

### 9.5 The full journey

`git push` -> GitHub detects the event -> picks a runner -> checkout -> login -> build image -> tag -> push to Docker Hub -> you (or a server) `docker pull` -> `docker run` -> app is live.

```bash
docker pull <user>/myapp:latest
docker run -d -p 5000:5000 --name myapp <user>/myapp:latest
curl http://localhost:5000/health
```

---

## 📘 10. Reusable Workflows and Composite Actions

Stop copy-pasting. Write once, call from many places.

### 10.1 Reusable workflow (`workflow_call`)

A workflow that other workflows call like a function. It lives in `.github/workflows/`.

**Called workflow** (`.github/workflows/reusable-build.yml`):

```yaml
name: Reusable Build
on:
  workflow_call:
    inputs:
      app_name:
        type: string
        required: true
      environment:
        type: string
        required: false
        default: staging
    secrets:
      docker_token:
        required: true
    outputs:
      build_version:
        description: Version produced by this build
        value: ${{ jobs.build.outputs.build_version }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      build_version: ${{ steps.ver.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      - run: echo "Building ${{ inputs.app_name }} for ${{ inputs.environment }}"
      - name: Token check
        env:
          TOKEN: ${{ secrets.docker_token }}
        run: '[ -n "$TOKEN" ] && echo "Docker token is set: true"'
      - id: ver
        run: echo "version=v1.0-$(echo ${{ github.sha }} | cut -c1-7)" >> "$GITHUB_OUTPUT"
```

**Caller workflow** (`.github/workflows/call-build.yml`):

```yaml
name: Call Build
on:
  push:
    branches: [main]

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml     # same repo
    # uses: my-org/shared/.github/workflows/build.yml@main   # other repo
    with:
      app_name: my-web-app
      environment: production
    secrets:
      docker_token: ${{ secrets.DOCKER_TOKEN }}
      # or: secrets: inherit   (pass all secrets)

  show:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Version is ${{ needs.build.outputs.build_version }}"
```

Key points:
- `uses:` at **job level** (not inside steps) calls a workflow. No `runs-on` or `steps` in the calling job.
- `inputs` = plain values; `secrets` = sensitive values; `outputs` = results back to the caller.
- Limits: up to 4 levels of nesting; a repo can call a limited number (20) of unique reusable workflows in one run.

### 10.2 Composite action

Bundles several **steps** into one custom action (`.github/actions/setup-and-greet/action.yml`):

```yaml
name: Setup and Greet
description: Greets and prints environment info
inputs:
  name:
    description: Who to greet
    required: true
  language:
    description: Greeting language
    default: en
outputs:
  greeted:
    description: Whether the greeting ran
    value: ${{ steps.done.outputs.greeted }}
runs:
  using: composite              # makes this a composite action
  steps:
    - name: Greet
      shell: bash               # REQUIRED on every run step here
      run: |
        if [ "${{ inputs.language }}" = "hi" ]; then
          echo "Namaste, ${{ inputs.name }}"
        else
          echo "Hello, ${{ inputs.name }}"
        fi
    - shell: bash
      run: echo "Date: $(date) | OS: ${{ runner.os }}"
    - id: done
      shell: bash
      run: echo "greeted=true" >> "$GITHUB_OUTPUT"
```

Use it:

```yaml
jobs:
  hi:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4        # needed so the local action folder exists
      - uses: ./.github/actions/setup-and-greet
        with:
          name: Rohit
          language: en
```

### 10.3 Reusable workflow vs composite action

| | Reusable workflow | Composite action |
|---|---|---|
| Triggered by | `workflow_call` | `uses:` inside a step |
| Contains | Whole jobs (with their own runners) | Only steps (run inside the caller's job) |
| Multiple steps | Yes | Yes |
| File | `.github/workflows/*.yml` | `action.yml` in any folder (e.g. `.github/actions/<name>/`) |
| Secrets | Declared under `secrets:` (or `inherit`) | Not natively, pass as an input |
| Best for | Whole pipelines (build, test, deploy) | A repeated group of steps (setup, notify) |
| `shell:` needed | No | Yes, on every `run` step |

---

## 📘 11. Advanced Triggers

### 11.1 Pull request activity types

```yaml
name: PR Lifecycle
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]

jobs:
  info:
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "Action: ${{ github.event.action }}"
          echo "Title: ${{ github.event.pull_request.title }}"
          echo "Author: ${{ github.event.pull_request.user.login }}"
          echo "From ${{ github.head_ref }} to ${{ github.base_ref }}"
      - name: Only when merged
        if: github.event.pull_request.merged == true
        run: echo "PR was merged"
```

| Type | Fires when |
|------|-----------|
| `opened` | PR created |
| `synchronize` | New commits pushed to the PR branch |
| `reopened` | Closed PR reopened |
| `closed` | Closed OR merged (check `merged == true`) |
| `labeled`, `edited`, `ready_for_review` | Other lifecycle moments |

### 11.2 PR validation gate

```yaml
name: PR Checks
on:
  pull_request:
    branches: [main]

jobs:
  file-size-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Fail on files over 1 MB
        run: |
          big=$(find . -path ./.git -prune -o -type f -size +1M -print)
          if [ -n "$big" ]; then echo "Too large:"; echo "$big"; exit 1; fi

  branch-name-check:
    runs-on: ubuntu-latest
    steps:
      - name: Validate branch name
        env:
          BRANCH: ${{ github.head_ref }}
        run: |
          if [[ ! "$BRANCH" =~ ^(feature|fix|docs)/ ]]; then
            echo "Branch must start with feature/, fix/ or docs/"
            exit 1
          fi

  pr-body-check:
    runs-on: ubuntu-latest
    steps:
      - name: Warn if description empty
        env:
          BODY: ${{ github.event.pull_request.body }}
        run: |
          if [ -z "$BODY" ]; then echo "::warning::PR description is empty"; fi
```

Notes: `::warning::text` creates a yellow annotation without failing. `::error::text` creates a red one. Passing user-controlled text (branch, PR body) through `env:` is safer than putting it directly inside the script.

### 11.3 Scheduled tasks and health checks

```yaml
name: Scheduled Tasks
on:
  schedule:
    - cron: '30 2 * * 1'
    - cron: '0 */6 * * *'
  workflow_dispatch:                # manual test button

jobs:
  health:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Triggered by ${{ github.event.schedule }}"
      - name: Health check
        run: |
          code=$(curl -s -o /dev/null -w "%{http_code}" https://example.com)
          echo "HTTP status: $code"
          [ "$code" = "200" ]
```

Why scheduled runs may be late or skipped: GitHub shares capacity (high load at the top of the hour), and in inactive public repos it pauses schedules.

### 11.4 Path and branch filters

```yaml
on:
  push:
    branches: [main, 'release/*']
    paths:
      - 'src/**'
      - 'app/**'
```

```yaml
on:
  push:
    paths-ignore:
      - '*.md'
      - 'docs/**'
```

- `**` matches nested folders, `*` matches within one folder level.
- `paths`: run ONLY when these change (allow-list). `paths-ignore`: run unless ONLY these changed (block-list). You cannot use both for the same event.
- Same idea exists for branches: `branches` / `branches-ignore`.

### 11.5 `workflow_run` (chain workflows)

```yaml
# tests.yml
name: Run Tests
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "tests pass"
```

```yaml
# deploy-after-tests.yml
name: Deploy After Tests
on:
  workflow_run:
    workflows: ["Run Tests"]        # must match the other workflow's name:
    types: [completed]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Stop if tests failed
        if: github.event.workflow_run.conclusion != 'success'
        run: |
          echo "::warning::Tests did not succeed, skipping deploy"
          exit 1
      - name: Deploy
        if: github.event.workflow_run.conclusion == 'success'
        run: echo "Deploying..."
```

### 11.6 `workflow_run` vs `workflow_call`

| | `workflow_run` | `workflow_call` |
|---|----------------|-----------------|
| Relationship | Reacts AFTER another workflow finishes (loose, event-based) | Called directly like a function (tight) |
| Runs as | A separate, independent workflow run | A child job inside the caller's run |
| Data passing | Via artifacts or `github.event.workflow_run` | `inputs`, `secrets`, `outputs` |
| Use for | "Deploy after tests", post-processing | Shared building blocks |

### 11.7 `repository_dispatch` (external trigger)

```yaml
name: External Trigger
on:
  repository_dispatch:
    types: [deploy-request]

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Environment: ${{ github.event.client_payload.environment }}"
```

Trigger it from outside:

```bash
gh api repos/<owner>/<repo>/dispatches \
  -f event_type=deploy-request \
  -f 'client_payload[environment]=production'
```

Needs a token with `repo` scope. Used by Slack bots, monitoring alerts, other systems' webhooks. Like `schedule`, it runs from the default branch.

---

## 📘 12. End-to-End Project Pipeline

The capstone combines everything: one app, reusable building blocks, and several small caller workflows.

```text
PR opened       -> build & test                              -> PR checks pass/fail
Merge to main   -> build & test -> Docker build & push -> deploy (approval)
Every 12 hours  -> health check
```

### 12.1 Files

```text
.github/workflows/
  reusable-build-test.yml     (workflow_call: build + test)
  reusable-docker.yml         (workflow_call: docker build + push)
  pr-pipeline.yml             (pull_request -> build-test only)
  main-pipeline.yml           (push main -> test -> docker -> deploy)
  health-check.yml            (schedule + manual)
```

### 12.2 Reusable build and test

```yaml
name: Reusable Build Test
on:
  workflow_call:
    inputs:
      python_version:
        type: string
        default: '3.12'
      run_tests:
        type: boolean
        default: true
    outputs:
      test_result:
        value: ${{ jobs.build-test.outputs.test_result }}

jobs:
  build-test:
    runs-on: ubuntu-latest
    outputs:
      test_result: ${{ steps.result.outputs.test_result }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ inputs.python_version }}
      - run: pip install -r requirements.txt
      - name: Run tests
        if: inputs.run_tests
        run: python -m pytest
      - id: result
        if: always()
        run: echo "test_result=${{ job.status == 'success' && 'passed' || 'failed' }}" >> "$GITHUB_OUTPUT"
```

### 12.3 Reusable docker workflow

```yaml
name: Reusable Docker
on:
  workflow_call:
    inputs:
      image_name: { type: string, required: true }
      tag:        { type: string, required: true }
    secrets:
      docker_username: { required: true }
      docker_token:    { required: true }
    outputs:
      image_url:
        value: ${{ jobs.push.outputs.image_url }}

jobs:
  push:
    runs-on: ubuntu-latest
    outputs:
      image_url: ${{ steps.meta.outputs.url }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.docker_username }}
          password: ${{ secrets.docker_token }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ secrets.docker_username }}/${{ inputs.image_name }}:${{ inputs.tag }}
      - id: meta
        run: echo "url=${{ secrets.docker_username }}/${{ inputs.image_name }}:${{ inputs.tag }}" >> "$GITHUB_OUTPUT"
```

### 12.4 PR pipeline (tests only, no push)

```yaml
name: PR Pipeline
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize]

jobs:
  build-test:
    uses: ./.github/workflows/reusable-build-test.yml
    with:
      run_tests: true

  pr-comment:
    needs: build-test
    runs-on: ubuntu-latest
    steps:
      - run: echo "PR checks passed for branch: ${{ github.head_ref }}"
```

### 12.5 Main pipeline (test, docker, deploy with approval)

```yaml
name: Main Pipeline
on:
  push:
    branches: [main]

jobs:
  build-test:
    uses: ./.github/workflows/reusable-build-test.yml

  docker:
    needs: build-test
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image_name: myapp
      tag: latest
    secrets:
      docker_username: ${{ secrets.DOCKER_USERNAME }}
      docker_token: ${{ secrets.DOCKER_TOKEN }}

  deploy:
    needs: docker
    runs-on: ubuntu-latest
    environment: production        # can require manual approval
    steps:
      - run: echo "Deploying image ${{ needs.docker.outputs.image_url }} to production"
```

**Environments:** Repo, Settings, Environments, New environment `production`, enable **Required reviewers**. The job then pauses until someone approves.

### 12.6 Scheduled health check with a step summary

```yaml
name: Health Check
on:
  schedule:
    - cron: '0 */12 * * *'
  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Pull and run
        run: |
          docker pull ${{ secrets.DOCKER_USERNAME }}/myapp:latest
          docker run -d --name hc -p 5000:5000 ${{ secrets.DOCKER_USERNAME }}/myapp:latest
          sleep 5
      - name: Probe
        id: probe
        run: |
          code=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:5000/health)
          echo "code=$code" >> "$GITHUB_OUTPUT"
          [ "$code" = "200" ]
      - name: Cleanup
        if: always()
        run: docker stop hc && docker rm hc
      - name: Summary
        if: always()
        run: |
          echo "## Health Check Report" >> "$GITHUB_STEP_SUMMARY"
          echo "- Image: myapp:latest" >> "$GITHUB_STEP_SUMMARY"
          echo "- HTTP status: ${{ steps.probe.outputs.code }}" >> "$GITHUB_STEP_SUMMARY"
          echo "- Time: $(date)" >> "$GITHUB_STEP_SUMMARY"
```

`$GITHUB_STEP_SUMMARY` is a file; whatever Markdown you append appears on the run's summary page.

### 12.7 Ideas to add next

Slack/email notifications, multiple environments (dev, staging, prod), automatic rollback, release tagging, deployment to Kubernetes or a cloud VM.

---

## 📘 13. DevSecOps

**DevSecOps** = put security checks inside the pipeline you already have, so problems are caught before production.

### 13.1 Principles

1. **Shift left**: find problems early (PR stage costs minutes; production costs days).
2. **Automate**: the pipeline checks every time, no memory needed.
3. **Block on serious issues**: a critical vulnerability should fail the build like a failing test.
4. **Never store secrets in code**: use GitHub Secrets.
5. **Least privilege**: give workflows only the permissions they need.

### 13.2 Scan the Docker image with Trivy

```yaml
- name: Build image (not pushed yet)
  run: docker build -t myapp:scan .

- name: Scan image for vulnerabilities
  uses: aquasecurity/trivy-action@0.28.0   # pin a version, avoid @master
  with:
    image-ref: myapp:scan
    format: table
    exit-code: '1'                  # fail the step if findings match
    severity: 'CRITICAL,HIGH'
    ignore-unfixed: true            # skip issues with no available fix
```

| Option | Meaning |
|--------|---------|
| `image-ref` | Image to scan |
| `format` | `table` (readable), `sarif`, `json` |
| `exit-code: '1'` | Fail pipeline on findings; `'0'` only reports |
| `severity` | Which levels count: `LOW,MEDIUM,HIGH,CRITICAL` |
| CVE | Public ID of a known vulnerability, e.g. CVE-2024-12345 |

Order matters: **build, scan, push only if the scan passes, deploy**.

### 13.3 Upload results to the Security tab (optional)

```yaml
- uses: aquasecurity/trivy-action@0.28.0
  with:
    image-ref: myapp:scan
    format: sarif
    output: trivy-results.sarif
- uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: trivy-results.sarif
```

Also upload the report as an artifact with `actions/upload-artifact`.

### 13.4 Secret scanning and push protection

Repo, **Settings, Code security (and analysis)**, enable both. No YAML needed.

| Feature | What it does |
|---------|--------------|
| **Secret scanning** | Looks through pushed code and history for leaked keys, then alerts you (and often the provider, who may revoke the key) |
| **Push protection** | Blocks the `git push` itself if a secret is detected, preventing the leak |

If a key leaks: revoke/rotate it immediately (deleting the commit is not enough, history is public).

### 13.5 Dependency review (PRs only)

```yaml
name: PR Security
on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/dependency-review-action@v4
        with:
          fail-on-severity: critical
```

Checks **newly added** dependencies in the PR against a vulnerability database. Only works on `pull_request` events.

### 13.6 Limit permissions

```yaml
permissions:
  contents: read              # workflow level default

jobs:
  comment:
    runs-on: ubuntu-latest
    permissions:               # job level override
      contents: read
      pull-requests: write
    steps:
      - run: echo "can comment on PRs"
```

The workflow token (`GITHUB_TOKEN`) is created per run. Restricting it limits damage if a third-party action is compromised. Common scopes: `contents`, `pull-requests`, `issues`, `packages`, `id-token`, `actions`, `security-events`.

### 13.7 Pin actions to a commit SHA

```yaml
# Tag can be moved by the author
- uses: actions/checkout@v4
# Immutable commit (supply-chain safe)
- uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11   # v4.1.1
```

Dependabot can keep pinned versions updated.

### 13.8 OIDC (keyless cloud login)

Instead of storing long-lived cloud keys as secrets, the job asks GitHub for a short-lived identity token and the cloud (AWS, GCP, Azure) trusts it. Needs:

```yaml
permissions:
  id-token: write
  contents: read
```

### 13.9 The secure pipeline

```text
PR opened
  -> build & test
  -> dependency review            (security)
  -> PR passes/fails

Merge to main
  -> build & test
  -> Docker build
  -> Trivy scan (fail on CRITICAL/HIGH)   (security)
  -> Docker push (only if scan passes)
  -> deploy

Always on: secret scanning + push protection   (security)
```

### 13.10 Script injection warning

Never put untrusted text such as `${{ github.event.pull_request.title }}` directly inside a `run:` script. A malicious title can run commands. Pass it through `env:` and use `"$VAR"`.

---

## 📘 14. Troubleshooting and Best Practices

### 14.1 Common problems

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Workflow does not appear/run | Wrong folder or filename, YAML error | Must be `.github/workflows/*.yml`; lint it |
| "Invalid workflow file" | Tab characters or bad indent | Use spaces; check line number in the error |
| Version `3.10` becomes `3.1` | Unquoted number | Quote it: `'3.10'` |
| Schedule never runs | Not on default branch, or repo inactive | Merge to default branch; add `workflow_dispatch` to test |
| Needed file missing in a later job | Jobs are separate machines | Use artifacts or outputs |
| `secrets.X` is empty | Wrong name, fork PR, or wrong environment | Check name/case and scope |
| Reusable workflow not found | Wrong path or missing `@ref` for cross-repo | Use `./.github/workflows/x.yml` (same repo) |
| Composite action error "shell required" | Missing `shell:` on a `run` step | Add `shell: bash` |
| `${{ }}` shows literal text | Used inside single-quoted YAML wrongly or wrong context | Check quoting and context availability |
| Matrix job cancelled | `fail-fast` default is true | Set `fail-fast: false` |

### 14.2 Best practices checklist

- [ ] Pin action versions (`@v4`, or a commit SHA for sensitive ones).
- [ ] Set `permissions:` to the minimum.
- [ ] Keep secrets in Secrets, pass them via `env:`.
- [ ] Use `concurrency` to cancel superseded runs.
- [ ] Use caching to speed up installs.
- [ ] Set `timeout-minutes` on jobs.
- [ ] Use reusable workflows to avoid duplication.
- [ ] Protect production with Environments and required reviewers.
- [ ] Test PR code, but only push images / deploy from `main`.
- [ ] Lint YAML before committing (`yamllint`).
- [ ] Add status badges to the README.
- [ ] Keep workflows small and readable; name every step.

### 14.3 Mental model in one picture

```text
Event (on:)  ->  Workflow  ->  Jobs (parallel, or ordered by needs)
                                   -> each job runs on a Runner
                                        -> Steps (uses: action  |  run: command)
                                   -> share data with: outputs (small values), artifacts (files)
```

---

*Notes written for personal study. See `CI-CD-Commands-Table.md` for the quick-reference tables.*
