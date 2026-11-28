# Install

## Debian package (recommended)

Download the `.deb` from [Releases](https://github.com/jwklijnsma/log2ram/releases) or the latest CI artifact, then:

```bash
sudo apt install ./log2ram-guard_*_all.deb
```

This installs `/usr/sbin/log2ram-guard`, enables `log2ram-guard.timer` and writes the journald cap.
Settings live in `/etc/default/log2ram-guard` (kept on upgrade). After changing `THRESHOLD` or
`JOURNAL_PCT`, run `sudo log2ram-guard --journald`.

Remove: `sudo apt purge log2ram-guard`

## Build the package yourself

```bash
./build-deb.sh                  # version from VERSION file
VERSION=1.0.0 ./build-deb.sh    # explicit version -> dist/log2ram-guard_1.0.0_all.deb
```

Releasing: bump `VERSION` and push to `main`. GitHub Actions builds the package and, if release `v<VERSION>` doesn't exist yet, creates the tag and release with the `.deb` attached. Pushing a `v*` tag works too.

## Without packaging

```bash
git clone https://github.com/jwklijnsma/log2ram
cd log2ram
sudo ./log2ram-guard.sh --dry-run   # show what it would do
sudo ./log2ram-guard.sh --install
```

`--install` does:

- copies the script to `/usr/local/sbin/log2ram-guard`
- adds `log2ram-guard.timer` (every 5 min, first run 2 min after boot)
- adds `/etc/systemd/journald.conf.d/50-log2ram-guard.conf` capping the journal at 25% of the log2ram size

Remove with `sudo ./log2ram-guard.sh --uninstall`.
