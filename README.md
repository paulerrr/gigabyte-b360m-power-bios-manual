# GIGABYTE B360M POWER — BIOS & Manual (unofficial mirror pointer)

The **B360M POWER** support page has been removed from GIGABYTE's website, so the
product no longer shows up in their Download Center or search. The files
themselves are still hosted on GIGABYTE's CDN and download fine directly —
this repo just documents where to find them, since the product page that used
to link to them is gone.

This repo is **not affiliated with or endorsed by GIGABYTE**. It does not
host GIGABYTE's files; it only links to GIGABYTE's own servers and provides
checksums so you can confirm you got the genuine, untampered files.

## Downloads

| File | Direct link |
|---|---|
| BIOS F17a | [mb_bios_b360m-power_8a1fag01_f17a.zip](https://download1.gigabyte.com/Files/BIOS/mb_bios_b360m-power_8a1fag01_f17a.zip) |
| Manual (English, rev. 1001) | [mb_manual_b360m-power_1001_e.pdf](https://download1.gigabyte.com/Files/Manual/mb_manual_b360m-power_1001_e.pdf) |

## Verify what you downloaded

SHA256 checksums (also in [checksums.txt](checksums.txt)):

```
70f5189ae3ec95013dd04f3e1007fd9a0146cc682a9972264eae3b23d0b4b883  mb_bios_b360m-power_8a1fag01_f17a.zip
cb7efeec2e3a046841a070826817e486674e4dffb8371e282156441d38506054  mb_manual_b360m-power_1001_e.pdf
```

Check on Windows (PowerShell):

```powershell
Get-FileHash .\mb_bios_b360m-power_8a1fag01_f17a.zip -Algorithm SHA256
Get-FileHash .\mb_manual_b360m-power_1001_e.pdf -Algorithm SHA256
```

Check on Linux/macOS:

```bash
sha256sum mb_bios_b360m-power_8a1fag01_f17a.zip mb_manual_b360m-power_1001_e.pdf
```

## Flashing the BIOS

1. Unzip `mb_bios_b360m-power_8a1fag01_f17a.zip` — it contains a single file,
   `B360MPOWER.F17a`.
2. Copy that file to the root of a FAT32-formatted USB drive.
3. Boot into BIOS setup (`Del` at POST) and open **Q-Flash** (or press `End`
   at boot to launch Q-Flash directly).
4. Select the USB drive, choose `B360MPOWER.F17a`, and confirm the update.
5. Do not power off or unplug the drive during the flash.

As always with BIOS updates: know your current BIOS version first, and don't
flash if you're not prepared to recover from a failed update.

## Why this exists

If GIGABYTE's product page for the B360M POWER is ever restored, or if these
CDN links stop working, please open an issue so this README can be updated
or the files can be mirrored properly.
