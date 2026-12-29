# Spin the Web

[![WIP v1.0.0](https://img.shields.io/badge/WIP-v1.0.0-yellow)](https://github.com/spintheweb/webspinner)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/agpl-3.0.en.html)

Spin the Web is an open-source project for **systems orchestration through portals**. It defines **WBOL** (Webbase Ontology Language), a declarative XML specification for portal structure, access control, governance metadata, and connector bindings, paired with **Webspinner**, a Node.js runtime that executes a Webbase as a live portal. Autonomous legacy, SaaS, and AI-built systems stay decoupled behind connectors while the portal coordinates their interfaces, roles, and workflows.

- Website: [https://spintheweb.org](https://spintheweb.org)
- Labs: [https://labs.spintheweb.org](https://spintheweb.org?mode=labs) ***They may be offline**
- Book: [The Spin the Web Project](https://spintheweb.github.io/book/SpinTheWeb.pdf)
- Release: [/spintheweb/webspinner](https://github.com/spintheweb/webspinner/releases) ***WIP**

---

**Figure: Spin the Web architecture**. Three logical spaces separate data sources, server-side orchestration, and client interfaces. Webspinner executes a declarative Webbase (WBOL), coordinating access to databases, web services, IoT devices, and file systems while supporting credentials and localization. Web browsers and Spin the Web Studio provide the client-facing interfaces.

![Spin the Web Banner](https://raw.githubusercontent.com/spintheweb/.github/main/profile/banner.png)

---

Spin the Web is a **Copilot Assisted** project: GitHub Copilot supports
development, while architectural authority and project decisions remain
human-controlled. See the [project governance policy](https://github.com/spintheweb/project/blob/main/GOVERNANCE.md#copilot-assisted-development).
See the [project mission](https://github.com/spintheweb/project/blob/main/MISSION.md)
and [roadmap](https://github.com/spintheweb/project/blob/main/ROADMAP.md).

Contributions across runtime engineering, schemas, webbaselets, security, documentation, and testing are welcome. See [CONTRIBUTING.md](https://github.com/spintheweb/project/blob/main/CONTRIBUTING.md), [CODE_OF_CONDUCT.md](https://github.com/spintheweb/project/blob/main/CODE_OF_CONDUCT.md), and [GOVERNANCE.md](https://github.com/spintheweb/project/blob/main/GOVERNANCE.md).

## Repositories

- **[schemas](https://github.com/spintheweb/schemas)** — `WBOL 1.1` XML Schema (`wbol.xsd`) defining portal structure, localization, visibility roles, and referential integrity.
- **[webspinner](https://github.com/spintheweb/webspinner)** — Node.js runtime (`v1.0.0`) that executes WBOL Webbase models as portals, connects elements to external backends, enforces role-based visibility (RBV), exposes read-only `stw.agent.v1` governance blueprints, and ships the built-in `Common` and `Studio` webbaselets.
- **[webbaselets](https://github.com/spintheweb/webbaselets)** — Public catalog of reusable domain WBOL modules (e.g., `Calibration.wbol`) linked into host portals. `Common` and `Studio` are project-managed built-in webbaselets maintained in `webspinner`.
- **[assistant](https://github.com/spintheweb/assistant)** — Optional loopback Studio assistant supporting the Gemini Interactions API v1 and local Ollama. Generates review-before-save proposals without direct access to Webbase files, live database rows, or credentials.
- **training** *(private)* — Corpus of verified WBOL/WBLL knowledge cards, datasets, and evaluation scripts for the Studio assistant.
- **[migration](https://github.com/spintheweb/migration)** — Deterministic ETL tooling converting legacy KeyVisions eSite databases/exports into validated WBOL `1.1`, `users.json`, and `connectors.json`.
- **[book](https://github.com/spintheweb/book)** — Architectural and reference documentation for WBOL, Webspinner, and Studio.
- **[project](https://github.com/spintheweb/project)** — Mission, roadmap, governance, and contributor guidelines.

## Licensing

- **Runtime & tooling (`webspinner`, `assistant`, `migration`):** [GNU AGPLv3 (`AGPL-3.0-or-later`)](https://www.gnu.org/licenses/agpl-3.0.en.html) — stays 100% open source; modifications distributed or offered over a network must share their source under the same license.
- **Specifications, reusable modules & org config (`schemas`, `webbaselets`, `.github`):** [Apache-2.0](https://opensource.org/licenses/Apache-2.0).
- **Book & project documentation (`book`, `project`):** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Private training corpus (`training`):** Proprietary (all rights reserved; not for redistribution).

## Technologies

- [Node.js](https://nodejs.org/) (`>=22.18`)
- [Ace Editor](https://ace.c9.io/), [Quill](https://quilljs.com/), [D3.js](https://d3js.org/)
- Studio Assistant providers: [Gemini Interactions API](https://ai.google.dev/) / [Ollama](https://ollama.com/)
