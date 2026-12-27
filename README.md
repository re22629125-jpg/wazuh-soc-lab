# Wazuh SOC Home Lab

A home SOC lab for monitoring Windows endpoints with Wazuh, with custom detection rules and Suricata network detection.

📄 **[Full technical walkthrough (PDF)](Wazuh_soc-_Lab_Report_final.pdf)**

## Lab Components

- Wazuh 4.14.9 (manager on Ubuntu)
- Windows 10 and Windows 11 endpoints
- Sysmon 15.22
- Microsoft Defender and PowerShell logging
- File Integrity Monitoring (FIM)
- Suricata 8.0.3 with Hyper-V port mirroring
- Atomic Red Team and manual tests

## Detections

| Rule / SID | Detection | MITRE ATT&CK |
|---|---|---|
| 100100 | PowerShell encoded command | T1059.001, T1027 |
| 100110 | False-positive suppression (PSScriptPolicyTest) | - |
| 100123 | Shadow copy deletion / recovery disabling | T1490 |
| 100130 | PowerShell or curl download activity | T1105 |
| 100132 | CertUtil remote download | T1105 |
| 100140 | Office app launching scripting tools | T1204.002, T1059 |
| 100200 | Brute force | T1110 |
| 100201 | Successful logon after brute force | T1110, T1078 |
| 100202 | Password spraying | T1110.003 |
| 100610 | PowerShell AMSI bypass indicators | T1562.001 |
| 100611 | Offensive-tool keywords in script blocks | T1059.001, T1003.001 |
| 100710 | Sysmon service stopped (not tested) | T1562.001 |
| 100711 | Sysmon configuration changed (not tested) | T1562.001 |
| 91837, 92066 | Modified default Wazuh rules | T1059.001 |
| SID 1000006 | Internal TCP SYN scan (Suricata) | - |
| SID 9000001 | Long DNS queries (Suricata) | T1071.004 |

The report also covers outdated TLS detection using Emerging Threats signatures.

## Disclaimer

All tests were run in an isolated lab for educational purposes. The rules need tuning before production use.
