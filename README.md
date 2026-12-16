# Verity Bible Presentation: downloads

Installers for **Verity Bible Presentation**, church presentation software for Windows 10 and 11.

**[Download the latest version](https://github.com/desdagofficial/verity-releases/releases/latest)** (currently **1.1.11**): open the latest release and download `Verity-Setup-<version>.exe` under **Assets**.

## Installing

1. Run `Verity-Setup-<version>.exe`.
2. If Windows SmartScreen warns about the app, click **More info**, then **Run anyway**.
3. Verity opens with Scripture ready to show. Pro or Max: click **Free** at the bottom right, choose **Have a licence key?**, paste the key from your email and press **Activate**.

## Updates

Verity updates itself. It checks for a new version every few hours, downloads it in the background (never on a Sunday) and installs it when you close Verity. Every installer is signed, and Verity refuses any installer that wasn't published here.

## Checking a download

Each release lists the installer's SHA-256. To check yours, run this in PowerShell:

```powershell
Get-FileHash .\Verity-Setup-1.1.11.exe -Algorithm SHA256
```

---

This repository holds installers only. Verity's source code is private.
