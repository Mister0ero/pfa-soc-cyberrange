# Wazuh integration

## Purpose

Wazuh is the central security monitoring and detection platform in this lab. The intended pipeline is:

1. Application writes structured events.
2. Wazuh Agent collects approved log files.
3. Wazuh Manager analyses events.
4. Decoders parse event fields where required.
5. Rules identify suspicious patterns.
6. Alerts are reviewed in the dashboard by the analyst.

## Application log inventory

Recovered notes identify these files inside the application container:

| File | Intended use |
|---|---|
| `auth.log` | Authentication events |
| `security.log` | Security-relevant application events |
| `audit.log` | User and administrative activity |
| `app.log` | Application lifecycle and operational events |

The exact schemas and collection configuration must be checked against the current application before use.

## Example event contract

A structured HTTP event may contain fields such as `event_type`, `method`, `path`, `status_code`, `client_ip`, `user_agent`, `severity`, and `timestamp`.

Example below is illustrative only; validate field names and values against a real, sanitised event before writing decoders:

```json
{
  "event_type": "HTTP_REQUEST",
  "method": "GET",
  "path": "/",
  "status_code": 302,
  "client_ip": "LAB_CLIENT_IP",
  "severity": "INFO",
  "timestamp": "2026-01-01T12:00:00Z"
}
```

## Validation requirements

- [ ] Confirm log format (JSON or plain text) for each file.
- [ ] Confirm rotation and file permissions.
- [ ] Configure Wazuh collection for the actual paths.
- [ ] Verify parsing in `archives` or equivalent event view where enabled.
- [ ] Add custom decoders only when built-in parsing is insufficient.
- [ ] Add custom rules only after confirming the event schema.
- [ ] Test rules with benign synthetic fixtures.
- [ ] Document rule IDs, severity, rationale, and test results.

Do not commit agent keys, passwords, private IP inventories, or unredacted event data.
