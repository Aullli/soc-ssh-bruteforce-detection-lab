# SSH Brute Force Detection Lab (Basic SOC Project)

## 📌 Overview
This project simulates a brute force attack on an SSH service and demonstrates how to detect it using system logs.

## 🧪 Lab Setup
- Attacker: Kali Linux
- Target: Ubuntu Server
- Service: SSH (Port 22)

## ⚔️ Attack Simulation
- Tool used: Nmap (ssh-brute script)
- Method: Dictionary-based brute force attack
- Multiple username/password attempts executed against SSH service

## 🔍 Log Analysis
Log file analyzed:
/var/log/auth.log


### Key Findings:
- Multiple failed login attempts detected
- Various invalid usernames used (admin, test, webadmin, etc.)
- High frequency of login attempts in short time
- Attack originated from IP: 192.168.1.11

## 📸 Evidence

### Brute Force Attack
![Brute Force](screenshots/01-nmap-bruteforce.png)

### Log Evidence
![Auth Log](screenshots/02-authlog-evidence.png)

## 🧠 Detection Insight
Indicators of brute force attack:
- Repeated authentication failures
- Multiple username enumeration attempts
- High-frequency login attempts from single IP

## 📂 Project Structure
soc-ssh-bruteforce-detection-lab/
├── screenshots/
├── logs/
└── analysis/


## 🚀 Conclusion
This lab demonstrates how brute force attacks can be identified through log monitoring and highlights the importance of analyzing authentication logs in SOC environments.
