# MCP Server Guide (`forensics2rust-mcp`)

`forensics2rust-mcp` exposes all **45 DFIR views** over newline-delimited **JSON-RPC 2.0 `stdio` (`2024-11-05`)** via `guap-mcp`, accessible either via `forensics2rust mcp` or the standalone **`forensics2rust-mcp`** executable (one of the suite's 4 shipped binaries alongside `forensics2rust`, `forensics2rust-win32`, and `forensics2rust-iced`). Every single endpoint is **strictly read-only** (`readOnlyHint: true`, zero mutating endpoints exist in the suite).

---

## 1. Client Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "forensics2rust": {
      "command": "forensics2rust-mcp",
      "args": []
    }
  }
}
```

Inspect the complete JSON Schema manifest directly from either binary:

```powershell
forensics2rust-mcp --tools
# or via the unified CLI
forensics2rust mcp --tools
```

All internal diagnostics are written strictly to `stderr` so `stdout` carries valid JSON-RPC 2.0 frames only.

---

## 2. Registered Read-Only MCP Tools (`45` Total, `ro=45, mut=0`)

| Family | Count | Tool IDs |
| :--- | :---: | :--- |
| **`evtx.*`** | 14 | `evtx.all`, `evtx.channels`, `evtx.defender`, `evtx.legacy`, `evtx.logon`, `evtx.powershell`, `evtx.process`, `evtx.rdp`, `evtx.sources`, `evtx.tasks`, `evtx.timeline`, `evtx.uptime`, `evtx.usb`, `evtx.wifi` |
| **`hive.*`** | 6 | `hive.diff`, `hive.export`, `hive.find`, `hive.offline`, `hive.scan`, `hive.watch` |
| **`srum.*`** | 4 | `srum.app`, `srum.db`, `srum.energy`, `srum.net` |
| **`artifacts.*`** | 14 | `artifacts.activity`, `artifacts.executed`, `artifacts.jumplists`, `artifacts.muicache`, `artifacts.opensave`, `artifacts.prefetch`, `artifacts.previous`, `artifacts.profiles`, `artifacts.recent`, `artifacts.shellbags`, `artifacts.usb_devices`, `artifacts.usb_log`, `artifacts.userassist`, `artifacts.vss` |
| **`crash.*`** | 3 | `crash.bsod`, `crash.report`, `crash.wer` |
| **`posture.*`** | 4 | `posture.defender_status`, `posture.full_updates`, `posture.security_center`, `posture.updates` |
