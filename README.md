# Network Notes

**Understand technology. Master how it works.**

Network Notes is an independent technical knowledge library focused on networking, system administration, data center operations, cloud infrastructure, IT security, and artificial intelligence.

It aims to build a structured learning and documentation resource that connects theoretical foundations with practical engineering knowledge.

## Knowledge Domains

| Domain | Description |
|---|---|
| Networking | Computer networks, protocols, network infrastructure, and connectivity |
| System Administration | Operating systems, server management, and system operations |
| Data Center | Data center infrastructure, operations, and hardware |
| Cloud & Infrastructure | Cloud platforms, virtualization, and infrastructure engineering |
| IT Security | Security principles, network defense, and system protection |
| AI & Machine Learning | Artificial intelligence concepts and machine learning technologies |

## Documentation Languages

Documentation is maintained in:

- **English** — primary documentation language.
- **Bahasa Indonesia** — Indonesian learning and reference material.

Technical terminology is retained where appropriate to maintain consistency with industry standards.

## Technology Stack

- [MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [mkdocs-static-i18n](https://github.com/ultrabug/mkdocs-static-i18n)
- Markdown
- Git and GitHub

## Local Development

### Requirements

- Python 3.x
- Git

### Setup

Clone the repository:

```bash
git clone https://github.com/sahuurrr/network-notes.git
cd network-notes
```

Install dependencies:

```bash
pip install mkdocs-material==9.8.2
pip install mkdocs-static-i18n==1.3.1
```

Start the local development server:

```bash
mkdocs serve
```

Open `http://127.0.0.1:8000/` in your browser.

Build the documentation:

```bash
mkdocs build --strict
```

## Repository Structure

```text
network-notes/
├── .github/
│   └── workflows/
├── docs/
│   ├── ai-machine-learning/
│   ├── cloud-infrastructure/
│   ├── data-center/
│   ├── it-security/
│   ├── networking/
│   ├── system-administration/
│   ├── assets/
│   ├── index.en.md
│   └── index.id.md
├── mkdocs.yml
└── README.md
```

## Contribution Guidelines

Contributions that improve technical accuracy, clarity, structure, and learning quality are welcome.

When contributing:

1. Keep technical explanations accurate and verifiable.
2. Prefer structured explanations and practical examples.
3. Use reliable references and provide source attribution.
4. Maintain consistency between English and Indonesian documentation.
5. Validate documentation with `mkdocs build --strict` before submitting changes.

## Project Status

Network Notes is actively evolving. Its documentation is developed progressively, with an emphasis on technical foundations, practical learning, and structured knowledge development.

**Website:** https://notes.glennk.my.id/

**Repository:** https://github.com/sahuurrr/network-notes

## References & Learning Resources

Network Notes uses established technical references and learning resources to support its documentation.

Resources include:

- [Cisco Networking Academy](https://www.netacad.com/) — Networking fundamentals and practical networking concepts.
- [Cisco](https://www.cisco.com/) — Networking technologies, protocols, and infrastructure documentation.
- [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) — CCNA learning materials and networking explanations.
- [IETF RFC Editor](https://www.rfc-editor.org/) — Internet standards and protocol specifications.
- [IEEE](https://www.ieee.org/) — Engineering and networking standards.
- [Telecommunications and Information Engineering resources](https://telkomuniversity.ac.id/) — Academic foundations and telecommunications knowledge.
- [Wikimedia Commons](https://commons.wikimedia.org/) — Supporting diagrams and visual references, with individual image attribution.

References are selected according to their relevance and reliability. Specific articles should cite the sources used to develop their technical explanations.

Network Notes is an independent educational project and is not affiliated with or endorsed by the organizations listed above.