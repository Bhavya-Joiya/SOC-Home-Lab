# Project Scope — SOC Home Lab

## 1. Project Overview

This project aims to build a practical Security Operations Centre (SOC) environment in a controlled virtual lab. The primary objective is to understand how security monitoring, log collection, alert generation, and incident investigation work in a real-world environment.

The lab will use **Wazuh as its central security monitoring and SIEM platform**, with an Ubuntu Server hosting the Wazuh components and a Windows endpoint generating security events through the Wazuh Agent.

Rather than simply deploying the tools and observing their dashboards, the project will focus on understanding the complete investigation workflow from the perspective of a SOC analyst. This includes collecting endpoint telemetry, examining Windows security events, identifying suspicious authentication patterns, investigating alerts, and documenting the findings.

The initial investigation will focus on detecting and analysing repeated failed login attempts on a Windows system, which may indicate password-guessing activity or other suspicious authentication behaviour.

## 2. Problem Statement

Modern organisations operate across multiple systems, endpoints, servers, and network devices. Each of these components generates security-related events, making it difficult to manually monitor and investigate every activity.

Among the common security concerns are suspicious authentication attempts, unauthorised access, and repeated login failures. If these activities are not monitored properly, they may go unnoticed and potentially lead to account compromise.

This project addresses the problem by establishing a centralised monitoring environment where Windows security events can be collected, analysed, and investigated through Wazuh.

The goal is to understand how a SOC analyst can use endpoint logs and security monitoring tools to distinguish ordinary user behaviour from potentially malicious activity.

## 3. Project Objectives

The project is designed around the following objectives:

- **Build a functional SOC environment:** Deploy Wazuh in a virtualised environment and establish communication between the central server and a monitored Windows endpoint.
- **Centralise security monitoring:** Collect Windows endpoint security events and make them available through a centralised monitoring platform.
- **Understand Windows authentication logs:** Examine important Windows Security Event IDs and understand the information they provide during an investigation.
- **Investigate suspicious login behaviour:** Analyse repeated failed authentication attempts and identify patterns that may indicate password-guessing activity.
- **Perform alert triage:** Examine generated alerts, assess their severity, and distinguish potentially malicious activity from legitimate events.
- **Develop detection capabilities:** Explore detection rules and their role in identifying suspicious authentication behaviour.
- **Practise incident investigation:** Correlate multiple security events to reconstruct user and system activity.
- **Document investigation findings:** Maintain technical documentation, supporting evidence, investigation notes, and a final incident report.

## 4. Technology Stack

The following tools and technologies are planned for the initial implementation of the lab.

| Component                 | Technology         | Purpose                                                                |
| ------------------------- | ------------------ | ---------------------------------------------------------------------- |
| Virtualisation            | Oracle VirtualBox  | Creating and managing virtual machines.                                |
| SOC / SIEM Platform       | Wazuh              | Centralised security monitoring, event analysis, and alert generation. |
| Central Monitoring Server | Ubuntu Server      | Hosting the Wazuh server-side components.                              |
| Monitored Endpoint        | Windows            | Generating endpoint and authentication-related security events.        |
| Endpoint Monitoring       | Wazuh Agent        | Collecting and forwarding security events from the Windows endpoint.   |
| Log Source                | Windows Event Logs | Providing authentication and system activity records.                  |
| Documentation             | Markdown           | Recording research, configurations, investigations, and findings.      |
| Version Control           | Git and GitHub     | Maintaining project history and publishing the project documentation.  |

The final deployment configuration may be adjusted depending on available system resources and compatibility requirements.

## 5. Lab Architecture and Environment

The initial lab will consist of two primary virtual machines operating within a controlled virtual network.

![alt text](../Evidence/Lab-Architecture.png)

### 5.1 Ubuntu Server — Central Monitoring System

Ubuntu Server will host the central Wazuh components:

- **Wazuh Manager:** Responsible for receiving and analysing endpoint data, applying detection rules, and generating security alerts.
- **Wazuh Indexer:** Responsible for storing and indexing security event data for efficient searching and retrieval.
- **Wazuh Dashboard:** Provides the interface through which security events, alerts, and monitoring information can be examined.

### 5.2 Windows Endpoint — Monitored System

A Windows virtual machine will act as the monitored endpoint.

The Wazuh Agent will be installed on this machine to collect relevant security events and forward them to the central Wazuh environment.

Particular attention will be given to Windows authentication events, including:

| Event ID | Description                            | Investigation Relevance                                                    |
| -------- | -------------------------------------- | -------------------------------------------------------------------------- |
| 4625     | An account failed to log on.           | Identifying repeated failed authentication attempts.                       |
| 4624     | An account was successfully logged on. | Checking whether successful authentication followed suspicious failures.   |
| 4740     | A user account was locked out.         | Identifying possible account lockout activity following repeated failures. |

These events will form the foundation of the initial investigation.

## 6. Scope of the Project

To keep the project focused and achievable, the initial implementation will concentrate on Windows authentication monitoring rather than attempting to cover every possible SOC use case.

### 6.1 Activities Included in Scope

The project will cover:

1. Deployment and initial configuration of the Wazuh monitoring environment.
2. Installation and registration of the Wazuh Agent on a Windows endpoint.
3. Establishment and verification of communication between the endpoint and the Wazuh server.
4. Collection and examination of Windows Security Event Logs.
5. Identification of failed and successful authentication events.
6. Investigation of repeated failed login attempts.
7. Correlation of authentication events to understand the sequence of activities.
8. Development and testing of relevant detection logic.
9. Alert investigation, triage, and classification.
10. Documentation of findings and preparation of an incident report.

### 6.2 Activities Outside the Initial Scope

The following areas will not be part of the initial implementation:

- Monitoring a large enterprise network with multiple physical endpoints.
- Deploying a production-grade SOC infrastructure.
- Implementing a complete Security Orchestration, Automation and Response (SOAR) platform.
- Performing advanced malware analysis or reverse engineering.
- Conducting penetration testing against external or unauthorised systems.
- Building a complete threat intelligence platform.
- Implementing advanced threat hunting across multiple enterprise data sources.

These areas may be considered for future improvements once the initial lab is functional.

## 7. Primary Investigation Scenario

The first practical investigation will focus on **repeated failed authentication attempts against a Windows user account**.

The objective is to understand how a SOC analyst identifies and investigates potentially suspicious login behaviour using endpoint security logs.

### 7.1 Investigation Hypothesis

Repeated failed authentication attempts against a particular Windows user account within a relatively short period may indicate suspicious password-guessing activity.

If these failed attempts originate from a common source or are followed by a successful login or account lockout, the activity may require further investigation.

However, repeated login failures do not automatically confirm an attack. They may also result from incorrect passwords, outdated stored credentials, misconfigured applications, or legitimate user activity.

The investigation will therefore rely on event correlation and contextual analysis rather than treating individual failed login events as definitive evidence of compromise.

### 7.2 Events to Be Investigated

The primary Windows Security Event IDs will include:

- **4625 — Failed Logon:** Used to identify unsuccessful authentication attempts.
- **4624 — Successful Logon:** Used to examine successful authentication activity and determine whether it is related to preceding failures.
- **4740 — Account Lockout:** Used to identify account lockout events that may be associated with repeated failed login attempts.

Relevant event fields may include:

- TargetUserName
- TargetDomainName
- LogonType
- IpAddress
- WorkstationName
- Status
- SubStatus
- TimeCreated

These fields will help establish the affected account, identify available source information, understand the authentication method, and reconstruct the sequence of events.

### 7.3 Investigation Questions

During the investigation, the following questions will guide the analysis:

1. Which user account experienced repeated failed login attempts?
2. How frequently did the failed authentication attempts occur?
3. Did the attempts originate from the same IP address or workstation?
4. What authentication method or logon type was involved?
5. Were there any successful logins associated with the same account?
6. Did the activity result in an account lockout?
7. Could the observed behaviour be explained by legitimate user activity or a configuration issue?
8. Is there sufficient evidence to classify the activity as suspicious?

The final classification will be based on the available evidence and may be recorded as **suspicious, likely benign, or inconclusive**.

## 8. Expected Deliverables

By the end of the project, the repository should contain the following deliverables:

| Deliverable                 | Expected Outcome                                                                                |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| Lab Architecture            | A documented representation of the virtual lab and its components.                              |
| Wazuh Deployment            | A functioning central monitoring environment.                                                   |
| Windows Agent Integration   | A monitored Windows endpoint successfully communicating with Wazuh.                             |
| Log Collection              | Relevant Windows Security Events available within Wazuh.                                        |
| Detection Logic             | Detection rules or configurations for identifying suspicious authentication behaviour.          |
| Investigation Evidence      | Screenshots and supporting evidence from actual monitoring and investigation activities.        |
| Investigation Documentation | A structured record of the investigation process, observations, and analysis.                   |
| Incident Report             | A final report describing the observed activity, evidence, assessment, and recommended actions. |

## 9. Resource Constraints and Limitations

This project is being developed as a personal learning lab using the hardware resources available on a student laptop.

The virtual environment must therefore remain lightweight and manageable.

The initial design will prioritise:

- Running a limited number of virtual machines.
- Allocating CPU, RAM, and storage according to actual system requirements.
- Avoiding unnecessary services and resource-intensive configurations.
- Using an isolated virtual network for controlled testing.
- Keeping the deployment simple enough to troubleshoot and maintain independently.

The Wazuh server components can consume considerable system resources, particularly when deployed together on a single virtual machine. Resource allocation and compatibility will therefore be evaluated before the full deployment.

The lab is intended for educational purposes and does not represent a production-ready enterprise SOC.

## 10. Security and Ethical Considerations

All testing and investigation activities will be conducted within a controlled environment using systems owned or explicitly authorised for testing.

The project will follow these principles:

- No testing against systems or networks without permission.
- Authentication testing will be limited to the controlled lab environment.
- Lab credentials and sensitive information will not be published in the public repository.
- Screenshots and investigation evidence will be reviewed to ensure they do not expose unnecessary personal or sensitive information.
- Any simulated suspicious activity will be clearly distinguished from real-world security incidents.
