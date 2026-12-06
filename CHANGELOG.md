# x64Dump 1.3.1 beta

## Release scope

100 functional additions/settings/engineering changes and 32 UI changes relative to 1.1.0.
These are granular, auditable changes—not 100 independent subsystems or promises of complete source recovery.
Some options are intentionally bounded. Read VERIFICATION.md for what actually ran and remaining gaps.

## Functional changes

- **F001** Streaming Gzip memory storage, enabled by default in new GUI/CLI profiles. ([implementation](src/x64Dump.Core/MemoryOutput.cs))
- **F002** Fast, balanced or smallest compression presets. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F003** Configurable 64–4096 KiB read chunks. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F004** Reusable pooled bulk-read buffers instead of per-range large allocations. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F005** Pooled fallback-page buffers, cleared on return. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F006** Address-labelled memory file splitting with configurable logical file cap. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F007** Inclusive start-VA capture bound. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F008** Exclusive end-VA capture bound. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F009** Minimum raw-region size filter. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F010** Maximum raw-region size filter. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F011** Explicit raw range-count budget. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F012** Wall-clock capture time budget with retained Partial report. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F013** Page fallback independently configurable in each mode. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F014** Bounded 0–3 failed-page retry setting. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F015** Inventory/analysis-only pipelines with memory output disabled. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F016** Module-name/path inclusion substring. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F017** Module-name/path exclusion substring. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F018** Main-module-only analysis selection. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F019** Analysis module-count budget. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F020** Analysis input-file size budget. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F021** Managed C# stage selectable in every capture mode. ([implementation](src/x64Dump.Core/PeAnalysis.cs))
- **F022** Native assembly stage selectable in every capture mode. ([implementation](src/x64Dump.Core/PeAnalysis.cs))
- **F023** Per-module native instruction budget and visible truncation marker. ([implementation](src/x64Dump.Core/AnalysisOutput.cs))
- **F024** Intel, NASM and MASM assembly syntax selection. ([implementation](src/x64Dump.Core/AnalysisOutput.cs))
- **F025** Optional native instruction-byte column. ([implementation](src/x64Dump.Core/AnalysisOutput.cs))
- **F026** Buffered native code reader instead of whole-section byte arrays. ([implementation](src/x64Dump.Core/AnalysisOutput.cs))
- **F027** Managed source written through TextWriter without an extra whole-source string. ([implementation](src/x64Dump.Core/AnalysisOutput.cs))
- **F028** Reduced 200,000-character managed/native preview limit. ([implementation](src/x64Dump.App/MainWindow.Decompiler.cs))
- **F029** Independently enabled ASCII extraction. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F030** Independently enabled basic-Latin UTF-16LE extraction. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F031** Configurable minimum printable string length. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F032** Configurable long-string segment length. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F033** String output record-count budget. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F034** String scan-byte budget independent of memory capture. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F035** String-contains output filter. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F036** Optional regular-expression string filter. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F037** Case-sensitive or insensitive string-filter mode. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F038** Unique text/encoding string-segment filtering. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F039** 100 ms regex match timeout with explicit extraction warning. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F040** Bounded string deduplication cache. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F041** URL/path/text classification for extracted strings. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F042** Optional string CSV output. ([implementation](src/x64Dump.Core/StringScanner.cs))
- **F043** Optional memory-map CSV output. ([implementation](src/x64Dump.Core/ReportFiles.cs))
- **F044** Optional module-inventory CSV output. ([implementation](src/x64Dump.Core/ReportFiles.cs))
- **F045** Offline HTML report with relative artifact links. ([implementation](src/x64Dump.Core/ReportFiles.cs))
- **F046** Artifact catalog with file types, sizes, addresses and available hashes. ([implementation](src/x64Dump.Core/ReportFiles.cs))
- **F047** Independent uncompressed-content SHA-256. ([implementation](src/x64Dump.Core/MemoryOutput.cs))
- **F048** Stored-byte SHA-256 generated during writing, without rereading raw files. ([implementation](src/x64Dump.Core/MemoryOutput.cs))
- **F049** Independent content-hash and stored-hash toggles. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F050** Logical-byte versus compressed stored-byte accounting. ([implementation](src/x64Dump.Core/Models.cs))
- **F051** Whole-pipeline elapsed seconds and read-throughput measurement. ([implementation](src/x64Dump.Core/Models.cs))
- **F052** Memory, analysis and diagnostic-DMP stage timing records. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F053** Periodic rather than per-artifact full-report checkpoints. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F054** Image-backed raw-memory scope. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F055** Mapped raw-memory scope. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F056** Writable readable raw-memory scope. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F057** Private-executable raw-memory scope. ([implementation](src/x64Dump.Core/CaptureEngine.cs))
- **F058** Cooperative pause/resume between reads and analysis modules. ([implementation](src/x64Dump.Core/CaptureTuning.cs))
- **F059** Separate persisted tuning profile for each capture mode. ([implementation](src/x64Dump.App/ModeProfile.cs))
- **F060** Searchable, metadata-driven mode setting controls. ([implementation](src/x64Dump.App/MainWindow.Settings.cs))
- **F061** Validated mode-profile JSON import. ([implementation](src/x64Dump.App/MainWindow.Settings.cs))
- **F062** Mode-profile JSON export. ([implementation](src/x64Dump.App/MainWindow.Settings.cs))
- **F063** Reset only the selected mode profile. ([implementation](src/x64Dump.App/MainWindow.Settings.cs))
- **F064** Read-only memory preflight planner. ([implementation](src/x64Dump.Core/CapturePlanner.cs))
- **F065** Open an existing saved capture as an application workspace. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F066** Artifact filename/address search. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F067** Artifact-kind filtering. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F068** Artifact ordering by name, size or address. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F069** Read-gap-only artifact filter. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F070** Bounded saved raw-memory hex/ASCII previews. ([implementation](src/x64Dump.Core/CaptureWorkspace.cs))
- **F071** Bounded Gzip decoding for compressed-memory previews. ([implementation](src/x64Dump.Core/CaptureWorkspace.cs))
- **F072** Saved-VA to artifact and logical-offset resolution. ([implementation](src/x64Dump.Core/CaptureWorkspace.cs))
- **F073** Previous/next hex-preview pages. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F074** Find-next within the displayed artifact preview. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F075** Double-click/reveal selects the artifact in Windows Explorer. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F076** Copy artifact address or recorded stored hash. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F077** Capture workspace hash/size verification with per-file outcomes. ([implementation](src/x64Dump.Core/CaptureWorkspace.cs))
- **F078** Filtered artifact table CSV export. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F079** Module inventory viewer with saved-address navigation. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F080** Memory-map inventory viewer with saved-address navigation. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F081** String inventory viewer with saved-address navigation. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F082** Inventory filtering and bounded 10,000-row materialization. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F083** Send a module's original file from inventory to file analysis. ([implementation](src/x64Dump.App/MainWindow.Workspace.cs))
- **F084** Saved-workspace path traversal and linked-child-path rejection. ([implementation](src/x64Dump.Core/CaptureWorkspace.cs))
- **F085** Automatic navigation to saved workspace after a pipeline completes. ([implementation](src/x64Dump.App/MainWindow.Settings.cs))
- **F086** Filter recent capture locations and local notes. ([implementation](src/x64Dump.App/MainWindow.History.cs))
- **F087** Pin/unpin recent capture locations. ([implementation](src/x64Dump.App/MainWindow.History.cs))
- **F088** Add/edit a local note for a recent capture. ([implementation](src/x64Dump.App/MainWindow.History.cs))
- **F089** Forget a recent location without deleting its files. ([implementation](src/x64Dump.App/MainWindow.History.cs))
- **F090** Recent-location metadata JSON export. ([implementation](src/x64Dump.App/MainWindow.History.cs))
- **F091** Recent-location metadata import with path validation and deduplication. ([implementation](src/x64Dump.App/MainWindow.History.cs))
- **F092** Configurable recent-location retention, up to 100. ([implementation](src/x64Dump.App/MainWindow.Settings.cs))
- **F093** Process-list architecture filter. ([implementation](src/x64Dump.App/MainWindow.xaml.cs))
- **F094** Process ordering by name, PID or architecture. ([implementation](src/x64Dump.App/MainWindow.xaml.cs))
- **F095** Optional process auto-refresh while the app is visible and idle. ([implementation](src/x64Dump.App/MainWindow.Settings.cs))
- **F096** Save or clear the bounded activity view. ([implementation](src/x64Dump.App/MainWindow.xaml.cs))
- **F097** CLI tuning JSON input and typed Property=Value overrides. ([implementation](src/x64Dump.Cli/Program.cs))
- **F098** CLI saved-workspace file listing and manifest JSON output. ([implementation](src/x64Dump.Cli/Program.cs))
- **F099** CLI saved-file preview, VA location and manifest verification. ([implementation](src/x64Dump.Cli/Program.cs))
- **F100** CLI streamed Gzip decompression with overwrite and partial-output guards. ([implementation](src/x64Dump.Cli/Program.cs))

## UI changes

- **UI01** Original geometric capture mark with amber center arrow.
- **UI02** New seven-resolution Windows executable/taskbar icon.
- **UI03** New x64Dump beta wordmark asset.
- **UI04** Consistent 32-glyph original outline icon family.
- **UI05** Custom bitmap tab icons without the crashing PathIconSource route.
- **UI06** Compact 36-DIP custom caption row.
- **UI07** Persistent beta build identity in the caption.
- **UI08** Native File/Pipeline/Workspace/View menu bar.
- **UI09** Compact process table with PID, architecture and name columns.
- **UI10** Reduced two-line process-row metadata layout.
- **UI11** Architecture and ordering selectors beside process search.
- **UI12** One-action process-search reset control.
- **UI13** Capture + analyze tab identifies the integrated pipeline.
- **UI14** Mode settings grouped into Memory, Modules, Strings, Analysis and Reports.
- **UI15** Search field for mode settings with matching-group expansion.
- **UI16** Quiet three-DIP mode/group borders instead of large rounded cards.
- **UI17** Smaller mode title and helper typography for tool-like density.
- **UI18** Fixed pipeline actions stay below the scrollable configuration.
- **UI19** Persistent read/stored/time/gap metric strip.
- **UI20** Bottom status strip shared across work areas.
- **UI21** Saved workspace uses a file-list / preview split pane.
- **UI22** Address navigation bar above the saved-memory preview.
- **UI23** Monospaced hex-and-ASCII artifact preview.
- **UI24** Explicit empty-artifact and filter states.
- **UI25** Expandable module/map/string inventory pane.
- **UI26** Expandable human-readable capture summary pane.
- **UI27** File-analysis symbols and source use the same compact visual density.
- **UI28** Dark, Light and System theme selection.
- **UI29** Compact or comfortable process row density.
- **UI30** Short state-driven tab/view opacity transition.
- **UI31** Short bounded-preview reveal transition.
- **UI32** Windows animation preference plus local reduced-motion toggle.

## Limits

Live reads are not atomic snapshots. Guard/no-access pages are not made readable. Native output is linear assembly, not original C++. Managed source is reconstructed, not universal deobfuscation. Gzip savings depend on the actual data. Decompilation still builds a syntax tree in RAM. A prerelease build is unsigned and clean-machine deployment is unverified.
