# Architecture

## Recovered lab topology

The latest recovered project notes describe the following intended topology:

- Physical host: Windows 10, 8 GB RAM.
- Hypervisor: VMware.
- Wazuh virtual machine: 4 GB RAM, 2 vCPU.
- Kali Linux virtual machine: controlled Red Team workstation.
- Network: VMware NAT (VMnet8), selected because bridged networking was not working in that setup.
- Fake Administration: Docker-hosted on the physical host.

```text
Windows 10 host
|
+-- VMware NAT / VMnet8
|   +-- Wazuh VM (4 GB RAM, 2 vCPU)
|   +-- Kali Linux VM
|
+-- Docker
    +-- Fake Administration web application
    +-- Synthetic database
    +-- Application / audit / security / authentication logs
```

## Telemetry path

```text
Fake Administration logs
          |
          v
      Wazuh Agent
          |
          v
     Wazuh Manager
       /         Decoders     Rules
       \       /
          v
        Alerts
          |
          v
   Wazuh Dashboard
          |
          v
     SOC Analyst
```

## Resource constraints

The host has limited memory. Keep the lab minimal, avoid starting unnecessary services simultaneously, and record actual resource usage during validation. The topology above is recovered documentation, not an independently verified live configuration.
