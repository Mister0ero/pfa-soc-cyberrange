# Fake Administration integration notes

The fictional DRA-Souss administration is the synthetic business application used as the telemetry source.

Recovered notes describe:
- a Docker container named `dra-souss-web`;
- an image tag `dra-souss-portal:latest`;
- a database initialised with synthetic users;
- log files `audit.log`, `app.log`, `security.log`, and `auth.log`.

Synthetic user roles previously documented:
- `admin.dra` — ADMIN
- `manager.gen` — MANAGER
- `agent.rh` — HR
- `agent.fin` — FINANCE
- `technicien.it` — IT
- `observateur` — VIEWER

These names are included as recovered lab documentation. Verify that they still exist before relying on them. Do not add passwords or live database exports here.

## Integration contract

Document the actual container paths, log format, event schema, rotation behaviour, and Wazuh collection settings after checking the current implementation.
