# Recordist for Scoop

Recordist keeps the record of your conversations on your own devices: transcripts and notes made on-device, for Mac,
Windows and Linux.

This bucket installs the Windows app with [Scoop](https://scoop.sh).

```powershell
scoop bucket add recordist https://github.com/recordist-app/scoop-bucket
scoop install recordist/recordist
```

Scoop runs the same signed installer that [recordist.app](https://recordist.app/download?from=scoop) serves. It
installs for your Windows account, and Recordist then updates itself from inside the app. `scoop update recordist`
also works. `scoop uninstall recordist` removes the app and keeps your transcripts and notes.

Other ways to install on Windows: [recordist.app/download](https://recordist.app/download?from=scoop) and Chocolatey
(`choco install recordist`).

Help: [recordist.app/support](https://recordist.app/support). Privacy: [recordist.app/privacy](https://recordist.app/privacy).
