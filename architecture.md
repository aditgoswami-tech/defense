# Hybrid Cloud Network Architecture

## 1. Objective

Protect a simulated enterprise environment spanning on-premises infrastructure and a cloud Virtual Private Cloud (VPC). The design combines network segmentation, firewalls, intrusion detection/prevention, endpoint security, email filtering, sandboxing, and centralized monitoring.

## 2. Trust zones

| Zone | Example components | Trust and access policy |
|---|---|---|
| Internet | External users and services | Untrusted; only explicitly published services are reachable |
| DMZ | Web/reverse proxy, email gateway | Public-facing services isolated from internal networks |
| Application subnet | Enterprise application servers | Accepts only required traffic from approved DMZ or cloud components |
| Database subnet | PostgreSQL or other database servers | No direct internet access; only approved application identities and hosts |
| Management subnet | Admin jump host, management services | Privileged access only; MFA and strong authentication |
| Hybrid link | IPsec VPN or private connectivity | Encrypted, authenticated, route- and port-restricted |
| Cloud public subnet | Load balancer/WAF | Only required public entry points |
| Cloud private subnet | Application workloads | No direct inbound internet access |
| Cloud database subnet | Managed/private database | Accessible only from authorized application workloads |

## 3. Core design principles

- Default deny at every network boundary.
- Least-privilege access by source, destination, identity, protocol, and port.
- Stateful inspection at perimeter and segmentation boundaries.
- Application-layer inspection through a WAF/reverse proxy.
- Encryption in transit using TLS 1.2+ and IPsec or equivalent private connectivity.
- Centralized logging to the SIEM with synchronized time sources.
- Separate administrative access from ordinary user and workload traffic.
- Regular vulnerability management, configuration review, and recovery testing.

## 4. Firewall boundaries

1. Internet to DMZ: publish only approved HTTPS and mail services.
2. DMZ to internal application tier: allow only the proxy-to-application service.
3. Application to database: allow only the required database protocol from approved application hosts.
4. Management to workloads: allow administration only from hardened jump hosts.
5. On-premises to cloud: permit only documented hybrid application flows over encrypted connectivity.
6. Cloud public to private: allow only load-balancer-to-application flows.
7. Egress: restrict outbound traffic to approved destinations and services.

See `../config/firewall-rules.csv` for example rules.

## 5. Monitoring

Forward firewall, NIDS/NIPS, endpoint, identity, cloud audit, DNS, and network-flow events to a central SIEM. Correlate events to identify reconnaissance, exploitation, credential abuse, lateral movement, command-and-control traffic, and possible data exfiltration.
