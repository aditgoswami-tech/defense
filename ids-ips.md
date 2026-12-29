# IDS/IPS Deployment

## Network-based sensors

Deploy network IDS/IPS sensors at high-value trust boundaries:

- Behind the perimeter firewall to inspect permitted traffic entering and leaving the DMZ.
- Between DMZ and internal networks to detect attempted pivoting.
- At the on-premises/cloud hybrid boundary.
- At cloud VPC inspection points or through supported traffic mirroring/flow-monitoring services.

Use passive IDS monitoring initially to establish baselines. Enable inline IPS blocking for well-understood, high-confidence detections after testing to reduce false-positive outages.

Candidate technologies include Suricata or Snort for network detection/prevention and Zeek for network security monitoring and protocol analysis.

## Host-based sensors

Install EDR/HIDS agents on:

- Application and database servers.
- Identity infrastructure and domain controllers.
- Privileged administrator workstations and jump hosts.
- Critical cloud virtual machines and supported container hosts.

Monitor authentication, process execution, file integrity, privilege changes, persistence mechanisms, and endpoint network connections. Wazuh can provide host monitoring; a commercial EDR platform can add behavioral detection and response.

## SIEM/SOC integration

Forward alerts and relevant telemetry from sensors, firewalls, endpoint agents, identity providers, and cloud audit services to a central SIEM. Normalize timestamps, retain logs according to policy, and build detections for:

- Port scanning and reconnaissance.
- Repeated authentication failures and suspicious logins.
- Exploit signatures and anomalous application requests.
- Lateral movement and privilege escalation.
- Known command-and-control indicators.
- Unusual outbound data volume or destinations.

## Response workflow

1. Detect and generate an alert.
2. Correlate network, host, identity, and cloud events.
3. Validate severity and scope.
4. Contain affected hosts or block malicious flows.
5. Preserve evidence and investigate root cause.
6. Eradicate persistence and remediate vulnerabilities.
7. Recover from trusted backups or clean images.
8. Document lessons learned and tune detections.
