# Sentinel Tools

Author: SHUVO PAUL

Two cross-platform Python desktop security tools with PyQt6 interfaces and command-line modes:

- **NetWatch Sentinel** monitors network traffic and flags suspicious patterns.
- **Password Sentinel** assesses password strength and prepares authorized password audits.

> **Authorized use only.** Monitor only networks you own or are permitted to monitor, and assess only passwords or systems you are authorized to test.

---

## 1. NetWatch Sentinel 2.0.2

**Network packet metadata monitor with heuristic anomaly detection.**

NetWatch captures packets from a chosen network interface with Scapy and extracts metadata only (IPs, ports, protocol, TCP flags, length, timestamp). It evaluates the metadata against rolling-window rules and stores packets and alerts in a local SQLite database. Raw packet payloads are never stored.

### Key features

- Live capture on Windows, Linux and macOS, with IPv4 and IPv6 support.
- Seven detection rules over a 10-second rolling window with a 30-second alert cooldown:

| Rule | Default threshold | Severity |
|---|---:|---|
| TCP_PORT_SCAN | 15 unique TCP destination ports | HIGH |
| UDP_PORT_SCAN | 12 unique UDP destination ports | HIGH |
| TCP_HORIZONTAL_SCAN | 20 unique destination hosts | HIGH |
| SYN_FLOOD | 100 initial SYN packets | CRITICAL |
| UDP_FLOOD | 150 UDP packets | HIGH |
| ICMP_FLOOD | 100 ICMP packets | HIGH |
| SOURCE_PACKET_SPIKE | 250 packets from one source | MEDIUM |

- Dark SOC-style GUI with six pages: Dashboard, Live Traffic, Alerts Center, Network Analytics, Reports and Detection Rules.
- Alert workflow: Open, Acknowledged, Resolved.
- CSV export of packets and alerts.
- Bounded capture queue with batched database writes.
- Thresholds are editable in `netwatch/config.py`.

### Technology

Python 3.10+, Scapy, PyQt6, Matplotlib, SQLite.

### Extract The ZIP

### Usage

```bash
python -m netwatch --list-interfaces
python -m netwatch --interface "INTERFACE_NAME"
python -m netwatch --gui
```

Windows needs Npcap. Linux needs libpcap and capture permission.

### Limitations

Detection is threshold-based and heuristic: alerts are investigation leads, not proof of compromise. There is no payload inspection, signature engine or machine learning, and it sees only the traffic exposed to the selected interface.

---

## 2. Password Sentinel 3.1

**Password-assessment and authorized audit-preparation suite.**

Password Sentinel scores password strength with the zxcvbn pattern-aware estimator, shows crack-time estimates under several attack scenarios, can check a password against known breaches, and can generate targeted candidate lists for authorized audits.

### Key features

- **Password Analyzer:** live strength score (0 to 4), estimated bits, four attack-scenario crack times, and warnings and suggestions. Optional personal-context terms are penalized.
- **Breach check (optional):** Have I Been Pwned Pwned Passwords using the k-anonymity range API. Only the first 5 characters of the SHA-1 hash are sent, never the password.
- **Wordlist Lab:** seed-based candidate generation with case variants, leetspeak, years, suffixes and prefixes, and pair combinations, with length limits and a candidate cap.
- **Batch Audit:** assess a local file of passwords, with masked display and CSV export.
- **Assessment History:** a local SQLite log of metadata and a truncated SHA-256 fingerprint. Plaintext passwords are not stored.
- **CLI:** `analyze`, `batch`, `wordlist` and `gui` commands.
- Launchers for Windows, Linux and macOS, plus PyInstaller build scripts and a GitHub Actions workflow.

### Technology

Python 3.10+, PyQt6, zxcvbn, requests, SQLite.

### Extract the zip

### Usage

```bash
python cli.py gui
python cli.py analyze -p "Example-Passphrase" --check-pwned
python cli.py batch passwords.txt --mask
python cli.py wordlist -i "ExampleName" -i "ExamplePet" -o candidates.txt --stats
```

### Limitations

Crack times are model-based estimates, not guarantees. The score reflects zxcvbn's online-attack calibration, so it can look more optimistic than the offline crack-time figure beside it.

---

## Test status (4 December 2026)

Both tools were run on Linux with Python 3.13. See the accompanying PDF, *Sentinel Tools Test Report*, for full results.

| | NetWatch Sentinel | Password Sentinel |
|---|---|---|
| Unit tests | 7 of 7 pass | None shipped |
| Scenario checks | 25 of 27 pass | 11 of 22 pass, 3 notes |
| Main open issues | Alert storms; unreported packet loss under bursts | GUI Batch Audit crash; failure on passwords over 72 characters |
