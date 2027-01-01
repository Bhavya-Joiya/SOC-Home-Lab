# Research Notes — SOC Home Lab

> _A collection of research, technical concepts, observations, and things I am gradually figuring out while building this SOC Home Lab. The idea is to understand what is happening behind the tools rather than blindly clicking through dashboards and hoping something interesting appears._

---

## 1. Understanding the Security Operations Centre (SOC)

A **Security Operations Centre (SOC)** is a dedicated team or facility responsible for monitoring an organisation's IT infrastructure, identifying potential security threats, investigating suspicious activities, and coordinating incident response.

In simple terms, a SOC is where an organisation keeps an eye on its digital environment. Servers, endpoints, applications, networks, and cloud services generate enormous amounts of activity. Somewhere in all that activity, there might be something worth worrying about. The SOC's job is to find it before it becomes a much bigger problem.

A SOC generally performs the following functions:

| Function               | Description                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| Security Monitoring    | Continuously monitoring endpoints, networks, servers, and applications.                                 |
| Threat Detection       | Identifying suspicious behaviour through logs, alerts, and detection mechanisms.                        |
| Alert Triage           | Performing an initial assessment to determine the relevance and severity of an alert.                   |
| Incident Investigation | Examining events, collecting evidence, and understanding what actually happened.                        |
| Threat Hunting         | Proactively searching for potentially malicious activities that may not have triggered existing alerts. |
| Incident Response      | Coordinating containment, eradication, recovery, and other response activities.                         |
| Detection Engineering  | Developing and improving detection rules to identify suspicious behaviour.                              |
| Reporting              | Documenting investigations, findings, evidence, and recommended actions.                                |

### 1.1 SOC Analyst Tiers

SOC teams commonly divide responsibilities into different tiers. The exact structure varies between organisations, but a typical arrangement looks like this:

**Tier 1 (L1) — Monitoring and Initial Triage**

L1 analysts are generally responsible for monitoring security alerts and performing the first level of investigation.

Their responsibilities include:

- Monitoring SIEM dashboards and security alerts.
- Understanding the context of incoming alerts.
- Performing initial investigations.
- Identifying obvious false positives.
- Collecting preliminary evidence.
- Escalating suspicious or complicated incidents to L2 analysts.

**Tier 2 (L2) — Detailed Investigation**

L2 analysts investigate incidents that require deeper technical analysis.

Their responsibilities include:

- Investigating escalated security alerts.
- Correlating events from different log sources.
- Analysing suspicious authentication and network activities.
- Identifying potential Indicators of Compromise.
- Determining the scope and impact of incidents.
- Recommending containment and remediation actions.

**Tier 3 (L3) — Advanced Investigation and Detection Engineering**

L3 analysts generally handle complex incidents and advanced security investigations.

Their responsibilities include:

- Advanced threat hunting and forensic analysis.
- Investigating sophisticated attack techniques.
- Developing and improving detection rules.
- Identifying gaps in existing security monitoring.
- Analysing complex attack patterns.
- Supporting critical incident response activities.

**My understanding:** The tier structure is not simply a ranking system where L3 knows more commands than L1. Each tier handles a different level of investigative complexity. A good L1 analyst should still be able to explain why an alert matters before forwarding it to someone else.

---

## 2. Understanding Logs and Security Events

A **log** is a chronological record of activities performed by a system, application, network device, or other component of an IT environment.

Logs provide visibility into what happened, when it happened, and sometimes who or what initiated the activity.

For a SOC analyst, logs are one of the most important sources of investigative evidence. Without them, investigating an incident would be a lot like trying to solve a crime without witnesses, records, or any idea of what happened.

### 2.1 Common Types of Logs

Different systems generate different types of logs depending on their purpose.

| Log Type              | What It Records                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------- |
| Security Logs         | Authentication attempts, account changes, access activities, and security-related events. |
| Application Logs      | Application operations, errors, warnings, and unexpected behaviour.                       |
| Operating System Logs | System activities, service operations, configuration changes, and errors.                 |
| DNS Logs              | Domain resolution requests and responses.                                                 |
| Network Logs          | Network connections, communication activity, and traffic information.                     |
| Firewall Logs         | Allowed and blocked network connections.                                                  |
| System Logs           | General operating system and hardware-related events.                                     |

### 2.2 Windows Event Viewer

Windows provides a built-in utility called **Event Viewer** that allows users and administrators to inspect events generated by the operating system and installed applications.

To open Event Viewer:

1. Press `Windows + R`.
2. Enter `eventvwr.msc`.
3. Press `Enter`.

Some important categories available in Event Viewer are:

- **Application:** Events generated by installed applications.
- **Security:** Authentication attempts, account activities, and other security-related events.
- **System:** Events generated by Windows system components and services.
- **Setup:** Events associated with Windows installation and configuration.

For this project, the Security log is particularly important because it contains authentication-related events that can help identify suspicious login behaviour.

### 2.3 Difference Between an Event, Alert, and Incident

These terms are related, but they do not mean the same thing.

| Term     | Meaning                                                                                                                     |
| -------- | --------------------------------------------------------------------------------------------------------------------------- |
| Event    | A recorded activity or occurrence within a system.                                                                          |
| Alert    | A notification generated when an event or combination of events matches a detection condition.                              |
| Incident | A security event or series of events that requires investigation and response because of its potential or confirmed impact. |

For example:

- A failed login attempt is an **event**.
- A detection rule identifies several failed login attempts and generates an **alert**.
- After investigation, the activity is determined to represent an attempted account compromise, making it a potential security **incident**.

Not every event is an alert, and not every alert is a confirmed incident. This distinction is important because otherwise, every unusual activity would become a five-alarm emergency.

---

## 3. Understanding SIEM

**SIEM stands for Security Information and Event Management.**

A SIEM platform collects security-related data from different systems, centralises it, and provides capabilities to search, analyse, correlate, and detect potentially suspicious activities.

Imagine an organisation with hundreds of Windows and Linux machines, firewalls, servers, applications, and cloud services.

Every one of these systems generates its own logs. Checking every machine individually would be inefficient, especially when investigating an incident that involves multiple systems.

A SIEM solves this problem by bringing data from different sources into a centralised environment.

### 3.1 Why Organisations Use SIEM

Some of the main purposes of a SIEM platform include:

- Centralised log collection.
- Security event monitoring.
- Detection of suspicious behaviour.
- Correlation of events across multiple systems.
- Alert generation.
- Historical log searching.
- Investigation and incident analysis.
- Security reporting and visibility.

### 3.2 General SIEM Workflow

A typical SIEM workflow can be understood through the following stages:

**1. Log Ingestion**

Logs are collected from different endpoints, servers, applications, network devices, and other sources.

**2. Parsing**

Raw log data is processed to extract useful information such as usernames, IP addresses, timestamps, event IDs, and event descriptions.

**3. Normalisation**

Different log formats and field names are mapped into a consistent structure to make cross-platform analysis easier.

**4. Storage and Indexing**

The processed events are stored and indexed so that analysts can search and retrieve relevant information efficiently.

**5. Detection and Correlation**

Detection rules and correlation mechanisms examine the collected data to identify suspicious patterns or activities.

**6. Alert Generation**

When a detection condition is satisfied, the platform generates an alert for further investigation.

**7. Investigation and Response**

Security analysts examine the alert, collect supporting evidence, determine its significance, and take appropriate action.

### 3.3 Understanding Log Sources and Log Fields

A log entry can contain several pieces of information that help an analyst understand the recorded activity.

| Field             | Purpose                                                    |
| ----------------- | ---------------------------------------------------------- |
| Log Source        | Identifies the system or device that generated the event.  |
| Timestamp         | Indicates when the event occurred.                         |
| Event ID          | Identifies a particular event type, especially in Windows. |
| Username          | Identifies the account associated with the activity.       |
| Source IP         | Identifies the originating IP address, when available.     |
| Destination IP    | Identifies the destination IP address, when available.     |
| Event Outcome     | Indicates whether an operation succeeded or failed.        |
| Event Description | Provides additional context about the recorded activity.   |

These fields become particularly useful when correlating events and reconstructing an incident timeline.

---

## 4. Log Normalisation and Timestamp Handling

### 4.1 What Is Log Normalisation?

Different operating systems and applications do not necessarily record information using the same field names or formats.

For example, Windows may use `IpAddress` to represent an IP address, whereas another log source may use `src_ip`.

Both fields can represent similar information, but their naming conventions differ.

**Log normalisation** is the process of mapping information from different log formats into a consistent structure.

For example:

| Information | Windows Field    | Common Alternative Field |
| ----------- | ---------------- | ------------------------ |
| Source IP   | `IpAddress`      | `src_ip`                 |
| Username    | `TargetUserName` | `user`                   |
| Timestamp   | `TimeCreated`    | `timestamp`              |

Normalisation makes it easier to search and correlate events across different operating systems and applications.

### 4.2 Timestamp Normalisation

Timestamp handling is another important consideration when investigating incidents.

Different systems may record time using different time zones or formats.

For example:

- Windows may record timestamps using UTC internally in event data.
- Linux systems may use UTC or their configured local time zone.
- Cloud services commonly use UTC.

UTC (Coordinated Universal Time) is commonly used as a standard reference when correlating events.

India Standard Time (IST) is UTC+05:30.

| Time Zone | Example Time |
| --------- | ------------ |
| UTC       | 10:00 AM     |
| IST       | 3:30 PM      |

If timestamps are interpreted incorrectly, an analyst may reconstruct an incident timeline incorrectly.

For example, a successful login may appear to have occurred before a failed login simply because the two log sources use different time zones.

**Investigation note:** Always check the timestamp format and time zone before correlating events. A timeline is only useful when its timestamps actually mean what you think they mean.

---

## 5. Indicators of Compromise (IOCs)

An **Indicator of Compromise (IOC)** is a piece of evidence that may suggest a system, network, or device has been compromised or involved in malicious activity.

IOCs are used by security analysts to identify potentially malicious files, connections, domains, and other suspicious activities.

### 5.1 Common Examples of IOCs

| IOC Type             | Example                                                       |
| -------------------- | ------------------------------------------------------------- |
| Malicious IP Address | An IP address associated with known malicious infrastructure. |
| File Hash            | A SHA-256 hash associated with a known malicious file.        |
| Malicious Domain     | A domain associated with phishing or malware distribution.    |
| Suspicious URL       | A URL associated with a malicious campaign.                   |
| File Path            | An unexpected executable located in a suspicious directory.   |
| Network Connection   | Communication with an unusual external destination.           |

### 5.2 Understanding IOC Context

An IOC should not automatically be treated as proof of compromise.

For example, an IP address might appear in a threat intelligence database, but that does not necessarily mean every connection involving that address is malicious.

The analyst needs to examine the context.

Some important questions include:

- Where did the IOC come from?
- Is the threat intelligence source reliable?
- Which system communicated with the address?
- When did the activity occur?
- Was the activity repeated?
- Are there any other suspicious events associated with it?

An IOC becomes much more useful when supported by additional evidence.

---

## 6. Understanding Authentication Attacks

Authentication is the process of verifying the identity of a user, device, or system attempting to access a resource.

Weak passwords, reused credentials, and poorly monitored authentication systems can expose organisations to several types of attacks.

Since this project focuses on Windows authentication monitoring, understanding common password-based attacks is particularly relevant.

### 6.1 Brute-Force Attack

A brute-force attack involves repeatedly attempting different password combinations against an account until the correct credentials are discovered.

Common characteristics may include:

- A large number of failed login attempts.
- Repeated authentication attempts against one account.
- Attempts originating from a common source.
- A possible successful login following repeated failures.

### 6.2 Password Spraying

Password spraying is an attack in which an attacker attempts a small number of commonly used passwords against multiple user accounts.

Unlike traditional brute-force activity, which may target one account with many password attempts, password spraying distributes attempts across several accounts.

This can make the activity less obvious if monitoring focuses only on individual accounts.

### 6.3 Credential Stuffing

Credential stuffing involves using previously exposed username and password combinations to attempt authentication against other services.

This attack relies on users reusing passwords across different platforms.

A compromised account on one service can therefore become a potential entry point into another service.

### 6.4 Why Authentication Monitoring Matters

Authentication logs provide useful evidence about who attempted to access a system, whether access was successful, and what type of login activity occurred.

For a SOC analyst, repeated authentication failures may be worth investigating, especially when combined with other suspicious indicators.

However, there are also legitimate explanations for repeated failed logins:

- A user repeatedly entering an incorrect password.
- An application using an outdated stored password.
- A scheduled task or service attempting authentication with expired credentials.
- A misconfigured application.
- Legitimate administrative activity.

The objective is not to label every failed login as an attack. It is to identify patterns that deserve further investigation.

---

## 7. Important Windows Security Event IDs

Windows Security Event Logs contain useful information about authentication, account management, and other security-related activities.

For this project, the following event IDs are particularly relevant.

### 7.1 Event ID 4625 — Failed Logon

This event is generated when an account fails to log on to a Windows system.

It is one of the primary events for investigating unsuccessful authentication attempts.

Important fields include:

- `TargetUserName`
- `TargetDomainName`
- `LogonType`
- `IpAddress`
- `WorkstationName`
- `Status`
- `SubStatus`
- `TimeCreated`

These fields can help determine which account was targeted, the type of login attempt, and the available information about its source.

### 7.2 Event ID 4624 — Successful Logon

This event is generated when a logon session is successfully created.

It is useful when investigating whether suspicious failed login attempts were followed by successful authentication.

For example, if an account experiences repeated failed login attempts and is subsequently logged into successfully, the activity may deserve additional investigation.

However, the successful login alone does not establish that an account was compromised.

### 7.3 Event ID 4740 — Account Lockout

This event is generated when a user account is locked out.

Account lockouts can occur when repeated unsuccessful authentication attempts exceed the configured account lockout threshold.

This event can provide additional context when investigating repeated failed login attempts.

### 7.4 Additional Windows Event IDs Worth Knowing

| Event ID | Description                                       | Potential Investigation Use                                       |
| -------- | ------------------------------------------------- | ----------------------------------------------------------------- |
| 4634     | An account was logged off.                        | Understanding the end of a logon session.                         |
| 4648     | A logon was attempted using explicit credentials. | Investigating activity involving explicitly supplied credentials. |
| 4672     | Special privileges were assigned to a new logon.  | Examining logons associated with sensitive privileges.            |

These events may provide useful context when investigating authentication activity beyond the initial failed login scenario.

### 7.5 Understanding Windows Logon Types

The `LogonType` field in Windows authentication events helps identify the type of logon being performed.

Some commonly encountered values include:

| Logon Type | Description                                                                 |
| ---------- | --------------------------------------------------------------------------- |
| 2          | Interactive logon, generally associated with a user signing in locally.     |
| 3          | Network logon, generally associated with accessing a system over a network. |
| 4          | Batch logon, commonly associated with scheduled or batch processes.         |
| 5          | Service logon, associated with a service starting under an account.         |
| 7          | Unlock, associated with unlocking an existing workstation session.          |
| 10         | RemoteInteractive, commonly associated with Remote Desktop access.          |

**Why this matters:** A failed login attempt through a local console is different from an attempted network login or Remote Desktop login. Understanding the logon type helps establish what kind of authentication activity actually occurred.

---

## 8. Understanding Alert Triage

Alert triage is the initial process of examining a security alert to determine its nature, severity, relevance, and whether further investigation is required.

It is an important part of a SOC analyst's daily workflow.

An alert is not automatically proof of an attack. It is an indication that something matched a configured detection condition.

The analyst's responsibility is to investigate that indication rather than immediately assume the worst.

### 8.1 Basic Triage Process

A typical triage process involves:

1. **Alert Reception:** Receive the alert from the SIEM platform.
2. **Alert Examination:** Understand what triggered the alert and which system or account is involved.
3. **Evidence Collection:** Retrieve relevant logs and supporting information.
4. **Contextual Analysis:** Examine the activity in relation to historical events and normal system behaviour.
5. **Risk Assessment:** Evaluate the potential impact and seriousness of the activity.
6. **Classification:** Determine whether the activity appears benign, suspicious, or inconclusive.
7. **Escalation or Closure:** Continue the investigation, escalate it, or close the alert with a documented justification.

### 8.2 Understanding False Positives

A false positive occurs when a detection mechanism generates an alert for activity that is not actually malicious.

For example, a rule designed to detect repeated failed login attempts may trigger when a legitimate user repeatedly enters an incorrect password.

The rule may be working exactly as configured, but the activity may not represent an actual attack.

This is why detection engineering and alert investigation go hand in hand.

A detection rule should identify potentially suspicious behaviour, while the investigation determines what that behaviour actually represents.

### 8.3 Understanding Alert Severity

Security alerts are commonly classified into different severity levels.

| Severity      | Meaning                                                                        |
| ------------- | ------------------------------------------------------------------------------ |
| Informational | Provides useful security information without indicating an immediate concern.  |
| Low           | Minor or unusual activity with limited security implications.                  |
| Medium        | Suspicious activity requiring further investigation.                           |
| High          | Serious activity with a significant potential security impact.                 |
| Critical      | Severe activity that may represent an immediate or widespread security threat. |

Severity should be considered alongside other factors, such as the affected asset, business impact, confidence in the detection, and the scope of the activity.

---

## 9. Understanding Wazuh

**Wazuh** is an open-source security platform that provides capabilities for security monitoring, endpoint detection, log analysis, threat detection, and security event investigation.

For this project, Wazuh will serve as the central monitoring platform.

It will collect security events from the Windows endpoint, process the received information, and make relevant events and alerts available through its dashboard.

### 9.1 Main Components of Wazuh

The Wazuh architecture consists of several components that work together.

**1. Wazuh Agent**

The Wazuh Agent is installed on the monitored endpoint.

Its responsibilities include:

- Collecting endpoint security information.
- Monitoring configured log sources.
- Forwarding collected data to the Wazuh Manager.
- Providing endpoint monitoring capabilities.

In this project, the Wazuh Agent will be installed on the Windows virtual machine.

**2. Wazuh Manager**

The Wazuh Manager is responsible for receiving and analysing data from connected agents.

Its responsibilities include:

- Receiving endpoint information.
- Analysing incoming security events.
- Applying decoders and detection rules.
- Generating security alerts.
- Managing connected agents.

**3. Wazuh Indexer**

The Wazuh Indexer is responsible for storing and indexing security data.

Indexing makes it possible to search and retrieve large volumes of event information efficiently.

**4. Wazuh Dashboard**

The Wazuh Dashboard provides the graphical interface through which analysts interact with the monitoring environment.

It allows users to examine security alerts, inspect collected information, monitor endpoints, and investigate events.

### 9.2 General Wazuh Data Flow

The initial data flow for this project will look like this:

```text
             WINDOWS ENDPOINT
                    |
                    |
              Wazuh Agent
                    |
                    | Security Events
                    |
                    v
              WAZUH MANAGER
                    |
           Event Analysis and
           Detection Rules
                    |
                    v
              WAZUH INDEXER
                    |
             Indexed Data
                    |
                    v
             WAZUH DASHBOARD
                    |
                    v
              SOC ANALYST
        Monitoring and Investigation
```

The Ubuntu Server will host the central Wazuh components, while the Windows machine will act as the monitored endpoint.

### 9.3 Why Wazuh for This Project?

Wazuh is suitable for this learning environment because it provides an opportunity to explore several important SOC concepts within one platform.

Some of the capabilities relevant to this project include:

- Endpoint monitoring through agents.
- Collection and analysis of security events.
- Log monitoring and processing.
- Detection rules and alert generation.
- Centralised security visibility.
- Investigation of endpoint activity.

It also provides an opportunity to understand how the different components of a security monitoring platform communicate with each other.

---

## 10. Virtual Lab Infrastructure and Networking

Since this project is being developed on a personal laptop, virtualisation will be used to create an isolated environment without requiring separate physical machines.

**Oracle VirtualBox** will be used to create and manage the virtual machines.

### 10.1 Planned Virtual Machines

| Virtual Machine | Operating System | Purpose                                                       |
| --------------- | ---------------- | ------------------------------------------------------------- |
| VM 1            | Ubuntu Server    | Hosts the Wazuh central components.                           |
| VM 2            | Windows          | Acts as the monitored endpoint and generates security events. |

### 10.2 Understanding VirtualBox Network Modes

VirtualBox provides different networking modes. Understanding their differences is important before configuring communication between the Wazuh server and Windows endpoint.

**NAT (Network Address Translation)**

NAT allows a virtual machine to access external networks through the host system's network connection.

It is useful when a VM needs internet access, for example, to download updates or install packages.

However, inbound communication from other machines may require additional configuration.

**Host-Only Networking**

Host-only networking allows communication between the host machine and connected virtual machines through a private virtual network.

It is useful for creating a controlled lab environment where machines can communicate without being directly exposed to the external network.

**Bridged Networking**

Bridged networking connects a virtual machine to the same physical network as the host system.

The VM can appear as a separate device on the local network.

For this project, a private networking arrangement will be preferred for communication between the Windows endpoint and Wazuh server, with internet connectivity configured separately when required.

### 10.3 Resource Considerations

The available hardware resources will influence the final lab configuration.

Running multiple virtual machines alongside the host operating system can consume considerable RAM, CPU, and storage.

The Wazuh Manager, Indexer, and Dashboard will initially be deployed together on one Ubuntu Server VM, subject to the platform's system requirements and available resources.

Before deployment, the following will need to be considered:

- RAM allocation for each VM.
- CPU allocation.
- Virtual disk capacity.
- Available host storage.
- Network connectivity between the VMs.
- Overall performance and stability.

The objective is to build a functional lab, not a virtual machine collection that makes the laptop question its life choices.

---

## 11. Detection Engineering — Initial Understanding

Detection engineering involves creating, testing, and improving mechanisms that identify suspicious or malicious activity within an environment.

A detection rule defines certain conditions that, when satisfied by incoming security data, can trigger an alert.

For example, a rule may identify repeated failed authentication attempts against a particular user account within a defined time period.

### 11.1 Basic Detection Logic

For the initial authentication investigation, the detection concept will be:

- Monitor Windows failed logon events (Event ID 4625).
- Identify repeated failures associated with a particular account.
- Examine whether the attempts share a common source IP or workstation.
- Consider the frequency and time interval between attempts.
- Correlate the failures with successful logons (4624) and account lockouts (4740), where relevant.
- Generate or investigate an alert when the configured conditions indicate suspicious behaviour.

This is an initial detection concept, not a claim that a complete rule has already been implemented.

### 11.2 Important Detection Considerations

A detection rule should not rely on a single event without considering its context.

Some important considerations include:

- **Threshold:** How many failed attempts should be considered unusual?
- **Time Window:** Over what period should the events be counted?
- **Account Context:** Is the affected account a normal user account or a privileged account?
- **Source Context:** Do the attempts originate from the same IP address or multiple sources?
- **Correlation:** Are there successful logons or account lockouts associated with the activity?
- **False Positives:** Could legitimate activity trigger the rule?

The threshold and time window will need to be evaluated during implementation and testing.

---

## 12. Incident Investigation Methodology

Once an alert is generated, the next step is to investigate it systematically.

The purpose of an investigation is to understand what happened, identify the affected systems and accounts, evaluate the available evidence, and determine whether the activity represents a genuine security concern.

For this project, the investigation will follow a structured approach.

### 12.1 Investigation Workflow

**Step 1 — Understand the Alert**

Identify what triggered the alert, which endpoint is involved, and which account is associated with the activity.

**Step 2 — Examine the Relevant Logs**

Review the corresponding Windows Security Events, especially Event IDs 4625, 4624, and 4740.

**Step 3 — Identify Important Fields**

Extract information such as:

- Username.
- Source IP address.
- Workstation name.
- Logon type.
- Timestamp.
- Authentication status.
- Failure reason, where available.

**Step 4 — Establish an Event Timeline**

Arrange the relevant events chronologically to understand the sequence of activity.

**Step 5 — Correlate Related Events**

Look for relationships between failed logins, successful logins, account lockouts, and other relevant events.

**Step 6 — Evaluate Possible Explanations**

Consider both malicious and legitimate explanations for the observed activity.

**Step 7 — Classify the Findings**

The investigation may result in one of the following classifications:

| Classification | Meaning                                                                                                   |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| Suspicious     | The available evidence suggests potentially malicious activity and warrants further investigation.        |
| Likely Benign  | The activity has a reasonable legitimate explanation and no sufficient indication of malicious behaviour. |
| Inconclusive   | The available evidence is insufficient to confidently determine the nature of the activity.               |

**Step 8 — Document the Investigation**

Record the alert details, evidence, timeline, observations, conclusion, and recommended actions.

---

## 13. Common SIEM Platforms and Query Languages

Although this project will use Wazuh, it is useful to understand other widely used SIEM platforms.

### 13.1 Splunk

Splunk is a data analytics platform widely used for log management, security monitoring, and investigation.

It uses **Search Processing Language (SPL)** to search, filter, and analyse machine-generated data.

SPL is commonly used for:

- Searching large volumes of logs.
- Filtering events based on specific conditions.
- Identifying suspicious patterns.
- Performing statistical analysis.
- Creating dashboards and reports.

### 13.2 Microsoft Sentinel

Microsoft Sentinel is a cloud-native SIEM and security orchestration platform.

It uses **Kusto Query Language (KQL)** to query and analyse security data.

KQL is useful for:

- Searching authentication events.
- Filtering security logs.
- Correlating activities.
- Identifying suspicious behaviour.
- Investigating security incidents.

**Learning observation:** Different SIEM platforms may use different query languages and interfaces, but the underlying investigative thinking remains similar. Understanding the log, identifying the relevant fields, forming a hypothesis, and validating it through evidence are skills that transfer between platforms.

---
