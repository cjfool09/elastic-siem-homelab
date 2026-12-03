# Elastic Stack SIEM & Infrastructure Homelab

**Curtis Manning | B.S. Information Technology Management | CompTIA Security+ | CompTIA Network+**

![Project](https://img.shields.io/badge/Project-Cybersecurity-blue)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

## Project Overview

An independent cybersecurity homelab designed to develop practical experience in centralized log management, security monitoring, Linux administration, virtualized infrastructure, and technical troubleshooting using the Elastic Stack.

## Project Objectives

- Build a virtualized security monitoring environment.
- Configure Elastic Stack components.
- Configure Linux system log collection and filtering.
- Validate application and API connectivity.
- Investigate infrastructure and configuration errors.
- Document technical implementation and troubleshooting.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Elasticsearch | Log indexing and search |
| Logstash | Log collection and filtering |
| Kibana | Log visualization |
| Ubuntu Linux | Operating system |
| Oracle VirtualBox | Virtualization |
| Wireshark | Network traffic analysis |
| cURL | API connectivity testing |
| systemd | Linux service management |
| YAML | Application configuration |

## Lab Environment

- Host platform: MacBook Air
- Hypervisor: Oracle VirtualBox
- Guest operating system: Ubuntu ARM64
- Virtual machines: 2
- SIEM memory allocation: 4 GB
- Virtual CPUs: 2
- SIEM virtual storage: 40.10 GB
- Network configuration: NAT
- Elasticsearch version: 7.17.29

## Intended System Architecture

```mermaid
flowchart TD
    A[Ubuntu System Logs] --> B[Logstash]
    B --> C[Elasticsearch]
    C --> D[Kibana]
```

## Technical Accomplishments

- Provisioned Ubuntu virtual machines.
- Configured a Logstash pipeline for Linux system logs.
- Implemented basic conditional error tagging.
- Worked with Kibana YAML configuration.
- Validated Elasticsearch API connectivity using cURL.
- Documented Linux service and installation challenges.
- Explored Wireshark installation and capture permissions.

## Troubleshooting Experience

During implementation, I encountered several technical challenges:

- UEFI virtual machine boot failure.
- Linux package installation errors.
- Application configuration issues.
- Service startup and connectivity challenges.

These experiences strengthened my understanding of structured troubleshooting, Linux administration, and infrastructure dependencies.

## Security Considerations

This project is an independent learning environment, not a production deployment. Configuration files and screenshots should be sanitized before publication.

## Project Status

- [x] Virtual machine provisioning
- [x] Elasticsearch API connectivity validation
- [x] Basic Logstash configuration
- [x] Technical implementation documentation
- [ ] End-to-end log ingestion validation
- [ ] Security monitoring dashboard validation
- [ ] Simulated threat detection
- [ ] Incident investigation documentation

## Professional Portfolio

[View Full Technical Portfolio (PDF)](./Curtis%20Manning%20Elastic%20SIEM%20Portfolio%201.pdf)

The technical portfolio documents the lab architecture, Elastic Stack configuration, implementation screenshots, infrastructure troubleshooting, and service validation.

## Skills Demonstrated

- Security Information and Event Management (SIEM)
- Linux Administration
- Infrastructure Troubleshooting
- Virtualization
- Log Pipeline Configuration
- API Connectivity Testing
- Network Security Fundamentals
- Technical Documentation

## About the Author

Curtis Manning

- B.S. Information Technology Management
- CompTIA Security+
- CompTIA Network+
- Applied Cybersecurity Certificate

Focused on cybersecurity, security operations, IT infrastructure, and continuous technical development.
