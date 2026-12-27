# Americas Launcher Releases

Release notes, checksums and package index for **Americas Launcher v3.6.2** (26.12.2026).

<p align="center"><a href="https://uplora.link/americas_launcher"><b>⬇️ Download Americas Launcher v3.6.2 for Windows</b></a></p>

## Releases

| Version | Date | Notes |
|---|---|---|
| [v3.6.2](releases/v3.6.2.md) | 26.12.2026 | LMB setup fix after update, Coroq uninstall keeping saves, Vodka Continued cache row |
| [v3.6.1](releases/v3.6.1.md) | 26.12.2026 | LMB v0.9.0 support, Darner Runtime buttons, VIctory Bogdy AMD fix |
| [v3.6.0](releases/v3.6.0.md) | 25.12.2026 | Coroq runner, Darner on Launch Game, Vodka Continued stream budget |
| [v3.5.9](releases/v3.5.9.md) | 24.12.2026 | Vodka 0.9.2 final notice, DLSS 5 Neural Rendering runtime, Larp-AMD launch options |
| [v3.5.8](releases/v3.5.8.md) | 23.12.2026 | Vodka mirror downloads, 451 update fallback, DualSense navigation |

## Packages (3.6.2)

| File | What it is |
|---|---|
| `setup.exe` | Self-contained Windows 10/11 x64 package (~71.7 MB) |
| `SHA256SUMS.txt` | SHA-256 hash for the package |

Download: [uplora.link/americas_launcher](https://uplora.link/americas_launcher)

## Verify

```powershell
Get-FileHash -Algorithm SHA256 .\setup.exe
```

Expected hash for v3.6.2:

```text
e17e150f5943a3ea49940f3bf3b44e7e535a8184b3f9083443f429b18d98c69f
```

Compare the output with [SHA256SUMS.txt](SHA256SUMS.txt).

## Notes

- Americas Launcher ships no game files. Use your own unpacked GTA VI Xbox Series files.
- Existing saves (`data`) and `mods` folders are kept when updating.
- Project page and full technical README: [americas-launcher-win64/americas-launcher](https://github.com/americas-launcher-win64/americas-launcher).
- Documentation: [americas-launcher-win64/americas-launcher-docs](https://github.com/americas-launcher-win64/americas-launcher-docs).
- Runner catalog: [americas-launcher-win64/americas-launcher-runners](https://github.com/americas-launcher-win64/americas-launcher-runners).
