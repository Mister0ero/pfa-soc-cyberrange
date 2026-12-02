# SOC investigation playbook

## Initial triage

1. Confirm alert time, rule ID, severity, and affected asset.
2. Identify the user or service account involved.
3. Establish whether the event is isolated or part of a sequence.
4. Correlate authentication, application, and audit events.
5. Check whether the activity matches an approved test window.

## Investigation questions

- **Who?** Which synthetic account or process is involved?
- **What?** Which action or resource was accessed?
- **When?** What is the earliest relevant event and event sequence?
- **Where?** Which lab host or application endpoint generated the event?
- **How?** What evidence supports the suspected activity?

## Timeline template

| Timestamp (UTC) | Source | Event | Identity | Asset | Interpretation |
|---|---|---|---|---|---|
| YYYY-MM-DD HH:MM:SS | auth.log | Replace with observed event | synthetic-user | lab-host | Pending analysis |

## Response options

Within the lab, demonstrate proportionate actions such as disabling a synthetic account, revoking a test session, restoring a known-good configuration, and increasing monitoring. Record the action, operator, timestamp, and validation result.
