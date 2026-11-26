# Security & Stability Considerations (`forensics2rust`)

1. **Read-Only Forensics Guarantee**: Neither the CLI nor the 45-tool MCP server modifies registry hives, event logs, shadow volumes, or artifact sources.
2. **R4 Credential Exclusion**: Zero credential-extraction APIs (`CryptUnprotectData`, `CredEnumerateW`, `VaultEnumerateItems`, `LsaRetrievePrivateData`, plaintext `WLAN` keys) exist anywhere in the workspace (`0` R4 violations verified by `guap-e2e`).
3. **Hostile Evidence Parser Safety**: Core and report crates enforce `#![forbid(unsafe_code)]`; collection crates default to `#![deny(unsafe_code)]`; all binary offsets, decompressed slices (`MAM\x04`), and B-Tree depth are bounds-checked against truncated or adversarial disk images.
4. **Spreadsheet & HTML Sanitization (`guap-export`)**: Neutralizes CSV/TSV formula triggers (`=`, `+`, `-`, `@`, `\t`, `\r`) and embeds strict offline CSP (`default-src 'none'`) in HTML exports.
5. **RDP & Session-0 Stability (`forensics2rust-win32`)**: Zero WebView2, Chromium, or GPU requirements guarantee responsive UI operation over Remote Desktop and elevated Admin consoles, with `ComCtl v6` manifests embedded in binaries and tests.
