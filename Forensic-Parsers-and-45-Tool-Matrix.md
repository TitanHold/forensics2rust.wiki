# Forensic Parsers & 45-Tool Matrix

Every tool in `forensics2rust` operates in live mode on Windows or offline mode against exported artifacts (`--source <PATH>`) using pure-Rust binary parsers where formats allow.

---

## 1. Windows Event Logs (`forensics2rust evtx` — 14 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `evtx all` | `evtx.all` | `FullEventLogView` — all EVTX channels and files |
| `evtx legacy` | `evtx.legacy` | `MyEventViewer` — Application, System, and Security unified view |
| `evtx channels` | `evtx.channels` | `EventLogChannelsView` — EVTX channel metadata and status |
| `evtx sources` | `evtx.sources` | `EventLogSourcesView` — Event Log publishers and provider DLLs |
| `evtx logon` | `evtx.logon` | `WinLogOnView` — Security EID 4624/4634/4647/4625 logon sessions |
| `evtx uptime` | `evtx.uptime` | `TurnedOnTimesView` — System boot/shutdown/unexpected-shutdown events |
| `evtx wifi` | `evtx.wifi` | `WifiHistoryView` — WLAN-AutoConfig connection history |
| `evtx defender` | `evtx.defender` | `WinDefLogView` — Windows Defender Operational log view |
| `evtx timeline` | `evtx.timeline` | `ComputerTimeLine` — cross-channel normalized EVTX timeline |
| `evtx rdp` | `evtx.rdp` | TerminalServices RDP logon/session history |
| `evtx powershell` | `evtx.powershell` | PowerShell script block and module audit log view |
| `evtx process` | `evtx.process` | Security 4688 and Sysmon 1 process creation view |
| `evtx tasks` | `evtx.tasks` | Task Scheduler Operational execution view |
| `evtx usb` | `evtx.usb` | Kernel-PnP and DriverFrameworks USB/PnP event view |

---

## 2. Registry Hives (`forensics2rust hive` — 6 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `hive scan` | `hive.scan` | `RegScanner` — recursive live or offline Registry scanner |
| `hive diff` | `hive.diff` | `RegistryChangesView` — compare snapshots, live hives, or offline `regf` files |
| `hive offline` | `hive.offline` | `OfflineRegistryView` — pure-Rust `regf`/`hbin` key and value browser |
| `hive find` | `hive.find` | `OfflineRegistryFinder` — pure-Rust `regf` deep search |
| `hive export` | `hive.export` | `RegFileExport` — tolerant `regf` to `.reg` (`REGEDIT4`/`5`) exporter |
| `hive watch` | `hive.watch` | `RegFromApp` — ETW Kernel-Registry monitor and `.reg`/`F2RETW01` trace parser |

---

## 3. ESE Databases & SRUM Telemetry (`forensics2rust srum` — 4 Tools)

Pure-Rust Jet/ESE (`0x89ABCDEF`) B-tree & SRUM GUID decoder (with ECC/XOR page support):

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `srum db` | `srum.db` | `ESEDatabaseView` — `MSysObjects` catalog and generic ESE table browser |
| `srum net` | `srum.net` | `NetworkUsageView` — SRUM `{973F5D5C-...}` per-app network usage |
| `srum app` | `srum.app` | SRUM `{D10CA2FE-...}` Application Resource Usage view |
| `srum energy` | `srum.energy` | SRUM `{FEE4E14F-...}` Energy and `{DD6636C4-...}` Network Connectivity view |

---

## 4. Execution, Shell, USB & VSS Artifacts (`forensics2rust artifacts` — 14 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `artifacts activity` | `artifacts.activity` | `LastActivityView` — cross-artifact forensic activity timeline |
| `artifacts prefetch` | `artifacts.prefetch` | `WinPrefetchView` — `MAM\x04` / `SCCA` `.pf` Prefetch parser |
| `artifacts jumplists` | `artifacts.jumplists` | `JumpListsView` — OLE2/CFBF `DestList` and LNK parser |
| `artifacts shellbags` | `artifacts.shellbags` | `ShellBagsView` — `BagMRU` `SHITEMID` PIDL parser |
| `artifacts userassist` | `artifacts.userassist` | `UserAssistView` — ROT13 and 16/72-byte execution counter parser |
| `artifacts muicache` | `artifacts.muicache` | `MUICacheView` — `MuiCache` Registry key parser |
| `artifacts opensave` | `artifacts.opensave` | `OpenSaveFilesView` — `OpenSavePidlMRU` and `LastVisitedPidlMRU` decoder |
| `artifacts recent` | `artifacts.recent` | `RecentFilesView` — `[MS-SHLLINK]` `.lnk` recent files parser |
| `artifacts executed` | `artifacts.executed` | `ExecutedProgramsList` — aggregated execution evidence |
| `artifacts usb-devices` | `artifacts.usb_devices` | `USBDeview` — `USBSTOR`/`USB`/`MountedDevices`/`SetupAPI` inventory |
| `artifacts usb-log` | `artifacts.usb_log` | `USBLogView` — `setupapi.dev.log` and PnP plug/unplug view |
| `artifacts vss` | `artifacts.vss` | `ShadowCopyView` — read-only VSS catalog and shadow copy enumeration |
| `artifacts previous` | `artifacts.previous` | `PreviousFilesRecovery` — read-only shadow-volume browser and safe copy-out restore |
| `artifacts profiles` | `artifacts.profiles` | `UserProfilesView` — `ProfileList` live and offline `SOFTWARE` hive view |

---

## 5. Crash Dumps & Security Posture (`crash` 3 + `posture` 4 = 7 Tools)

| CLI Command | MCP Tool ID | Description |
| :--- | :--- | :--- |
| `crash bsod` | `crash.bsod` | `BlueScreenView` — pure-Rust `MDMP` kernel/BSOD minidump analyzer |
| `crash wer` | `crash.wer` | `AppCrashView` — UTF-16LE / UTF-8 `Report.wer` parser |
| `crash report` | `crash.report` | `WinCrashReport` — user-mode `MDMP` and PE export crash report viewer |
| `posture updates` | `posture.updates` | `WinUpdatesView` — WUA COM and offline `DataStore.edb` update history |
| `posture full-updates` | `posture.full_updates` | `FullUpdatesHistoryView` — `store.db`, `CBS.log`, and `DataStore.edb` history |
| `posture defender-status` | `posture.defender_status` | Windows Defender posture (`MSFT_MpComputerStatus` / Registry) |
| `posture security-center` | `posture.security_center` | Windows `SecurityCenter2` AV/Firewall/AntiSpyware bitmask posture |
