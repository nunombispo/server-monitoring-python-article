# Server Monitoring Without Prometheus

A lightweight Python + SSH server monitoring solution for small teams and indie hackers. No agents, no Prometheus, just one script and SSH.

If these scripts were useful to you, consider donating to support the Developer Service Blog: https://buy.stripe.com/bIYdTrggi5lZamkdQW

## Features

- ✅ Monitor multiple servers over SSH (no agents required)
- ✅ Real-time terminal dashboard with colors and status indicators
- ✅ Alerts to ntfy.sh (optional)
- ✅ Remote server updates with streaming output and ntfy notifications
- ✅ SSH key support: RSA and Ed25519, with optional passphrase (env var or interactive)
- ✅ Single Python script you can read and modify

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Your Servers

Edit `servers.yml` with your server details:

```yaml
servers:
  - name: prod-api
    host: 10.0.1.5
    user: deploy
    services:
      - nginx
      - docker
```

### 3. Run the Monitor

```bash
python monitor.py
```

You'll see a terminal dashboard with your server metrics:

```
🖥️  Server Monitoring Dashboard
┌───────────┬────────┬───────────┬──────────┬────────┬──────────────┐
│ Server    │ Status │ CPU Load  │ Memory   │ Disk   │ Services     │
├───────────┼────────┼───────────┼──────────┼────────┼──────────────┤
│ prod-api  │ 🟢 Up  │ ✅ 0.5    │ ✅ 62.0% │ ✅ 45% │ ✅ nginx     │
│           │        │           │          │        │ ✅ docker    │
└───────────┴────────┴───────────┴──────────┴────────┴──────────────┘
```

## Usage

### Check Server Status

```bash
python monitor.py
```

### Update All Servers

```bash
python monitor.py --update
```

Runs `apt-get update && apt-get upgrade -y` on all servers. Output is **streamed** so you see progress (updates can take 5–15 minutes). Uses `DEBIAN_FRONTEND=noninteractive` so apt never waits for prompts. Results are reported in the terminal and, if configured, via ntfy.

## Configuration

### servers.yml

```yaml
servers:
  - name: prod-api # Server name
    host: 10.0.1.5 # IP or hostname
    user: deploy # SSH user
    key_file: ~/.ssh/id_rsa # Optional: SSH key path
    # key_passphrase: "secret" # Optional; prefer SSH_KEY_PASSPHRASE env var
    services: # Services to monitor
      - nginx
      - docker

thresholds:
  cpu_load_factor: 2.0 # Alert if load > cores × 2
  memory_percent: 85 # Alert if memory > 85%
  disk_percent: 80 # Alert if disk > 80%

alerts:
  ntfy_topic: "myapp-monitoring" # Optional: ntfy.sh topic
```

### SSH key passphrase

If your private key has a passphrase you can:

1. **Environment variable** (recommended for cron/automation):

   ```bash
   export SSH_KEY_PASSPHRASE="your_passphrase"
   python monitor.py
   ```

2. **In config** — add `key_passphrase` to a server entry (avoid committing secrets).

3. **Interactive** — if neither is set, the script will prompt for the passphrase when needed.

### Alerts

Optional; configure in `servers.yml` under `alerts`:

- **ntfy.sh** — No account required, push to mobile; set `ntfy_topic`
- **Console** — Alerts are always printed in the terminal when thresholds are breached

## Prerequisites

- Python 3.8+
- SSH key authentication to your servers (RSA or Ed25519; passphrase supported)
- Servers: Linux with systemd (for service checks), apt (for `--update`)

## How It Works

1. **Connects via SSH** — Paramiko with RSA or Ed25519 keys (passphrase from env, config, or prompt)
2. **Runs standard commands** — `uptime`, `free`, `df`, `systemctl is-active`
3. **Parses output** — Simple string parsing, no agents on the servers
4. **Displays dashboard** — Rich tables with status icons (✅ ⚠️ ❌)
5. **Sends alerts** — Optional webhooks (ntfy) when thresholds are breached
6. **Updates** — Optional `--update` runs apt with streaming output so long runs don’t look stuck

No agents to install. No exporters to maintain. Just SSH and Python.

## Extending

Some ideas for extending the monitor:

- Add parallel SSH execution with `concurrent.futures`
- Store metrics in SQLite for historical data
- Add HTTP endpoint health checks
- Build a simple web dashboard with Flask/FastAPI
- Package as a CLI tool with typer

## Why Not Prometheus?

Prometheus is great at scale, but for 1-20 servers it's often overkill:

- Heavy infrastructure (Prometheus server, Grafana, exporters)
- Maintenance burden (upgrades, config drift)
- Learning curve (PromQL, recording rules)

This script gives you 80% of what you need with 20% of the complexity.

## License

MIT

## Contributing

Pull requests welcome! Keep it simple and boring.

Happy Monitoring!
