# Verity Bible Presentation: downloads

Installers for **Verity Bible Presentation**, church presentation software for Windows 10 and 11.

**[Download the latest version](https://github.com/desdagofficial/verity-releases/releases/latest)** (currently **1.3.0**): open the latest release and download `Verity-Setup-<version>.exe` under **Assets**.

## Installing

1. Run `Verity-Setup-<version>.exe`.
2. If Windows SmartScreen warns about the app, click **More info**, then **Run anyway**.
3. Verity opens with Scripture ready to show. Pro or Max: click **Free** at the bottom right, choose **Have a licence key?**, paste the key from your email and press **Activate**.

## Updates

Verity updates itself. It checks for a new version every few hours, downloads it in the background (never on a Sunday) and installs it when you close Verity. Every installer is signed, and Verity refuses any installer that wasn't published here.

## Checking a download

Each release lists the installer's SHA-256. To check yours, run this in PowerShell:

```powershell
Get-FileHash .\Verity-Setup-1.3.0.exe -Algorithm SHA256
```

## Verity Broadcast

Installers for **Verity Broadcast**, livestream production for churches, made to work with Verity Bible Presentation (Windows 10 and 11).

**[Download Verity Broadcast](https://github.com/desdagofficial/verity-releases/releases/tag/broadcast)**: open the **Verity Broadcast** release and download `Verity-Broadcast-Setup-<version>.zip` under **Assets**, open it and run the installer inside. Plus or Production: open **Settings → Licence** in Verity Broadcast to buy, or paste the key from your email and press **Activate**. A Verity Bible Presentation key doesn't unlock Broadcast.

Verity Broadcast updates itself in the same way as Verity, from its own release here, and refuses any installer that isn't its own.

---

This repository holds installers only. The source code of Verity and Verity Broadcast is private.
