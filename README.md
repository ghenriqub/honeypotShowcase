# 🕸️ SSH Honeypot — Cowrie + Threat Analysis

> A low-interaction SSH honeypot deployed on a public VPS, capturing real-world
> attack attempts, with hardened infrastructure and a data-analysis pipeline.
> Showcase project built at **42 Porto's Cybersecurity Club**.

![Status](https://img.shields.io/badge/status-live-brightgreen)
![Cowrie](https://img.shields.io/badge/honeypot-Cowrie-blue)
![Infra](https://img.shields.io/badge/infra-DigitalOcean-0080FF)
![Analysis](https://img.shields.io/badge/analysis-Python-yellow)

---

## About

This project exposes an **SSH honeypot** to the open Internet to observe, log and
analyse the automated malicious traffic that constantly scans the IPv4 space looking
for open SSH ports. The goal is educational: to understand **who attacks, with which
tools and which credential dictionaries**, and to turn that raw data into a readable report.

A honeypot solves a concrete problem: a normal server's `auth.log` tells you there are
login attempts, but it won't let you observe what an attacker would do **after** getting in.
Cowrie emulates a fake shell, so it captures not only the credentials being tried but also
the commands run post-login, malware downloaded, and the SSH client fingerprints.

---

## Architecture

```
                    Internet (attackers)
                            │
                            ▼  port 22 (exposed as bait)
            ┌────────────────────────────────────┐
            │            Public VPS              │
            │                                    │
            │   iptables NAT: 22 ──► 2222        │  ◄── redirect, Cowrie never needs root
            │   UFW: allow 2222 (INPUT)          │
            │                                    │
            │   ┌──────────────────────────┐     │
            │   │  Cowrie (systemd, :2222) │     │  ◄── emulated shell, unprivileged
            │   └──────────────────────────┘     │
            │                                    │
            │   REAL sshd ──► port 42042         │  ◄── admin access, key-only
            └────────────────────────────────────┘
```

The separation is the key idea: **port 22 is bait only**, the admin SSH was moved to a high
port with key-only authentication, and Cowrie runs as an unprivileged service listening on 2222.
The NAT redirect ensures attackers "hit" port 22 (which is what bots look for) while being
served by the fake shell.

---

## Stack

| Layer             | Technology                                               |
|-------------------|----------------------------------------------------------|
| Infrastructure    | DigitalOcean VPS (Ubuntu)                                |
| Firewall          | UFW + iptables (NAT)                                     |
| Honeypot          | [Cowrie](https://github.com/cowrie/cowrie) (SSH/Telnet)  |
| Service           | systemd (`Restart=on-failure`)                           |
| Analysis          | Python (pandas + matplotlib)                             |
| Output            | Self-contained HTML report (base64-embedded images)      |

---

## Deployment

### 1. Harden admin access

Before exposing anything, your own access must be locked down — otherwise you risk leaving
a **real** SSH port open right next to the bait.

```bash
# Move the real sshd to a high port and disable password auth
# /etc/ssh/sshd_config
Port 42042
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin prohibit-password
```

> **Pitfall:** make sure your public key is installed and that you can log in over 42042
> **before** restarting `sshd`. Otherwise you lock yourself out of the VPS.

### 2. Install Cowrie

```bash
git clone https://github.com/cowrie/cowrie.git
cd cowrie
python -m venv cowrie-env
source cowrie-env/bin/activate
pip install -e .
```

> **Critical pitfall:** `pip install cowrie` installs a **divergent beta** with an LLM module
> and without the `honeyfs` data — meaning the fake shell is incomplete. The correct install is
> `pip install -e .` from the cloned repo, which ships the real emulated filesystem.

### 3. NAT redirect (port 22 → 2222)

```bash
# Redirect external traffic on port 22 to Cowrie on 2222
iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
```

> **Persistence pitfall:** NAT rules added at runtime are **wiped when UFW is reinstalled
> or reloaded**. To survive reboots and `ufw reload`, they must be embedded in
> `/etc/ufw/before.rules` (inside the `*nat` section), not just in the live `iptables` table.

### 4. Firewall (UFW)

```bash
ufw allow 42042/tcp
ufw allow 2222/tcp
ufw enable
```

> **Non-obvious pitfall:** with the INPUT chain policy set to `DROP`, UFW **silently discards**
> the redirected packets if the destination port (2222) isn't explicitly allowed. The NAT redirect
> happens in PREROUTING, but the packet still has to traverse INPUT — where it gets dropped with no
> log. The result: the honeypot appears unresponsive with zero clues as to why. `allow 2222` fixes it.

### 5. systemd service

```bash
# /etc/systemd/system/cowrie.service
[Service]
ExecStart=/opt/cowrie/bin/cowrie start
Restart=on-failure
# ... (unprivileged user, WorkingDirectory, etc.)
```

`Restart=on-failure` ensures the honeypot recovers from crashes without manual intervention,
which is essential for continuous data collection.

### 6. Weak credentials (to capture post-login behaviour)

```
# etc/userdb.txt — let certain logins "succeed"
# so you can observe what the attacker does AFTER getting in
root:x:!root
root:x:123456
...
```

The logic is deliberate: if you reject **every** login, you only collect credential dictionaries.
By letting common credentials through, you capture the most valuable phase — the commands run
inside the emulated shell.

---

## Data analysis

The Python pipeline reads Cowrie's JSON logs and produces:

- Attacker source IPs (with **geolocation** and ranking)
- Most-used credential dictionaries (user/password)
- SSH client fingerprints (Go bots, ZGrab, Paramiko, libssh)
- Temporal distribution of sessions
- A **self-contained** HTML report with charts embedded as base64 (`dashboard_honeypot.html`)

```bash
python analysis/pipeline.py --input var/log/cowrie/cowrie.json --output dashboard_honeypot.html
```

### GDPR / Privacy

Attacker IPs are **masked** in any public-facing visualisation. While an attack's source IP is a
technical datum, it remains potentially personal data under GDPR — so anonymisation is applied
before any output meant for presentation.

---

---

## Key learnings

| Problem                                           | Root cause                                                                 |
|---------------------------------------------------|----------------------------------------------------------------------------|
| Honeypot unresponsive, no logs                    | UFW dropped redirected packets — missing `allow 2222`                      |
| NAT rules vanished after `ufw reload`             | Not stored in `before.rules`, only in the live table                       |
| Incomplete Cowrie / fake shell missing files      | `pip install cowrie` (beta) instead of `pip install -e .` from the repo    |
| `publickey` with `Incorrect signature` in logs    | self-inflicted `scp` hitting port 22 without the `-P` flag (landed on bait)|

---

## Disclaimer

This project is strictly **educational / defensive**. A honeypot is a passive observation tool —
it doesn't attack or hack back. Exposing a honeypot to the Internet carries responsibility: isolate
it from the rest of your infrastructure, monitor it, and never use it as a pivot for any offensive activity.

---

<sub>Built by **ghenriqub** · 42 Porto · 2026</sub>
