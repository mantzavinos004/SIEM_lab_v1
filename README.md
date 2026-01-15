## SIEM_lab_v1
A simple SIEM lab for training


# Part 1: The Theory
The "pipeline" of a SIEM:

-Ingestion (The Ears): Logs are collected from sources (firewalls, servers, routers). This is often done by "Agents" or "Forwarders" (e.g., Winlogbeat, Syslog).

-Normalization (The Translator): A Windows Event ID 4625 and a Linux "Failed Password" log look different but mean the same thing. The SIEM renames fields so they both become event.type: login_failure.

-Correlation (The Brain): This is where the magic happens.
  
  Rule: "If I see 1 login failure, ignore."

  Correlation: "If I see 10 login failures in 1 minute from the same IP, trigger an alert."

-Visualization (The Eyes): Dashboards for analysts to see trends (Kibana, Splunk Dashboards).

The Golden Rule of SIEM:

An alert without context is just noise. If a user fails a login, that is data. If a user fails a login 50 times in 1 minute from an IP in North Korea, that is intelligence.

# Part 2: Common tools

Splunk              - Huge market share, very expensive, but has a free tier for learning.
Microsoft Sentinel  - Cloud-native (Azure). Very popular right now because it integrates easily with Office 365.
Elastic Stack       - (ELK)Elasticsearch, Logstash, Kibana. Powerful but requires heavy configuration.
Wazuh               - It is built on top of ELK but comes pre-configured with security rules.
