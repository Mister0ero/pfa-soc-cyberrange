# Detection engineering

## Candidate detections

The following are design candidates, not verified detections:

| Detection use case | Signal to validate | Suggested analyst question |
|---|---|---|
| Repeated authentication failures | Multiple failed logins in a time window | Is this user behaviour expected? |
| Success after repeated failures | Failure sequence followed by success | Could an account be compromised? |
| Privileged account creation | Audit event for new privileged identity | Was the change authorised? |
| Unauthorised resource access | Access-denied or policy-violation event | Which resource and identity were involved? |
| Unusual document access volume | High count or unusual access pattern | Is there a legitimate business explanation? |
| Simulated data collection | Synthetic access events from a test sequence | Does the timeline indicate abnormal collection? |

## MITRE ATT&CK mapping

Map a use case to MITRE ATT&CK only after confirming the observed behaviour and the relevant technique. Record the technique ID, evidence, detection logic, and limitations. Do not infer a technique solely from a scenario label.

## Rule quality checklist

- [ ] Data source and schema documented.
- [ ] Rule condition is specific and testable.
- [ ] Severity is justified.
- [ ] Positive and negative test cases exist.
- [ ] False-positive behaviour is documented.
- [ ] Rule is version-controlled and reviewed.
