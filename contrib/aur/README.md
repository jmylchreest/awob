# AUR packaging

awob ships nine AUR packages: a slim "core" binary package, one
binary package per official listener, a meta-package that pulls every
listener at once, and a from-source VCS build.

| Package | Source file | What it installs |
|---|---|---|
| `awob-bin` | `PKGBUILD-bin` | Daemon + CLI + stock themes + systemd user unit. The minimum viable install. |
| `awob-listener-pipewire-bin` | [`aur.yml`](../../.github/workflows/aur.yml) | PipeWire volume / mute listener. |
| `awob-listener-battery-bin` | [`aur.yml`](../../.github/workflows/aur.yml) | Battery + AC state listener. |
| `awob-listener-backlight-bin` | [`aur.yml`](../../.github/workflows/aur.yml) | Display backlight listener. |
| `awob-listener-keyboard-backlight-bin` | [`aur.yml`](../../.github/workflows/aur.yml) | Keyboard backlight listener. |
| `awob-listener-power-profile-bin` | [`aur.yml`](../../.github/workflows/aur.yml) | Power-profile listener (ACPI `platform_profile`). |
| `awob-listener-wob-bin` | [`aur.yml`](../../.github/workflows/aur.yml) | wob-protocol FIFO bridge. |
| `awob-listeners-all` | `PKGBUILD-listeners-all-bin` | Meta-package — depends on every `awob-listener-*-bin`. No payload. |
| `awob-git` | `PKGBUILD-git` | From-source kitchen-sink build of `main`. Installs daemon + CLI + every official listener + themes + systemd unit. |

Pick the slice that matches how you use awob:

```sh
# Minimum: just the daemon + CLI.
yay -S awob-bin

# Daemon + every listener (the most common ask).
yay -S awob-bin awob-listeners-all

# Daemon + a specific listener subset.
yay -S awob-bin awob-listener-pipewire-bin awob-listener-battery-bin

# Track main from source.
yay -S awob-git
```

After install, enable the user unit (only `awob-bin` and `awob-git`
ship it; the listener packages are pure binary drop-ins that the
daemon's supervisor auto-discovers on `PATH`):

```sh
systemctl --user daemon-reload
systemctl --user enable --now awob.service
```

`awob-git` `provides=` and `conflicts=` cover all the binary packages
it would otherwise overlap with, so you can swap from `awob-bin +
awob-listeners-all` to `awob-git` (or back) with a single `pacman
-S` and pacman will resolve it cleanly.

## Maintainer notes

The release workflow generates the six listener recipes from [`aur.yml`](../../.github/workflows/aur.yml)
against the local archive. The core recipe retains its service rewrite and
theme installation. The meta-package and Git recipe stay handwritten.
All nine PKGBUILDs ship as release attachments under their existing names.
The shared action verifies the archive again when preparing the AUR update.

## Retrying publication

Run the Arch packages workflow on main to preview the recipes using an existing stable release.
Enable publication to retry the stable packages from the tagged checkout.

```sh
gh workflow run aur.yml --ref main -f tag=v0.1.10
gh workflow run aur.yml --ref main -f tag=v0.1.10 -F publish=true
```

The shared workflow checks the archive against GitHub's release digest and
generates .SRCINFO without the publishing key. A separate job skips unchanged
packages and rejects downgrades. Git recipe updates run on packaging changes
to main. The local publisher tests remain available for comparison.

Set GHA_AUR_DIR to a trusted checkout of the gha-aur revision pinned in release.yml for local preflight and publisher tests. Run the suite with Python 3.11+, PyYAML, Git and makepkg.

```sh
python3 -m unittest discover -s contrib/aur -p 'test_*.py' -v
```

It uses temporary local repositories, never AUR credentials or remote pushes.
