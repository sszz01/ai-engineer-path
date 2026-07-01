# Linux & Networking

> when your container can't reach the database, you need to debug it, not restart it 5 times

**XP: 150** | **Time: 2-3 days** | **Vibe: 🟢 chill**

## tl;dr

You deploy to Linux. Your containers run Linux. Your APIs talk over TCP/IP. Know enough to debug networking issues at the OS level. This is "learn once, never be confused again" knowledge.

## the move

### 1. TCP/IP & DNS (1.5 hrs)
How data moves between machines. DNS resolution, TCP handshake, ports, HTTP sitting on top of TCP. When your app can't connect to something, this is where you debug.

### 2. SSH & remote machines (45 min)
Key-based auth, tunneling, port forwarding. You'll use this literally every week.

### 3. containers at the OS level (1.5 hrs)
What Docker actually does underneath: namespaces, cgroups, overlay filesystems. Not "how to write a Dockerfile" — that's Phase 1. This is "why does my container behave differently from my laptop."

### 4. CLI tools that tell you what's happening (30 min)
`curl`, `ss`/`netstat`, `dig`, `traceroute`, `htop`, `lsof`. Memorize these like hotkeys.

## resources

1. **Julia Evans' zines** — "Bite Size Networking" and "Bite Size Linux." Dense, visual, perfect for ADHD brains. Worth the $12. (1 hr)
2. **"How DNS Works" comic by dnsimple** — 15 minute visual walkthrough. Start here. (15 min)
3. **Linux Upskill Challenge** (GitHub) — Terminal-based, 20 daily lessons. Do lessons 1-12 only. (3-4 hrs)

## build it (2 hrs) — [skip to here]

**Two-container debug challenge:**
- Docker Compose: Container A (Python HTTP server) + Container B (client)
- Custom networking between them
- From inside each container, use `curl`, `dig`, `ss` to debug connectivity
- Break the networking on purpose, then fix it using only CLI tools
- Add a volume mount and verify data persistence

**Bonus XP (+30):** SSH tunnel into a remote machine and forward a local port.

## you're cooked if you can't...

- [ ] Explain what happens at the network level when you hit a URL
- [ ] SSH with key auth and tunnel a port
- [ ] Use `curl` to debug an API (headers, auth, POST body)
- [ ] Explain what Docker does at the OS level (not "it's like a lightweight VM")
- [ ] Read a `docker-compose.yml` and understand the networking
