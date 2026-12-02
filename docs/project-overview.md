# Project overview

## Working title

**Design and Implementation of an Educational Cyber Range for Security Monitoring, Detection, SOC Investigation, and Incident Response**

## Context

The project builds a small, controlled environment that represents a fictional provincial administration named DRA-Souss. The environment generates synthetic application and security events so that a learner can study the lifecycle of a security incident without using real organisational data.

## Main objectives

1. Build or document a synthetic administration application and its supporting database.
2. Generate structured application, authentication, audit, and security events.
3. Forward relevant telemetry to Wazuh.
4. Develop and validate detection logic for suspicious activity.
5. Investigate alerts using a repeatable SOC workflow.
6. Demonstrate containment and recovery procedures in the lab.
7. Document limitations and measurable outcomes.

## Scope

**In scope:** Docker-based synthetic application, synthetic identities/documents, Wazuh, controlled Kali test activity, log analysis, alert triage, incident timeline, response playbooks.

**Out of scope:** real government systems, real CNSS or Massar records, production environments, public-target testing, real data exfiltration, and claims of a production-ready SOC.

## Method

Work proceeds incrementally: configure one component, validate it, preserve sanitised evidence, then continue. Planned work must remain clearly labelled as planned until tested.
