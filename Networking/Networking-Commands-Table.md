# 🌐 Networking Commands Quick Reference

> Fast lookup tables. Format: Command | What it does | Example.
> For explanations, see `Networking-Master-Cheat-Sheet.md`.

---

## 📘 Identity and Interfaces

| Command | What it does | Example |
|---|---|---|
| `hostname -I` | Shows all IP addresses of this machine | `hostname -I` |
| `hostname` | Shows the machine name | `hostname` |
| `ip addr show` | Lists interfaces with IPs and CIDR | `ip addr show` |
| `ip -br addr` | Short, one-line-per-interface view | `ip -br addr` |
| `ip link show` | Shows interface state (UP/DOWN) and MAC | `ip link show` |
| `ip route show` | Shows routing table and default gateway | `ip route show` |
| `ifconfig` | Older interface tool (needs net-tools) | `ifconfig` |

## 📘 Reachability and Path

| Command | What it does | Example |
|---|---|---|
| `ping` | Tests reachability with ICMP; shows latency and loss | `ping -c 4 google.com` |
| `ping -c N` | Sends only N packets then stops | `ping -c 4 8.8.8.8` |
| `tracepath` | Shows hops to a host (no root needed) | `tracepath google.com` |
| `traceroute` | Shows hops to a host | `traceroute google.com` |
| `mtr` | Live combined ping + traceroute | `mtr google.com` |

## 📘 Ports and Connections

| Command | What it does | Example |
|---|---|---|
| `ss -tulpn` | Lists listening TCP/UDP ports with process | `ss -tulpn` |
| `ss -tulpn \| grep` | Finds who uses a given port | `ss -tulpn \| grep :80` |
| `ss -s` | Summary of connection counts | `ss -s` |
| `ss -an` | All sockets, numeric | `ss -an \| head` |
| `netstat -tulpn` | Older version of `ss -tulpn` | `netstat -tulpn` |
| `netstat -an` | All connections and their states | `netstat -an \| head` |
| `lsof -i :PORT` | Shows which process uses a port | `lsof -i :8080` |
| `nc -zv` | Probes if a port is open (no data sent) | `nc -zv localhost 22` |
| `nc -zv HOST PORT` | Probes a remote port | `nc -zv 10.0.1.50 3306` |
| `telnet HOST PORT` | Old-style port test | `telnet 10.0.1.50 3306` |

## 📘 DNS

| Command | What it does | Example |
|---|---|---|
| `dig` | Full DNS lookup (A record by default) | `dig google.com` |
| `dig +short` | Prints only the answer | `dig +short google.com` |
| `dig TYPE` | Queries a record type (A, AAAA, MX, NS, CNAME, TXT) | `dig google.com MX` |
| `dig @SERVER` | Asks a specific DNS server | `dig @8.8.8.8 google.com` |
| `nslookup` | Simple DNS lookup | `nslookup google.com` |
| `host` | Quick name to IP lookup | `host google.com` |
| `cat /etc/resolv.conf` | Shows which DNS servers the machine uses | `cat /etc/resolv.conf` |
| `cat /etc/hosts` | Shows local name overrides | `cat /etc/hosts` |

## 📘 HTTP / Web

| Command | What it does | Example |
|---|---|---|
| `curl -I` | Fetches only response headers (status code) | `curl -I https://google.com` |
| `curl URL` | Fetches the page body | `curl http://myapp.com:8080` |
| `curl -v` | Verbose: shows DNS, TCP, TLS, headers | `curl -v https://google.com` |
| `curl -s -o /dev/null -w` | Prints only the HTTP status code | `curl -s -o /dev/null -w "%{http_code}\n" https://google.com` |
| `curl -L` | Follows redirects | `curl -L http://google.com` |
| `curl --max-time` | Gives up after N seconds | `curl --max-time 5 http://myapp.com` |
| `wget` | Downloads a file | `wget https://example.com/file.zip` |

## 📘 Firewall and Services (extra, handy in troubleshooting)

| Command | What it does | Example |
|---|---|---|
| `systemctl status` | Checks if a service is running | `systemctl status sshd` |
| `sudo ufw status` | Shows firewall rules (Ubuntu) | `sudo ufw status` |
| `sudo iptables -L -n` | Lists iptables rules | `sudo iptables -L -n` |
| `journalctl -u` | Reads service logs | `journalctl -u nginx -n 50` |

## 📘 Ports Cheat Table

| Port | Service | Port | Service |
|---:|---|---:|---|
| 22 | SSH | 3306 | MySQL |
| 53 | DNS | 5432 | PostgreSQL |
| 80 | HTTP | 6379 | Redis |
| 443 | HTTPS | 27017 | MongoDB |
| 8080 | Alt HTTP / app servers | 25 | SMTP (mail) |

## 📘 CIDR Cheat Table

| CIDR | Subnet mask | Total IPs | Usable hosts |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /28 | 255.255.255.240 | 16 | 14 |
| /32 | 255.255.255.255 | 1 | 1 |

Formula: total = 2^(32 - prefix), usable = total - 2.

## 📘 Private IP Ranges and DNS Records

| Private range | CIDR |
|---|---|
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 |

| DNS record | Purpose |
|---|---|
| A | Name to IPv4 |
| AAAA | Name to IPv6 |
| CNAME | Alias to another name |
| MX | Mail server |
| NS | Authoritative name server |

## 📘 Troubleshooting Order

| Step | Question | Command |
|---|---|---|
| 1 | Is my interface up with an IP? | `ip addr show` |
| 2 | Can I reach the IP? | `ping -c 4 <ip>` |
| 3 | Does the name resolve? | `dig +short <name>` |
| 4 | Where does the path break? | `tracepath <host>` |
| 5 | Is the port open? | `nc -zv <host> <port>` |
| 6 | Does the web app answer? | `curl -I <url>` |
| 7 | Is the service listening/running? | `ss -tulpn`, `systemctl status <svc>` |
