# Observatory releases

Installers and update files for **Observatory**, a private, local-first AI desktop app by zead.
Everything runs on your own computer: the app talks only to Ollama on `127.0.0.1`.

This repository holds **release files only** (installers, `SHA256SUMS.txt`, release notes and the
update manifest `latest.json`). The source code is not here.

## Install

Download the installer from the [latest release](../../releases/latest) and check it against
`SHA256SUMS.txt`:

```powershell
(Get-FileHash .\Observatory_<version>_x64-setup.exe -Algorithm SHA256).Hash
```

The installer is not code-signed yet, so Windows SmartScreen may say "Windows protected your PC".
Choose **More info**, then **Run anyway**. It installs for your user only and needs no
administrator rights.

## Updates

Observatory can check this repository for new versions (you can turn that off in its setup or
Settings). Updates are signed, and the app refuses any update whose signature does not match.
