<div align="center">

<img src="./.github/img/threatnex-brand.svg" alt="THREATNEX" width="520">

### CYBER THREAT INTELLIGENCE PLATFORM

**See the threat. Connect the evidence. Make informed security decisions.**

</div>

---

> **Rebranding notice:** THREATNEX is a customized, visually rebranded distribution of the OpenCTI project. The upstream application source code and its functionality have not been rewritten as part of this rebrand. Original copyright, licensing, attribution, and third-party notices are retained. This project is not an official Filigran product and is not endorsed by Filigran.

## Overview

THREATNEX is a cyber threat intelligence platform built around a structured knowledge graph. It helps security teams collect, connect, investigate, and operationalize information about cyber threats.

Use it to bring threat intelligence into one workspace and explore the relationships between threat actors, campaigns, malware, tools, vulnerabilities, indicators, infrastructure, and attack techniques.

## Core capabilities

- **Threat intelligence knowledge graph** — connect entities, relationships, reports, and evidence.
- **Threat actor and campaign analysis** — investigate adversaries, activity, targeting, and techniques.
- **Malware and infrastructure context** — relate malicious tools, infrastructure, and observed activity.
- **Vulnerability intelligence** — connect vulnerabilities to the threats and malware associated with them.
- **ATT&CK-oriented investigations** — explore attack patterns and techniques.
- **Dashboards and reporting** — organize intelligence and share findings.
- **Data integrations** — work with supported connectors and intelligence formats.
- **APIs and automation** — integrate with supported GraphQL, STIX, TAXII, and Python client workflows.

Capabilities available in a deployment depend on the edition and applicable license.

## Repository layout

This repository contains the platform source and supporting project resources:

- `opencti-platform/` — platform frontend and backend.
- `client-python/` — Python client library.
- `connectors/` — connector-related resources included in this source tree.
- `LICENSE` — upstream license terms and edition distinctions.
- `CONTRIBUTING.md` — contribution guidance.
- `SECURITY.md` — security reporting guidance.

## Deployment

The source repository is not a one-click desktop installer. A typical deployment uses Docker and Docker Compose.

1. Install a supported Docker Engine and Docker Compose environment.
2. Review the upstream deployment documentation and supported version requirements.
3. Configure the environment variables and secrets for your deployment.
4. Start the deployment using the Compose configuration supplied by the deployment project.
5. Open the configured platform URL and sign in with the administrator account created for your environment.

Useful upstream resources:

- [OpenCTI deployment documentation](https://filigran.io/docs/deploy/)
- [OpenCTI platform documentation](https://filigran.io/docs/opencti/)
- [OpenCTI Docker deployment repository](https://github.com/OpenCTI-Platform/docker)
- [Upstream source repository](https://github.com/OpenCTI-Platform/opencti)

**Security note:** Change all default credentials, use strong unique secrets, restrict network exposure, and configure backups before using a deployment with real intelligence data.

## Configuration and customization

The THREATNEX rebrand in this package updates the README and selected visual identity assets. Application logic, API behavior, database schema, and core source code have intentionally been left unchanged.

For additional application customization, use the platform's supported configuration and theme settings where available. Avoid editing licensed Enterprise Edition components unless you have the rights and applicable license to do so.

## Editions and licensing

The upstream project distinguishes between:

- **Community Edition:** licensed under the Apache License, Version 2.0, subject to its terms.
- **Enterprise Edition:** governed by the separate OpenCTI Enterprise Edition License, as identified in the upstream `LICENSE` file and source-file headers.

The original `LICENSE` file is included unchanged. Do not assume that every file in this repository is available under Apache 2.0. Check the license header and terms for each component before modifying, using, or redistributing it.

## Upstream attribution

THREATNEX is derived from **OpenCTI**, originally developed and maintained by **Filigran SAS** and its contributors.

- Upstream project: https://github.com/OpenCTI-Platform/opencti
- Original project website and documentation: https://filigran.io/docs/opencti/
- Original copyright and license notices: see [`LICENSE`](./LICENSE)

The THREATNEX name and visual assets in this rebrand do not transfer ownership of the upstream software, trademarks, or third-party materials.

## Change log for this rebrand

- Updated this README for the THREATNEX project identity.
- Replaced selected application logo and favicon assets with THREATNEX artwork.
- Preserved the original source code and project functionality.
- Preserved upstream license and attribution notices.

---

<div align="center">

**THREATNEX** · Cyber Threat Intelligence

<sub>Independent rebrand of the OpenCTI codebase. Not an official Filigran product.</sub>

</div>
"# THREATNEX" 
