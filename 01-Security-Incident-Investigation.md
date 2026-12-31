# Security Incident Investigation Report

**Role:** SOC Analyst Trainee  
**Project:** Simulated Security Incident Investigation  
**Tools studied:** Windows Event Viewer, Linux and Splunk

## 1. Incident Overview

This simulated investigation examines multiple failed login attempts followed by a successful administrator login.

Additional suspicious activities include a newly created user account, administrator group membership changes, an unusual process and suspicious outbound network communication.

These events may indicate unauthorised access and possible privilege escalation.

## 2. Evidence Identified

- Multiple failed login attempts.
- Successful administrator login following failed attempts.
- Creation of a new user account.
- Addition of the new account to the Administrators group.
- Suspicious outbound network connection.
- Unusual running process.

## 3. Potential Security Risks

- Brute-force password attempts.
- Unauthorised account access.
- Privilege escalation.
- Persistence through a newly created account.
- Possible data exfiltration or system disruption.

## 4. Investigation Procedures

1. Review authentication and security logs.
2. Identify source and destination IP addresses.
3. Identify the device and account involved.
4. Verify whether the new account was authorised.
5. Review administrator group membership changes.
6. Investigate the unusual process and network connection.
7. Preserve relevant evidence.

## 5. Recommended Response

- Preserve relevant evidence.
- Investigate account and login activity.
- Escalate findings to the SOC team leader.
- Contain confirmed threats according to organisational procedures.
- Remove unauthorised access after appropriate investigation.
- Document findings and recovery actions.

## 6. Conclusion

The simulated incident demonstrates how multiple suspicious activities can be correlated to identify a potential security compromise.

A SOC analyst must investigate available evidence carefully before confirming an attack.

**Status:** Simulated practical training project.
