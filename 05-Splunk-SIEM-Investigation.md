# Splunk SIEM Security Monitoring Report

## Project Overview
This project involved practising basic Security Information and Event Management (SIEM) activities using Splunk Enterprise.

The objective was to learn how to search, review and analyse Windows Security events.

## Tools Used
- Splunk Enterprise
- Windows 11
- Windows Security Event Logs

## Practical Activities

During this exercise, I practised:

1. Accessing Splunk Search.
2. Reviewing internal Splunk events.
3. Checking available data sources and sourcetypes.
4. Searching Windows Security events.
5. Identifying successful logon events.

## Splunk Search Queries

**Review internal events:**
```spl
index=_internal | head 10
```

**Review event counts by sourcetype:**
```spl
index=_internal | stats count by sourcetype
```

**Search Windows Security events:**
```spl
index=* sourcetype="WinEventlog:Security"
```

**Search successful logons:**
```spl
index=* EventCode=4624
```

**Search failed logons:**
```spl
index=* sourcetype="WinEventlog:Security" EventCode=4625
```

## Findings

- Windows Security events were successfully ingested into Splunk.
- The search for Event ID 4624 returned successful logon events.
- The initial search for Event ID 4625 returned no results in the available data.

The absence of results does not prove that failed logons never occurred. It may mean that no matching events were collected during the period examined.

## SOC Analyst Skills Practised

- SIEM navigation and basic configuration.
- Log searching and filtering.
- Windows Security event monitoring.
- Identifying relevant security events.
- Basic security investigation and evidence review.

## Conclusion

This practical exercise strengthened my understanding of Splunk SIEM and how SOC analysts use centralised logs to monitor systems and investigate potential security incidents.

**Project Type:** Cybersecurity Practical Training

**Career Focus:** Entry-Level SOC Analyst
