# Home SOC Detection Lab: Wazuh SIEM, Sysmon, Ubuntu Linux, and Kali Linux

This is a hands-on Security Operations Center (SOC) home lab I built in **Oracle VirtualBox**. The goal of this project is to show how a security analyst monitors a Windows computer for suspicious activity, collects detailed system logs, simulates basic attacker reconnaissance, and investigates alerts inside a SIEM dashboard.

---

## 1. Lab Setup (3 Virtual Machines)

I set up three virtual machines on my laptop and connected them on the same local network using VirtualBox **Bridged Networking** so they could communicate with each other:

| Machine Name | Role in the Lab | Operating System | IP Address |
| :--- | :--- | :--- | :--- |
| **Wazuh** | SIEM Server (collects and displays security logs) | Wazuh Linux OVA (v4.14.5) | `192.168.31.144` |
| **Windows-Lab** | Target Workstation (the computer being monitored) | Windows 11 Enterprise Eval | `192.168.31.44` |
| **Kali Linux** | Attacker Machine (used to test network scanning) | Kali Linux 2026.3 | Local Bridged IP |

---

## 2. Installing the Agent & Turning On Sysmon Logs

By default, Windows does not log every single program or command someone runs. To fix that visibility gap, I did three things on **Windows-Lab**:

1. **Installed the Wazuh Agent** so `Windows-Lab` could send its security logs to the Wazuh SIEM server (`192.168.31.144`).
2. **Installed Microsoft Sysmon** (System Monitor) to record detailed process creation events—including the exact command line used whenever a program runs.
3. **Edited `ossec.conf`** on `Windows-Lab` to tell the Wazuh agent to read the `Microsoft-Windows-Sysmon/Operational` log channel and forward those events to Wazuh.

In the Wazuh **Status** dashboard, I verified that `Windows-Lab` (`Agent ID: 001`, IP `192.168.31.44`) was **Active** and connected:

![Wazuh Manager and Active Agent Status](images/01-wazuh-agent-status.png)

Next, I opened **Wazuh Discover** and searched for `sysmon` to confirm that logs were actually arriving from `Windows-Lab` in real time:

![Baseline Sysmon Telemetry in Wazuh Discover](images/02-sysmon-baseline-telemetry.png)

---

## 3. Simulating Attacker Activity

To test whether my monitoring setup could catch suspicious behavior, I ran two simple tests:

### Step A: Network Scan from Kali Linux
From my **Kali Linux** VM, I first ran `ping -c 3 192.168.31.44` to make sure Kali could reach `Windows-Lab`. Then I ran an **Nmap** port scan (`nmap -sV -Pn -p 135,139,445,3389 192.168.31.44`) to check if common Windows remote access and file-sharing ports were open. Windows Defender Firewall blocked the probes and reported all four ports as `filtered`:

![Kali Linux Nmap Reconnaissance Scan](images/03-kali-nmap-recon.png)

### Step B: Checking User & Admin Accounts on Windows-Lab
Attackers who get access to a computer often check which user accounts exist and who has Administrator rights (known in MITRE ATT&CK as **Account Discovery: Local Account — T1087.001**). To simulate this on **Windows-Lab**, I opened PowerShell and ran:

![Wazuh Account Discovery Detection](images/04-wazuh-account-discovery-detection.png)
```powershell
net user
net localgroup administrators
```

---

## 4. Multi-OS Hardening, Auth Monitoring, and Real-Time FIM (Wazuh v4.14.5)

Expanded the VirtualBox SOC lab from Windows-only monitoring to a multi-OS setup covering **Windows-Lab (`001`)** and **ubuntu-lab (`002`, Ubuntu 24.04.5 LTS)** in Wazuh `v4.14.5`.

### A. Windows Agent Overview & Sysmon Verification
Confirmed active Windows telemetry (`wazuhsvc`, `eventlog`, and `Sysmon64` running with live Event ID `11` file-creation logs) alongside the **CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0** baseline (**26%** score — 123 passed, 349 failed).

![Windows-Lab Wazuh Overview](images/windows-agent-overview.png)
![Windows Sysmon and Wazuh Services](images/windows-sysmon-services.png)

### B. Ubuntu 24.04 Agent, Vulnerabilities & CIS Benchmark
Onboarded `ubuntu-lab (002)` running **Ubuntu 24.04.5 LTS**. Initial scans flagged **47 Critical**, **427 High**, and **716 Medium** package vulnerabilities, plus a **47%** score on the **CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0** (112 passed, 125 failed).

![Ubuntu 24.04 Wazuh Overview](images/ubuntu-agent-overview.png)

### C. Linux Authentication & Threat Hunting Dashboard
Monitored `pam`, `sudo`, `sshd`, and `invalid_login` alert groups inside Threat Hunting (**290** total alerts, **2** authentication failures, **2** authentication successes).

![Ubuntu Authentication and Threat Hunting Dashboard](images/ubuntu-auth-threat-hunting.png)

### D. Real-Time File Integrity Monitoring (FIM) Investigation
Tested real-time `syscheck` monitoring on `/home/amit/fim-test/secret.txt` on `ubuntu-lab`, capturing the full file lifecycle:

| Timestamp | Action | Rule ID | Level | Description |
| :--- | :--- | :---: | :---: | :--- |
| `Dec 17, 2026 @ 18:47:49.460` | `added` | `554` | 5 | File added to the system. |
| `Dec 17, 2026 @ 18:48:40.790` | `modified` | `550` | 7 | Integrity checksum changed. |
| `Dec 17, 2026 @ 18:49:14.350` | `deleted` | `553` | 7 | File deleted. |

![Ubuntu File Integrity Monitoring Events](images/ubuntu-fim-events.png)

Inspecting **Rule `550`** in Wazuh Discover confirmed `realtime` detection, changed attributes (`size`, `mtime`, `md5`, `sha1`, `sha256`), file size growth (`18` → `38` bytes), the exact line diff (`> Unauthorized change`), and compliance/framework mappings (**MITRE ATT&CK `T1565.001`** — *Stored Data Manipulation* / *Impact*, **NIST 800-53 `SI.7`**, **PCI DSS `11.5`**).

![Wazuh Rule 550 Real-Time Diff and MITRE Mapping](images/ubuntu-fim-rule550-diff.png)

### E. Exported Reports & Raw Evidence
* [Ubuntu Threat Hunting & CIS Report (PDF)](reports/ubuntu-threat-hunting-cis-report.pdf)
* [Ubuntu FIM Events Export (CSV)](reports/ubuntu-fim-events.csv)
