# Docker Commands — Complete Reference Table (Day 29–37)

A quick-reference table of every Docker command practiced, organized by category.

---

## 1. Installation & Service Management

| Command | Explanation |
|---|---|
| `sudo apt update` | Refreshes the list of available software versions before installing anything |
| `sudo apt install docker.io -y` | Installs Docker on Ubuntu; `-y` auto-confirms the installation |
| `docker --version` | Checks whether Docker is installed and shows the version |
| `docker compose version` | Checks whether Docker Compose is installed and shows its version |
| `sudo systemctl status docker` | Checks if the Docker background service (daemon) is currently running |
| `sudo systemctl enable docker` | Makes Docker start automatically every time the machine reboots |
| `sudo systemctl is-enabled docker` | Confirms whether auto-start on boot is enabled |

---

## 2. Running Containers

| Command | Explanation |
|---|---|
| `docker run <image>` | Creates and starts a new container from an image |
| `docker run -d <image>` | Runs the container in the background (detached mode) |
| `docker run -it <image> bash` | Runs interactively with a terminal attached, opening a shell inside |
| `docker run -d -it <image> bash` | Background mode + keeps `bash` alive (needs `-it` or it exits instantly with nothing to do) |
| `docker run --name <name> <image>` | Gives the container a custom, memorable name |
| `docker run -p <host_port>:<container_port> <image>` | Maps a host port to a container port, so it's reachable from outside |
| `docker run -e KEY=VALUE <image>` | Sets an environment variable inside the container |
| `docker run -v <volume>:<path> <image>` | Attaches a named volume to a container path |
| `docker run -v <host_path>:<container_path> <image>` | Bind-mounts a host folder into a container path |
| `docker run -v $(pwd):<container_path> <image>` | Bind-mounts the *current* host folder (using its full path automatically) |
| `docker run --network <name> <image>` | Attaches the container to a specific Docker network |
| `docker run <image> sleep infinity` | Runs a command that never finishes — useful to keep a test container alive |

---

## 3. Managing Running Containers

| Command | Explanation |
|---|---|
| `docker ps` | Lists all currently RUNNING containers |
| `docker ps -a` | Lists ALL containers — running, stopped, exited |
| `docker stop <container>` | Gracefully stops a running container (asks nicely, gives time to close) |
| `docker kill <container>` | Immediately force-stops a container (no cleanup time given) — like pulling the power plug |
| `docker restart <container>` | Stops and starts the same container again in one command |
| `docker pause <container>` | Freezes a running container (stops CPU usage, stays in memory) |
| `docker unpause <container>` | Resumes a paused container |
| `docker rm <container>` | Deletes a stopped container permanently |
| `docker rm -f <container>` | Force stops AND removes a container in one step |
| `docker create --name <name> <image>` | Creates a container without starting it |
| `docker start <container>` | Starts a container that already exists but isn't running |
| `docker container prune` | Deletes ALL stopped containers at once (asks for confirmation) |
| `docker stats --no-stream` | Shows a one-time snapshot of CPU/memory usage per running container |

---

## 4. Inspecting & Debugging Containers

| Command | Explanation |
|---|---|
| `docker logs <container>` | Shows everything the container has printed to its console |
| `docker logs -f <container>` | Follows logs live/in real-time as new output appears |
| `docker exec -it <container> bash` | Opens a NEW, separate shell inside an already-running container (safe — exiting doesn't stop the container) |
| `docker exec <container> <command>` | Runs a single command inside a running container without opening a full shell |
| `docker attach <container>` | Connects directly to the container's ORIGINAL main process — exiting this session stops the whole container (use `exec` instead for routine work) |
| `docker inspect <container_or_image>` | Shows a detailed JSON report — IPs, mounts, env vars, network settings, etc. |
| `docker cp <container>:<path> <host_path>` | Copies a file out of a container onto the host |

---

## 5. Images

| Command | Explanation |
|---|---|
| `docker pull <image>` | Manually downloads an image from Docker Hub |
| `docker images` | Lists all images currently stored locally, with sizes |
| `docker rmi <image>` | Deletes an image permanently (must remove containers using it first) |
| `docker rmi -f $(docker images -aq)` | Force-deletes every local image at once |
| `docker image history <image>` | Shows every layer used to build an image and its size |
| `docker build -t <name>:<tag> .` | Builds a custom image from a Dockerfile in the current folder |
| `docker tag <old-name> <new-name>` | Gives an existing image an additional name/tag — does NOT create a copy; both names point to the same image |
| `docker login` | Authenticates the CLI with Docker Hub, needed before pushing images |
| `docker push <username>/<repo>:<tag>` | Uploads a tagged image to Docker Hub |

---

## 6. Dockerfile Instructions

| Instruction | Explanation |
|---|---|
| `FROM <image>` | Chooses the base image to build on top of (always the first line) |
| `FROM <image> AS <stage-name>` | Starts a named build stage — used in multi-stage builds |
| `RUN <command>` | Executes a command during the image build process |
| `WORKDIR <path>` | Sets the default working folder for later instructions and the running container |
| `COPY <source> <destination>` | Copies files from the host into the image |
| `COPY --from=<stage> <source> <destination>` | Copies files from an earlier build stage (multi-stage builds only) |
| `EXPOSE <port>` | Documents which port the app expects to use (doesn't actually open it) |
| `USER <username>` | Switches to a non-root user for everything after this line |
| `CMD [...]` | Sets the default startup command; **fully replaced** if `docker run` is given extra arguments |
| `ENTRYPOINT [...]` | Sets a fixed startup command; extra arguments get **appended**, not replaced |
| `HEALTHCHECK --interval=5s CMD <command>` | Defines a test Docker runs periodically to check if the container is actually ready |

---

## 7. Volumes (Data Persistence)

| Command | Explanation |
|---|---|
| `docker volume create <name>` | Creates a named, Docker-managed volume for persistent storage |
| `docker volume ls` | Lists all volumes on the machine |
| `docker volume inspect <name>` | Shows volume details, including its real host location (`Mountpoint`) |
| `docker volume rm <name>` | Permanently deletes a volume and its data |
| `docker volume prune` | Removes all volumes not attached to any container |
| `-v <volume>:<container_path>` (used inside `docker run`) | Attaches a named volume to a folder inside the container |

---

## 8. Bind Mounts

| Command | Explanation |
|---|---|
| `-v <host_path>:<container_path>` (used inside `docker run`) | Links a real host folder directly into a container folder — edits on host reflect instantly inside the container |
| `-v $(pwd):<container_path>` | Same idea, but automatically uses the current directory's full path instead of typing it out |

---

## 9. Networking

| Command | Explanation |
|---|---|
| `docker network ls` | Lists all Docker networks (`bridge`, `host`, `none`, and custom ones) |
| `docker network create <name>` | Creates a custom bridge network with built-in DNS (name-based container discovery) |
| `docker network inspect <name>` | Shows subnet, gateway, and containers connected to a network |
| `docker network connect <net> <container>` | Attaches an already-running container to an additional network |
| `docker network disconnect <net> <container>` | Removes a container from a network |
| `docker network rm <name>` | Deletes a custom network |
| `--network <name>` (used inside `docker run`) | Attaches a container to a specific network at startup |
| `ping -c 3 <target>` | Tests connectivity to another container by name (custom network only) or IP |

---

## 10. Docker Compose

| Command | Explanation |
|---|---|
| `docker compose up` | Starts every service in `docker-compose.yml` (foreground, logs visible) |
| `docker compose up -d` | Starts every service in the background |
| `docker compose up -d --build` | Rebuilds any changed images, then starts — use after editing code |
| `docker compose up -d --scale <service>=3` | Runs 3 replicas of a service (requires removing any fixed `container_name` and fixed host port first) |
| `docker compose ps` | Shows status of services belonging to this specific Compose project |
| `docker compose logs` | Shows combined logs of every service |
| `docker compose logs <service>` | Shows logs for just one specific service |
| `docker compose stop` | Stops containers but keeps them (not deleted) |
| `docker compose down` | Stops and removes containers + network — named volumes are left untouched |
| `docker compose down -v` | Same as above, but **also deletes named volumes** — permanently wipes their data |
| `docker compose config` | Shows the final YAML with every `${VARIABLE}` filled in from `.env` — used to verify before running |
| `docker compose config \| grep -A 4 "labels:"` | Checks one specific section of the resolved config |

### Key Compose YAML fields

| Field | Explanation |
|---|---|
| `services:` | Top-level list of every container to run |
| `image:` / `build: .` | Use a ready-made image / build from a local Dockerfile instead |
| `ports: - "8080:80"` | Host:container port mapping, same as `-p` |
| `environment:` | Injects env vars; can reference `.env` values via `${VARIABLE}` |
| `depends_on:` | Controls start order only — does NOT wait for readiness by itself |
| `depends_on: <svc>: condition: service_healthy` | Waits for the other service's healthcheck to actually pass first — the reliable version |
| `healthcheck:` | Defines a real readiness test Docker runs periodically |
| `restart: always` | Auto-restarts this container whenever it stops or crashes |
| `volumes: - name:/path` | Attaches a named volume, same idea as `-v` |
| `networks: - net_name` | Puts this service on a custom network |
| `labels: - "key=value"` | Attaches metadata for organizing/filtering resources |
| `volumes:` / `networks:` (top-level, outside `services:`) | Declares named volumes / custom networks used above — required |

---

## 11. Cleanup / Disk Space

| Command | Explanation |
|---|---|
| `docker system df` | Shows disk space used by images, containers, volumes, and build cache |
| `docker container prune` | Removes all stopped containers |
| `docker image prune -a` | Removes all images not currently used by any container |
| `docker volume prune` | Removes all volumes not attached to any container |
| `docker stop $(docker ps -q)` | Stops every currently running container in one command |
| `df -h` | (Linux command, not Docker) Shows host machine's disk space usage |
| `free -m` / `free -h` | (Linux command, not Docker) Shows host machine's memory (RAM) usage — useful for diagnosing exit code `137` |

---

## 12. MySQL Commands (used inside containers)

| Command | Explanation |
|---|---|
| `mysql -u root -pROOT` | Logs into MySQL as root, with the password attached directly (no space after `-p`) |
| `CREATE DATABASE dbname;` | Creates a new database |
| `USE dbname;` | Switches into a specific database |
| `SHOW DATABASES;` | Lists every database that exists |
| `CREATE TABLE tablename (...);` | Creates a table with defined columns |
| `INSERT INTO tablename VALUES (...);` | Adds a row of data to a table |
| `SELECT * FROM tablename;` | Shows all rows in a table |
| `EXIT;` | Leaves the MySQL shell |

---

## 13. Non-Root Users in Dockerfiles

| Command / Instruction | Explanation |
|---|---|
| `RUN useradd --create-home --shell /bin/bash appuser` | Creates a non-root user (Debian/Ubuntu-based images) |
| `RUN addgroup -S appgroup && adduser -S appuser -G appgroup` | Creates a non-root user + group (Alpine-based images — different command set) |
| `RUN chown -R appuser:appuser /app` | Gives the new user ownership of the app folder (needed before switching users) |
| `USER appuser` | Switches to that non-root user for the rest of the Dockerfile and at runtime |
| `docker exec <container> whoami` | Verifies which user the container is actually running as |

---

## Quick Workflow Reference (typical Docker flow)

```
docker pull <image>                        → get the image
docker run -d --name <n> <image>           → start a container
docker ps                                  → confirm it's running
docker exec -it <n> bash                   → go inside to check/configure
docker logs <n>                            → check what happened
docker stop <n> && docker rm <n>           → clean up when done
```

## Quick Volume + Network Combo (production-style setup)

```
docker network create <net-name>
docker volume create <vol-name>
docker run -d --name db --network <net-name> -v <vol-name>:/var/lib/mysql mysql
docker run -d --name app --network <net-name> <app-image>
docker exec app ping -c 3 db              → confirm app can reach db by name
```

## Quick Docker Hub Shipping Flow

```
docker build -t <local-name> .                         → build the image
docker tag <local-name> <username>/<repo>:<tag>         → add a Docker Hub–style name
docker login                                            → authenticate
docker push <username>/<repo>:<tag>                     → upload
docker rmi -f $(docker images -aq)                      → wipe local images (optional, for testing)
docker pull <username>/<repo>:<tag>                     → pull fresh, verify it works standalone
```

## Quick Compose Flow (multi-container app)

```
nano docker-compose.yml                    → define services, volumes, networks
nano .env                                  → put real secret values here (never commit this)
docker compose up -d --build               → build + start everything in the background
docker compose ps                          → confirm every service is Up (and healthy, if using healthchecks)
docker compose logs <service>              → debug a specific service if something's wrong
docker compose down                        → stop everything (data in volumes is kept)
docker compose down -v                     → stop everything AND wipe volume data
```

## Quick Troubleshooting Flow (container keeps restarting / exit code 137)

```
docker ps -a                               → check exit code and status
free -m                                    → check host RAM (low/no available memory = suspect)
docker stats --no-stream                   → see which container is using the most memory
docker stop <unnecessary-container>        → free up memory
docker compose ps                          → confirm the problem service becomes healthy
```
