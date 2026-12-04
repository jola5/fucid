# Backlog

- Dock apps on Fedora (`--no-apps` path): zen-browser, vscodium, vesktop, spotify (+ spicetify), proton-vpn, steam — need flatpak/COPR/vendor repos; steam/multilib logic is Arch-only.
- Unpackaged on Fedora: songrec (flathub re.fossplant.songrec), pywal (pip pywal16), JetBrains Mono Nerd Font (copr or manual to ~/.local/share/fonts) — find COPR/pip/manual route or document.
- Cursor plugin on Fedora: verify `support/hypr/scripts/cursor-plugin.sh` builds against `hyprland-devel`; its error hint says `pacman`.
- SDDM theme + fingerprint PAM on Fedora: test `support/sddm/install-theme.sh` (`/usr/lib64/security`, SELinux contexts).
- Runtime `pacman`/Arch assumptions in the shell itself: `Sys.qml`, `lucidwidgets/FetchWidget.qml`, `lucidprefs/StoragePage.qml`, `lucidprefs/storagetool.py`, `luciddesktop/desktop-icons.py`, `lucidlumen/lumend.py`, `lucidprint/printd.py`, `lucidupdate/updater.py` (update checks), `uninstall.sh`.
- README: document Fedora install (lionheartp/Hyprland COPR prerequisite).
- Consider offering the dnf path and the logout fix (uwsm `compositor-only` guard) upstream as PRs to Sn3akyy1/lucid.
- Power menu: reboot, shutdown, suspend, hibernate untested on Fedora (lock and logout work).
- Idle: `Idle.qml:483` reads `~/.config/hypr/hypridle.conf`, which the installer did not create for a fresh user on Fedora (warning in qs log). Check whether idle/screen-off works.
