<!--
SPDX-FileCopyrightText: 2026 ShakeWM's Contributors
SPDX-License-Identifier: BSD-2-Clause OR ISC
-->

# ShakeMirror-ArchLinux

Signed Arch Linux binary repository mirror (`x86_64` and `aarch64`) for [ShakeWM](https://github.com/Leitwolf11/ShakeWM).

## Setup

Import and trust the signing key (`3F2A02DD2CFDF8943DF87BD72DBB94C30E5BF826`):

```bash
curl -fsSL https://leitwolf11.github.io/ShakeMirror-ArchLinux/shakewm.gpg | sudo pacman-key --add -
sudo pacman-key --lsign-key 3F2A02DD2CFDF8943DF87BD72DBB94C30E5BF826
```

Add the repository to `/etc/pacman.conf`:

```ini
[shakewm]
Server = https://leitwolf11.github.io/ShakeMirror-ArchLinux/$arch
```

Install `shakewm`:

```bash
sudo pacman -Syu shakewm
```
