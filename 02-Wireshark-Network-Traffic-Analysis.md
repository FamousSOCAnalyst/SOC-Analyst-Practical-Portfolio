# Wireshark Network Traffic Analysis Report

**Role:** SOC Analyst Trainee  
**Project:** Network Traffic Investigation  
**Tool:** Wireshark

## 1. Objective

To develop practical skills in monitoring and analysing network traffic to identify potentially suspicious communication.

## 2. Practical Skills Demonstrated

- Identifying source and destination IP addresses.
- Analysing TCP traffic.
- Identifying DNS requests.
- Recognising HTTPS communication on port 443.
- Understanding SSH communication on port 22.
- Applying Wireshark display filters.

## 3. Wireshark Filters Practised

```text
dns
tcp
tcp.port == 443
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

## 4. Security Investigation

During practical exercises, I learned that repeated outbound connections to unfamiliar external IP addresses may indicate suspicious communication.

I also learned to investigate connection timing, source and destination addresses, ports and associated processes.

## 5. Security Findings

Network anomalies do not automatically confirm malicious activity. Additional evidence and investigation are necessary before classifying an event as a security incident.

## 6. Conclusion

This exercise developed my foundational network monitoring and traffic analysis skills using Wireshark.

**Status:** Practical training completed.
