# 🛡️ LOGHUNTER — SOC Log Analysis Training Simulator

> **Free, browser-based training game for aspiring SOC Analysts.**  
> Practice reading raw logs, identifying attacks, and making triage decisions — just like a real Security Operations Center job.

🔗 **[▶ Play Live →](https://mr-ash0x.github.io/loghunter/)**
 
---

## 🎮 Game Modes

| Mode | What You Learn |
|---|---|
| 🎯 **Attack Identifier** | Read raw logs → classify the attack type |
| 🔍 **Spot the Threat** | Find ALL malicious lines in mixed log output |
| ⏱️ **Timeline Builder** | Drag & drop events into correct attack sequence |
| 🚨 **Rapid Triage** | 30-second timer — escalate or monitor? |
| 🧩 **Field Extractor** | Pinpoint the exact IOC field in a log entry |

## 📋 What's Covered

- SSH brute force & credential attacks
- SQL injection in web server logs
- Kerberoasting & Active Directory attacks
- Lateral movement via SMB (port 445)
- Malicious Office macros launching PowerShell
- AWS CloudTrail credential compromise
- DNS tunneling & data exfiltration
- Linux cron persistence backdoors
- WordPress reconnaissance scanning
- DCSync domain controller attacks

## 🏆 Scoring System

- ✅ Correct answer: **+100 pts**
- ⚡ Speed bonus (triage mode): **up to +60 pts**
- 🔥 Streak multiplier: **+10 pts per streak level**
- 💡 Hint penalty: **-50 pts**
- 🎖️ Achievements: Perfect Score, Hot Streak, Speed Demon, No Hints

## 📚 Log Types Included

- `Linux /var/log/auth.log` — SSH, sudo, user creation
- `Windows Security Event Log` — EventIDs 4624/4625/4688/4769/4662
- `Apache/Nginx access.log` — Web attacks, scanners
- `Firewall logs` — Port scans, lateral movement
- `DNS query logs` — DGA, tunneling, C2 beaconing
- `AWS CloudTrail JSON` — IAM abuse, cloud attacks
- `Sysmon EVTX` — Process creation, network connections

## 🛡️ MITRE ATT&CK Coverage

`T1110.001` `T1059.001` `T1566.001` `T1027` `T1558.003` `T1003.006`  
`T1021.002` `T1048.003` `T1078.004` `T1136.001` `T1053.003` `T1505.003`

---


**Built for SOC Analyst Aspirant.**  
No backend, no login, no data collected. Pure front-end HTML/CSS/JS.
