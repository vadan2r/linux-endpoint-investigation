# Linux Endpoint Investigation — Project 3

## Project Overview

This project documents a controlled Linux endpoint investigation conducted in a virtualized laboratory environment.

The objective was to investigate endpoint activity through process analysis, system inspection, SSH authentication log analysis, session correlation, and evidence preservation.

The investigation focused on two scenarios:

1. Controlled process execution and endpoint inspection.
2. SSH authentication and session activity analysis.

All activities were intentionally generated in an isolated laboratory environment. No real security incident or endpoint compromise is asserted.

## Lab Environment

| Component | Configuration |
|---|---|
| Endpoint | Debian GNU/Linux 13.8 |
| Kernel | 6.12.118+deb13-amd64 |
| Virtualization | Oracle VirtualBox |
| Investigation server | Debian |
| Internal network | 192.168.50.0/24 |
| Endpoint IP | 192.168.50.20 |
| Server IP | 192.168.50.10 |

The endpoint and server communicated through an isolated internal network.

## Investigations

### 1. Controlled Process Execution

A Python process was intentionally launched to simulate endpoint activity.

The investigation included:

- Process identification and ancestry analysis.
- Execution context and user identification.
- Executable and script path inspection.
- Open file descriptor inspection using `lsof`.
- Point-in-time network socket inspection.
- Evidence collection and SHA-256 integrity verification.

The process was traced to the controlled simulation. Its execution context and observed termination status were documented.

### 2. SSH Authentication Analysis

Controlled SSH authentication scenarios were performed between the laboratory server and the endpoint.

The investigation included:

- Successful password authentication.
- Intentionally failed password authentication.
- OpenSSH and PAM journal analysis.
- Session accounting review.
- Correlation of authentication and session records.
- Evaluation of command attribution limitations.

The endpoint recorded one successful authentication and one failed authentication attempt.

The available records did not allow reliable reconstruction of commands executed during the successful session.

## Key Findings

- Process ancestry and execution context were successfully documented.
- Open file inspection provided additional context about the simulated process.
- One successful SSH authentication and one failed password attempt were confirmed.
- System journal and session accounting records provided corroborating evidence.
- SHA-256 verification succeeded across the endpoint, intermediate server, and investigation host.

## Limitations

The investigation identified several visibility limitations:

- `auditd` and `auditctl` were not installed during the investigation.
- The shell history did not contain per-command timestamps.
- The system journal did not provide a complete record of interactive command execution.
- `/var/log/btmp` was empty, and `lastb` was unavailable.
- Network socket inspection represented a point-in-time observation.

These limitations prevented complete reconstruction of all endpoint activity.

## Repository Structure

```text
linux-endpoint-investigation/
├── investigation/
│   ├── baseline/
│   └── evidence/
├── .gitignore
├── README.md
└── endpoint-investigation-report.md
```

The `baseline/` directory contains initial system inventories.

The `evidence/` directory contains preserved investigation artifacts, scripts, journal records, and SHA-256 manifests.

The main report provides the detailed methodology, analysis, findings, and limitations.

## Evidence Integrity

SHA-256 manifests were used to verify the integrity of baseline and investigation evidence.

Verification was performed after evidence transfer between the endpoint, the intermediate Debian server, and the Ubuntu investigation host.

## Scope and Disclaimer

This project is a controlled educational cybersecurity exercise focused on Linux endpoint investigation and evidence handling.

The findings apply only to the simulated activities and collected evidence within this laboratory environment.