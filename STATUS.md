# Status

_Last updated: 2026-12-04_

## Done
- GitHub over SSH (`~/.ssh/id_ed25519_github`), repo identity `jola5` + noreply email.
- `main` rebased onto upstream Sn3akyy1/lucid v1.21.2 (remote `upstream`).
- `install.sh` supports Fedora via dnf (`PKG_FEDORA` name map, `pkg_has`/`pkg_in_repo`/`pkg_install`); Arch path unchanged. (`da0c6f2`)
- Logout fixed for non-uwsm Hyprland sessions (`uwsm check is-active compositor-only` guard). (`06ef1d9`)
- First increment's definition of done met on Fedora 44 + lionheartp/Hyprland COPR, tested with test user `fucidtest`:
  `./install.sh --terminal --no-apps --no-sddm --no-plugins` completes, shell comes up in Hyprland, lock + logout work.

## Current state
- Missing on Fedora (feature loss only): songrec, pywal, JetBrains Mono Nerd Font.
- Not yet tested: dock apps, cursor plugin, SDDM theme, reboot/shutdown/suspend, uwsm session.
- Everything open is in `BACKLOG.md`.
- Testing: change files here, copy into `fucidtest` with
  `sudo install -o fucidtest -g fucidtest -m 644 -t /home/fucidtest/.config/quickshell/ <files>`.

## Next step (≤ 25 min)
As `fucidtest`: check whether idle / screen-off works without `~/.config/hypr/hypridle.conf` (warning from `Idle.qml:483` in `qs log`). If broken, find what should create that file.
