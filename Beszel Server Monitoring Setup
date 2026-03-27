# Beszel Server Monitoring Setup

## What is Beszel?

Beszel is a lightweight server monitoring tool. It has two parts:
- **Hub** — the dashboard UI where you see all metrics
- **Agent** — a small container that runs on each server you want to monitor and sends metrics to the hub

---

## Step 1 — Deploy the Hub

Deploy the Beszel Hub on your server using Docker Compose via Coolify or manually.

The hub runs on port `8090` by default. Access the UI at:
```
http://YOUR_SERVER_IP:8090
```

---

## Step 2 — Add a System (Connect a Server)

1. Open the Beszel UI
2. Click **+ Add System** in the top right
3. Fill in the form:

| Field | What to put |
|---|---|
| Name | A label for this server e.g. `oracle-coolify` |
| Host / IP | Your server's public IP address |
| Port | `45876` (default, leave as is) |
| Public Key | Auto-generated — do not change |
| Token | Auto-generated — do not change |

4. Click **Copy docker compose** — this gives you a `docker-compose.yml` with the token and public key already included

---

## Step 3 — Deploy the Agent on Your Server

SSH into the server you want to monitor, then run:

```bash
mkdir ~/beszel-agent && cd ~/beszel-agent
nano docker-compose.yml
```

Paste the compose content you copied from Beszel. Save with `Ctrl+X` → `Y` → `Enter`.

Then start the agent:

```bash
docker compose up -d
```

---

## Step 4 — Open Port 45876

The hub connects to the agent on port `45876`. You need to open this port in two places.

**A — Cloud firewall (e.g. Oracle Cloud VCN security list)**

Add an ingress rule:
- Protocol: TCP
- Port: 45876
- Source: `0.0.0.0/0` (or restrict to your hub's IP for better security)

**B — Server firewall (iptables)**

```bash
sudo iptables -I INPUT -p tcp --dport 45876 -j ACCEPT
```

---

## Step 5 — Confirm Connection

Go back to Beszel, click **Add system**.

If the agent is running and the port is open, the server will appear in your dashboard within seconds and start showing metrics.

---

## What Beszel Monitors

- CPU usage
- Memory usage
- Disk usage and I/O
- Network usage
- Per Docker container stats
- Load average
- Uptime

---

## Notes

- The agent uses less than 10MB RAM — safe for any server
- Each new server you want to monitor needs its own agent deployed
- The hub only needs to be deployed once
