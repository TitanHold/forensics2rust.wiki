# Workspace Architecture (`forensics2rust`)

`forensics2rust` is a modular **12-crate Cargo workspace** (`edition = "2024"`, MSRV `1.92+`, resolver `2`) layered on **`guap-kit`** (`guap-table`, `guap-export`, `guap-mcp`, `guap-gui-win32`, `guap-gui-iced`).

```mermaid
flowchart LR
    CORE["forensics2rust-core<br/>Provider Registry, Path/Offline Resolution,<br/>Common Table Helpers"]
    EVTX["forensics2rust-evtx<br/>14 EVTX DFIR Views"]
    HIVE["forensics2rust-hive<br/>6 Registry (live/regf/diff/ETW) Tools"]
    SRUM["forensics2rust-srum<br/>4 Pure-Rust ESE/SRUDB Views"]
    ART["forensics2rust-artifacts<br/>14 Prefetch/Shell/USB/VSS Tools"]
    CRASH["forensics2rust-crash<br/>3 MDMP/WER Crash Views"]
    POS["forensics2rust-posture<br/>4 Updates/Defender/SecCenter Views"]
    REP["forensics2rust-report<br/>guap-export Bundling & Custody"]
    MCP["forensics2rust-mcp<br/>45 Read-Only MCP Tools"]
    CLI["forensics2rust-cli<br/>Unified CLI + GUI Launcher"]
    WIN32["forensics2rust-win32<br/>Native WinSafe Virtual List GUI"]
    ICED["forensics2rust-iced<br/>Cross-Platform Iced 0.14 GUI"]

    EVTX --> CORE
    HIVE --> CORE
    SRUM --> CORE
    ART --> CORE
    CRASH --> CORE
    POS --> CORE
    REP --> CORE
    MCP --> CORE
    CLI --> CORE
    CLI --> EVTX
    CLI --> HIVE
    CLI --> SRUM
    CLI --> ART
    CLI --> CRASH
    CLI --> POS
    CLI --> REP
    CLI --> MCP
    WIN32 --> CORE
    WIN32 --> REP
    ICED --> CORE
    ICED --> REP
```

---

## Crate Safety Boundaries

- **Strictly Safe Core, Report, Crash, CLI & MCP (`#![forbid(unsafe_code)]`)**: `forensics2rust-core`, `forensics2rust-crash`, `forensics2rust-report`, `forensics2rust-mcp`, `forensics2rust-cli`, and `forensics2rust-iced` enforce `#![forbid(unsafe_code)]`. `forensics2rust-hive` and `forensics2rust-srum` enforce `#[forbid(unsafe_code)]`.
- **Bounded OS Collection (`#![deny(unsafe_code)]`)**: `forensics2rust-evtx`, `forensics2rust-artifacts`, and `forensics2rust-posture` default to `#![deny(unsafe_code)]` with strictly scoped Win32 API calls for live Windows Event Log / VSS / WMI queries.
- **Native Desktop Host (`forensics2rust-win32`)**: Hosts `guap-gui-win32` with an embedded `Microsoft.Windows.Common-Controls` `6.0.0.0` `app.manifest`.
- **Read-Only MCP & Schema Parity (`forensics2rust-mcp`)**: Pins `PolicyMode::ReadOnlyOnly` across all 45 DFIR views, applies `guap-mcp` pre-execution JSON Schema validation (`-32003` policy checks ahead of `-32602` invalid-params) with dynamic `srum.db` column schemas and union `query`/`sort` types, and advertises `capabilities.experimental.guapRollback = true` while rejecting `guap/rollback` with `-32003`.
