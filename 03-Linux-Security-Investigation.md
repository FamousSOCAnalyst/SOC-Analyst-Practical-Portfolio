# Linux Security Investigation Report

**Role:** SOC Analyst Trainee  
**Project:** Linux Security Monitoring and Investigation  
**Environment:** Ubuntu Linux (WSL 2)

## 1. Objective

To develop practical skills in investigating Linux security activities, monitoring user accounts and identifying potentially suspicious system behaviour.

## 2. Linux Commands Practised

| Command | Purpose |
|---|---|
| `whoami` | Identifies the current user |
| `pwd` | Displays current directory |
| `cat /etc/passwd` | Displays local account information |
| `getent group sudo` | Checks sudo group membership |
| `who` | Displays logged-in users |
| `last` | Displays login history |
| `ps aux` | Lists running processes |
| `sudo ss -tulpn` | Displays network sockets and processes |
| `ip addr` | Displays network interfaces |

## 3. Authentication Log Investigation

The following commands were practised:

```bash
sudo grep "Failed password" /var/log/auth.log
sudo grep "Accepted password" /var/log/auth.log
sudo grep "useradd" /var/log/auth.log
```

These commands help investigate failed authentication, successful authentication and user account creation when the relevant log entries are available.

## 4. Security Areas Investigated

- Failed and successful login activity.
- User account creation.
- Privileged account membership.
- Running processes.
- Network connections.
- Potential persistence and privilege escalation.

## 5. SOC Analyst Findings

Repeated failed logins may indicate password-guessing activity.

Unexpected privileged account membership may indicate possible privilege escalation.

Unusual processes and network connections require further investigation before determining whether they are malicious.

## 6. Conclusion

This practical exercise developed my ability to use Linux commands and authentication logs to investigate user activity, privileges, processes and network connections.

**Status:** Practical training completed.
