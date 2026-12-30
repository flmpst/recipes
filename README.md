# FlmpLinux Recipes

Official `pkgbuilder` v2 (`recipe.toml`) package recipes for **FlmpLinux 0.1** (MLFS 13.1 systemd + `x86_64`/`i386` multilib, KDE Plasma 6.8.4, KF6 6.32.0, Qt 6.12.1, Linux `7.1.8-flmp`).

## Layout

- `packages/<name>/recipe.toml` — 273 declarative package recipes (plus sidecar files such as `packages/linux/config`)
- `build-kf6.sh` / `build-plasma.sh` — ordered build scripts for KF6 6.32.0 and Plasma 6.8.4
- `INVENTORY.md` — package inventory and notes

## Quick Start

Build a single package (and its `[arch.i386]` multilib variant when declared):

```bash
cd packages/<name>
pkgbuilder b -all-arch -o ~/flps
```

Install into a clean rootfs using `fmpm` v2:

```bash
sudo fmpm install --root /tmp/flmp-rootfs ~/flps/*.flp
```

The `filesystem` package creates the FHS directory skeleton, top-level compatibility symlinks (`bin -> usr/bin`, `sbin -> usr/sbin`, `lib -> usr/lib`, `lib64 -> usr/lib`, `lib32 -> usr/lib32`), and `/usr/lib/tmpfiles.d/flmplinux-fhs.conf` (handled automatically by the `root_aware` `20-systemd-tmpfiles` trigger in both live and `--root` installs).

## Conventions

- **`/usr/sbin` is kept separate from `/usr/bin`** — `chroot` sessions should set `PATH=/usr/bin:/usr/sbin`.
- **Non-root builds** — `install` scripts must not mutate host paths or require `chown`/`setcap` to `root`; use `sysusers.d`/`tmpfiles.d`/triggers or `post_commit`.
- **`i386` multilib** — variants target `/usr/lib32` and strip non-`lib32` paths to avoid conflicting with `x86_64` (except deliberate paths in `glibc:i386` and `gmp:i386`).
- **Source cache & mirrors** — `pkgbuilder` caches downloads at `~/.cache/pkgbuilder/<sha256(url)[:16]>/<filename>`. For LFS 13.1 archives in mainland China, `https://mirrors.ustc.edu.cn/lfs/lfs-packages/13.1/` mirrors the full release tarball set.

## Related Repositories

- [`flmpst/fmpm`](https://github.com/flmpst/fmpm) — atomic transaction package manager & triggers
- [`flmpst/pkgbuilder`](https://github.com/flmpst/pkgbuilder) — `recipe.toml` builder & `.flp` packer
- [`flmpst/libsolver`](https://github.com/flmpst/libsolver) — CDCL SAT dependency solver
- [`flmpst/mkinitrd`](https://github.com/flmpst/mkinitrd) — initramfs & SRE image generator
- [`flmpst/fmpm_ci`](https://github.com/flmpst/fmpm_ci) — recipe-driven CI/CD platform
