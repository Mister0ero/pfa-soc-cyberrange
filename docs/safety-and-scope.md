# Safety, privacy, and scope

This project is an educational cyber range. Its target is a fictional administration application with synthetic records.

## Permitted project activity

- Configuration and monitoring of systems owned or controlled by the project author.
- Benign test events and controlled simulations inside the isolated lab.
- Analysis of synthetic logs and test evidence.
- Documentation of defensive detections and response procedures.

## Prohibited repository content

Never commit:
- passwords, tokens, API keys, SSH keys, certificates, or Wazuh agent keys;
- real citizen, employee, student, or government data;
- unredacted logs, packet captures, database dumps, or browser exports;
- public IP addresses or other infrastructure details that should remain private;
- exploit output containing third-party information.

## Before every commit

1. Inspect staged files.
2. Search for secrets and personal data.
3. Replace private addresses and identifiers with placeholders.
4. Confirm screenshots do not expose credentials or unrelated browser tabs.
5. Keep raw evidence outside Git; commit only sanitised summaries.
