# Lab setup and validation checklist

This file is a checklist, not a claim that every step has been completed.

## Prerequisites

- Windows host with VMware installed.
- Wazuh VM configured for the available hardware.
- Kali Linux VM.
- Docker available on the host.
- Fake Administration application and synthetic database.
- VMware NAT network configured.

## Validation sequence

### 1. Host and virtual network
- [ ] Record host OS and available RAM.
- [ ] Confirm VMware NAT network is active.
- [ ] Record private lab IP addresses in a local-only note; do not publish personal or public IPs.
- [ ] Confirm only intended lab systems can communicate.

### 2. Fake Administration
- [ ] Confirm web application starts.
- [ ] Confirm database is initialised.
- [ ] Confirm only synthetic users and data exist.
- [ ] Confirm expected log files are created.

### 3. Wazuh
- [ ] Confirm manager and dashboard health.
- [ ] Confirm agent registration and connectivity.
- [ ] Configure collection for approved log paths.
- [ ] Verify a harmless test event reaches Wazuh.
- [ ] Record timestamps and sanitised screenshots.

### 4. End-to-end validation
- [ ] Generate a benign login-success event.
- [ ] Generate a benign login-failure event.
- [ ] Confirm event fields and timestamps are parsed correctly.
- [ ] Validate detection rules against test events.
- [ ] Record false positives and false negatives.

### 5. Controlled test workstation
- [ ] Confirm Kali can reach only the intended lab target.
- [ ] Confirm test activity is authorised and isolated.
- [ ] Stop immediately if traffic leaves the lab scope.

## Evidence standard

For each validation, record: test ID, date/time, component versions, action, expected result, observed result, screenshot or sanitised event reference, and pass/fail status.
