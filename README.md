# Verity Suite: downloads

## Bible Scroll

Installers for **Bible Scroll** (Verity Bible Presentation), church presentation software for Windows 10 and 11.

**[Download Bible Scroll](https://github.com/desdagofficial/verity-releases/releases/tag/bible)**: open the **Bible Scroll** release and download `Verity-Setup-<version>.exe` under **Assets**.

### Installing

1. Run `Verity-Setup-<version>.exe`.
2. If Windows SmartScreen warns about the app, click **More info**, then **Run anyway**.
3. Bible Scroll opens with Scripture ready to show. Pro or Max: click **Free** at the bottom right, choose **Have a licence key?**, paste the key from your email and press **Activate**.

### Updates

Bible Scroll updates itself. It checks for a new version every few hours, downloads it in the background (never on a Sunday) and installs it when you close it. Every installer is signed, and Bible Scroll refuses any installer that wasn't published here.

### Checking a download

Each release lists the installer's SHA-256. To check yours, run this in PowerShell:

```powershell
Get-FileHash .\Verity-Setup-<version>.exe -Algorithm SHA256
```

## Verity Broadcast

Installers for **Verity Broadcast**, livestream production for churches, made to work with Bible Scroll (Windows 10 and 11).

**[Download Verity Broadcast](https://github.com/desdagofficial/verity-releases/releases/tag/broadcast)**: open the **Verity Broadcast** release and download `Verity-Broadcast-Setup-<version>.zip` under **Assets**, open it and run the installer inside. Plus or Production: open **Settings → Licence** in Verity Broadcast to buy, or paste the key from your email and press **Activate**. A Bible Scroll key doesn't unlock Broadcast.

Verity Broadcast updates itself in the same way as Bible Scroll, from its own release here, and refuses any installer that isn't its own.

## Verity Pew

Installers for **Verity Pew**, church management for desktop, Android and iPhone.

**[Download Verity Pew](https://github.com/desdagofficial/verity-releases/releases/tag/pew)**: open the **Verity Pew** release and download the installer under **Assets**.

---

This repository holds installers only. The source code of the Verity apps is private.
