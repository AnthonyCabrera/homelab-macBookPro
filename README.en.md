# MacBook Homelab — Debian 13

  

A repurposed **2011 MacBook Pro** used as a private-cloud server and a learning environment for Linux administration, private networking, automation, and cybersecurity.

  

**Evidence scope:** the supplied documentation covers a private-cloud implementation audited on **November 27–29, 2026**. This repository does not claim a fresh live audit. The owner reported installing Suricata; its Docker Compose configuration, custom rules, reproducible synthetic PCAPs, scripts and a validation report are now included. The Codex report explicitly states that Suricata engine execution and actual alerts could not be verified due to blocked Docker daemon access. The other cybersecurity lab folders remain planned.

  

### Documented work

  

- Dedicated ext4 storage under `/srv`, with a Copyparty file interface listening on loopback.

- Tailscale Serve providing private HTTPS access; OpenSSH/SFTP for administration.

- Rclone Google Drive integrations with distinct read-only and limited upload scopes.

- Verified example transfers and content comparison; six Bash operational scripts.

- systemd service hardening, resource limits, private logs, and deployment examples.

- An independent, encrypted Restic backup and recovery test are **still pending**.

  

Suricata lab: [Project 01](security-labs/01-suricata-ids/README.md) · [Validation report](security-labs/01-suricata-ids/documentacion/informe-validacion.md).

  

Additional setup notes: [Debian infrastructure history (Spanish)](docs/infraestructura-base.md), including Docker and PostgreSQL checks from November 2026.

  

### Explore

  

[Detailed Spanish documentation](docs/private-cloud/README.md) · [Architecture](diagrams/private-cloud.md) · [Security model](docs/private-cloud/security-model.md) · [Evidence checklist](evidence/private-cloud/README.md) · [Project status](docs/ESTADO_Y_AVANCES.md)

  

Only sanitized examples should be published. Screenshots, tokens, personal files, and actual runtime configurations are excluded. See [the privacy policy](SEGURIDAD.md).