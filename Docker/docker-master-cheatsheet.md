# 🐳 Master Docker Cheat Sheet

**A complete, beginner-friendly reference.** Every command is explained word-by-word — what it is, why we use it, and how to use it — so that even someone who has never touched Docker before can follow along.

---

# 📖 Part 0: The Basics You Must Know First

Before touching any command, understand these 4 words. Everything else builds on top of them.

### 1. **Image**
Think of an image like a **recipe** or a **blueprint**. It's a read-only file that contains everything needed to run an application — the code, the software it depends on, and its settings. You don't "run" a recipe, you use it to cook something.

Examples of images: `nginx`, `mysql`, `ubuntu`, `alpine`

### 2. **Container**
A container is the **actual dish cooked from that recipe** — a running (or stopped) copy created from an image. You can create many containers from the same image, just like you can cook the same dish multiple times from one recipe.

### 3. **Docker Daemon (`dockerd`)**
This is the background engine that does all the real work — building images, starting/stopping containers, managing networks and storage. You never talk to it directly.

### 4. **Docker Client**
This is what YOU type into — the `docker` command in your terminal. It sends your instructions to the Docker Daemon, which then does the actual work.

**Simple flow:**
```
You type "docker run nginx"
        |
        v
Docker Client sends the request
        |
        v
Docker Daemon does the work (finds image, creates container, starts it)
        |
        v
Container is running
```

### 5. **Docker Registry (Docker Hub)**
This is like an **online library of recipes (images)**. When you ask for an image Docker doesn't have locally, it downloads (pulls) it from here automatically. Default registry = **Docker Hub**.

### 6. Containers vs Virtual Machines (VMs) — why containers are popular

| Containers | Virtual Machines |
|---|---|
| Share the host computer's operating system | Carry their own full operating system |
| Very lightweight (few MBs) | Heavy (several GBs) |
| Start in seconds | Take minutes to boot |
| Use less RAM/CPU | Use much more RAM/CPU |

**In plain words:** A VM is like renting a whole separate house just to store one box. A container is like putting that box in a shared storage locker — much faster and cheaper, but you share the building (OS) with others.

---

# 📦 Part 1: Installing & First Steps with Docker

### `sudo apt update`
- `sudo` → "do this as an administrator"
- `apt` → Ubuntu's package manager
- `update` → refresh the list of available software versions

### `sudo apt install docker.io -y`
- `install docker.io` → install the Docker software package
- `-y` → automatically answer "yes" to any confirmation prompts

### `docker --version`
Asks Docker to tell you which version is installed.

### `sudo systemctl status docker`
Confirms the Docker engine (daemon) is actually alive and working.

### `sudo systemctl enable docker`
Tells Linux "start the Docker service automatically every time this machine reboots."

### `docker run hello-world`
The traditional **"first command"** every Docker learner runs — confirms the entire setup (client → daemon → registry → container) works end-to-end.

---

# 🚀 Part 2: Running Real Containers

### `docker run -d -p 8080:80 --name my-nginx nginx`

| Word/Flag | Meaning |
|---|---|
| `docker run` | "Create a new container and start it" |
| `-d` | detached mode — run in the background |
| `-p 8080:80` | port mapping — host port 8080 → container port 80 |
| `--name my-nginx` | give this container a friendly name |
| `nginx` | which image to use |

### Understanding `-p 8080:80` (Port Mapping)
Format: `-p <host_port>:<container_port>`. The container is "hidden" inside Docker's internal network; port mapping opens a "window" on the host so the outside world can reach the app inside.

### `docker ps` / `docker ps -a`
`ps` shows running containers only. `-a` shows every container — running, stopped, exited.

### `docker run -it ubuntu bash`
- `-i` → interactive, keeps input open
- `-t` → tty, gives a proper terminal-like screen
- Together, they give you a normal-feeling terminal *inside* the container.

Basic commands once inside: `pwd`, `ls`, `cat /etc/os-release`, `whoami`, `hostname`, `exit`.

### `docker stop <name>`
Graceful shutdown — asks nicely.

### `docker rm <name>`
Permanently deletes a container (must be stopped first, or use `docker rm -f`).

### `docker logs <name>`
Shows everything the container has printed to its console.

### `docker exec -it <name> bash`
Goes **inside an already-running** container (unlike `docker run`, which creates a new one). Safer than `docker attach` for poking around — `exec` starts a separate process, so exiting doesn't kill the container's main process.

### `docker attach <name>`
Connects to the container's *original* main process — exiting an attach session kills that process, stopping the whole container. Use `exec` for day-to-day work instead.

---

# 🖼️ Part 3: Docker Images & Container Lifecycle

### `docker pull <image>`
Manually download an image without running a container yet.

### `docker images`
Lists every image stored locally, with size. `alpine` images are tiny; `ubuntu`/`nginx` are bigger.

### `docker inspect <image_or_container>`
A deep, detailed JSON report about an image or container.

### `docker rmi <image>`
`rmi` = remove image. Fails if any container (even stopped) still uses it.

### `docker tag <old-name> <new-name>`
Does **not** create a new image — just gives an existing image an additional name/tag. Both names point to the same IMAGE ID. Removing one tag (`docker rmi`) only removes that label ("Untagged", not "Deleted") — the actual image data stays as long as another tag still points to it.

### `docker image history <image>`
Shows every **layer** used to build an image, and how much space each takes.

**What is a "layer"?** Every instruction in a Dockerfile creates a new stacked layer — like transparent sheets, each recording only what changed. Docker reuses layers that haven't changed across builds and across different images sharing the same base, which is why builds/downloads get much faster after the first time.

```
Base Image (Layer 1) → Layer 2 (installed a package) → Layer 3 (copied app files) → Final Image
```

**How caching speeds up builds:** Docker checks each instruction top-to-bottom; if an instruction and everything before it are unchanged, it reuses the cached result (`---> Using cache`) instead of redoing the work. The moment one instruction changes, that layer **and everything after it** must rebuild. This is why dependency-install steps should always come before copying frequently-changing application code in a Dockerfile.

---

## Container Lifecycle — the full journey a container goes through

```
docker create   →  Created (exists, but not started)
docker start    →  Running
docker pause    →  Paused (frozen, uses no CPU, stays in memory)
docker unpause  →  Running again
docker stop     →  Exited (asked nicely to shut down)
docker restart  →  Running (stopped and started again)
docker kill     →  Exited (forced, no cleanup time)
docker rm       →  Removed (permanently deleted)
```

### `docker create --name <name> <image>` / `docker start <name>`
`create` makes a container without starting it; `start` starts an existing (or previously stopped) container.

### `docker pause` / `docker unpause`
Freezes/resumes a running container completely.

### `docker kill` vs `docker stop`
`stop` = polite request, gives time to close properly. `kill` = immediate force-stop, like pulling the power plug. Use `stop` normally; `kill` only if stuck/unresponsive, or to deliberately test crash behavior.

### Understanding "Exited (0)" — not always a problem
If a container's main process is meant to wait forever for input (like `bash`) and it exits immediately, that's usually a real problem — it had nothing to do. But if the main process is a **task-based script** that just does something and finishes, `Exited (0)` means **success** — code `0` = "finished with no errors." Ask: *was this supposed to run forever, or do a task and stop?*

### Exit Code `137`
Means the process was killed with `SIGKILL` — most commonly because the **host ran out of memory** and the OOM killer force-stopped it to protect the system. Diagnose with:
```bash
free -m                      # host RAM: total / used / available
docker stats --no-stream     # per-container memory/CPU usage right now
```
**Important:** `restart: always` combined with low memory can create a loop — killed, restarted, memory pressure returns, killed again. Fixing the restart policy doesn't fix the root cause; you have to free up or add memory.

---

## 🧹 Docker Cleanup Commands

### `docker container prune`
Deletes all **stopped** containers in one shot.

### `docker image prune -a`
Deletes all images not currently used by any container.

### `docker volume prune`
Deletes all volumes not attached to any container.

### `docker system df`
Summary of disk space used (images + containers + volumes + build cache), and how much is reclaimable.

### `docker stop $(docker ps -q)`
`docker ps -q` lists just running container IDs; wrapping in `$()` feeds them into `docker stop` — stops every running container at once.

---

# 🏗️ Part 4: Dockerfile – Building Your Own Images

### What is a Dockerfile?
A plain text file with step-by-step build instructions — a recipe you write yourself.
```
Your Dockerfile → docker build → Docker Image → docker run → Running Container
```

### Basic Instructions

#### `FROM <image>`
Always the first line — the base image to build on top of.

#### `RUN <command>`
Executes a command **during the build** (once, while baking the image).
```dockerfile
RUN apt update && apt install -y curl
```

#### `WORKDIR <path>`
Sets the default folder for everything after it.

#### `COPY <source> <destination>`
Copies files from the host into the image.
```dockerfile
COPY index.html .
```

#### `EXPOSE <port>`
Documentation only — does **not** actually open/map the port; you still need `-p` in `docker run`.

#### `CMD [...]`
Default command when a container starts. **Overridable** — extra args in `docker run` replace it entirely.

### `docker build -t <name>:<tag> .`
`-t` tags (names) the image; `.` is the build context (current folder, used both to find the Dockerfile and to make files available for `COPY`).

---

## CMD vs ENTRYPOINT — explained simply

### CMD — a *suggestion*
```dockerfile
CMD ["echo", "Hello"]
```
`docker run my-image` → prints `Hello`. `docker run my-image ls` → `ls` **completely replaces** CMD.

### ENTRYPOINT — a *fixed instruction*
```dockerfile
ENTRYPOINT ["echo"]
```
`docker run my-image Rohit` → `Rohit` is **appended as an argument** to `echo`, so it prints `Rohit`. The `echo` part can't easily be replaced — it's locked in.

**Analogy:** CMD is a suggested outfit you can swap. ENTRYPOINT is a uniform — fixed, but you can accessorize (add arguments) on top.

**Real-world use case:** A database backup tool image whose only job is `pg_dump`. With `CMD`, anyone accidentally running `docker run backup-tool bash` silently skips the backup entirely — no warning. With `ENTRYPOINT`, the backup command is locked in and always runs. This is why official images like `postgres` and `nginx` use `ENTRYPOINT` for their core process.

**When to use which:** `CMD` for flexible, general-purpose images where different commands might be run. `ENTRYPOINT` for single-purpose tool images that should always do one specific job no matter what.

---

## `.dockerignore` — what and why

Tells Docker which files/folders to skip when building, even if they exist in the project folder.
```
node_modules
.git
*.md
.env
```
**Why:** smaller/faster build context, avoids accidentally baking secrets (like `.env`) into the image, avoids copying huge unnecessary folders.

---

## Build Cache & Layer Ordering — why it matters

**Best practice — order your Dockerfile like this:**
```dockerfile
FROM ubuntu
RUN apt install dependencies      # rarely changes → put early, benefits from caching
COPY application-code .           # changes often → put later
```
Tweaking app code doesn't force dependencies to reinstall — Docker reuses the cached dependency layer and only rebuilds the last step.

---

# 💾 Part 5: Volumes — Solving the "Data Disappears" Problem

### The Core Problem
Data created inside a running container lives in that container's private, temporary storage. The moment the container is removed, that data is gone forever — this is normal Docker behavior, not a bug.

### `docker volume create <name>`
Creates a **named volume** — storage Docker manages on your behalf, kept outside any single container's lifecycle.

### `docker volume ls` / `docker volume inspect <name>`
Lists volumes / shows details including the real **Mountpoint** path on the host.

### `docker volume rm <name>`
Permanently deletes a volume — irreversible.

### Attaching: `-v <volume_name>:<container_path>`
```bash
docker run -d -v mysql-data:/var/lib/mysql mysql:latest
```
Redirects the app's data folder inside the container to live inside the named volume instead — a brand-new container attached to the same volume sees all the same data.

---

# 📁 Part 6: Bind Mounts — Linking a Real Host Folder

### The Idea
Unlike a named volume (Docker manages a hidden location), **you** choose the exact host folder to link directly into the container.

### Attaching: `-v <host_folder_path>:<container_folder_path>`
```bash
docker run -d -v ~/nginx-site:/usr/share/nginx/html nginx:latest
```
These two folders become the literal same storage — edits on the host appear inside the container instantly, no rebuild needed. Ideal for live development.

### Named Volume vs Bind Mount

| | Named Volume | Bind Mount |
|---|---|---|
| Who manages the location? | Docker (hidden folder) | You (any folder you pick) |
| Can you see/edit it directly? | Not easily | Yes, anytime |
| Best for | Databases, production data | Development — live code editing |
| Survives container removal? | Yes | Yes |

---

# 🌐 Part 7: Docker Networking — How Containers Talk to Each Other

### The Default Situation
Docker auto-creates a network called `bridge`; every container joins it unless told otherwise.

### `docker network ls`
Shows at least 3 defaults: `bridge` (auto-join default), `host` (shares host networking directly), `none` (fully isolated).

### `docker network inspect <name>`
Shows `Subnet` (range of possible container IPs) and `Gateway` (exit point to the outside world).

### The BIG Limitation of the default `bridge` network
Containers can reach each other by **IP**, but **NOT by name** on the default bridge:
```bash
docker exec container1 ping container2      # ❌ FAILS
docker exec container1 ping 172.17.0.3       # ✅ WORKS
```
Docker only runs its embedded DNS (name lookup) service on **custom** networks — not the legacy default bridge. This matters because IPs change on restart, silently breaking hardcoded connections.

### `docker network create <name>`
Creates a custom bridge network — the fix.

### `--network <name>`
Attaches a container to a specific network at `docker run` time.
```bash
docker run -d --name app1 --network my-app-net nginx:latest
docker run -d --name app2 --network my-app-net nginx:latest
docker exec app1 ping -c 3 app2     # ✅ SUCCESS!
```
On a custom network, every container's name resolves automatically to its current IP — this is exactly why real setups (and Compose) always use custom networks.

### `ping -c 3 <target>`
`-c 3` sends only 3 test signals then stops (otherwise `ping` runs forever until `Ctrl+C`).

> ⚠️ Lightweight images (`nginx`, `mysql`) don't ship with `ping` — install first: `apt update && apt install -y iputils-ping`.

---

# 🏗️ Part 8: Putting It All Together — Real Multi-Container Setup (Manual)

```bash
# 1. Custom network (name-based discovery)
docker network create shop-net
# 2. Volume (data survives restarts)
docker volume create shop-db-data
# 3. Database, on the network, with the volume attached
docker run -d --name shop-db -e MYSQL_ROOT_PASSWORD=ROOT \
  --network shop-net -v shop-db-data:/var/lib/mysql mysql:latest
# 4. App, on the SAME network
docker run -d --name shop-app --network shop-net nginx:latest
# 5. Confirm the app reaches the database by NAME
docker exec shop-app ping -c 3 shop-db
```
This is a simplified, manual version of what **Docker Compose** automates for real projects — see Part 9.

---

# 🧩 Part 9: Docker Compose — Managing Multiple Containers from One File

### The problem Compose solves
Part 8's manual setup works, but repeating those flags every time is tedious and error-prone. **Docker Compose** puts everything into one YAML file (`docker-compose.yml`), so the whole stack starts with **one command**.

### `docker compose version`
Confirms Compose is installed.

### Anatomy of a `docker-compose.yml`

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    environment:
      SOME_VAR: value
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - my_data:/some/path
    networks:
      - app_network

  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always
    labels:
      - "app=myapp"
      - "environment=dev"

volumes:
  my_data:

networks:
  app_network:
    driver: bridge
```

| Field | Meaning |
|---|---|
| `services:` | Top-level list — every container we want, each given a name |
| `image:` | Use a ready-made image directly |
| `build: .` | Build from a Dockerfile in this folder instead |
| `ports: "8080:80"` | Same `host:container` mapping as `-p` |
| `environment:` | Inject env vars, same idea as `docker run -e` |
| `depends_on:` | Controls start order — by itself, only waits for start, not readiness |
| `depends_on: <svc>: condition: service_healthy` | Waits for the other service's **healthcheck** to pass before starting — the reliable version |
| `volumes: - name:/path` | Attach a named volume, same idea as `-v` |
| `networks: - net_name` | Put this service on a custom network |
| `healthcheck:` | A real test Docker runs periodically to check actual readiness |
| `restart: always` | Auto-restart if this container stops/crashes |
| `labels:` | Key-value metadata for organizing/filtering |
| `volumes:` / `networks:` (top-level) | Declare every named volume / custom network used above — required |

**Common beginner mistake:** `volumes:` and `networks:` at the top level must be indented at the **same level as `services:`**, not nested inside a service — otherwise YAML thinks they're extra services.

---

## Compose Lifecycle Commands

| Command | What it does |
|---|---|
| `docker compose up` | Start every service (foreground, logs visible) |
| `docker compose up -d` | Start every service in the background |
| `docker compose up -d --build` | Rebuild changed images, then start — use after code changes |
| `docker compose ps` | Status of services belonging to *this* Compose project only |
| `docker compose logs` | Combined logs of all services |
| `docker compose logs <service>` | Logs for just one service — faster debugging |
| `docker compose stop` | Stop containers, keep them (not deleted) |
| `docker compose down` | Stop + remove containers and network — **named volumes survive** |
| `docker compose down -v` | Same, but **also deletes named volumes** — permanently wipes their data |
| `docker compose config` | Preview the final YAML with every `${VARIABLE}` filled in — verify `.env` is wired correctly before running anything |
| `docker compose config \| grep -A 4 "labels:"` | Check one specific section of the resolved config |

---

## Using `.env` Files with Compose

Same idea as `-e` in `docker run`, centralized in one file.

**`.env`** (plain text, next to `docker-compose.yml`):
```
MYSQL_ROOT_PASSWORD=rootpass
MYSQL_DATABASE=wordpress
```

**Reference with `${VARIABLE_NAME}`:**
```yaml
environment:
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
```

Compose reads `.env` automatically — no extra command needed. Keeps secrets out of the YAML file, so YAML can be safely committed to Git while `.env` is excluded via `.gitignore`. It's common for different services to reference the *same* `.env` values under *different* variable names their own code expects (e.g. app code wants `DB_PASSWORD`, Postgres wants `POSTGRES_PASSWORD` — both point at the same `.env` value).

---

## Scaling a Service

```bash
docker compose up -d --scale web=3
```
Runs 3 replicas of `web`. **Prerequisite:** remove any fixed `container_name:` first — a fixed name can't be reused by multiple replicas (naming conflict). Without it, Compose auto-generates unique names like `project-web-1`, `-2`, `-3`.

**A common wall:** a fixed host port (`ports: - "5000:5000"`) causes:
```
Bind for 0.0.0.0:5000 failed: port is already allocated
```
because all replicas try to claim the same host port, and a host port can only be bound once. Simple scaling alone doesn't solve this — real setups put replicas behind a **load balancer/reverse proxy**, which receives traffic on one public port and distributes it across replicas internally.

---

# 🔁 Part 10: Restart Policies & Troubleshooting

### `restart:` policy
```yaml
restart: always
```
Auto-restarts a container whenever it stops — crashed, killed, or after a host reboot. Other values: `on-failure` (only restarts on an error exit, not a clean stop), `unless-stopped`.

### `docker kill <name>`
Deliberately test crash behavior — force-stops instantly, no cleanup.

### A subtle volume-renaming gotcha
```yaml
volumes:
  mysql_data:
    name: my-new-volume-name
```
Changing `name:` does **not rename** the existing volume — Compose treats it as a brand-new, separate volume; the old one (with old data) still exists untouched under its old name. Always check `docker volume ls` after a rename before assuming data "moved."

---

# 🏷️ Part 11: Tags, Digests, and Non-Root Users on Alpine

### `v1` vs `latest`
`latest` is **just a tag name** like any other — not automatically the newest or safest version. For anything beyond quick testing, pin an exact version tag so your setup doesn't silently change when someone pushes a new `latest`.

### What is a digest?
```
sha256:df40f2b1...
```
A unique fingerprint of the exact image content. Unlike a tag (reassignable later), a digest always points to one specific, unchangeable set of bytes.

### Non-root user on Alpine-based images
Alpine uses different commands than Debian/Ubuntu-based images (`useradd`):
```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```
Verify: `docker exec <container> whoami` → should print `appuser`, not `root`.

### Combining `RUN` commands
```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
```
Chaining with `&&` inside one `RUN` creates one layer instead of two — a minor but standard best practice.

### Avoiding `latest` as a base image tag
```dockerfile
# Avoid: FROM node:latest
# Prefer:
FROM node:20-alpine
```
Explicit tags make builds predictable and repeatable.

---

# 🗄️ Bonus: MySQL Quick Commands (used inside containers)

```sql
CREATE DATABASE dbname;
USE dbname;
SHOW DATABASES;
CREATE TABLE tablename (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    role VARCHAR(50)
);
INSERT INTO tablename (name, role) VALUES ('Rohit', 'DevOps Engineer');
SELECT * FROM tablename;
EXIT;
```

Connecting to MySQL from inside a container:
```bash
mysql -u root -pROOT
```
⚠️ **Common mistake:** `-p ROOT` (with a space) breaks the command — MySQL thinks "ROOT" is a database name, not a password. Always write `-pROOT` (no space).

---

# 🔑 Ultimate One-Line Summary Table

| Command | Plain-English meaning |
|---|---|
| `docker run` | Create and start a new container from an image |
| `docker ps` / `docker ps -a` | Show running containers / show ALL containers |
| `docker exec -it <c> bash` | Go inside an already-running container |
| `docker attach <c>` | Connect to container's main process (exiting kills it!) |
| `docker stop` / `docker kill` | Politely stop / forcefully stop a container |
| `docker rm` / `docker rmi` | Delete a container / delete an image |
| `docker logs` | See what a container has printed to its console |
| `docker build -t name .` | Build a custom image from a Dockerfile |
| `docker tag old new` | Give an existing image an additional name (not a copy) |
| `FROM` / `RUN` / `COPY` / `CMD` / `ENTRYPOINT` | Base image / setup command / copy files / default (overridable) start command / fixed start command |
| `docker volume create` | Docker-managed storage that survives container deletion |
| `-v vol:/path` | Attach a named volume to a container |
| `-v /host/path:/path` | Bind-mount a real host folder into a container |
| `docker network create` | Custom network with name-based container discovery |
| `--network <name>` | Attach a container to a specific network |
| `docker system df` / `prune` commands | Check and free up Docker's disk usage |
| `-p host:container` | Open a "window" from host into a container's internal port |
| `docker compose up -d` | Start every service in a compose file, in the background |
| `docker compose down` / `down -v` | Stop + remove containers (volumes safe) / same + delete volumes too |
| `docker compose ps` / `logs <svc>` | Status of this project's services / logs for one service |
| `docker compose config` | Preview final YAML with `.env` values filled in |
| `docker compose up -d --scale web=3` | Run 3 replicas of a service |
| `restart: always` | Auto-restart a container whenever it stops |
| `free -m` / `docker stats --no-stream` | Check host RAM / per-container resource usage |
| Exit code `137` | Process force-killed, usually due to host running out of memory |
| `addgroup -S` / `adduser -S` | Create a non-root user on Alpine (vs. `useradd` on Debian/Ubuntu) |
| Tag vs Digest | Tag can be reassigned later; digest always points to one exact image |

---

# 💡 A Few Extra Things Worth Knowing

1. **Images are read-only, containers are not.** Docker adds a thin writable layer per container on top of the shared image — one image can create hundreds of independent containers without interfering with each other.

2. **Restarting ≠ Rebuilding.** `docker restart` just stops/starts the same container — it does NOT rebuild the image or reset volume-backed data.

3. **`depends_on` alone only controls order, not readiness.** Pair it with `healthcheck` + `condition: service_healthy` for a real guarantee that a dependency is actually ready to use.

4. **Docker Hub is just one registry among many.** Companies often run private registries (AWS ECR, Google Artifact Registry, self-hosted) for internal images.

5. **The `latest` tag is not magic** — pin exact versions for anything beyond quick testing.

6. **Detached mode (`-d`) doesn't mean "safer" or "faster"** — it just runs in the background instead of taking over your terminal.

7. **Container is running ≠ Application is ready**, and **Restarting a container ≠ Problem solved.** Always ask *why* something is failing (check `free -m`, `docker stats`, `docker logs`) rather than just restarting and hoping.
