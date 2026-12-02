# Controlled incident scenario

## Scenario name

SSH / application authentication anomaly and synthetic data-access sequence.

## Purpose

Demonstrate how an analyst correlates authentication, application, and audit telemetry in a controlled environment.

## Planned sequence

1. Normal baseline activity.
2. A small number of deliberately generated failed authentication events.
3. A successful test login using a designated synthetic account.
4. A synthetic privilege or access-change event, if supported by the application.
5. Access to a synthetic document.
6. A harmless local marker event representing attempted data collection.
7. Wazuh alert review and investigation.

## Safety boundaries

- Use only accounts created for the lab.
- Do not use real personal or administrative records.
- Do not send data to an external destination.
- Do not run password spraying or brute-force activity against any non-lab host.
- The scenario is a plan until the corresponding test evidence is recorded.

## Evidence to capture

- Sanitised event records.
- Wazuh alert details.
- A chronological timeline.
- Detection result and limitations.
- Analyst decision and recommended containment.
