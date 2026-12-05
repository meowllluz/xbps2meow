# xbps2meow

Converts a **Void Linux package database** (`/var/db/xbps`) into the format of
[meow](https://github.com/meowllluz/meowpm), the package manager of Meow Linux.
Switches an already installed Void from xbps to meow without reinstalling.

Russian: [README-ru.md](README-ru.md)

## What it does

Reads `/var/db/xbps/pkgdb-0.38.plist` and writes, for every installed package:

- `/var/db/meow/<pkg>.json` — name, version, architecture, description,
  `run_depends`, `provides`, `conflicts`, file list with sha256 and the
  `automatic-install` flag;
- `/var/db/meow/installed.list` — the `name|version|date|auto` index.

File lists come from the sibling `.pkgname-files.plist` files, where the path sits
in the `file` key (normalised to `/usr/...` with a leading slash). Packages already
in meow's `installed.list` are skipped, so running it twice is fine.

`automatic-install` maps to `Auto`; anything installed by hand stays `Auto=false`, so
`meow remove -R` won't cascade-delete system packages like glibc or coreutils.

```
# xbps2meow
pkgdb: 214 packages
converted: 214, skipped: 0, failed: 0
```

## Usage

As root, on the Void you're migrating:

```sh
go build -o xbps2meow .
sudo ./xbps2meow

# then install meow itself, see github.com/meowllluz/meowpm
sudo meow sync
sudo meow list | head

# and only after that drop xbps
sudo meow remove -y xbps
```

`meow list`, `meow info` and `meow upgrade -n` must show what xbps showed before the
migration. Check that before removing xbps.

- no args, no flags: always `/var/db/xbps` → `/var/db/meow`;
- touches nothing outside those two dirs and runs no package scripts — metadata only;
- the old xbps database stays in place, so rollback works until you delete it.

## Build

```sh
git clone https://github.com/meowllluz/xbps2meow.git
cd xbps2meow
go build -o xbps2meow .
```

Go 1.27+, one dependency: `howett.net/plist`.

## About

One person's project. Most code is written by an AI agent from a text description of
the intended behaviour. Published as is; issues welcome.

*by AI agent

GNU GPL v2 — [LICENSE](LICENSE).
