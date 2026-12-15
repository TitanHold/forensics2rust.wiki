# Building, Testing & CI/CD (`forensics2rust`)

## Prerequisites

- **Rust `1.89+`** (`edition = "2024"`, workspace resolver `2`).
- **`guap-kit` Sibling Workspace**: Checked out at `../guap-kit` alongside `forensics2rust`.

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

---

## Building & Testing Commands

```powershell
# Format & lint checks
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --offline -- -D warnings

# Offline workspace check & tests
cargo check --workspace --offline
cargo test --workspace --offline

# Generate MCP schema & verify CLI help (via unified CLI or standalone forensics2rust-mcp binary)
cargo run --offline -p forensics2rust-cli -- list
cargo run --offline -p forensics2rust-cli -- mcp --tools
cargo run --offline -p forensics2rust-mcp -- --tools
```

Release builds emit **4 binaries**: `forensics2rust`, `forensics2rust-win32`, `forensics2rust-iced`, and standalone `forensics2rust-mcp`.

## Cross-Workspace E2E & R4 Gate

From the sibling `guap-e2e` repository:

```powershell
cargo run --offline --bin guap-e2e -- --all --r4-check --target forensics2rust --json
```

---

## GitHub Actions CI, CodeQL & Policy G10 Releases

- **`.github/workflows/ci.yml`**: Cross-platform CI (`ubuntu-latest`, `windows-latest`) running `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test --workspace`, release builds, and `cargo-deny` (`advisories bans licenses sources`).
- **`.github/workflows/codeql.yml`**: Automated GitHub CodeQL static security scanning covering Rust source code and GitHub Actions workflows on pushes, pull requests, and weekly schedules.
- **`.github/workflows/release.yml`**: Multi-target release pipeline governed by **GUAP Policy G10** (`YYYY.MM.DD-<h4 >` UTC date + 4-character lowercase commit SHA Git tags; Cargo SemVer `YYYY.M.D+<h4 >`) with protected `release-approval` environments, MSVC CFG + `/CETCOMPAT` hardening, `SBOM-crates.txt`, and `SHA256SUMS.txt`.
