# Verity Suite downloads

Church software for the hall, the stream and the people. Each app is free to use, with no time limit.

| App | What it does | Download | Website |
| --- | --- | --- | --- |
| **Verity Bible Presentation** | Church projection: Scripture as a page, songs, pictures and video on the big screen, with Bible quizzes and memory verses for children’s church | [Download](https://github.com/desdagofficial/verity-releases/releases/tag/bible) | [bible.theveritysuite.com](https://bible.theveritysuite.com) |
| **Verity Broadcast** | Church livestreaming: cameras, sound and Scripture in one live picture | [Download](https://github.com/desdagofficial/verity-releases/releases/tag/broadcast) | [broadcast.theveritysuite.com](https://broadcast.theveritysuite.com) |
| **Verity Pew** | Church management: members, attendance, children, giving and teams | [Download](https://github.com/desdagofficial/verity-releases/releases/tag/pew) | [pew.theveritysuite.com](https://pew.theveritysuite.com) |

You may also know Verity Bible Presentation by its nickname, **Verity Bible Scroll**. They are the same app.

## Install

You need a computer with 64-bit Windows 10 or 11.

1. Choose **Download** beside the app you want.
2. Under **Assets**, download the file ending in `.exe`. The `latest.json` file is for the app's own updates, so you can ignore it.
3. Run it. If Windows says it protected your PC, choose **More info**, then **Run anyway**.

Verity Pew also works in a browser at [pew.theveritysuite.com/app](https://pew.theveritysuite.com/app/). Its Android and iPhone apps are still to come.

## Use a licence key

The free versions don't need a key. If you bought a plan, your key comes by email.

- **Verity Bible Presentation:** click **Free** at the bottom right, choose **Have a licence key?**, paste the key and press **Activate**.
- **Verity Broadcast:** open **Settings → Licence**, paste the key and press **Activate**.
- **Verity Pew:** sign in as the church's owner, open **Plan** and paste the key under **Have a licence key?**

Each app has its own plan, so a key for one doesn't unlock another. Compare plans, or save with a bundle, at [theveritysuite.com](https://theveritysuite.com/#plans).

## Updates

Each app checks here for a new version, downloads it in the background and installs it when you close the app. It never downloads by itself on a Sunday. Updates are signed by DesDag, and the apps refuse any that aren't.

## Check a download

GitHub shows a SHA-256 code beside each file under **Assets**. To compare it with the file you downloaded, run this in PowerShell with your file's name:

```powershell
Get-FileHash ".\file-you-downloaded.exe" -Algorithm SHA256
```

## Help

Ask a question or [suggest a feature](https://bible.theveritysuite.com/request).

---

Authored by DesDag. This repository holds the installers and the hymn library. The source code is private.
