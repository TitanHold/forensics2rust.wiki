# Validation Rules & Status Codes (`forensics2rust`)

## 1. Artifact Parsing & Missing/Corrupt Handling

`forensics2rust` never panics on truncated, malformed, or hostile forensic artifacts:
- **Graceful Degradation**: Truncated `.evtx`, `regf`/`hbin`, ESE `SRUDB.dat`, `.pf`, `.lnk`, `MDMP`, or UTF-16LE `Report.wer` files return structured error diagnostics or empty/partial tables without crashing CLI pipelines.
- **Filter / Sort Validation**: Invalid `--filter` (`GetNirQuery`) syntax or unknown `--sort` column identifiers fail early with clear stderr errors and non-zero exit status rather than silently ignoring filter constraints.
- **Permission & Platform Fallbacks**: Running Windows live-only collectors (e.g., Security EVTX without admin rights or VSS/WMI on non-Windows hosts) returns structured capability diagnostics or points to `--source <PATH>` offline mode (`forensics2rust diag`).

---

## 2. MCP JSON-RPC 2.0 Error Codes

| Code | Meaning |
| :--- | :--- |
| `-32700` | Parse error (invalid JSON frame on `stdio`) |
| `-32601` | Method not found or unregistered tool name |
| `-32602` | Invalid parameters (e.g., missing required arguments or malformed types) |
| **`0` (CLI Exit)** | Tool/export succeeded cleanly |
| **Non-Zero Exit** | Structured I/O, query syntax, or corrupt artifact failure |
