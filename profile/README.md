# Spin the Web

[![WIP](https://img.shields.io/badge/status-WIP-yellow)](https://github.com/spintheweb/project)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Book Latest Release](https://img.shields.io/github/v/release/spintheweb/book?label=book)](https://github.com/spintheweb/book/releases)
![Contributors Wanted](https://img.shields.io/badge/contributors-wanted-brightgreen)

Spin the Web is an open-source project for building web portals. It includes WBOL, a language for describing a portal, and Webspinner, a runtime that turns a Webbase into a working site. The project focuses on connecting an organization's content and services with existing systems rather than replacing them.

[Read the project mission](https://github.com/spintheweb/project/blob/main/MISSION.md) and [roadmap](https://github.com/spintheweb/project/blob/main/ROADMAP.md).

---

**Contributions are welcome.** Help with code, design, documentation, testing, or community work is appreciated.

See the [contributing guide](https://github.com/spintheweb/project?tab=contributing-ov-file#), [code of conduct](https://github.com/spintheweb/project?tab=coc-ov-file#), and [governance documents](https://github.com/spintheweb/project/blob/main/GOVERNANCE.md).

---

![Spin the Web Banner](https://raw.githubusercontent.com/spintheweb/.github/main/profile/banner.png)

## Our Workspace

The project is developed across these core repositories, some of which are private:

- **[schemas](https://github.com/spintheweb/schemas)**  
  _WBOL schemas:_ Define the **Webbase Ontology Language (WBOL)**, used to describe portal structure and features.

- **[book](https://github.com/spintheweb/book)**  
  _Documentation:_ A book about WBOL, Webspinner, Studio, and building web portals.

- **[webspinner](https://github.com/spintheweb/webspinner)**  
  _WBOL runtime:_ Reads Webbase models and renders them as working portals, connecting portal elements to data and services. It includes **Spin the Web Studio**, a webbaselet that demonstrates the project's capabilities and serves as a lab for exploring and testing Webspinner. The repository is private; to request access, contact [info@spintheweb.org](mailto:info@spintheweb.org).

- **[webbaselets](https://github.com/spintheweb/webbaselets)** — _Reusable WBOL modules:_ The public collection aims to grow to include business-domain webbaselets such as CRM, ERP, MRP, BPMS, MES, HR, and QC, designed to be linked into portal webbases. Common and Studio remain private in Webspinner.

- **[assistant](https://github.com/spintheweb/assistant)** — _Studio assistant:_ An optional local Ollama assistant for Spin the Web Studio that can suggest limited edits to existing Webbase elements. Developers review changes before saving.

- **[training](https://github.com/spintheweb/training)** — _Assistant training corpus:_ Curated WBOL/WBLL knowledge cards, datasets, and evaluation material used to ground and fine-tune the Studio assistant. The repository is private.

- **[migration](https://github.com/spintheweb/migration)** — _eSite migration:_ Tooling and documentation to migrate legacy KeyVisions eSite (`WBDL` / SQL Server) portals to Spin the Web (`webbase.wbol`, `users.json`, `connectors.json`). The repository is private.

- **[project](https://github.com/spintheweb/project)**  
  _Project information:_ Governance, contributing, and community coordination.

---

## Get Involved

- Visit our website: [spintheweb.org](https://spintheweb.org)
- Visit our labs: [labs.spintheweb.org](https://labs.spintheweb.org)
- Contact us: [info@spintheweb.org](mailto:info@spintheweb.org)
- Learn more in the [Spin the Web book](https://github.com/spintheweb/book).

---

## Selected technologies
- [Node](https://nodejs.org/)
- [Ace Editor](https://ace.c9.io/)
- [Quill](https://quilljs.com/)
- [D3.js](https://d3js.org/)
- [Ollama](https://ollama.com/) (optional, for the local Studio assistant)

*Thanks for taking a look at Spin the Web.*
