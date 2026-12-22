# Ebbfall

Windows installers and checksums for Ebbfall, an original hack and slash action RPG in first and third person.

- The page of the game, and the version for the browser: https://breachworksgame.com/ebbfall/
- Download: see [Releases](https://github.com/BartekZawadzki/ebbfall-releases/releases/latest)

`Ebbfall-Setup.exe` installs for the current user and needs no administrator. `Ebbfall-Portable.zip` runs from any folder.

The program is not code-signed, so Windows SmartScreen may warn on the first run. Compare the file with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Ebbfall-Setup.exe
```

Needs Windows 10 or 11 (64 bit) and a graphics card with WebGPU support and a current driver.
