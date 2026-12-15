# `forensics2rust` Project Wiki

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** This project is under active pre-release development; APIs, CLI flags, schemas, and packaging may change without notice.

Welcome to the official documentation hub for **`forensics2rust` (`v0.1.0`)** — a **45-tool pure-Rust, strictly read-only Windows Digital Forensics & Incident Response (DFIR) suite** covering Event Logs (`evtx`), Registry Hives (`hive`), ESE / SRUM telemetry (`srum`), Execution & Shell Artifacts (`artifacts`), Minidump / WER Crashes (`crash`), and Security Posture (`posture`), paired with Dual Native GUIs (`forensics2rust-win32` + `forensics2rust-iced`) and a 45-tool read-only MCP server (`forensics2rust-mcp`).

- **Repository:** <https://github.com/TitanHold/forensics2rust>
- **Ecosystem Hub:** <https://guap.ca/forensics2rust/>
- **Current Version:** `0.1.0` (`Rust 2024 Edition`, 12 crates, integrated with `guap-kit`)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-ff37`)**: [Forensics2Rust v1 Alpha (2026.12.15-ff37)](https://github.com/TitanHold/forensics2rust/releases/tag/2026.12.15-ff37) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`forensics2rust-win32.exe`) | Cross-Platform Iced 0.14 (`forensics2rust-iced`) |
| :---: | :---: |
| ![forensics2rust Win32 GUI](https://raw.githubusercontent.com/TitanHold/forensics2rust/main/docs/screenshots/forensics2rust-win32.png) | ![forensics2rust Iced GUI](https://raw.githubusercontent.com/TitanHold/forensics2rust/main/docs/screenshots/forensics2rust-iced.png) |
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Strictly Read-Only DFIR Guarantee:** Every CLI view and all 45 MCP tools are strictly read-only (`readOnlyHint: true`, zero mutating endpoints). `forensics2rust-mcp` enforces pre-execution JSON Schema validation (`-32602` after `-32003` policy checks; supporting dynamic `srum.db` columns and union `query`/`sort` schemas) and advertises `capabilities.experimental.guapRollback = true` while permanently failing `guap/rollback` closed with `-32003` (`ReadOnlyOnly`).
2. **Live Windows Triage + Offline Image Parity:** Run seamlessly against the live Windows host *or* offline mounted images / triage directories via `--source <PATH>` (`--offline`).
3. **Zero Heavy Runtimes & Virtualized RDP Performance:** No Electron, WebView2, or .NET required; native Win32 virtual `SysListView32` (`LVS_OWNERDATA`) renders large EVTX/Registry datasets over RDP without GPU acceleration, while `forensics2rust-iced` runs identically on Windows and Linux.
4. **Tamper-Evident Evidence Outputs:** Supports 7 `guap-export` formats (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown`) with automatic CWE-1236 formula neutralization and dual SHA-256 + SHA-512 Merkle `CustodyManifest` generation (`--custody`).

---

## Wiki Directory

- **[Architecture](Architecture)** — 12-crate workspace DAG (`core`, `evtx`, `hive`, `srum`, `artifacts`, `crash`, `posture`, `report`, `mcp`, `cli`, `win32`, `iced`) and `guap-kit` integration.
- **[Forensic Parsers & 45-Tool Matrix](Forensic-Parsers-and-45-Tool-Matrix)** — Deep dive into EVTX chunks, `regf`/`hbin` hives, Jet/ESE `SRUDB.dat`, `MAM\x04`/`SCCA` Prefetch, ShellBags/LNK/JumpLists, MDMP/WER, and Windows Posture.
- **[CLI Reference](CLI-Reference)** — Global query/export flags (`--source`, `--filter`, `--sort`, `--columns`, `--limit`, `--offset`, `--custody`) and all subcommands (`evtx`, `hive`, `srum`, `artifacts`, `crash`, `posture`, `export`, `diff`, `list`, `diag`, `mcp`, `gui`).
- **[Dual-GUI Guide (Win32 & Iced)](Dual-GUI-Guide)** — `forensics2rust-win32` and `forensics2rust-iced` usage and panes.
- **[GUI Framework Decision & Comparison](GUI-Framework-Decision-and-Comparison)** — Tradeoffs between WinSafe Win32 and Iced `0.14`.
- **[MCP Server Guide](MCP-Server-Guide)** — JSON-RPC 2.0 `stdio` setup (`2024-11-05`) and all 45 read-only MCP tool schemas.
- **[Reports & Forensic Exports](Reports-and-Forensic-Exports)** — 7 export formats, `TableTextCompare` offline diffs, and Merkle `CustodyManifest`.
- **[Validation Rules & Status Codes](Validation-Rules-and-Status-Codes)** — Malformed artifact diagnostics, read-only boundary checks, and CLI exit codes.
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Rust toolchain setup, offline workspace builds, and `guap-e2e` M6 verification.
- **[Security & Stability](Security-and-Stability)** — `#![forbid(unsafe_code)]` / `#![deny(unsafe_code)]` parser hardening, read-only guarantee, and CSP/CSV safety.
