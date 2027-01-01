# **Security Operations Centre (SOC) — Fundamentals and Core Concepts**

## **1. What Is a Security Operations Centre (SOC)?**

A **Security Operations Centre (SOC)** is a dedicated team, department, or facility responsible for continuously monitoring an organisation's IT infrastructure and protecting its digital assets against cybersecurity threats.

The primary objective of a SOC is to identify, investigate, and respond to potential security incidents before they cause significant damage to the organisation.

A SOC performs several key security operations:

- **Security Monitoring:** Continuously monitoring network traffic, endpoints, servers, and system activities to identify suspicious behaviour.
- **Threat Detection:** Identifying potential security threats through security events, alerts, and detection mechanisms.
- **Detection Engineering:** Developing and improving detection rules to identify malicious activities and suspicious patterns.
- **Alert Investigation:** Analysing generated alerts to determine whether they represent genuine security threats or false positives.
- **Incident Response:** Containing, investigating, and responding to confirmed security incidents.
- **Reporting:** Documenting investigations, findings, security incidents, and recommended remediation measures.

## **2. SOC Analyst Tiers and Responsibilities**

SOC teams commonly follow a tier-based structure in which analysts are assigned responsibilities according to their experience, technical expertise, and investigative capabilities.

### **SOC Tier 1 (L1) — Alert Monitoring and Initial Triage**

Tier 1 analysts are generally the first line of defence within a SOC. Their primary responsibility is to monitor security alerts and perform initial investigations to determine their severity and relevance.

**Key responsibilities:**

- Monitoring security dashboards and incoming alerts.
- Performing initial alert triage and classification.
- Identifying obvious false positives and benign activities.
- Collecting relevant logs and preliminary evidence.
- Documenting initial findings.
- Escalating complex or suspicious incidents to Tier 2 analysts.

### **SOC Tier 2 (L2) — Incident Investigation and Analysis**

Tier 2 analysts handle incidents that require deeper investigation and technical analysis. They correlate multiple security events to understand the nature, scope, and potential impact of an attack.

**Key responsibilities:**

- Conducting detailed investigations of escalated alerts.
- Correlating events across multiple systems and log sources.
- Identifying attack patterns and suspicious behaviour.
- Analysing Indicators of Compromise (IOCs).
- Determining the scope and potential impact of security incidents.
- Recommending containment and remediation actions.
- Escalating advanced incidents to Tier 3 when necessary.

### **SOC Tier 3 (L3) — Advanced Threat Analysis and Detection Engineering**

Tier 3 analysts are responsible for handling sophisticated threats and complex security incidents that require advanced technical expertise.

**Key responsibilities:**

- Investigating advanced and difficult-to-detect security threats.
- Performing advanced threat hunting and forensic analysis.
- Developing and optimising detection rules.
- Improving security monitoring capabilities.
- Analysing complex attack techniques and adversary behaviour.
- Supporting incident response for critical security incidents.
- Identifying detection gaps and recommending improvements to the organisation's security posture.

## **3. Understanding Security Logs**

A **log** is a chronological record of activities, events, or operations performed on a system, application, network, or device.

Logs provide visibility into what happened, when it happened, and sometimes who or what initiated the activity. They are essential for security monitoring, troubleshooting, incident investigation, and forensic analysis.

Different systems generate different categories of logs.

### **Common Types of Security Logs**

| Log Type              | Description                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| Security Logs         | Record authentication attempts, account changes, access activities, and security-related events. |
| Application Logs      | Record application behaviour, errors, warnings, and operational activities.                      |
| Operating System Logs | Capture system-level activities, errors, service operations, and configuration changes.          |
| DNS Logs              | Record domain name resolution requests and responses.                                            |
| Network Logs          | Provide visibility into network connections, traffic, and communication activities.              |
| Firewall Logs         | Record allowed and blocked network connections and traffic.                                      |
| System Logs           | Capture general system events, hardware-related activities, and service status information.      |

### **3.1 Viewing Logs in Windows**

Windows provides a built-in utility called **Event Viewer**, which allows administrators and security analysts to inspect system, application, and security-related events.

To open Event Viewer:

1. Press `Windows + R` to open the Run dialog.
2. Type `eventvwr.msc`.
3. Press `Enter`.

Event Viewer provides access to several important log categories, including:

- **Application:** Events generated by installed applications.
- **Security:** Authentication attempts, account activity, and other security events.
- **System:** Events generated by Windows system components and services.
- **Setup:** Events related to Windows installation and configuration.

For SOC investigations, the **Windows Security log** is particularly important because it contains authentication and account-related events that can help identify suspicious login behaviour.

## **4. Security Information and Event Management (SIEM)**

**SIEM (Security Information and Event Management)** is a security platform that collects, centralises, processes, and analyses logs from multiple systems and devices across an organisation's IT infrastructure.

Its primary purpose is to provide security teams with centralised visibility into activities occurring across an organisation's environment.

### ** Why Is SIEM Important?**

Consider an enterprise environment containing hundreds or thousands of devices, including:

- Windows and Linux machines.
- Servers and workstations.
- Firewalls and routers.
- Cloud infrastructure.
- Applications and databases.
- Endpoint security solutions.

Each of these systems generates its own logs. Investigating every system individually would be inefficient and time-consuming.

A SIEM platform addresses this challenge by collecting logs from different sources and bringing them into a centralised environment.

This enables security analysts to:

- Monitor activities across multiple systems from a single platform.
- Search and analyse large volumes of security logs.
- Correlate events from different sources.
- Identify suspicious patterns and potential threats.
- Generate alerts based on predefined detection rules.
- Investigate security incidents using centralised evidence.

### ** Important Components of a Log**

A security log generally contains several fields that provide context about the recorded event.

| Log Component     | Description                                                                               |
| ----------------- | ----------------------------------------------------------------------------------------- |
| Log Source        | The system, application, or device that generated the log.                                |
| Timestamp         | The date and time at which the event occurred.                                            |
| Time Zone         | The time zone associated with the recorded timestamp.                                     |
| Event ID          | A numerical identifier used to distinguish specific event types, particularly in Windows. |
| Event Description | A human-readable explanation of the recorded activity.                                    |
| Source IP         | The IP address associated with the originating system or connection, when available.      |
| Username          | The account associated with the activity, when available.                                 |
| Event Outcome     | Indicates whether an operation succeeded, failed, or was otherwise classified.            |

These fields help analysts reconstruct activity, correlate events, and establish an accurate incident timeline.

### ** Timestamp Normalisation and Time Zones**

Timestamp consistency is important when investigating security incidents across multiple systems.

Different operating systems and applications may record timestamps using different time zones or formats.

For example:

- Windows systems may record timestamps using the local system time or UTC, depending on the event source and configuration.
- Linux systems may use UTC or a configured local time zone.
- Cloud services frequently provide timestamps in UTC.

**UTC (Coordinated Universal Time)** is commonly used as a standard reference for correlating events across different systems.

India Standard Time (IST) is UTC+05:30, meaning IST is five hours and thirty minutes ahead of UTC.

For example:

| Time Standard | Timestamp |
| ------------- | --------- |
| UTC           | 10:00 AM  |
| IST           | 3:30 PM   |

When investigating an incident, analysts should verify the timestamp format and time zone of each log source. SIEM platforms can use timestamp parsing and normalisation to make events easier to correlate and arrange chronologically.

This is particularly important when reconstructing an incident timeline from multiple systems.

### **Log Normalisation**

**Log normalisation** is the process of converting logs from different sources into a consistent structure and format so that they can be searched, analysed, and correlated effectively.

Different operating systems and applications may use different field names to represent similar information.

For example:

| Information       | Windows Field    | Possible Linux / Syslog Field |
| ----------------- | ---------------- | ----------------------------- |
| Source IP Address | `IpAddress`      | `src_ip`                      |
| Username          | `TargetUserName` | `user`                        |
| Event Timestamp   | `TimeCreated`    | `timestamp`                   |

Without normalisation, analysing and correlating information from different systems becomes more difficult.

Normalisation allows SIEM platforms to map different field names into a common schema, making cross-platform security investigations more efficient.

## **5. Indicators of Compromise (IOCs)**

An **Indicator of Compromise (IOC)** is a piece of digital evidence that may suggest a system, network, or device has been compromised or involved in malicious activity.

IOCs help security analysts identify potentially malicious behaviour and investigate whether an environment has been affected by a security threat.

### **Common Examples of IOCs**

- **Suspicious IP Addresses:** IP addresses associated with malicious infrastructure or suspicious connections.
- **File Hashes:** Unique cryptographic hashes, such as SHA-256, used to identify potentially malicious files.
- **Malicious Domains:** Domains associated with phishing campaigns, malware distribution, or command-and-control infrastructure.
- **Suspicious File Paths:** Unexpected files or executables located in unusual directories.
- **Unusual Network Connections:** Connections to unfamiliar or potentially malicious external destinations.
- **Known Malicious URLs:** Web addresses associated with phishing, malware delivery, or other malicious activities.

### **Understanding IOC Context**

An IOC should not automatically be treated as proof of a security compromise.

For example, an IP address appearing in a threat intelligence feed may also belong to a shared hosting provider or a legitimate service.

Therefore, analysts must evaluate IOCs in context by considering:

- The source and reliability of the threat intelligence.
- The system or user associated with the activity.
- The time and frequency of the observed behaviour.
- Other correlated security events.
- Whether the activity matches known malicious patterns.

Combining IOC information with contextual evidence helps analysts make more accurate security assessments.

## **6. Initial Alert Triage**

**Alert triage** is the process of performing an initial assessment of a security alert to determine its nature, severity, relevance, and the appropriate next course of action.

It is one of the fundamental responsibilities of a Tier 1 SOC analyst.

The objective is to distinguish genuine security concerns from false positives and determine whether an alert requires further investigation or escalation.

### ** Basic Alert Triage Workflow**

A typical initial triage process involves the following steps:

1. **Alert Reception:** Receive a security alert generated by the SIEM or another monitoring solution.
2. **Alert Understanding:** Examine the alert details, including the event type, affected system, associated user, and timestamp.
3. **Evidence Collection:** Retrieve relevant logs and supporting information from the available data sources.
4. **Contextual Analysis:** Examine the activity in relation to the system, user behaviour, historical events, and other available evidence.
5. **Risk Assessment:** Evaluate the potential severity and business impact of the activity.
6. **Classification:** Determine whether the alert appears to be a false positive, benign activity, or a potentially genuine security threat.
7. **Investigation or Escalation:** Close the alert with proper justification, continue investigating it, or escalate it to the appropriate SOC tier.

### ** Understanding Alert Severity Levels**

Security alerts are commonly classified into severity levels to help SOC teams prioritise their workload and allocate investigation resources effectively.

| Severity      | Description                                                                                                     |
| ------------- | --------------------------------------------------------------------------------------------------------------- |
| Informational | Events that provide useful security context but do not indicate an immediate concern.                           |
| Low           | Minor or unusual activity with limited security implications.                                                   |
| Medium        | Suspicious activity that requires further investigation but does not currently indicate a confirmed compromise. |
| High          | Serious security activity with a significant potential impact or strong indications of malicious behaviour.     |
| Critical      | Severe security incidents involving an immediate or widespread threat to the organisation's environment.        |

Severity levels help analysts determine which alerts require immediate attention and which can be investigated through routine monitoring.

**Important:** Alert severity and incident priority are related but not necessarily identical. Actual prioritisation may also depend on asset criticality, business impact, threat confidence, and the scope of the affected environment.

## **7. SIEM Architecture and Log Processing Workflow**

A SIEM platform follows a structured workflow to collect, process, store, and analyse security data from different sources.

The general workflow can be understood through the following stages:

### **Log Ingestion**

Log ingestion is the process of collecting security logs from different sources and forwarding them to the SIEM platform.

These sources may include:

- Windows and Linux endpoints.
- Servers and workstations.
- Firewalls and network devices.
- Applications and databases.
- Cloud infrastructure and security services.

The collected logs are forwarded to a centralised platform for further processing.

### **Parsing and Normalisation**

Once logs are received, the SIEM platform processes their contents.

This stage involves:

- Extracting relevant information from raw log entries.
- Identifying important fields such as timestamps, usernames, IP addresses, and event IDs.
- Mapping different field names into a consistent schema.
- Normalising timestamps and other values where required.

This structured representation makes the data easier to search, correlate, and analyse.

### **Data Storage and Indexing**

After processing, security events are stored in the SIEM platform.

**Indexing** organises the stored data in a way that enables efficient searching and retrieval.

This is particularly important because enterprise environments can generate millions of log entries over time.

Efficient indexing allows analysts to search for specific events, investigate historical activity, and identify relationships between different security events.

### **Detection and Correlation**

The SIEM platform uses detection rules, correlation logic, and analytical techniques to identify suspicious activities.

For example, a detection rule may identify repeated failed authentication attempts against a particular user account within a defined time window.

The platform can correlate multiple events to identify patterns that may not be obvious when examining individual logs separately.

### **Alert Generation**

When an event or combination of events matches a configured detection condition, the SIEM platform can generate a security alert.

The alert provides analysts with information about the observed activity and helps them decide whether further investigation is necessary.

### **Investigation and Response**

SOC analysts investigate generated alerts by examining the relevant logs, identifying associated systems and users, correlating events, and evaluating potential security impact.

Depending on the findings, the incident may be classified as benign, suspicious, or confirmed malicious activity.

Appropriate containment, remediation, and escalation procedures are then followed.

## **8. Common SIEM Platforms and Query Languages**

Several SIEM platforms are widely used by organisations to centralise security monitoring and investigate potential threats.

Two commonly recognised platforms are:

### **1. Splunk Enterprise Security**

Splunk

Splunk is a data analytics platform widely used for log management, security monitoring, and incident investigation.

It uses **Search Processing Language (SPL)** to search, filter, transform, and analyse machine-generated data.

SPL enables analysts to:

- Search through large volumes of logs.
- Filter events based on specific conditions.
- Identify patterns and anomalies.
- Perform statistical analysis.
- Build dashboards and visualisations.
- Create searches that support security detection and investigation.

### **2. Microsoft Sentinel**

Microsoft Sentinel

Microsoft Sentinel is a cloud-native SIEM and security orchestration platform designed to provide centralised security monitoring and threat detection.

It uses **Kusto Query Language (KQL)** to query and analyse security data stored in its data environment.

KQL enables analysts to:

- Search and filter security events.
- Investigate authentication activities.
- Correlate information across different data sources.
- Identify suspicious patterns.
- Analyse security incidents.
- Build detection queries and workbooks.

Both SPL and KQL are valuable skills for SOC analysts because they enable efficient investigation and analysis of large-scale security telemetry.