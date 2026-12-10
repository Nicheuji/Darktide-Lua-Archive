# Darktide Lua Archive

An independently extracted, locally maintained archive of Lua files from **Warhammer 40,000: Darktide**.

> **Scope:** This repository records an extraction snapshot and its provenance. It is not an official Fatshark repository, a game source release, or a claim of authorship over Darktide's underlying code.

## Snapshot at a glance

| Field | Value |
|---|---:|
| Snapshot date | 2026-12-10 |
| Game build | **1.14.2** (reported by the maintainer; not independently verified from the ZIP metadata) |
| Files | 11,266 |
| File type | `.lua` only |
| Extracted size | 197,666,806 bytes (about 188.5 MiB) |
| Top-level directories | `content/`, `core/`, `dialogues/`, `scripts/` |
| Extraction-tool version | Not recorded in the supplied archive |

The file-level SHA-256 values and byte sizes are recorded in [`docs/manifest.csv`](docs/manifest.csv). Directory notes are in [`docs/STRUCTURE.md`](docs/STRUCTURE.md). The snapshot record is in [`docs/SNAPSHOT.md`](docs/SNAPSHOT.md).

## Repository layout

```text
.
├── content/       # Extracted content-related Lua files
├── core/          # Core Lua files
├── dialogues/     # Dialogue Lua files, including generated dialogue data
├── scripts/       # Gameplay and system Lua files
└── docs/
    ├── manifest.csv
    ├── SNAPSHOT.md
    └── STRUCTURE.md
```

The original paths are preserved. Files have not been renamed or reorganized into a new hierarchy.

## Extraction provenance

This snapshot was generated independently by the repository maintainer from their own local Darktide installation, using a separately maintained extraction utility. The maintainer reports that the source installation was running game build **1.14.2** at the time of extraction. The build identifier is not embedded in the supplied ZIP metadata, so this version is recorded as maintainer-reported rather than independently verified by the archive.

The archive supplied for this snapshot contained 11,266 Lua files under the four directories listed above.

No extracted files were taken from [Aussiemon's Darktide-Source-Code repository](https://github.com/Aussiemon/Darktide-Source-Code). That project was consulted as a community reference for the general idea of making extracted game-code files navigable. This repository has its own name, documentation, provenance record, manifest and maintenance approach. It is not affiliated with or endorsed by Aussiemon or Fatshark.

## Snapshot maintenance

For each later extraction, record the exact game build, extraction-tool version, extraction date, and any exclusions. Keep each snapshot distinguishable rather than silently replacing files. Compare file hashes to identify additions, removals and changed files. See [docs/SNAPSHOT.md](docs/SNAPSHOT.md) for the update checklist.

## Rights and permitted use

Darktide and its underlying game code are the property of their respective rights holders. The fact that this snapshot was independently extracted does **not** make the extracted game code the maintainer's original work or transfer ownership of it.

Before making this repository public or authorizing others to redistribute or reuse its contents, confirm that the distribution is permitted by the applicable game terms and law, or obtain permission from the relevant rights holder. Do not assume that the maintainer's extraction process grants redistribution rights.

No open-source license is granted for the extracted game files. This repository intentionally does not include an MIT, GPL, Apache or other license that could be misread as relicensing third-party game code. The maintainer's original documentation and manifest are separate from the extracted game files and do not change the rights in those files.

## Disclaimer

Warhammer 40,000: Darktide is a third-party game. All game names and related rights belong to their respective owners. This is an independent community archive and is not an official source release.
