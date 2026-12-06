# x64Dump 1.3.1 beta verification

Verified on the Windows x64 development machine on 2026-12-06.

## Fresh checks

- WinUI and CLI self-contained Release publishing completed using the existing pinned dependencies.
- Native launcher compilation completed with MSVC.
- The package was created separately from source; CLI `--help` returned success and the expected beta command list.
- The packaged launcher started the WinUI application; the window was responsive, identified itself as x64Dump 1.3.1 beta, exposed capture controls to UI Automation, and closed normally.
- `tests/X64Dump.Checks` completed **267 checks**, all passing. The count varies with the controlled process's enumerated regions; this is the observed count, not the previous session's count.
- Those checks covered all four capture modes, diagnostic DMPs, inventories, stored/raw/decoded hashes, Gzip splitting, bounded previews, saved address resolution, archive round trips, traversal rejection, cancellation, partial budgets, pause/resume, PID identity, mode filters, managed C# output, native syntax/instruction budgets, and CSV neutralization.
- The deliberately repetitive fixture produced 41,938,944 raw bytes versus 405,507 stored Gzip bytes. This is fixture-specific, not a game-memory compression guarantee.

## Packaging notes

The original build script's custom output destination needed its parent directory created first. The completed staging output was then moved and archived; the failed move was not reported as a successful package. The source is preserved unchanged, including the build script. Create the parent of a custom `-OutputDirectory` before running it, or use the normal `build.cmd` destination.

The package includes its runtime, dependency license files, and third-party notices. The included older README describes the 1.1 baseline; CHANGELOG.md and FEATURES.json describe the beta additions. GUI end-to-end capture interactions were not rerun during this backup task; the fresh capture-engine suite and launcher/window smoke test are separate observations.

## Not verified

Clean-machine deployment; code signing; arbitrary protected processes or games; x86 targets; screen readers; screenshot-based visual review; mixed-DPI or 150%/200% scaling. No universal deobfuscation, original C++ source reconstruction, or protection bypass is claimed.

## Local cleanup backup

Development source and its byte-verified fresh clone are stored in the private development repository. Original local builds, intermediates, test captures, and app settings are preserved in a separate private release asset with a per-file SHA-256 manifest. Windows-managed crash report directories were found, but their contents were inaccessible without elevation; these are not claimed backed up or deleted. No chats or chat exports are included in the published backup.

App settings referenced a Discord capture whose OneDrive directory enumerated empty during this task. Missing capture contents could not be backed up and are not claimed to have been preserved.
