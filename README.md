# PFA — SOC Cyber Range

[![Project](https://img.shields.io/badge/project-PFA-blue)](docs/project-overview.md)
[![Focus](https://img.shields.io/badge/focus-SOC%20%7C%20SIEM%20%7C%20Incident%20Response-informational)](docs/project-overview.md)
[![Status](https://img.shields.io/badge/status-in%20progress-orange)](docs/project-status.md)
[![Environment](https://img.shields.io/badge/lab-controlled%20environment-success)](docs/safety-and-scope.md)

A controlled, educational cyber-range project for studying security telemetry, SIEM-based detection, SOC investigation, and incident response through a fictional administration environment.

> **Important:** This repository documents a laboratory project. It does not contain real administrative data, production credentials, or instructions to target third-party systems. All attack-like activity must remain inside the isolated lab.

## Project at a glance

The lab models a fictional organisation, **DRA-Souss**, with a Docker-hosted fake administration application and synthetic data. Wazuh is intended to collect and analyse the application's security events. Kali Linux is used only as a controlled test workstation.

```text
Kali Linux (controlled tests)
           |
           v
Fake Administration (Docker)
  Web app | Database | Synthetic data
           |
     Application logs
           |
           v
      Wazuh Agent
           |
           v
      Wazuh Manager
           |
   Decoders / Detection rules
           |
           v
     Alerts / Dashboard
           |
           v
      SOC investigation
           |
           v
     Incident response
```

## Repository map

| Path | Purpose |
|---|---|
| `docs/` | Scope, architecture, setup notes, status, and methodology |
| `architecture/diagrams/` | Architecture diagrams and future network drawings |
| `fake-administration/` | Notes and integration contract for the synthetic application |
| `wazuh/` | Placeholders for validated agent, decoder, and rule configuration |
| `scenarios/` | Controlled incident scenarios and expected telemetry |
| `playbooks/` | Analyst triage and response procedures |
| `evidence/` | Safe, sanitised evidence index; no raw sensitive logs |
| `reports/` | Report outline and deliverables |

## Current implementation status

The recovered project notes report that the fake administration application, Docker container, database initialisation, synthetic users, and four log files have been created. Wazuh is described as operational in a constrained VM configuration. Detailed log validation, end-to-end integration, and detection validation remain work items.

See [Project status](docs/project-status.md). Status statements are based on recovered project notes and should be updated only after re-verification.

## Getting started

1. Read [Project overview](docs/project-overview.md).
2. Review [Architecture](docs/architecture.md).
3. Follow the [Lab setup and validation checklist](docs/lab-setup.md).
4. Check [Wazuh integration](docs/wazuh-integration.md).
5. Run only the safe, in-scope scenarios described in `scenarios/`.

## Safety and responsible use

- Use synthetic identities and synthetic documents only.
- Keep Kali testing limited to the lab network and assets you control.
- Do not include public-sector records, personal data, passwords, API keys, private keys, tokens, or unredacted logs.
- Do not expose the lab dashboard or vulnerable test application to the public internet.
- Treat simulated exfiltration as a local, harmless test event; never transmit real data.
- Review [Safety and scope](docs/safety-and-scope.md) before running tests.

## Academic use

This repository is a technical companion to the PFA report and demonstration. It is not a claim that every planned phase has been completed. Add screenshots, measurements, detection rules, and results only after reproducing and validating them.

## Author

**Ahmed Bakhaddour**  
Cybersecurity Engineering Student

Update this section with your preferred professional contact links before making the repository public.
