# Forensic Parsers & 45-Tool Matrix

Every tool in `forensics2rust` operates in live mode on Windows or offline mode against exported artifacts (`--source <PATH>`) using pure-Rust binary parsers where formats allow.

---

## 1. Windows Event Logs (`forensics2rust evtx` — 14 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `evtx all` | `evtx.all` | Full Windows Event Log viewer across `.evtx` files/directories and live channels |
| `evtx legacy` | `evtx.legacy` | Unified Application, System, and Security classic event viewer |
| `evtx channels` | `evtx.channels` | EVTX channel metadata, retention mode, and log status |
| `evtx sources` | `evtx.sources` | Event Log publishers, GUIDs, and provider message DLL mappings |
| `evtx logon` | `evtx.logon` | Security EID 4624/4634/4647/4625 logon/logoff session reconstruction |
| `evtx uptime` | `evtx.uptime` | System boot, shutdown, and unexpected-shutdown uptime windows |
| `evtx wifi` | `evtx.wifi` | `WLAN-AutoConfig` Operational Wi-Fi connection history |
| `evtx defender` | `evtx.defender` | Windows Defender Operational detection and remediation events |
| `evtx timeline` | `evtx.timeline` | Cross-channel normalized chronological EVTX timeline |
| `evtx rdp` | `evtx.rdp` | `TerminalServices` RDP logon and session connection history |
| `evtx powershell` | `evtx.powershell` | PowerShell ScriptBlock and module execution audit events |
| `evtx process` | `evtx.process` | Security EID 4688 and Sysmon EID 1 process creation timeline |
| `evtx tasks` | `evtx.tasks` | Task Scheduler Operational job registration & execution log |
| `evtx usb` | `evtx.usb` | `Kernel-PnP` and `DriverFrameworks` USB/PnP device events |

---

## 2. Registry Hives (`forensics2rust hive` — 6 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `hive scan` | `hive.scan` | Recursive live Registry or offline hive pattern scanner |
| `hive diff` | `hive.diff` | Compare Registry snapshots, live hives, or offline `regf` files |
| `hive offline` | `hive.offline` | Pure-Rust `regf`/`hbin` key and value hive browser |
| `hive find` | `hive.find` | Pure-Rust deep value/key search across offline `regf` hives |
| `hive export` | `hive.export` | Tolerant `regf` to `.reg` (`REGEDIT4`/`5`) exporter |
| `hive watch` | `hive.watch` | ETW `Kernel-Registry` monitor and `.reg`/`F2RETW01` trace parser |

---

## 3. ESE Databases & SRUM Telemetry (`forensics2rust srum` — 4 Tools)

Pure-Rust Jet/ESE (`0x89ABCDEF`) B-tree & SRUM GUID decoder (with ECC/XOR page support):

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `srum db` | `srum.db` | `MSysObjects` catalog and generic Jet/ESE table browser |
| `srum net` | `srum.net` | SRUM `{973F5D5C-...}` per-application network usage telemetry |
| `srum app` | `srum.app` | SRUM `{D10CA2FE-...}` Application Resource Usage telemetry |
| `srum energy` | `srum.energy` | SRUM `{FEE4E14F-...}` Energy and `{DD6636C4-...}` Network Connectivity telemetry |

---

## 4. Execution, Shell, USB & VSS Artifacts (`forensics2rust artifacts` — 14 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `artifacts activity` | `artifacts.activity` | Cross-artifact forensic activity timeline |
| `artifacts prefetch` | `artifacts.prefetch` | `MAM\x04` / `SCCA` `.pf` Prefetch execution parser |
| `artifacts jumplists` | `artifacts.jumplists` | OLE2/CFBF `DestList` and LNK Jump List parser |
| `artifacts shellbags` | `artifacts.shellbags` | `BagMRU` `SHITEMID` PIDL folder-navigation parser |
| `artifacts userassist` | `artifacts.userassist` | ROT13 and 16/72-byte `UserAssist` execution counter parser |
| `artifacts muicache` | `artifacts.muicache` | `MuiCache` Registry application name extractor |
| `artifacts opensave` | `artifacts.opensave` | `OpenSavePidlMRU` and `LastVisitedPidlMRU` dialog MRU decoder |
| `artifacts recent` | `artifacts.recent` | `[MS-SHLLINK]` `.lnk` recent files link parser |
| `artifacts executed` | `artifacts.executed` | Aggregated executed-programs forensic evidence |
| `artifacts usb-devices` | `artifacts.usb_devices` | `USBSTOR`/`USB`/`MountedDevices`/`SetupAPI` device inventory |
| `artifacts usb-log` | `artifacts.usb_log` | `setupapi.dev.log` and PnP plug/unplug event log |
| `artifacts vss` | `artifacts.vss` | Read-only Volume Shadow Copy catalog enumeration |
| `artifacts previous` | `artifacts.previous` | Read-only shadow-volume browser and safe copy-out restore |
| `artifacts profiles` | `artifacts.profiles` | `ProfileList` live and offline `SOFTWARE` hive profile view |

---

## 5. Crash Dumps & Security Posture (`crash` 3 + `posture` 4 = 7 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `crash bsod` | `crash.bsod` | Pure-Rust `MDMP` kernel/BSOD minidump analyzer |
| `crash wer` | `crash.wer` | UTF-16LE / UTF-8 Windows Error Reporting (`Report.wer`) parser |
| `crash report` | `crash.report` | User-mode `MDMP` and PE export crash report viewer |
| `posture updates` | `posture.updates` | WUA COM and offline `DataStore.edb` Windows Update history |
| `posture full-updates` | `posture.full_updates` | `store.db`, `CBS.log`, and `DataStore.edb` full update history |
| `posture defender-status` | `posture.defender_status` | Windows Defender posture (`MSFT_MpComputerStatus` / Registry) |
| `posture security-center` | `posture.security_center` | Windows `SecurityCenter2` AV/Firewall/AntiSpyware bitmask posture |
