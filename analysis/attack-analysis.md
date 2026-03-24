# Attack Analysis Report

## Attack Type
SSH Brute Force Attack

## Source
- IP Address: 192.168.1.11

## Target
- Ubuntu Server
- SSH Service (Port 22)

## Attack Pattern
- Multiple login attempts using common usernames
- Rapid authentication attempts within seconds
- Use of dictionary-based credentials

## Indicators of Compromise (IoC)
- Multiple "Failed password" entries
- Invalid user attempts (admin, test, web, etc.)
- Repeated login attempts from single IP

## Detection Method
- Log analysis using:
grep "Failed password" /var/log/auth.log


## Analyst Notes
The attack indicates automated brute force activity targeting SSH service.  
The attacker attempts multiple common usernames, suggesting no prior knowledge of valid accounts.

## Recommendation
- Implement fail2ban or rate limiting
- Disable root login via SSH
- Use strong password policies
