# Revit Code Check: downloads

Installers for the **Revit Code Check** desktop app. The app checks Revit models against city and county building code rules, groups possible issues by room, and can select them in Revit.

## Install

1. Open the [latest release](https://github.com/mdthomasson-dev/revit-code-check-releases/releases/latest) and download `Revit-Code-Check-Setup-x.y.z.exe`.
2. Run it. Windows may say "Windows protected your PC": click **More info → Run anyway** (the installer isn't code-signed).
3. The app installs for your Windows account and opens. It sets up `C:\Tools\RevitCodeCheckMcp` (the checker, code rules, code PDFs and the pyRevit extension).

After that the app **updates itself**: when a new version is published here, it downloads it in the background and offers **Restart now**.

Results are possible issues for human review, not official code determinations.

This repository only hosts the installers. Please don't open issues here.
