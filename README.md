![Chinonso Ani profile banner](assets/banner.svg)

**Chinonso Ani (CipherChi)** · Enugu, Nigeria

[LinkedIn](https://www.linkedin.com/in/sabastine-ani-6a8448272/) · [Website](https://www.chinetpulse.com)

## Profile

BSc Computer Science, University of Nigeria. I work on security tooling and SvelteKit website delivery, and I'm interested in CTFs, QA, and bug testing.

## Core areas

| Security | Web & mobile delivery | Platform & tooling |
| --- | --- | --- |
| `Python` · `FastAPI` · `Rust` · `Go` | `SvelteKit` · `TypeScript` · `React` · `Flutter` · `Dart` · `Supabase` | `Docker` · `PostgreSQL` · `GitHub Actions` · `Playwright` · `Vite` |

## Featured projects

### ChineScan

A local-first security-assessment workstation with authenticated workflows for code assessment, log analysis, static malware triage, and reporting and evidence management.

Known limitations: some host-level isolation (Linux cgroups and Landlock, Windows AppContainer), firewall enforcement, and full crash/restart acceptance still need suitable hosts and privileges. Scanner profiles that depend on an unverified control stay unavailable.

`Python` · `FastAPI` · `React` · `TypeScript` · `Rust` · `SQLite` · `PostgreSQL`

[Repository](https://github.com/ChiNetPulse/ChiNeScan)

### ARTEX

A fork of [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), an autonomous security-testing harness. The documented source base is [RuoJi6/ARTEX](https://github.com/RuoJi6/ARTEX) v0.3.15. Licensed AGPL-3.0, as upstream.

`Go` · `Docker` · `Docker Compose` · `Node.js` · `Playwright`

My changes add a source-built container image and Compose deployment, bind the console to loopback, leave the proxy port unpublished, pin base images, and add build checks.

The container still runs as root with Docker's default capabilities, so this is not a least-privilege runtime.

[Repository](https://github.com/CipherChi/ARTEX) · [Change set](https://github.com/CipherChi/ARTEX/commit/f7c7772faf612b6c854a8ac1f1e04975a1f05750)

## Selected experience

- Contributed to website delivery for a SvelteKit site with a protected admin area, Supabase integration, tests, and CI.
- Contributed to a second SvelteKit website with smoke checks, accessibility and security workflows, and build checks. Its API and deployment are planned and have not been built.
