# GUI Framework Decision & Comparison

To serve both **incident responders working over elevated Windows Server RDP/VM consoles** and **forensic analysts examining Windows disk images on Linux (macOS currently unsupported) workstations**, `forensics2rust` pairs two native pure-Rust GUIs sharing the exact same backend (`forensics2rust-core`, `guap-table`, `guap-export`):

1. **`forensics2rust-win32` (`guap-gui-win32`)**: Built on Win32 Common Controls (`ComCtl v6` + virtual `SysListView32` `LVS_OWNERDATA`). Avoids Chromium/WebView2 memory spikes, DLL surface area, and WDDM/GPU acceleration failures in Session 0 / WinPE / RDP environments.
2. **`forensics2rust-iced` (`guap-gui-iced`)**: Built on `iced 0.14` (`wgpu` with automatic `tiny-skia` CPU fallback). Enables full offline inspection of Windows `.evtx`, `regf`, `SRUDB.dat`, `.pf`, `.lnk`, `MDMP`, and `.wer` artifacts natively on Linux (macOS currently unsupported) without Wine or VMs.

| Criterion | WinSafe Win32 (`forensics2rust-win32`) | Iced `0.14` (`forensics2rust-iced`) |
| :--- | :--- | :--- |
| **Cold Startup & Idle RAM** | Sub-second, minimal native Win32 footprint | Lightweight pure-Rust binary |
| **Virtualization (`25k+` EVTX rows)** | Native OS `LVS_OWNERDATA` virtualization | Paginated `IcedDataGrid` |
| **OS Coverage** | Windows | Windows, Linux |
| **ComCtl v6 Manifest** | Embedded `6.0.0.0` `app.manifest` via `build.rs` | N/A |
