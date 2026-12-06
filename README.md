# x64Dump downloads

Windows x64 process capture and analysis utility. This repository contains downloads and release documentation only.

## v1.3.1 beta

Download **x64dump-release-v1.3.1-beta.zip** from [Releases](https://github.com/yoericwsg/x64Dump/releases/tag/v1.3.1-beta), extract it, and open `x64dump-release/x64Dump.exe`. Keep the `app` directory beside the launcher. `CLI.cmd --help` lists command-line options.

This beta adds a configurable capture-and-analysis pipeline, Gzip memory storage, bounded saved-file previews, artifact verification, revised icons, and mode profiles. See the included changelog for the detailed ledger.

This is an unsigned prerelease, not a universal unpacker or deobfuscator. Native analysis is linear disassembly, not original C++ source. Inspect only processes you are permitted to inspect; dumps can contain secrets. Source, app settings, memory captures, test outputs, and private backups are **not** published here.

Packaging, launcher startup, a responsive WinUI window, normal close, and CLI help were checked on the development machine. Clean-machine deployment, protected games, screen readers, and mixed-DPI behavior are not verified. See VERIFICATION.md for the controlled-process test result.

## Integrity and licenses

The release includes `SHA256SUMS.txt`, dependency licenses, and third-party notices. Verify the ZIP SHA-256 before running it. Development source and build tooling are stored separately in the owner's private repository.
