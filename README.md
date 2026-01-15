## SIEM_lab_v1
A simple SIEM (Security Information & Event Management) lab for training

**Key features provided by SIEM:**
Real-Time log investigation

Alerting against abnormal activities

24/7 Monitoring

Data insights and visualization

Ability to investigate past incidents

Protection against latest threats through early detection



# Part 1: The Theory
The "pipeline" of a SIEM:

-**Ingestion** (Collection): Logs don't just "appear." They must be shipped. There are two methods:

*Agent-based*: You install software (like Splunk Universal Forwarder, Wazuh Agent, Auditbeat) on the server. It reads the log files locally and pushes them. Pros: Reliable, buffering if network goes down. Cons: Another agent to manage.

*Agentless* (Syslog (a widely used protocol to collect data from various systems like web servers,dbs ,etc. in real time to a centralized destination)/WMI): The device sends logs over the network (usually UDP/514 or TCP/6514) to a collector. Pros: No software to install. Cons: UDP drops packets if the network is busy.

*Manual Upload*: Some SIEMs like SPlunk, ELK allow users to upload offline data for quick analysis.

*Port-Forwarding*: Some SIEMs can be configured to listen to a certain port.

Based on log sources:

1) **Host-Centric Log Sources** --> capture events that occered within or related to the host. (Windows Event Logs, Sysmon, Osquery, etc.) Examples:

   A user accessing a file

   A user attempting to authenticate

   PowerShell execution
2) **Network-Centric Log Sources** --> when host communicates with each other or access the internet to visit a website. (SSH, VPN, HTTPS, FTP, etc.) Examples:

   SSH connection

   A file being accessed via FTP

   Web traffic


-**Normalization** (The Translator): This is the most critical concept. Every vendor speaks a different language.

Cisco Firewall says: %ASA-6-106015: Deny TCP (no connection) from 192.168.1.5/2222 to 10.0.0.1/80

Apache Web Server says: 192.168.1.5 - - [10/Oct/2000] "GET /index.html"

A SIEM expert writes Parsers (often using Regex) to map these to a Common Information Model (CIM) or Schema.

SrcIP = 192.168.1.5

Action = Blocked/Allowed

Why this matters: If you don't normalize correctly, your correlation rules will fail because they won't know that "Deny" and "Block" mean the same thing.

-**Correlation** (The Brain): This is where the magic happens.
  
  Rule: "If I see 1 login failure, ignore."

  Correlation: "If I see 10 login failures in 1 minute from the same IP, trigger an alert."

-**Visualization** (The Eyes): Dashboards for analysts to see trends (Kibana, Splunk Dashboards).

-**Storage** (Hot, Warm, Cold)
SIEMs ingest Terabytes of data. Storing it all on fast SSDs is too expensive.

Hot Buckets: Data from today. Searched instantly. (Expensive storage).

Warm/Cold Buckets: Data from last month/year. Slower to search. (Cheap storage).

Theory Note: Expert architects design storage policies based on Compliance (e.g., "Keep PCI data for 1 year").


The Golden Rule of SIEM:

An alert without context is just noise. If a user fails a login, that is data. If a user fails a login 50 times in 1 minute from an IP in North Korea, that is intelligence.





# Part 2: Detection Theory (The Brain)
How do we catch the bad guys? (3 approaches)

1) Signature-Based (Pattern Matching) --- The simplest form. "If you see string X, alert."

Example: If a log contains mimikatz.exe, Alert High.

+ Pro: Fast, low false positives.

- Con: Easy to evade (just rename the file).

2) Correlation (Stateful Logic) --- Connecting multiple events over time. This requires the SIEM to hold "state" in memory.

Logic: IF (Login Failure) AND (Login Success) WITHIN (5 minutes) BY (Same User) FROM (Different Country).

Result: Impossible Travel Alert.

3) UEBA (User and Entity Behavior Analytics) --- This uses statistical baselines (Machine Learning) instead of hard rules.

Baseline: User Bob usually uploads 10MB of data a day.

Anomaly: Today Bob uploaded 5GB.

Alert: Data Exfiltration Anomaly.

Pro: Catches "unknown unknowns" (Zero-days).

Con: High false positives (maybe Bob just backed up his iPhone).







# Part 3: Key metrics & terms
Keep in mind:

1) EPS --> Events Per Second: A small company might have 500 EPS while a bank might be a 50.000 EPS. Licensing is often based on this or GB/day.

2) FP --> False Positive: The alarm went off, but nothing bad happened.

3) FN --> False Negative: The alarmed stayed silent, but something bad happened. (The worst-case scenario)

4) Tuning --> The ongoing process of adjusting (configuring) rules to lower FP without creating FN. 

5) Aggregation --> Grouping similar logs to save space. " I saw this X error 1.000 times", is better than storaging 1.000 error lines.




# Part 4: Next Gen SIEM
An expert knows SIEM is not an island. It connects to:

SOAR (Security Orchestration, Automation, and Response): The "Arms." If SIEM sees a virus, SOAR automatically isolates the PC.

XDR (Extended Detection and Response): A marketing term, but essentially a SIEM that is tightly integrated with Endpoint (EDR) and Network (NDR) tools out of the box.



# Part 5: Common tools

Splunk              - Huge market share, very expensive, but has a free tier for learning.

Microsoft Sentinel  - Cloud-native (Azure). Very popular right now because it integrates easily with Office 365.

Elastic Stack       - (ELK)Elasticsearch, Logstash, Kibana. Powerful but requires heavy configuration.

Wazuh               - It is built on top of ELK but comes pre-configured with security rules.


# Part 6: What you need to know
Regex: To parse logs.

Networking: To understand what the logs actually mean (Ports, Protocols).

Query Languages: SPL (Splunk), KQL (Kusto/Microsoft), or Lucene (Elastic) to find data.

Windows --> Event Viewer

Linux --> /var/log/httpd , /cron, /auth.log, /secure, /kern, /apache
