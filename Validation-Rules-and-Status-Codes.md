# Validation Rules & Status Codes (`forensics2rust`)

## 1. Artifact Parsing & Missing/Corrupt Handling

`forensics2rust` never panics on truncated, malformed, or hostile forensic artifacts:
- **Graceful Degradation**: Truncated `.evtx`, `regf`/`hbin`, ESE `SRUDB.dat`, `.pf`, `.lnk`, `MDMP`, or UTF-16LE `Report.wer` files return structured error diagnostics or empty/partial tables without crashing CLI pipelines.
- **Filter / Sort Validation**: Invalid `--filter` (`GuapQuery`) syntax or unknown `--sort` column identifiers fail early with clear stderr errors and non-zero exit status rather than silently ignoring filter constraints.
- **Permission & Platform Fallbacks**: Running Windows live-only collectors (e.g., Security EVTX without admin rights or VSS/WMI on non-Windows hosts) returns structured capability diagnostics or points to `--source <PATH>` offline mode (`forensics2rust diag`).

---

## 2. MCP JSON-RPC 2.0 Error Codes & Schema Parity

- **Pre-Execution Schema Validation & Precedence**: Policy checks (`-32003` `SAFETY REFUSAL`) execute **before** JSON Schema validation (`-32602` `Invalid params`). Because `forensics2rust-mcp` pins `PolicyMode::ReadOnlyOnly` with zero mutating tools, any `guap/rollback` request fails closed with `-32003` (even though `initialize` advertises `capabilities.experimental.guapRollback = true`).
- **Dynamic `srum.db` & Union `query`/`sort` Schemas**: `srum.db` omits static column enums so dynamic `table_name` columns validate cleanly; all other 44 tools enforce static column enums, `query` accepts `["string", "object"]`, `sort` accepts `["string", "array"]`, `offset >= 0`, `limit >= 1`, and unknown keys fail with `-32602`.

| Code | Meaning |
| :--- | :--- |
| `-32003` | `SAFETY REFUSAL` (e.g., `guap/rollback` rejected under permanent `ReadOnlyOnly` posture, evaluated before `-32602`) |
| `-32700` | Parse error (invalid JSON frame on `stdio`) |
| `-32601` | Method not found or unregistered tool name |
| `-32602` | Invalid parameters (missing/unknown arguments, out-of-range `limit`/`offset`, invalid column enum, or malformed `query`/`sort` type) |
| **`0` (CLI Exit)** | Tool/export succeeded cleanly |
| **Non-Zero Exit** | Structured I/O, query syntax, or corrupt artifact failure |
