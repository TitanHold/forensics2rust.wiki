# Dual-GUI Guide (`forensics2rust-win32` & `forensics2rust-iced`)

`forensics2rust` pairs an ultra-lightweight native Windows interface with a cross-platform Iced interface backed by **`guap-gui-win32`** and **`guap-gui-iced`**:

| Surface | `forensics2rust-win32` | `forensics2rust-iced` |
| :--- | :--- | :--- |
| **UI Technology** | Native Win32 Common Controls (`winsafe` + `LVS_OWNERDATA`) | `iced 0.14` (`wgpu` + `tiny-skia` software fallback) |
| **Platforms** | Windows (`x86_64`) | Windows, Linux, macOS |
| **RDP / Elevated Admin Safety** | 100% GDI / ComCtl v6 — zero GPU, WebView2, or Electron overhead | Software rasterization (`tiny-skia`) when GPU unavailable |
| **Navigation** | Grouped DFIR catalog (`evtx`, `hive`, `srum`, `artifacts`, `crash`, `posture`) across all 45 views | Category/tool switcher with pagination & dark/light theme |
| **Filtering & Sorting** | Live `GuapQuery` expression bar + sortable virtual `SysListView32` headers | `IcedDataGrid` filter bar + multi-column sorting |
| **Evidence Source** | Toggle seamlessly between live host triage and `--source` offline evidence directory | Pick offline `.evtx`, `regf`, `SRUDB.dat`, `.pf`, or `MDMP` directories/files |
| **Inspector & Export** | Structured detail JSON + raw hex dump pane; 7-format `guap-export` + Merkle custody export | Detail JSON + hex viewer with CSV/TSV/JSON/JSONL/HTML/HTML-V/Markdown export |

---

## Launching the Desktop Consoles

```powershell
# Launch platform default GUI (forensics2rust-win32 on Windows; forensics2rust-iced on Linux/macOS)
forensics2rust gui

# Launch Iced explicitly on Windows
forensics2rust gui --iced
```
