# 🌐 Networking Master Cheat Sheet (Beginner Friendly)

> Based on 90 Days of DevOps - Day 14 (Networking Fundamentals) and Day 15 (DNS, IP, Subnets, Ports).
> Every concept: what it is, why it matters in DevOps, and an example.

---

## 📑 Table of Contents

1. 📘 Why networking matters in DevOps
2. 📘 OSI model vs TCP/IP model
3. 📘 Where common protocols live
4. 📘 IP addresses (IPv4, public, private)
5. 📘 CIDR and subnetting
6. 📘 Ports
7. 📘 DNS and record types
8. 📘 Hands-on commands (identity, ping, path, ports, DNS, HTTP, connections, port probe)
9. 📘 Putting it together: what happens on `curl`
10. 🛠️ Troubleshooting section
11. 🧠 Key takeaways

---

## 📘 1. Why networking matters in DevOps

**What it is:** Networking is how computers find and talk to each other.

**Why it matters:** Almost every DevOps problem ("site is down", "app cannot reach DB", "pipeline cannot pull image") is at some point a network problem. If you can check the network step by step, you can find the broken piece quickly.

**Simple idea:** Think of sending a letter.

| Letter world | Network world |
|---|---|
| Person's name | Domain name (`google.com`) |
| Street address | IP address (`172.31.36.59`) |
| Apartment/door number | Port (`443`) |
| Postal rules | Protocols (TCP, HTTP) |
| Neighborhood/postcode | Subnet |

---

## 📘 2. OSI model vs TCP/IP model

**What it is:** Two "layer" models that describe how data travels from an app on one machine to an app on another. Each layer does one job and hands the data to the next layer.

**Why it matters:** Layers tell you *where to look* when something breaks. "DNS fails" is an application-layer problem; "cable unplugged" is physical.

### OSI model (7 layers)

| # | Layer | Job in simple words | Examples |
|---|---|---|---|
| 7 | Application | The thing the user/app talks to | HTTP, HTTPS, DNS, SSH |
| 6 | Presentation | Formats, encrypts, compresses data | TLS encryption |
| 5 | Session | Opens, keeps and closes conversations | Sessions |
| 4 | Transport | Delivers data to the right app (ports), reliably or fast | TCP, UDP |
| 3 | Network | Addressing and routing between networks | IP, ICMP |
| 2 | Data Link | Delivery inside one local network | MAC address, switch |
| 1 | Physical | Cables, Wi-Fi signals | Ethernet cable |

Memory trick (top to bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

### TCP/IP model (4 layers, what the real internet uses)

| TCP/IP layer | Matches OSI | Protocols |
|---|---|---|
| Application | 5, 6, 7 | HTTP, HTTPS, DNS, SSH |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP |
| Network Access (Link) | 1, 2 | Ethernet, Wi-Fi |

**TCP vs UDP (quick):**

| | TCP | UDP |
|---|---|---|
| Style | Careful, confirms delivery | Fast, no confirmation |
| Connection setup | Yes (handshake) | No |
| Used for | Web, SSH, databases | DNS queries, streaming, video calls |

---

## 📘 3. Where common protocols live

| Protocol | What it does | Layer (TCP/IP) |
|---|---|---|
| IP | Gives addresses, routes packets | Internet |
| ICMP | Error/diagnostic messages (used by `ping`) | Internet |
| TCP / UDP | Moves data between ports | Transport |
| HTTP / HTTPS | Web requests and responses | Application |
| DNS | Name to IP lookup | Application |
| SSH | Secure remote login | Application |

---

## 📘 4. IP addresses

**What it is:** An IPv4 address is a number that identifies a device on a network. It has four numbers (called octets), each from 0 to 255, separated by dots, for example `192.168.1.10`. Each octet is 8 bits, so the whole address is 32 bits.

**Why it matters:** Servers, containers, load balancers and databases all need addresses to be reached. You will constantly read and write them in configs, security groups and firewall rules.

### Public vs private

| | Public IP | Private IP |
|---|---|---|
| Reachable from internet | Yes | No (only inside its own network) |
| Who assigns | ISP / cloud provider | You / your network (DHCP) |
| Example | `13.48.x.x` | `172.31.36.59` |
| Typical use | Websites, load balancers | App servers, databases |

### Private ranges (memorize these three)

| Range | Block | Typical use |
|---|---|---|
| `10.0.0.0` - `10.255.255.255` | `10.0.0.0/8` | Big company/cloud networks |
| `172.16.0.0` - `172.31.255.255` | `172.16.0.0/12` | AWS default VPC, Docker (`172.17.x.x`) |
| `192.168.0.0` - `192.168.255.255` | `192.168.0.0/16` | Home/office routers |

Special: `127.0.0.1` / `localhost` means "this same machine" (loopback).

**IPv6 (short):** The newer, much larger address format, written in hex like `2404:6800:4009::200e`. Same idea, more addresses.

---

## 📘 5. CIDR and subnetting

**What it is:** CIDR notation writes a network as `address/number`. The number after the slash says how many of the 32 bits are the **network part**; the rest are the **host part** (the devices).

Example: `192.168.1.0/24`
- First 24 bits (`192.168.1`) = network
- Last 8 bits = hosts (the `.0` to `.255` part)

**Why subnetting matters:** Subnetting cuts one big network into smaller ones. Benefits: easier management, better security (put DB in a private subnet, web in a public one), less broadcast noise, and not wasting addresses. In AWS/Azure/GCP you design VPC and subnet CIDRs yourself.

### The formula

```
Total IPs    = 2 ^ (32 - prefix)
Usable hosts = Total IPs - 2     (network address + broadcast address are reserved)
```

### CIDR table

| CIDR | Subnet mask | Host bits | Total IPs | Usable hosts |
|---|---|---|---:|---:|
| /8 | 255.0.0.0 | 24 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 16 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /32 | 255.255.255.255 | 0 | 1 | 1 (single host) |

Example: `10.0.1.0/24` gives addresses `10.0.1.0` (network), `10.0.1.1` to `10.0.1.254` (usable), `10.0.1.255` (broadcast).

Note: cloud providers reserve a few more addresses per subnet (AWS reserves 5), so usable count is slightly lower there.

**Tip:** A smaller prefix number means a bigger network. `/16` is much larger than `/28`.

---

## 📘 6. Ports

**What it is:** An IP address finds the *machine*; a port finds the *service* on that machine. A port is a number from 0 to 65535. Written as `IP:port`, e.g. `172.31.36.59:22`.

**Why it matters:** One server runs many services at once (SSH, web, database). Ports keep them separate. Firewalls and security groups open or close specific ports, so knowing common ones saves a lot of time.

### Common ports

| Port | Service | Notes |
|---:|---|---|
| 22 | SSH | Secure remote login |
| 80 | HTTP | Plain web |
| 443 | HTTPS | Encrypted web |
| 53 | DNS | Name lookups (UDP mostly, TCP too) |
| 3306 | MySQL | Database |
| 6379 | Redis | Cache / key-value store |
| 27017 | MongoDB | Database |
| 5432 | PostgreSQL | Database (extra) |
| 8080 | Alt HTTP | Common for dev/app servers |

Port ranges: 0-1023 well-known, 1024-49151 registered, 49152-65535 temporary (client side).

**Listening vs established:** A service *listens* on a port waiting for clients. Once a client connects, the connection is *ESTABLISHED*.

---

## 📘 7. DNS (Domain Name System)

**What it is:** DNS is the internet's phone book. It turns names people remember (`google.com`) into IP addresses machines use.

**Why it matters:** If DNS breaks, everything looks "down" even though servers are fine. DNS is also how you point domains to load balancers and services.

### What happens when you open google.com

1. Browser/OS checks its local cache (and `/etc/hosts`).
2. If not found, it asks a **DNS resolver** (your ISP, or a cloud/public one).
3. The resolver asks root, then `.com`, then Google's authoritative name servers until it gets the answer.
4. The IP is returned (and cached for the TTL time).
5. Browser connects to that IP on port 443 (TCP), does the TLS handshake, sends the HTTP request, and shows the page.

### DNS record types

| Record | Meaning | Example |
|---|---|---|
| A | Name to IPv4 address | `google.com -> 142.250.x.x` |
| AAAA | Name to IPv6 address | `google.com -> 2404:6800:...` |
| CNAME | Alias: one name points to another name | `www.site.com -> site.com` |
| MX | Mail server for the domain | `mail.site.com` (with priority) |
| NS | Authoritative name servers of the domain | `ns1.site.com` |
| TXT | Free text (verification, SPF) - extra | `v=spf1 ...` |

**TTL (Time To Live):** How many seconds a DNS answer may be cached. Low TTL = changes spread fast; high TTL = fewer lookups.

---

## 📘 8. Hands-on commands

Target used in examples: `google.com` (outputs are shortened and will differ on your machine).

### 8.1 Network identity: who am I?

```bash
hostname -I
```
```
172.31.36.59 172.17.0.1
```

```bash
ip addr show
```
```
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 state UP
    inet 172.31.36.59/20 brd 172.31.47.255 scope global ens5
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 state DOWN
    inet 172.17.0.1/16 scope global docker0
```

How to read it:
- `ens5` is the main network card; `inet` is its IPv4 address and `/20` is the CIDR.
- `172.31.x.x` is a private address (AWS default VPC range).
- `docker0` is the bridge Docker creates for containers.
- `lo` (not shown) is loopback `127.0.0.1`.

### 8.2 Reachability: can I reach it?

```bash
ping -c 4 google.com
```
```
64 bytes from ...: icmp_seq=1 ttl=115 time=3.4 ms
...
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max = 3.1/3.6/4.0 ms
```

- `-c 4` = send 4 packets then stop (without it, ping runs forever; stop with Ctrl+C).
- Look at **packet loss** (0% good) and **time** (latency, lower is better).
- Note: some hosts block ICMP, so no reply does not always mean "down".

### 8.3 Path: which route do packets take?

```bash
tracepath google.com
```
```
 1?: [LOCALHOST]                 pmtu 9001
 1:  ip-172-31-32-1               0.9ms
 2:  no reply
 3:  52.93.x.x                    1.5ms
 ...
```

- Shows each router (hop) on the way. `no reply` hops are normal - many routers drop these probes.
- A big jump in time at one hop, or the path dying for good, points to where the problem is.
- `traceroute` does the same job (may need installing: `sudo apt install traceroute`).

### 8.4 Listening ports: what is running here?

```bash
ss -tulpn
```
```
Netid State  Local Address:Port  Process
udp   UNCONN 127.0.0.53%lo:53    users:(("systemd-resolve",...))
tcp   LISTEN 0.0.0.0:22          users:(("sshd",...))
```

Flags: `t` TCP, `u` UDP, `l` listening only, `p` show process, `n` numbers instead of names.
Meaning here: SSH listens on 22, the local DNS resolver on 53. `0.0.0.0` = on all interfaces; `127.0.0.1` = only local machine.
(`netstat -tulpn` is the older equivalent.)

### 8.5 DNS lookup

```bash
dig google.com
```
```
;; ANSWER SECTION:
google.com.    120   IN   A   142.250.195.78
;; Query time: 2 msec
;; SERVER: 127.0.0.53#53
```

Read the answer line: name, **TTL (120 seconds)**, class `IN`, record type **A**, and the **IP**.

Handy variants:

```bash
dig +short google.com          # only the IP
dig google.com MX              # mail records
dig @8.8.8.8 google.com        # ask a specific DNS server
nslookup google.com            # alternative tool
```

### 8.6 HTTP check

```bash
curl -I https://google.com
```
```
HTTP/2 301
location: https://www.google.com/
content-type: text/html; charset=UTF-8
```

`-I` fetches only headers. Status code families:

| Code | Meaning |
|---|---|
| 2xx | Success (200 OK) |
| 3xx | Redirect (301 moved, as above) |
| 4xx | Client error (404 not found, 403 forbidden) |
| 5xx | Server error (500, 502, 503) |

Useful: `curl -v URL` (verbose, shows DNS/TCP/TLS steps), `curl -s -o /dev/null -w "%{http_code}\n" URL` (just the code).

### 8.7 Connections snapshot

```bash
netstat -an | head
```
```
Proto Recv-Q Send-Q Local Address    Foreign Address   State
tcp        0      0 0.0.0.0:22       0.0.0.0:*         LISTEN
tcp        0     36 172.31.36.59:22  203.0.x.x:51234   ESTABLISHED
```

- `LISTEN` = service waiting; `ESTABLISHED` = live connection (here, your own SSH session).
- Modern alternative: `ss -an` or `ss -s` (summary counts).
- If `netstat` is missing: `sudo apt install net-tools`.

### 8.8 Port probe with netcat

```bash
nc -zv localhost 22
```
```
Connection to localhost (127.0.0.1) 22 port [tcp/ssh] succeeded!
```

`-z` scan only (send no data), `-v` verbose. Works for remote targets too: `nc -zv 10.0.1.50 3306`.
Alternative: `curl -I http://localhost:8080`.

---

## 📘 9. Putting it together: what happens on a request

Example: `curl http://myapp.com:8080`

| Step | What happens | Concept |
|---|---|---|
| 1 | `myapp.com` is turned into an IP | DNS (A record) |
| 2 | Client picks the route to that IP | IP / routing / subnets |
| 3 | TCP connection opened to port **8080** | Transport, ports |
| 4 | HTTP GET request is sent | Application layer |
| 5 | Server replies with status + body | HTTP response |

Layer view of `curl https://google.com`:

```
Application  : HTTP over TLS (HTTPS) + DNS lookup
Transport    : TCP, port 443
Internet     : IP addresses
Network Access: Ethernet / Wi-Fi frames
```

---

## 🛠️ 10. Troubleshooting section

### Golden rule: go from the bottom up

```
1. Is my own network up?        ip addr show
2. Can I reach the target IP?   ping <ip>
3. Does the name resolve?       dig <name>
4. Is the route OK?             tracepath <host>
5. Is the port open?            nc -zv <host> <port>
6. Does the app answer?         curl -I <url>
7. Is the service running?      ss -tulpn  /  systemctl status <svc>
```

### Quick symptom table

| Symptom | Likely cause | What to check |
|---|---|---|
| `ping 8.8.8.8` works but `ping google.com` fails | DNS problem | `dig google.com`, `/etc/resolv.conf`, resolver reachable |
| `Name or service not known` | DNS failure / typo | Spelling, DNS server, `dig @8.8.8.8` |
| `ping` times out | Host down, no route, or ICMP blocked | `tracepath`, security group/firewall |
| `Connection refused` | Nothing listening on that port | `ss -tulpn`, `systemctl status <service>` |
| `Connection timed out` | Firewall/security group dropping traffic, wrong IP | Security groups, NACLs, `iptables`/`ufw` |
| HTTP 502/503 | Reverse proxy cannot reach backend | Backend running? Port correct? |
| HTTP 500 | Bug/crash inside the app | App logs, web server logs, backend status |
| HTTP 403/404 | Permission or wrong path | Config, file/route, auth |
| Works locally, fails remotely | Service bound to `127.0.0.1` only or firewall | `ss -tulpn` (check bind address), firewall |

### Scenario: app cannot reach database `10.0.1.50:3306`

1. `ping 10.0.1.50` - is the host reachable (same VPC/subnet, route exists)?
2. `nc -zv 10.0.1.50 3306` - is the port open from the app server?
3. On the DB server: `ss -tulpn | grep 3306` - is MySQL listening, and not only on `127.0.0.1`?
4. `systemctl status mysql` - is the service running?
5. Check firewall / security group allows 3306 from the app's IP or subnet.
6. Check credentials and DB user host permissions (only after the network is proven OK).

### Scenario: DNS fails - which layer?

DNS is at the **Application** layer. Check: resolver config (`cat /etc/resolv.conf`), `dig @8.8.8.8 domain` to compare with another resolver, and whether UDP/TCP port 53 is allowed out.

### Fastest signal commands

- `ping` - fastest basic "is the network alive" test.
- `curl -I` - fastest "is the web app answering" test.
- `ss -tulpn` - fastest "is my service even listening" test.

---

## 🧠 11. Key takeaways

- 🔹 Layers (OSI/TCP-IP) tell you where to look: DNS and HTTP are application layer, TCP/UDP transport, IP internet.
- 🔹 IP finds the machine, port finds the service, DNS finds the IP from a name.
- 🔹 Private ranges: `10.x`, `172.16-31.x`, `192.168.x`.
- 🔹 `/N` = N network bits. Hosts = 2^(32-N) - 2.
- 🔹 Troubleshoot bottom up: interface, ping, DNS, route, port, HTTP, service/logs.
- 🔹 "Refused" means reached but nobody listening; "timeout" usually means blocked or unreachable.
