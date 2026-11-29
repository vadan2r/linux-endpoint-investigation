# Linux Endpoint Investigation — Project 3

**Report Version:** 0.2  
**Investigation Date:** November 28, 2026  
**Endpoint:** DebEI  
**Operating System:** Debian GNU/Linux 13.8  
**Kernel:** 6.12.118+deb13-amd64  
**Investigation Type:** Controlled Linux Endpoint Investigation

## 1. Objective and Scope

The objective of this project is to investigate Linux endpoint activity through process analysis, system inspection, authentication and session log examination, and evidence preservation.

The investigation comprises two controlled laboratory scenarios:

- Process execution analysis, including process ancestry, open files, and point-in-time network inspection.
- SSH authentication and session analysis, including successful and failed authentication attempts and correlation of available system records.

The project also evaluates the availability and limitations of endpoint logging and auditing mechanisms, as well as the integrity of preserved evidence.

All scenarios were intentionally generated in a controlled laboratory environment. No real security incident or endpoint compromise is asserted.

## 2. Environment and Baseline Assessment

The investigated endpoint, DebEI, runs Debian GNU/Linux 13.8 in a VirtualBox environment. It communicates with a Debian server named `deb` through an isolated internal lab network:

- `deb`: `192.168.50.10`
- `DebEI`: `192.168.50.20`

The internal network was used for the controlled SSH authentication scenario. The endpoint's NAT adapter was temporarily enabled to install and update the OpenSSH server package, then disabled again before the authentication tests.

Initial reconnaissance included:

- Process inventory and process-tree inspection.
- Identification of running system services.
- Verification of system journal availability and review of selected records.
- Identification of available investigation tools.
- Inspection of listening network sockets.

Persistent systemd journal storage was available. Traditional `/var/log/auth.log` and `/var/log/syslog` files were not present in the examined environment.

Linux Audit support was compiled into the kernel (`CONFIG_AUDIT=y`), but the `auditd` package and `auditctl` utility were not installed during the investigations.

Baseline process and service inventories were captured before the controlled process execution scenario in Investigation 1. Their SHA-256 hashes were subsequently verified successfully.

The OpenSSH server was installed on DebEI for Investigation 2. Its service logs and related system records were used as primary sources for the SSH authentication analysis.

## 3. Investigation 1 — Controlled Process Execution Simulation

### 3.1 Scenario

The script only printed its process ID and entered a 900-second sleep. It contained no instructions to initiate network communication, modify files, or execute privileged operations.

Execution was initiated through a shell chain:

`bash → sh → python3`

### 3.2 Process Analysis

The principal process was identified as:

- PID: 3040
- Parent PID: 3039
- Executable: `/usr/bin/python3.13`
- Script: `/tmp/p3_process_sim.py`
- User: `rdg`

The process tree established the following ancestry:

`bash (2358) → sh (3039) → python3 (3040)`

All three processes belonged to the same user (`rdg`) and were part of the observed process ancestry. No privilege escalation through `sudo` was involved.

### 3.3 Open Files and Network Inspection

The `lsof` examination identified the Python executable, loaded shared libraries, the current working directory, and standard input/output/error descriptors connected to the terminal.

No additional unexpected open files were identified in the captured output. This finding is limited to the process state at the time of collection.

A TCP socket inspection performed during execution returned no connections associated with PID 3040.

This observation is limited to the time of collection and does not establish the absence of all past or future network activity.

The lsof output also contained warnings about inaccessible FUSE filesystems (gvfs and portal), indicating that the overall inspection may have been incomplete. These warnings did not prevent the collection of the displayed entries for PID 3040.

### 3.4 Evidence Preservation and Integrity

The following evidence files were preserved:

- `process-3040.txt`
- `lsof-3040.txt`
- `simulation-end.txt`
- `p3_process_sim.py`

SHA-256 hashes were generated and stored in `evidence-hashes.txt`. All four files passed subsequent integrity verification.

The baseline files `processes-before.txt` and `services-before.txt` also passed their SHA-256 verification.

### 3.5 Findings and Limitations

The process execution chain was successfully reconstructed. The intermediate shell (`sh`) and execution of a script from `/tmp` are characteristics that could warrant additional examination in a real investigation.

A subsequent process check, performed at 15:38:47, returned no entry for PID 3040, indicating that the simulated process was no longer running. This observation is consistent with the script's 900-second sleep interval, although the process status output alone does not establish the exact termination mechanism.

However, in this laboratory scenario, both were expected consequences of the controlled execution procedure.

The absence of `auditd` limited the availability of detailed process execution audit records. The network and open-file inspections were point-in-time observations rather than continuous monitoring.

The TCP socket inspection was performed interactively, but its output was not preserved as a separate evidence file. Therefore, this observation is documented as an investigative note rather than a retained evidence artifact.

### 3.6 Evidence Reference

The following files were preserved during the investigation:

| Evidence File | Description |
|---|---|
| `investigation/baseline/processes-before.txt` | Process inventory captured before the simulation |
| `investigation/baseline/services-before.txt` | Running services captured before the simulation |
| `investigation/baseline/baseline-hashes.txt` | SHA-256 hashes of baseline files |
| `investigation/evidence/process-3040.txt` | Process details, timestamps, and process ancestry |
| `investigation/evidence/lsof-3040.txt` | Open files and file descriptors associated with PID 3040 |
| `investigation/evidence/p3_process_sim.py` | Script used in the controlled simulation |
| `investigation/evidence/simulation-end.txt` | Post-simulation process status check showing that PID 3040 was no longer running |
| `investigation/evidence/evidence-hashes.txt` | SHA-256 hashes of the preserved investigation evidence |

All baseline data files and preserved investigation evidence files passed subsequent SHA-256 integrity verification against their respective hash manifests.

## 4. Investigation 2 — SSH Authentication Analysis

### 4.1 Scenario and Scope

A controlled SSH authentication scenario was conducted between the Debian server (`deb`, 192.168.50.10) and the endpoint under investigation (`DebEI`, 192.168.50.20).

The scenario included:
- One successful SSH password authentication for user `rdg`.
- One intentionally failed password authentication for the same account.
- Review of SSH service logs, system journal records, session accounting data, and shell history.

These activities were deliberately generated for this laboratory exercise and do not represent an actual security incident.

### 4.2 Successful Authentication and Session

At 17:58:13 on November 28, 2026, the SSH service recorded:

- `Accepted password for rdg from 192.168.50.10 port 34020 ssh2`
- `pam_unix(sshd:session): session opened for user rdg(uid=1000)`

The records confirm successful authentication and the opening of a session for user `rdg`, originating from the internal lab server.

The `last` command also recorded an SSH login for `rdg` from `192.168.50.10`, associated with `pts/1`, between approximately 17:58 and 18:00.

At 18:00:30, the journal recorded the client disconnect, PAM session closure, systemd session scope deactivation, and logind session removal. These records correlate with the termination of the SSH session.

The message `syslogin_perform_logout: logout() returned an error` was also observed during session termination. By itself, this message does not establish authentication failure, compromise, or malicious activity.

### 4.3 Failed Authentication Attempt

An intentionally incorrect SSH password was submitted for user `rdg` from the internal lab server (`192.168.50.10`).

Between 18:06:39 and 18:06:41 on November 28, 2026, the endpoint recorded the following events:

- `unix_chkpwd` reported that the password check failed for user `rdg`.
- PAM recorded an authentication failure for the SSH connection.
- OpenSSH explicitly logged `Failed password for rdg from 192.168.50.10 port 42130 ssh2`.

At 18:07:17, the connection was closed while still in the pre-authentication stage. This is consistent with the client-side interruption performed during the controlled test.

No successful authentication or PAM session opening was recorded for this connection.

These records confirm a failed password authentication attempt. They do not establish unauthorized access or account compromise.

### 4.4 Session Activity and Command Attribution

Additional journal queries were performed for the successful SSH session's time window.

No entries from the `sudo` identifier were found between 17:58 and 18:01. This does not rule out commands executed without elevated privileges.

The user's `.bash_history` file was inspected. Its modification time was 18:13, after the SSH session had ended, and its entries did not contain per-command timestamps. Consequently, its contents could not be reliably attributed to the SSH session.

The system journal did not provide a complete record of interactive command execution. Furthermore, `auditd` and `auditctl` were not installed on the endpoint during this investigation.

Therefore, the commands, if any, executed during the successful SSH session could not be reliably reconstructed.

During the successful SSH session's time window, the system journal also recorded PackageKit transactions and GNOME Software activity under the local user context. Repeated GLib messages reporting invalid UTF-8 strings were observed during these transactions.

Although these events occurred shortly after the SSH session opened, the available records do not establish a causal relationship between them and commands executed through the SSH session. They were therefore documented as concurrent system activity rather than attributed to the remote session.

### 4.5 Session Accounting and Additional Observations

The `last` output corroborated the successful SSH session, recording user `rdg` from `192.168.50.10` on `pts/1`, between approximately 17:58 and 18:00. The failed authentication attempt did not appear in this session accounting output, which records login sessions rather than every authentication event.

The `lastb` utility was unavailable, and `/var/log/btmp` existed but was empty. Consequently, no additional failed-login accounting records were available from these sources.

### 4.6 Evidence Preservation and Integrity

The following evidence files were preserved:

- `ssh-session-01.txt` — SSH service records covering the successful session.
- `ssh-failed-01.txt` — SSH service records covering the failed authentication attempt.
- `ssh-session-01-full-journal.txt` — Full system journal output for the successful session's time window.
- `ssh-evidence-hashes.txt` — SHA-256 integrity manifest for the three evidence files.

The evidence files were transferred from DebEI to the Ubuntu host through the `deb` server. SHA-256 verification succeeded on DebEI, the intermediate `deb` server, and the final Ubuntu host destination.

### 4.7 Findings and Limitations

The investigation established the following:

- One successful SSH password authentication and corresponding session opening for user `rdg`.
- Corroborating session accounting and journal records for the successful connection.
- One intentionally generated failed password authentication attempt.
- No successful session opening associated with the failed attempt.
- Insufficient evidence to reconstruct commands executed during the successful session.
- Concurrent PackageKit and GNOME Software activity that could not be reliably attributed to the SSH session.

The investigation was limited by the absence of `auditd` and `auditctl`, the lack of per-command timestamps in `.bash_history`, and the absence of a populated `/var/log/btmp`.

The observed failed authentication event does not constitute evidence of a compromise. Both authentication scenarios were intentionally generated as part of the controlled laboratory exercise.

### 4.8 Evidence Reference

All preserved SSH investigation evidence is located under:

`investigation/evidence/`

The SHA-256 manifest is:

`investigation/evidence/ssh-evidence-hashes.txt`

## 5. Preliminary Conclusion

Two controlled investigations were completed on the Debian endpoint.

The first investigation examined process execution, process ancestry, open files, and point-in-time network activity. The observed Python process was traced to the intentionally generated simulation, and its execution context was documented.

The second investigation examined SSH authentication and session activity. One successful authentication and one intentionally failed authentication attempt were identified and correlated with system journal and session accounting records.

The collected evidence is consistent with the controlled activities performed during this laboratory exercise. No evidence of malicious behavior was identified within the scope of the investigations.

However, limitations in command execution auditing and authentication accounting prevented a complete reconstruction of all endpoint activity. In particular, the commands potentially executed during the successful SSH session could not be reliably established.

This conclusion applies only to the scenarios investigated and the evidence collected. It should not be interpreted as a general declaration that the endpoint is free of compromise.

## 6. Further Investigation

Potential improvements and follow-up activities include:

- Installing and configuring Linux Audit (`auditd`) to capture process execution and other relevant security events.
- Defining and validating audit rules, then confirming that generated events can be collected, preserved, and interpreted reliably.
- Conducting an additional controlled endpoint activity scenario involving persistence mechanisms or service execution.
- Correlating process, authentication, system journal, filesystem, and network evidence to improve event reconstruction and timeline analysis.

These activities would expand the investigation's coverage, improve endpoint visibility, and address some of the evidence collection limitations identified in the current phase.