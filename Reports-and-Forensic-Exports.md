# Reports & Forensic Exports (`forensics2rust-report`)

`forensics2rust-report` connects all 45 tabular providers to **`guap-export`** for deterministic, tamper-evident deliverables.

---

## 1. Seven Deterministic Export Formats (`-f` / `--format`)

| Format | Flag | Features |
| :--- | :--- | :--- |
| Terminal Table | `--format table` *(default)* | Readable aligned columns for interactive triage |
| CSV | `--format csv` | RFC-4180 compliant + CWE-1236 formula neutralization (`=`, `+`, `-`, `@`, `\t`, `\r`) |
| TSV | `--format tsv` | Tab-separated + formula neutralization |
| JSON / JSONL | `--format json` \| `jsonl` | Machine-readable arrays or line-delimited JSON objects |
| HTML / Vertical HTML | `--format html` \| `html-vertical` | Standalone air-gapped HTML with strict `default-src 'none'` CSP |
| Markdown | `--format markdown` | Pipe-escaped GitHub-Flavored Markdown tables |

---

## 2. Batch Exports & Merkle Chain-of-Custody (`export` & `--custody`)

```powershell
# Export an offline bundle across a category or single tool with SHA-256/SHA-512 Merkle custody
forensics2rust evtx logon --source .\evidence\evtx --format jsonl -o .\out\logon.jsonl --custody .\out\custody.json
forensics2rust export --source .\evidence --out .\bundle_out --custody .\bundle_out\custody_manifest.json
```

`CustodyManifest` records dual **SHA-256** and **SHA-512** digests per generated artifact plus a balanced binary Merkle root hash.

## 3. Baseline vs. Target Diffing (`forensics2rust diff`)

`forensics2rust diff` runs `guap_table::TableTextCompare` across two offline snapshots of any tool to report **`Added`**, **`Removed`**, **`Modified`**, and **`Unchanged`** entries with strict primary-key duplicate rejection.
