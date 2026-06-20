# rate-mirrors-service

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

By [Yishen Miao](https://github.com/mys721tx)

## Description

Systemd service/timer integration for [rate-mirrors](https://github.com/westandskif/rate-mirrors).


## Get started

```bash
yay -S rate-mirrors-service
```

Or build manually in an AUR checkout:

```bash
makepkg -si
```

Enable a timer instance (weekly refresh):

```bash
sudo systemctl enable --now rate-mirrors@arch.timer
```

Run a one-shot refresh immediately:

```bash
sudo systemctl start rate-mirrors@arch.service
```

Use replace `arch` with your own for other package repositories.

## Configuration

Global defaults:
- `/etc/default/rate-mirrors`

Per-instance overrides:
- `/etc/default/rate-mirrors-<instance>`

Example override for instance `custom`:

```bash
sudo tee /etc/default/rate-mirrors-custom >/dev/null <<'EOF'
RATE_MIRRORS_OUTPUT=/etc/pacman.d/custom-mirrorlist
RATE_MIRRORS_BACKUP=/etc/pacman.d/custom-mirrorlist.backup
EOF
```

Load order:
1. `/etc/default/rate-mirrors`
2. `/etc/default/rate-mirrors-%i`

Environment variables:
- `RATE_MIRRORS_GLOBAL_ARGS`
- `RATE_MIRRORS_SUBCOMMAND_ARGS`
- `RATE_MIRRORS_OUTPUT`
- `RATE_MIRRORS_BACKUP`
