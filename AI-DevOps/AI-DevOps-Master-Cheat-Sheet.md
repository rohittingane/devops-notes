# 🤖 AI for DevOps Master Cheat Sheet (Beginner Friendly)

> Covers: AI agents, the ReAct pattern, Ollama and local LLMs, LangChain tools, MCP, a CI/CD failure analyzer, KubeHealer (AIOps with Temporal), production guardrails, and the full 90-day recap.

---

## 📑 Table of Contents

1. [Key Vocabulary](#-1-key-vocabulary)
2. [What is an AI Agent?](#-2-what-is-an-ai-agent)
3. [The ReAct Pattern](#-3-the-react-pattern)
4. [Environment Setup](#-4-environment-setup)
5. [A Plain LLM Call (Error Explainer)](#-5-a-plain-llm-call-error-explainer)
6. [Building Tools and a Docker Agent](#-6-building-tools-and-a-docker-agent)
7. [Multi-Tool Agent (Docker + Kubernetes)](#-7-multi-tool-agent-docker--kubernetes)
8. [MCP: Model Context Protocol](#-8-mcp-model-context-protocol)
9. [CI/CD Failure Analyzer](#-9-cicd-failure-analyzer)
10. [Custom Tool Ideas](#-10-build-your-own-tool)
11. [AIOps and Production Guardrails](#-11-aiops-and-production-guardrails)
12. [Durable Execution with Temporal](#-12-durable-execution-with-temporal)
13. [KubeHealer Walkthrough](#-13-kubehealer-walkthrough)
14. [AI Agents vs Traditional Automation](#-14-ai-agents-vs-traditional-automation)
15. [Grand Finale: The 90-Day Map](#-15-grand-finale-the-90-day-map)
16. [Tips, Gotchas, Quick Q&A](#-16-tips-gotchas-and-quick-qa)

---

## 📘 1. Key Vocabulary

| Term | Plain meaning |
|------|---------------|
| **AI** | Software that performs tasks needing human-like judgment. |
| **LLM** (Large Language Model) | A model trained on huge amounts of text that predicts and generates text (Claude, GPT, Gemma). |
| **Prompt** | The text you send to the LLM. |
| **System prompt** | Hidden instructions that set the LLM's role and output format. |
| **Temperature** | A dial for randomness. 0 = predictable, higher = more creative. |
| **Token** | A chunk of text the LLM reads. Models have a token limit per request. |
| **Tool** | A function the LLM may ask to run (for example, run `kubectl get pods`). |
| **Agent** | An LLM plus tools plus a loop that lets it think, act and repeat. |
| **ReAct** | Reason + Act. The agent loop pattern. |
| **MCP** | Model Context Protocol. A standard way to expose tools to any AI app. |
| **AIOps** | Using AI to monitor, diagnose and fix IT operations. |
| **Guardrail** | A safety rule that limits what an agent can do. |
| **Durable execution** | A workflow engine that saves progress so crashes do not lose work. |
| **Ollama** | A program that runs LLMs on your own computer, free, with no API key. |
| **LangChain** | A Python framework for building LLM apps and agents. |
| **LangGraph** | Graph-based engine under LangChain that runs the agent loop. |

---

## 🧠 2. What is an AI Agent?

A **chatbot** only produces text. An **agent** can *do things*: run commands, read files, call APIs. The LLM decides which tool to call and with what arguments, based on your question.

**Why it fits DevOps:** DevOps is full of command-line tools (`docker`, `kubectl`, `terraform`, `gh`, `ansible`). Wrap each as a tool and let the LLM reason about the output.

Example: "Why is my pod crashing?"
1. Agent runs `kubectl get pods` and sees `CrashLoopBackOff`.
2. Agent runs `kubectl describe pod` and reads the events.
3. Agent explains the root cause in plain English.

**The four parts of an agent:**

| Part | Role | Course example |
|------|------|----------------|
| LLM | The brain | Gemma 4 via Ollama (local), Claude (production) |
| Tools | The hands | Python functions wrapping CLI commands |
| Framework | Runs the loop | LangChain / LangGraph `create_react_agent` |
| Protocol | Shares tools widely | MCP |

---

## 🔁 3. The ReAct Pattern

**ReAct = Reason + Act.** The agent repeats: think, act, observe, until it can answer.

```
User:    "Why is broken-app crashing?"

THINK:   I should see which containers exist.
ACT:     list_containers()
OBSERVE: broken-app is "Restarting".

THINK:   Check the logs.
ACT:     get_logs("broken-app")
OBSERVE: "app starting..." then exit code 1.

THINK:   It exits right after starting.
ANSWER:  "The command exits with code 1 after 2 seconds, so the container crashes."
```

Nobody told the agent to check logs. It chose that itself. The architecture:

```
[User question] -> [LLM reasons] -> [Pick tool] -> [Tool runs CLI] -> [Output text]
        ^                                                                  |
        +-------------------- LLM reads output, reasons again <------------+
                                  (until final answer)
```

---

## ⚙️ 4. Environment Setup

Reference repo: `TrainWithShubham/agentic-ai-for-devops`.

```bash
git clone https://github.com/TrainWithShubham/agentic-ai-for-devops.git
cd agentic-ai-for-devops
```

**Install Ollama (local LLM runtime):**

```bash
brew install ollama                          # macOS
curl -fsSL https://ollama.com/install.sh | sh   # Linux
ollama serve &          # start the server in background
ollama pull gemma4      # download the model (~5 GB RAM needed)
ollama list             # confirm it is installed
```

Low on RAM? Use a smaller model: `ollama pull gemma3:4b`, then change `model="gemma3:4b"` in code.

**Python environment:**

```bash
python3 -m venv .venv          # create isolated environment
source .venv/bin/activate      # activate it
pip install -r requirements.txt
```

| Package | Purpose |
|---------|---------|
| `ollama` | Python client for Ollama |
| `langchain`, `langchain-ollama` | Agent framework and Ollama link |
| `langgraph` | Runs the agent loop |
| `fastmcp` | Build MCP servers |
| `langchain-mcp-adapters` | Bring MCP tools into LangChain |

**Pre-flight check:**

```bash
python3 module-0/verify_setup.py
```

It checks Python 3.10+, Docker, kubectl, Kind, and Ollama with gemma4. **Kind** = "Kubernetes in Docker", a tiny local cluster.

---

## 💬 5. A Plain LLM Call (Error Explainer)

The simplest use: no tools, no loop, one call.

```python
import ollama

SYSTEM_PROMPT = """You are a Docker expert. When given a Docker error, explain:
1. What went wrong (plain English)
2. Most likely cause
3. How to fix it (with commands)
Keep it short."""

response = ollama.chat(
    model="gemma4",
    messages=[
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": error},
    ],
    options={"temperature": 0.3},
)
```

Line by line:

- `ollama.chat(...)` sends a conversation to the model.
- `model="gemma4"` picks which model answers.
- `messages` is a list of turns. Role `system` sets behaviour; role `user` is your question.
- `temperature: 0.3` keeps answers focused and repeatable, which suits technical help.

Experiment: change the system prompt (tone, format, strictness) and see how output quality changes. Good prompts give better answers.

Sample errors to try: container name already in use, port already allocated, pull access denied.

---

## 🔧 6. Building Tools and a Docker Agent

**Create something broken to diagnose:**

```bash
docker run -d --name broken-app nginx:alpine sh -c "echo 'app starting...' && sleep 2 && exit 1"
```

**A tool is a Python function with a docstring:**

```python
import subprocess
from langchain_core.tools import tool

@tool
def list_containers() -> str:
    """List all Docker containers (running and stopped)."""
    result = subprocess.run(["docker", "ps", "-a"], capture_output=True, text=True)
    return result.stdout or result.stderr
```

Word by word:

- `@tool` (decorator) = registers the function so the agent can use it.
- **Docstring** (the text in triple quotes) = **the LLM reads this to decide when to use the tool.** Vague docstring = wrong tool choices.
- `subprocess.run([...])` = runs a real command. Passing a list avoids shell injection.
- `capture_output=True, text=True` = capture output and give it back as a string.
- `stdout or stderr` = return normal output, or the error if there was none.
- Tools must **return strings**. The LLM cannot read binary or complex objects.

**Create the agent:**

```python
from langchain_ollama import ChatOllama
from langgraph.prebuilt import create_react_agent

llm = ChatOllama(model="gemma4", temperature=0)
tools = [list_containers, get_logs, inspect_container]
agent = create_react_agent(llm, tools)
```

- `temperature=0` = deterministic, best for troubleshooting.
- `create_react_agent` builds the whole think-act-observe loop for you.

**The three Docker tools:**

| Tool | Wraps | Use |
|------|-------|-----|
| `list_containers()` | `docker ps -a` | See all containers and states |
| `get_logs(name)` | `docker logs --tail 50 <name>` | Read recent logs |
| `inspect_container(name)` | `docker inspect <name>` | Exit code, config, network |

**Run and ask:**

```bash
python3 module-2/agent.py
# > Why is broken-app crashing?
# > Is any container using port 8080?
docker rm -f broken-app       # clean up
```

**Universal tool template (works for any CLI):**

```python
@tool
def my_tool(argument: str) -> str:
    """Description the LLM reads to decide when to use this tool."""
    result = subprocess.run(["some-cli", "command", argument], capture_output=True, text=True)
    return result.stdout or result.stderr
```

**Safety note:** a `restart_container` tool can restart *anything*. Real systems add confirmation prompts and allow-lists (see guardrails, section 11).

---

## 🧩 7. Multi-Tool Agent (Docker + Kubernetes)

Add Kubernetes tools to the same agent, giving 6 tools across 2 domains.

```bash
kind create cluster --name devops-demo
kubectl apply -f module-3/broken_pod.yaml
```

The broken pod runs `sh -c "echo 'app starting...' && sleep 2 && exit 1"`, so it crashes immediately.

| Tool | Wraps | Use |
|------|-------|-----|
| `list_pods(namespace)` | `kubectl get pods -n <ns>` | See pod status |
| `describe_pod(pod, namespace)` | `kubectl describe pod` | Events and conditions |
| `get_events(namespace)` | `kubectl get events --sort-by=.lastTimestamp` | Recent cluster events |

`namespace: str = "default"` gives the argument a default value.

```bash
python3 module-3/agent.py
# > What's broken across Docker and Kubernetes?
# > Why is broken-pod crashing?
```

One agent, many tools, one brain that picks the right ones.

---

## 🔌 8. MCP: Model Context Protocol

**MCP** = an open standard (created by Anthropic) for connecting AI apps to tools and data. Think of it like **USB-C for AI tools**: build a tool once, plug it into any compatible app.

| Without MCP | With MCP |
|-------------|----------|
| Tools tied to one framework | Tools work with any MCP client |
| Every app rebuilds Docker/K8s tools | Write once, reuse everywhere |
| Tools hardcoded in the agent | Tools discovered at runtime |

**Roles:**

- **MCP server** = exposes tools.
- **MCP client** = the AI app that discovers and calls them (Claude Desktop, Claude Code, VS Code Copilot, Cursor, or your Python agent).
- **Transport** = how they talk: `stdio` (same machine, simplest) or HTTP (remote).

**Server with FastMCP:**

```python
from fastmcp import FastMCP

mcp = FastMCP("Kubernetes Tools")      # name the server

@mcp.tool                              # register a tool with MCP
def list_pods(namespace: str = "default") -> str:
    """List all pods in a Kubernetes namespace with their status."""
    result = subprocess.run(["kubectl", "get", "pods", "-n", namespace],
                            capture_output=True, text=True)
    return result.stdout or result.stderr

if __name__ == "__main__":
    mcp.run()                          # start (stdio by default)
```

**Client agent that discovers tools:**

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    "docker-mcp": {"transport": "stdio", "command": "python", "args": ["mcp_server.py"]}
})
tools = await client.get_tools()       # discovered dynamically
agent = create_agent(llm, tools)
```

**Claude Desktop config** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "kubernetes-tools": {
      "command": "python3",
      "args": ["/full/path/to/module-3/mcp_server.py"]
    }
  }
}
```

Restart the app, then ask "List the pods in my cluster" and it calls your server.

---

## 🔍 9. CI/CD Failure Analyzer

Same agent pattern, now diagnosing GitHub Actions with the `gh` CLI.

```bash
gh auth login       # authenticate first
cd AI-BankApp-DevOps
python3 ../agentic-ai-for-devops/module-6/ci_analyzer.py
```

| Tool | Wraps | Use |
|------|-------|-----|
| `list_workflow_runs(status)` | `gh run list --status failure --limit 5` | Find failed runs |
| `get_failed_logs(run_id)` | `gh run view <id> --log-failed` | Read failing step logs |
| `get_workflow_file(name)` | Reads `.github/workflows/<name>` | See the pipeline definition |

**Truncate long logs.** LLMs have token limits, so cap the output:

```python
if len(output) > 5000:
    output = output[:5000] + "\n[...truncated]"
```

Questions to ask: "What failed in my last CI run?", "Read gitops-ci.yml and explain it."

Test it with a deliberately broken workflow (`npm test` with no `package.json`).

---

## 🛠️ 10. Build Your Own Tool

| Idea | Wraps | Notes |
|------|-------|-------|
| Terraform plan analyzer | `terraform plan -no-color` | Use `cwd=` for the project path; truncate output |
| AWS EC2 checker | `aws ec2 describe-instances --query ... --output table` | Needs AWS credentials |
| Log searcher | `kubectl get pods -o name` then `kubectl logs <pod> --tail=100` | Loops over pods, filters by keyword |

**The recipe, always:**
1. Define tools wrapping CLI commands.
2. Create an LLM instance.
3. Create a ReAct agent.
4. Ask a question; the agent reasons, calls tools, reads output, answers.

**Cleanup:**

```bash
kind delete cluster --name devops-demo
docker rm -f broken-container
deactivate        # leave the Python venv
```

---

## 🛡️ 11. AIOps and Production Guardrails

**AIOps** = AI-powered operations: watch, diagnose, and (carefully) fix. It *augments* humans. It handles routine problems and escalates hard ones.

| Guardrail | Why | Example |
|-----------|-----|---------|
| **Human approval** | No destructive change without permission | "Found 3 broken pods. Approve fixes?" |
| **Scope limits** | Only touch allowed namespaces/clusters | Never `kube-system` or prod databases |
| **Audit trail** | Record every action | Temporal workflow history |
| **Rollback capability** | Every fix reversible | Use patches, not replacements |
| **Timeout and retry limits** | Never loop forever | Max 3 retries, 5-minute timeout |
| **Escalation path** | Alert a human when stuck | "Needs a ConfigMap I cannot create" |

---

## ⏱️ 12. Durable Execution with Temporal

**Problem:** if an agent crashes halfway through repairing a cluster, you lose progress and risk partial fixes.

**Temporal** = a workflow engine that records every step in an event history. If the worker dies and restarts, Temporal **replays completed steps from history** and resumes where it stopped.

| Term | Meaning |
|------|---------|
| **Workflow** | The overall durable process (scan, diagnose, approve, fix). |
| **Activity** | One step with side effects (a kubectl call, a Claude call). |
| **Worker** | The process that runs workflows/activities (`worker.py`). |
| **Starter** | Script that kicks off a run (`starter.py`). |
| **Signal** | A message sent into a running workflow (used for human approval). |

```bash
temporal server start-dev      # local Temporal, UI at http://localhost:8233
```

---

## 🩺 13. KubeHealer Walkthrough

KubeHealer = an agent that scans a cluster for broken pods, diagnoses with Claude (Claude Sonnet 4), proposes fixes, waits for approval, then patches. Repo: `TrainWithShubham/kubehealer`. It uses Claude rather than a small local model because safe infrastructure changes need strong reasoning.

**Setup:**

```bash
git clone https://github.com/TrainWithShubham/kubehealer.git && cd kubehealer
kind create cluster --name kubehealer-demo
temporal server start-dev                # terminal 1
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY="your-api-key-here"
```

**Three intentionally broken pods:**

| Pod | Fault | Symptom | Agent action |
|-----|-------|---------|--------------|
| `web-app` | Image typo `ngnix:latest` | `ImagePullBackOff` | Fix image to `nginx:latest` |
| `memory-app` | Memory limit `1Mi` | `OOMKilled` / `CrashLoopBackOff` | Raise limit to `128Mi` |
| `config-app` | References missing ConfigMap `app-config` | `CreateContainerConfigError` | **Escalate** (needs a human decision) |

**Run:**

```bash
python3 worker.py      # terminal 2: the agent worker
python3 starter.py     # terminal 3: trigger a healing run
```

**Flow:** Scan, then Diagnose (`kubectl describe`, events, ask Claude), then Propose fixes, then **Ask approval** (a Temporal signal), then Patch with `kubectl patch`, then Report.

```
Found 3 broken pods.
1. web-app: Fix image typo (ngnix -> nginx)
2. memory-app: Increase memory limit (1Mi -> 128Mi)
3. config-app: CANNOT FIX - needs manual ConfigMap creation
Approve all fixes? [yes/no]:
```

**Crash recovery test:** start a run, kill the worker mid-diagnosis (`kill %1`), restart `python3 worker.py`. Temporal replays finished activities and resumes at the approval prompt. The Temporal UI (`localhost:8233`) shows every activity, input/output, and the recovery point, which doubles as an audit trail.

**Cleanup:**

```bash
kind delete cluster --name kubehealer-demo
```

Good agents know their limits: `config-app` is intentionally left for a human.

---

## ⚖️ 14. AI Agents vs Traditional Automation

| Use AI agents when | Use traditional automation when |
|--------------------|---------------------------------|
| The cause is unknown and needs reasoning | There is one known cause and one fix |
| Many possible causes and fixes | Simple if X then Y |
| Human-readable explanation helps | No human in the loop |
| Troubleshooting, root cause analysis | Scaling, restarts, deployments |

**Evolution across days:**

```
Day 87: LLM explains errors (passive)
Day 88: Agent investigates Docker/K8s/CI (autonomous diagnosis)
Day 89: Agent diagnoses AND fixes with approval (autonomous action)
```

**Six principles:** tools are CLI wrappers; ReAct is universal; MCP standardizes tools; guardrails are mandatory; durability matters; know when not to use AI.

**Ideas for the future:** agents querying Prometheus/Loki for metric-based diagnosis, or triggering ArgoCD syncs and rollbacks.

---

## 🏁 15. Grand Finale: The 90-Day Map

| Days | Block | One-line meaning |
|------|-------|------------------|
| 1-13 | Linux | Foundation: commands, processes, permissions, LVM |
| 14-15 | Networking | DNS, IP, subnets, ports |
| 16-21 | Shell scripting | Automate manual typing |
| 22-28 | Git and GitHub | Version control backbone |
| 29-37 | Docker | Package apps to run anywhere |
| 38-49 | CI/CD and GitHub Actions | Automate build, test, deploy |
| 50-58 | Kubernetes | Orchestrate containers |
| 59-67 | Terraform | Infrastructure as Code |
| 68-72 | Ansible | Configuration management |
| 73-77 | Observability | Metrics, logs, traces |
| 78-80 | Helm | Kubernetes package manager |
| 81-83 | Amazon EKS | Managed Kubernetes on AWS |
| 84-86 | ArgoCD and GitOps | Git as the source of truth |
| 87-89 | Agentic AI | Agents that diagnose and fix |

**One code change through everything:** write code (Linux, shell, Git) then push to GitHub, GitHub Actions builds a Docker image and updates the manifest, ArgoCD syncs to EKS (provisioned by Terraform, configured by Ansible, packaged with Helm), Prometheus/Grafana/Loki watch it, and an AI agent diagnoses problems. Fixes go back through Git.

**What next:** service mesh, secrets management (Vault), chaos engineering, FinOps, multi-cluster Kubernetes; certifications (CKA, CKAD, Terraform Associate, AWS SA); a portfolio project built from scratch, put on GitHub with a blog post.

**Main lesson:** DevOps is about connecting tools into a pipeline. Tools change, patterns (IaC, containers, orchestration, observability, GitOps, automation) stay.

---

## 💡 16. Tips, Gotchas, and Quick Q&A

- Bad docstrings cause wrong tool choices. Be specific about when to use each tool.
- Agent loops forever? The tool output is probably confusing. Simplify it or fix the docstring.
- Truncate big outputs to respect token limits.
- `temperature=0` for troubleshooting; about 0.8 for chatty assistants.
- Ollama is free and offline but needs about 5 GB RAM; use a smaller model if slow.
- Run `gh auth login` before using the CI analyzer.
- Never hardcode API keys. Use environment variables like `ANTHROPIC_API_KEY`.
- If Temporal UI does not load, check the server is running and port 8233 is free.

| Question | Short answer |
|----------|--------------|
| Agent vs chatbot? | Agent uses tools to act; chatbot only writes text. |
| What is ReAct? | Reason, act, observe, repeat until answered. |
| Why MCP? | Write tools once, use them from any AI client. |
| Why Temporal? | Crash-proof, auditable multi-step workflows. |
| Why approval step? | Humans must okay infrastructure changes. |
| Why `kubectl patch`? | Minimal, targeted, reversible change. |
