# Snapshot record

- **Snapshot label:** `darktide-1.14.2-2026-12-10`
- **Source:** User-provided ZIP archive generated from a locally maintained extraction workflow.
- **Extraction date:** 2026-12-10 (archive/upload date; exact extraction time not recorded in the archive).
- **Game build:** **1.14.2** (reported by the maintainer; not independently verified from the ZIP metadata).
- **Extractor name/version:** Not encoded in the ZIP metadata. The maintainer reports using their own extraction utility.
- **Included files:** 11,266 Lua files.
- **Excluded files:** No non-Lua files were present in the supplied archive. This does not establish whether the extraction utility excluded any files before packaging.
- **Integrity:** Per-file SHA-256 hashes and byte sizes are in [`manifest.csv`](manifest.csv).

## Refresh checklist

1. Record the exact game build and extraction-tool version before extracting.
2. Preserve the raw extraction output as an immutable snapshot.
3. Generate a new manifest and compare SHA-256 hashes against the previous snapshot.
4. Summarize additions, removals and changed files.
5. Record any skipped or failed files explicitly.
6. Do not describe game-code files as maintainer-authored or assign them an open-source license.
