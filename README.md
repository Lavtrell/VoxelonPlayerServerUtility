# Voxelon Server Host

Run your own server for **[Voxelon](https://playvoxelon.com)**, a multiplayer voxel sandbox RPG: start and stop it,
see who's on, change its settings, keep backups, restart it on a schedule, and manage it from another PC.

## Download

**[Download the Voxelon Server Host for Windows](https://github.com/Lavtrell/VoxelonPlayerServerUtility/releases/latest/download/VoxelonServerHost-win-Setup.exe)**

Run `VoxelonServerHost-win-Setup.exe`. It installs for your Windows account only (no administrator rights needed) and
adds shortcuts to the desktop and the Start menu. Then **Add** a server, open **Settings**, sign in with your Voxelon
account and press **Get the latest server**: it downloads the server that matches the live game.

Windows may say "Windows protected your PC" the first time. Choose **More info**, then **Run anyway**.

- **Needs:** Windows 10 or 11, 64-bit, and a Voxelon account that owns the game.
- **Updates:** the app updates itself. When a new version is ready, a **Restart to update** button appears;
  otherwise it updates when you quit it. **Get the latest server** updates the server itself.
- **Uninstall:** Windows **Settings > Apps > Installed apps > Voxelon Server Host**. Your worlds and backups stay in
  `%LOCALAPPDATA%\Voxelon\ServerHost`.

## Running a server on a machine without a desktop

`voxelon-host` runs a server without a window (a Linux or Windows VM, say) and lets the app on your PC manage it over
an encrypted, password-protected admin port. Download it from the newest release:

- [voxelon-host for Linux](https://github.com/Lavtrell/VoxelonPlayerServerUtility/releases/latest) (`voxelon-host-<version>-linux64.zip`)
- [voxelon-host for Windows](https://github.com/Lavtrell/VoxelonPlayerServerUtility/releases/latest) (`voxelon-host-<version>-win64.zip`)

Unzip it into the folder that will hold the server, then:

```
voxelon-host login          sign in with your Voxelon account
voxelon-host get-server     download the server that matches the live game
voxelon-host init           set this folder up as a host
voxelon-host password       set the admin password (for managing it from the app)
voxelon-host run            run it (!help lists its commands; !update latest updates the server)
```

Allow TCP 25600 (players) and 25610 (admin) through the firewall. `voxelon-host self-update` updates voxelon-host itself.

## Help

- [Frequently asked questions](https://playvoxelon.com/#faq)
- [Discord](https://discord.gg/ZfkHkXWb2Q)

## About this repository

This repository only hosts the Server Host's releases. Every file carries a record signed by the Voxelon team, and the
app and `voxelon-host` install only updates that match it; the server itself comes from Voxelon, checked the same way.
Please don't open issues here: ask on Discord instead.
