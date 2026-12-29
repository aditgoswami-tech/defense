# Layered Defense Blueprint for Hybrid Cloud Networks

A GitHub-ready assignment project describing a layered security architecture for a simulated hybrid enterprise network.

## Contents

- `docs/architecture.md` — network topology and architecture explanation
- `diagrams/hybrid-cloud-topology.mmd` — Mermaid topology diagram
- `config/firewall-rules.csv` — example boundary firewall policy
- `docs/ids-ips.md` — network- and host-based IDS/IPS deployment
- `docs/malware-defense.md` — endpoint, email, and sandbox strategy
- `risk/risk-assessment.csv` — threat likelihood, impact, and mitigations
- `docs/implementation-and-testing.md` — phased implementation and validation plan

## Architecture at a glance

The design includes:
- Internet-facing perimeter next-generation firewall (NGFW)
- DMZ with web/reverse proxy and email gateway
- Internal application, database, and privileged-management subnets
- Encrypted IPsec VPN or private connectivity to a cloud VPC
- Cloud public and private subnets with cloud network controls
- Network IDS/IPS, host EDR/HIDS, and centralized SIEM/SOC monitoring

## View the topology

GitHub can render Mermaid diagrams in Markdown. Open
[`diagrams/hybrid-cloud-topology.mmd`](diagrams/hybrid-cloud-topology.mmd)
or paste its contents into a Mermaid-compatible editor.

## Important implementation notes

This is a reference design for a simulated environment, not a production-ready ruleset.
Replace example ports, addresses, identities, and service names with validated
environment-specific values before deployment. Apply default-deny policies, least
privilege, MFA, centralized logging, change control, and regular rule reviews.

The example PostgreSQL port is TCP/5432 and the example application service is
TCP/8443. SSH/RDP administration must be restricted to approved jump hosts and
authorized administrators. Do not expose database or management services directly
to the internet.

## Suggested GitHub upload

1. Create a new GitHub repository.
2. Upload the extracted project folder, or push it with Git.
3. Confirm the Mermaid diagram renders in GitHub's Markdown preview.
4. Customize the project with your institution/course details if required.

## License

Educational use. Adapt and verify all controls before real-world deployment.
