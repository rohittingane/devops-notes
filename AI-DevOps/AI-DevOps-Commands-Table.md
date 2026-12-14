# 📋 AI for DevOps: Concepts, Tools, Commands and Snippets Table

Format: **Item | What it does | Example**.

---

## 🧠 Key Concepts

| Concept | What it does / means | Example |
|---------|----------------------|---------|
| LLM | Generates text from a prompt | Gemma 4 via Ollama, Claude Sonnet 4 |
| System prompt | Sets the LLM's role and output format | `"You are a Docker expert. Explain the error and the fix."` |
| Temperature | Controls randomness (0 = predictable) | `temperature=0` for troubleshooting |
| Tool | A function the LLM can ask to run | `list_pods()` wrapping `kubectl get pods` |
| Agent | LLM plus tools plus a reasoning loop | `create_react_agent(llm, tools)` |
| ReAct | Think, act, observe, repeat | Check containers, then logs, then answer |
| Docstring | Text the LLM reads to choose a tool | `"""List all Docker containers."""` |
| MCP | Standard protocol to expose tools to any AI client | `FastMCP("Kubernetes Tools")` |
| MCP transport | How client and server communicate | `stdio` locally, HTTP remotely |
| AIOps | AI-powered monitoring, diagnosis, remediation | KubeHealer |
| Guardrail | Safety limit on agent behaviour | Human approval before patching |
| Durable execution | Workflow state survives crashes | Temporal replay |
| Signal (Temporal) | Message into a running workflow | Human "yes" approval |
| Token limit | Max text an LLM can read per request | Truncate logs to 5000 chars |
| Escalation | Agent hands unfixable issues to a human | Missing ConfigMap reported, not created |

---

## 🧰 Tools and Libraries

| Tool | What it does | Example |
|------|--------------|---------|
| Ollama | Runs LLMs locally, free, no API key | `ollama pull gemma4` |
| Gemma 4 | Local open model used in the labs | `ChatOllama(model="gemma4")` |
| LangChain | Framework for LLM apps and agents | `from langchain_ollama import ChatOllama` |
| LangGraph | Executes the agent loop | `from langgraph.prebuilt import create_react_agent` |
| FastMCP | Builds MCP servers in Python | `mcp = FastMCP("Kubernetes Tools")` |
| langchain-mcp-adapters | Loads MCP tools into LangChain | `MultiServerMCPClient({...})` |
| Kind | Local Kubernetes inside Docker | `kind create cluster --name devops-demo` |
| Temporal | Durable workflow engine | `temporal server start-dev` |
| gh (GitHub CLI) | Query GitHub Actions from terminal | `gh run list --status failure` |
| Claude Desktop / Claude Code / Cursor / VS Code | MCP-compatible clients | Add server in `claude_desktop_config.json` |
| Anthropic API (Claude) | Strong reasoning model for KubeHealer | `export ANTHROPIC_API_KEY="..."` |

---

## 💻 Setup Commands

| Command | What it does | Example |
|---------|--------------|---------|
| `git clone <url>` | Downloads the lab repo | `git clone https://github.com/TrainWithShubham/agentic-ai-for-devops.git` |
| `brew install ollama` | Installs Ollama on macOS | `brew install ollama` |
| `curl -fsSL https://ollama.com/install.sh \| sh` | Installs Ollama on Linux | same as left |
| `ollama serve &` | Starts the Ollama server in background | `ollama serve &` |
| `ollama pull <model>` | Downloads a model | `ollama pull gemma4` |
| `ollama list` | Shows installed models | `ollama list` |
| `python3 -m venv .venv` | Creates a virtual environment | `python3 -m venv .venv` |
| `source .venv/bin/activate` | Activates the venv | `source .venv/bin/activate` |
| `pip install -r requirements.txt` | Installs project dependencies | `pip install -r requirements.txt` |
| `python3 module-0/verify_setup.py` | Pre-flight check (Python, Docker, kubectl, Kind, Ollama) | `python3 module-0/verify_setup.py` |
| `deactivate` | Leaves the venv | `deactivate` |
| `export ANTHROPIC_API_KEY="..."` | Provides the API key to KubeHealer | `export ANTHROPIC_API_KEY="sk-..."` |

---

## 🏃 Run the Labs

| Command | What it does | Example |
|---------|--------------|---------|
| `python3 module-1/explainer.py` | Docker Error Explainer (single LLM call) | paste `port is already allocated` error |
| `python3 module-2/agent.py` | Docker troubleshooter agent | `> Why is broken-app crashing?` |
| `python3 module-3/agent.py` | Multi-tool Docker + Kubernetes agent | `> What's broken across Docker and Kubernetes?` |
| `python3 module-3/mcp_server.py` | Starts the MCP server (stdio) | used by clients, or via config JSON |
| `python3 agent_with_mcp.py` | Agent that discovers tools from MCP | `cd module-3 && python3 agent_with_mcp.py` |
| `python3 module-6/ci_analyzer.py` | CI/CD failure analyzer | `cd AI-BankApp-DevOps && python3 ../agentic-ai-for-devops/module-6/ci_analyzer.py` |
| `python3 worker.py` | Starts KubeHealer's Temporal worker | `python3 worker.py &` |
| `python3 starter.py` | Triggers a healing run | `python3 starter.py` |

---

## 🐳 Docker, Kind and Kubernetes Commands in the Labs

| Command | What it does | Example |
|---------|--------------|---------|
| `docker run -d --name <n> <img> <cmd>` | Starts a (deliberately broken) container | `docker run -d --name broken-app nginx:alpine sh -c "echo 'app starting...' && sleep 2 && exit 1"` |
| `docker ps -a` | Lists all containers | `docker ps -a` |
| `docker logs --tail 50 <c>` | Last 50 log lines | `docker logs --tail 50 broken-app` |
| `docker inspect <c>` | Detailed container info (exit code, config) | `docker inspect broken-app` |
| `docker images` | Lists local images | `docker images` |
| `docker restart <c>` | Restarts a container | `docker restart broken-app` |
| `docker rm -f <c>` | Force-removes a container | `docker rm -f broken-app` |
| `kind create cluster --name <n>` | Creates a local cluster | `kind create cluster --name devops-demo` |
| `kind delete cluster --name <n>` | Removes the cluster | `kind delete cluster --name kubehealer-demo` |
| `kubectl apply -f <file>` | Creates resources from YAML | `kubectl apply -f module-3/broken_pod.yaml` |
| `kubectl get pods -n <ns>` | Lists pods | `kubectl get pods -n default` |
| `kubectl describe pod <p> -n <ns>` | Shows pod events and conditions | `kubectl describe pod broken-pod` |
| `kubectl get events -n <ns> --sort-by=.lastTimestamp` | Recent events, oldest to newest | `kubectl get events -n default --sort-by=.lastTimestamp` |
| `kubectl logs <pod> -n <ns> --tail=100` | Last 100 log lines of a pod | `kubectl logs web-app --tail=100` |
| `kubectl get pods -o name` | Lists pod names only | `kubectl get pods -n default -o name` |
| `kubectl patch ...` | Minimal in-place fix (how KubeHealer repairs) | `kubectl patch pod memory-app ...` |
| `kubectl delete pod <names>` | Removes pods to reset the demo | `kubectl delete pod web-app memory-app config-app` |

---

## 🐙 GitHub CLI and Temporal

| Command | What it does | Example |
|---------|--------------|---------|
| `gh auth login` | Authenticates the GitHub CLI | `gh auth login` |
| `gh run list --status failure --limit 5` | Lists recent failed workflow runs | `gh run list --status failure --limit 5` |
| `gh run view <id> --log-failed` | Shows logs of failed steps | `gh run view 123456 --log-failed` |
| `temporal server start-dev` | Starts local Temporal (UI at `localhost:8233`) | `temporal server start-dev` |
| `kill %1` | Kills background job 1 (simulate worker crash) | `kill %1` |

---

## 🐍 Code Snippets

| Snippet | What it does | Example |
|---------|--------------|---------|
| `ollama.chat(model, messages, options)` | One-shot LLM call | `ollama.chat(model="gemma4", messages=[...], options={"temperature":0.3})` |
| `messages` roles | `system` sets behaviour, `user` is the question | `{"role": "system", "content": SYSTEM_PROMPT}` |
| `@tool` | Registers a LangChain tool | `@tool\ndef list_containers() -> str:` |
| `subprocess.run([...], capture_output=True, text=True)` | Runs a CLI command, returns string output | `subprocess.run(["docker","ps","-a"], capture_output=True, text=True)` |
| `result.stdout or result.stderr` | Returns output or the error | `return result.stdout or result.stderr` |
| `ChatOllama(model, temperature)` | Creates the LLM object | `ChatOllama(model="gemma4", temperature=0)` |
| `create_react_agent(llm, tools)` | Builds the ReAct loop | `agent = create_react_agent(llm, [list_pods, describe_pod])` |
| `@mcp.tool` | Registers a tool with an MCP server | `@mcp.tool\ndef get_events(namespace: str = "default") -> str:` |
| `mcp.run()` | Starts the MCP server | `if __name__ == "__main__": mcp.run()` |
| `MultiServerMCPClient({...})` | Connects to one or more MCP servers | `{"docker-mcp": {"transport":"stdio","command":"python","args":["mcp_server.py"]}}` |
| `await client.get_tools()` | Discovers tools from MCP at runtime | `tools = await client.get_tools()` |
| Output truncation | Respects token limits | `output = output[:5000] + "\n[...truncated]"` |
| `cwd=` in `subprocess.run` | Runs a command in a given folder | `subprocess.run([...], cwd="/path/to/terraform")` |
| Claude Desktop MCP config | Registers a server with the app | `{"mcpServers":{"kubernetes-tools":{"command":"python3","args":["/path/mcp_server.py"]}}}` |

---

## 🩺 KubeHealer Reference

| Item | What it does | Example |
|------|--------------|---------|
| `web-app` (image `ngnix:latest`) | Typo case, auto-fixable | Patch to `nginx:latest` |
| `memory-app` (limit `1Mi`) | OOM case, auto-fixable | Patch memory to `128Mi` |
| `config-app` (missing ConfigMap) | Not fixable, escalated | Human creates `app-config` |
| Approval prompt | Human gate before changes | `Approve all fixes? [yes/no]:` |
| Temporal UI | Audit trail of every activity | `http://localhost:8233` |
| Pod states to know | Common failure signals | `ImagePullBackOff`, `CrashLoopBackOff`, `OOMKilled`, `CreateContainerConfigError` |
