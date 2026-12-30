# FlmpLinux Hand-Crafted Recipes (`packages/` — Flat Deduplicated, Latest systemd)

All recipes are hand-authored directly from latest upstream **MLFS 13.1 systemd** (`ml-13.1`), **BLFS trunk systemd** (2026-12-22), **GLFS trunk systemd** (2026-12-22), and **SLFS trunk systemd** (2026-12-13), deduplicated into a single flat `packages/<pkg>/recipe.toml` layout ready to merge into `~/flmplinux-merged-recipes/packages/`.

- **Total unique recipes**: 139 (33 with `[arch.i386]` multilib)
- **Merge policy**: `BLFS trunk systemd + GLFS multilib` for overlapping graphics/base packages (`systemd 262.2`, `shadow 4.20.4`, `dbus 1.16.6`, `libcap` w/ `pam_cap.so`, Vulkan/SPIR-V/glslang `1.4.370.0`, `mesa 26.2.7`, `libdrm 2.4.134`).
- **Validation**: 0 `pkgbuilder v2` schema errors, 0 duplicates, 0 `sysv`/`elogind`/`openrc`/`11.3` leftovers.
- **Hooks**: Aligned with `fmpm-v2`'s 12 global path triggers (`/usr/lib/fmpm/triggers/`); only non-trigger per-package `post_commit` hooks (`systemd`, `dbus`, `shadow`, `fcitx5-gtk`) and 12 `/etc` `backup` lists are declared.

## Included Recipes (`packages/`)

| Package | Version | Source Provenance | `[arch.i386]` | Build System |
| --- | --- | --- | --- | --- |
| `acl` | `2.4.0` | MLFS 13.1 systemd | yes | `autotools` |
| `alacritty` | `0.17.0` | SLFS systemd | no | `cargo` |
| `attr` | `2.6.0` | MLFS 13.1 systemd | yes | `autotools` |
| `autoconf` | `2.73` | MLFS 13.1 systemd | no | `autotools` |
| `automake` | `1.18.1` | MLFS 13.1 systemd | no | `autotools` |
| `bash` | `5.3` | MLFS 13.1 systemd | no | `autotools` |
| `bc` | `7.0.3` | MLFS 13.1 systemd | no | `custom` |
| `binutils` | `2.47` | MLFS 13.1 systemd | no | `custom` |
| `bison` | `3.8.2` | MLFS 13.1 systemd | no | `autotools` |
| `btop` | `1.4.7` | SLFS systemd | no | `custom` |
| `bzip2` | `1.0.8` | MLFS 13.1 systemd | yes | `custom` |
| `coreutils` | `9.11` | MLFS 13.1 systemd | no | `autotools` |
| `dbus` | `1.16.6` | BLFS trunk systemd + MLFS multilib | yes | `meson` |
| `dejagnu` | `1.6.3` | MLFS 13.1 systemd | no | `custom` |
| `diffutils` | `3.12` | MLFS 13.1 systemd | no | `autotools` |
| `dxvk` | `3.1.1` | GLFS systemd | no | `custom` |
| `e2fsprogs` | `1.47.4` | MLFS 13.1 systemd | no | `custom` |
| `expat` | `2.8.3` | MLFS 13.1 systemd | yes | `autotools` |
| `expect` | `5.45.4` | MLFS 13.1 systemd | no | `autotools` |
| `fastfetch` | `2.70.0` | SLFS systemd | no | `cmake` |
| `fcitx5-chinese-addons` | `5.1.15` | SLFS systemd | no | `cmake` |
| `fcitx5-configtool` | `5.1.16` | SLFS systemd | no | `cmake` |
| `fcitx5-gtk` | `5.1.7` | SLFS systemd | no | `cmake` |
| `fcitx5-qt` | `5.1.16` | SLFS systemd | no | `cmake` |
| `fcitx5` | `5.1.23` | SLFS systemd | no | `cmake` |
| `fd` | `10.5.0` | SLFS systemd | no | `cargo` |
| `file` | `5.48` | MLFS 13.1 systemd | yes | `autotools` |
| `findutils` | `4.11.0` | MLFS 13.1 systemd | no | `autotools` |
| `flex` | `2.6.4` | MLFS 13.1 systemd | no | `autotools` |
| `flit-core` | `4.0.2` | MLFS 13.1 systemd | no | `custom` |
| `gamemode` | `1.8.2` | GLFS systemd | yes | `meson` |
| `gawk` | `5.4.1` | MLFS 13.1 systemd | no | `autotools` |
| `gcc` | `16.2.0` | MLFS 13.1 systemd | no | `custom` |
| `gdbm` | `1.26` | MLFS 13.1 systemd | yes | `autotools` |
| `gettext` | `1.0` | MLFS 13.1 systemd | no | `autotools` |
| `glibc` | `2.44` | MLFS 13.1 systemd | yes | `custom` |
| `glslang` | `1.4.370.0` | BLFS trunk 1.4.370.0 + GLFS multilib | yes | `cmake` |
| `gmp` | `6.3.0` | MLFS 13.1 systemd | yes | `autotools` |
| `go` | `1.27.3` | SLFS systemd | no | `custom` |
| `gperf` | `3.3` | MLFS 13.1 systemd | no | `autotools` |
| `grep` | `3.12` | MLFS 13.1 systemd | no | `autotools` |
| `groff` | `1.24.1` | MLFS 13.1 systemd | no | `autotools` |
| `grub` | `2.14` | MLFS 13.1 systemd | no | `custom` |
| `gzip` | `1.14` | MLFS 13.1 systemd | no | `autotools` |
| `iana-etc` | `20260805` | MLFS 13.1 systemd | no | `custom` |
| `inetutils` | `2.8` | MLFS 13.1 systemd | no | `autotools` |
| `iproute2` | `7.1.0` | MLFS 13.1 systemd | no | `custom` |
| `isl` | `0.28` | MLFS 13.1 systemd | no | `autotools` |
| `jinja2` | `3.1.6` | MLFS 13.1 systemd | no | `custom` |
| `kbd` | `2.10.0` | MLFS 13.1 systemd | no | `autotools` |
| `kmod` | `34.2` | MLFS 13.1 systemd | yes | `meson` |
| `less` | `704` | MLFS 13.1 systemd | no | `autotools` |
| `libcap` | `2.78` | BLFS trunk PAM + MLFS multilib | yes | `custom` |
| `libdrm` | `2.4.134` | BLFS trunk + GLFS multilib | yes | `meson` |
| `libelf` | `0.195` | MLFS 13.1 systemd | yes | `custom` |
| `libffi` | `3.8.0` | MLFS 13.1 systemd | yes | `autotools` |
| `libime` | `1.1.17` | SLFS systemd | no | `cmake` |
| `libpipeline` | `1.5.8` | MLFS 13.1 systemd | no | `autotools` |
| `libtool` | `2.6.2` | MLFS 13.1 systemd | yes | `autotools` |
| `libxcrypt` | `4.5.2` | MLFS 13.1 systemd | yes | `autotools` |
| `linux-api-headers` | `7.1.8` | MLFS 13.1 systemd | no | `custom` |
| `lz4` | `1.10.0` | MLFS 13.1 systemd | yes | `custom` |
| `m4` | `1.4.21` | MLFS 13.1 systemd | no | `autotools` |
| `make` | `4.4.1` | MLFS 13.1 systemd | no | `autotools` |
| `man-db` | `2.13.1` | MLFS 13.1 systemd | no | `autotools` |
| `man-pages` | `6.18` | MLFS 13.1 systemd | no | `custom` |
| `markupsafe` | `3.0.3` | MLFS 13.1 systemd | no | `custom` |
| `mesa` | `26.2.7` | BLFS trunk + GLFS multilib | yes | `meson` |
| `meson` | `1.12.0` | MLFS 13.1 systemd | no | `custom` |
| `mpc` | `1.4.1` | MLFS 13.1 systemd | no | `autotools` |
| `mpdecimal` | `4.0.1` | MLFS 13.1 systemd | no | `autotools` |
| `mpfr` | `4.2.2` | MLFS 13.1 systemd | no | `autotools` |
| `ncurses` | `6.6` | MLFS 13.1 systemd | yes | `autotools` |
| `ninja` | `1.13.2` | MLFS 13.1 systemd | no | `custom` |
| `openssl` | `4.0.1` | MLFS 13.1 systemd | yes | `custom` |
| `packaging` | `26.3` | MLFS 13.1 systemd | no | `custom` |
| `patch` | `2.8` | MLFS 13.1 systemd | no | `autotools` |
| `pcre2` | `10.47` | MLFS 13.1 systemd | yes | `autotools` |
| `perl` | `5.44.0` | MLFS 13.1 systemd | no | `custom` |
| `pkgconf` | `3.0.5` | MLFS 13.1 systemd | no | `meson` |
| `procps-ng` | `4.0.7` | MLFS 13.1 systemd | no | `autotools` |
| `psmisc` | `23.7` | MLFS 13.1 systemd | no | `autotools` |
| `python` | `3.14.7` | MLFS 13.1 systemd | no | `autotools` |
| `readline` | `8.3` | MLFS 13.1 systemd | yes | `custom` |
| `ripgrep` | `15.2.0` | SLFS systemd | no | `cargo` |
| `sed` | `4.10` | MLFS 13.1 systemd | no | `autotools` |
| `setuptools` | `84.0.0` | MLFS 13.1 systemd | no | `custom` |
| `shadow` | `4.20.4` | BLFS trunk systemd | no | `autotools` |
| `spirv-headers` | `1.4.370.0` | BLFS trunk 1.4.370.0 + GLFS multilib | no | `cmake` |
| `spirv-tools` | `1.4.370.0` | BLFS trunk 1.4.370.0 + GLFS multilib | yes | `cmake` |
| `sqlite` | `3.53.4` | MLFS 13.1 systemd | yes | `autotools` |
| `steam` | `1.0.0.87` | GLFS systemd | no | `custom` |
| `systemd` | `262.2` | BLFS trunk systemd + MLFS multilib | yes | `meson` |
| `tar` | `1.35` | MLFS 13.1 systemd | no | `autotools` |
| `tcl` | `8.6.18` | MLFS 13.1 systemd | no | `custom` |
| `texinfo` | `7.3` | MLFS 13.1 systemd | no | `autotools` |
| `util-linux` | `2.42.2` | MLFS 13.1 systemd | yes | `autotools` |
| `vim` | `9.2.1025` | MLFS 13.1 systemd | no | `autotools` |
| `vkd3d-proton` | `3.0.1` | GLFS systemd | no | `custom` |
| `vulkan-headers` | `1.4.370.0` | BLFS trunk 1.4.370.0 + GLFS multilib | no | `cmake` |
| `vulkan-loader` | `1.4.370.0` | BLFS trunk 1.4.370.0 + GLFS multilib | yes | `cmake` |
| `vulkan-tools` | `1.4.370.0` | BLFS trunk 1.4.370.0 + GLFS multilib | no | `cmake` |
| `wheel` | `0.48.0` | MLFS 13.1 systemd | no | `custom` |
| `wine` | `11.22` | GLFS systemd | no | `autotools` |
| `xz` | `5.8.3` | MLFS 13.1 systemd | yes | `autotools` |
| `zlib` | `1.3.2` | MLFS 13.1 systemd | yes | `custom` |
| `zstd` | `1.5.7` | MLFS 13.1 systemd | yes | `custom` |


## External Distro Additions (Arch PKGBUILD / Gentoo ebuild / SLFS)

| Package | Version | Source Reference | Build System |
| --- | --- | --- | --- |
| `age` | `1.4.0` | Arch PKGBUILD | `go` |
| `aria2` | `1.37.0` | Arch PKGBUILD | `autotools` |
| `bat` | `0.27.0` | Arch PKGBUILD | `cargo` |
| `ethtool` | `7.2` | Arch PKGBUILD | `autotools` |
| `fzf` | `0.77.0` | Arch PKGBUILD | `go` |
| `iperf3` | `3.22.2` | Arch PKGBUILD | `autotools` |
| `jq` | `1.8.2` | Arch PKGBUILD | `autotools` |
| `lazygit` | `0.68.0` | Arch PKGBUILD | `go` |
| `mtr` | `0.96` | Arch PKGBUILD + Gentoo ebuild | `autotools` |
| `neovim` | `0.13.0` | Arch PKGBUILD + Gentoo ebuild | `cmake` |
| `nvme-cli` | `3.3` | Arch PKGBUILD | `meson` |
| `rclone` | `1.76.1` | Arch PKGBUILD | `go` |
| `socat` | `1.8.1.3` | SLFS systemd + Arch PKGBUILD | `autotools` |
| `starship` | `1.28.1` | Arch PKGBUILD | `cargo` |
| `tcpdump` | `4.99.7` | Arch PKGBUILD + Gentoo ebuild | `autotools` |
| `wireguard-tools` | `1.0.20260223` | Arch PKGBUILD | `custom` |
| `zoxide` | `0.11.0` | Arch PKGBUILD | `cargo` |


## PAM Stack & Security Packages (BLFS trunk systemd)

| Package | Version | `/etc/pam.d/*` Files Shipped |
| --- | --- | --- |
| `linux-pam` | `1.7.4` | `system-account`, `system-auth`, `system-session` (with `pam_systemd.so`), `system-password`, `other` |
| `shadow` | `4.20.4` | `login`, `passwd`, `su`, `chpasswd`, `newusers`, `chage`, `chfn`, `chgpasswd`, `chsh`, `group*`, `user*` (16 files) |
| `systemd` | `262.2` | `systemd-user` |
| `util-linux` | `2.42` | `runuser`, `runuser-l` |
| `sudo` | `1.9.17p2` | `sudo` (+ `etc/sudoers.d/00-wheel`) |
| `openssh` | `10.6p2` | `sshd` (+ `UsePAM yes`, `sshd.service`, `sysusers.d/openssh.conf`) |
| `polkit` | `128` | `polkit-1` (+ SUID `polkit-agent-helper-1` & `pkexec`) |
| `kde-pam-config` | `6.8.4` | `kde`, `kde-np`, `kscreensaver` |


## Firmware, Microcode & Boot/Filesystem Stack

| Package | Version | Source Reference | Arch |
| --- | --- | --- | --- |
| `alsa-ucm-conf` | `1.2.16.1` | Arch PKGBUILD | `noarch` |
| `btrfs-progs` | `7.3` | BLFS trunk + Arch PKGBUILD | `x86_64` |
| `dosfstools` | `4.2` | BLFS trunk | `x86_64` |
| `efibootmgr` | `18` | BLFS trunk | `x86_64` |
| `efivar` | `39` | BLFS trunk | `x86_64` |
| `intel-ucode` | `20261110` | Arch PKGBUILD | `noarch` |
| `linux` | `7.1.8` | MLFS 13.1 Ch.10 + FlmpLinux `.config` | `x86_64` |
| `linux-firmware` | `20261224` | Arch PKGBUILD + kernel.org | `noarch` |
| `sof-firmware` | `2026.09.2` | Arch PKGBUILD + thesofproject | `noarch` |
| `wireless-regdb` | `2026.09.03` | Arch PKGBUILD | `noarch` |

## Full Upstream GLFS Catalog (for Next Batches)

- **`core/api`** (11): `aboutgl`, `api`, `glu`, `libatomic_ops`, `libdrm`, `libgbm`, `libglvnd`, `libva`, `opencl-sdk`, `spirv-llvm-translator`, `vulkan-sdk`
- **`core/audio`** (13): `alsa-lib-kernel`, `alsa-lib`, `alsa-plugins`, `alsa-utils`, `alsa`, `audio`, `flac`, `libogg`, `libsndfile`, `libvorbis`, `opus`, `pulseaudio`, `speex`
- **`core/checkpoint`** (2): `checkpoint`, `whatnow`
- **`core/dps/basicx`** (1): `basicx`
- **`core/dps/basicx/other`** (14): `dbus`, `fontconfig`, `freetype2`, `gnutls`, `harfbuzz`, `libevdev-kernel`, `libevdev`, `libinput`, `libpng`, `libunwind`, `mtdev`, `nettle`, `pixman`, `which`
- **`core/dps/basicx/x`** (10): `basic-xorg-7`, `libXau`, `libXdmcp`, `libxcb`, `libxcvt`, `util-macros`, `x7lib`, `xcb-proto`, `xcb-utils`, `xorgproto`
- **`core/dps/wl`** (3): `wayland-protocols`, `wayland`, `wl`
- **`core/dps/x`** (18): `libepoxy`, `x`, `x7app`, `x7driver-evdev`, `x7driver-libinput`, `x7driver-synaptics`, `x7driver-wacom-kernel`, `x7driver-wacom`, `x7driver`, `x7font`, `xbitmaps`, `xcursor-themes`, `xinit`, `xkeyboard-config`, `xorg-server-kernel`, `xorg-server-simpledrm-kernel`, `xorg-server`, `xwayland`
- **`core/drivers-mesa`** (2): `drivers-mesa`, `mesa`
- **`core/drivers-nvidia`** (13): `cuda-r580`, `cuda`, `current-intro`, `current`, `drivers-nvidia`, `nv-codec-headers`, `nvidia-kernel`, `nvidia-r580`, `nvidia-rev`, `nvidia-vaapi-driver`, `nvidia`, `r580-intro`, `r580`
- **`core/drivers-pre`** (6): `drivers-pre`, `gpuconfig-kernel`, `gpuconfig`, `hwdata`, `pciutils`, `whatdriver`
- **`core/net`** (14): `curl`, `icu`, `libidn2`, `libpsl`, `libtasn1`, `libunistring`, `libxml2`, `make-ca`, `net`, `nghttp2`, `nspr`, `nss`, `p11-kit`, `wget`
- **`core/security`** (14): `dbus-pass1`, `desktop-file-utils`, `duktape`, `elogind-kernel`, `elogind`, `glib2`, `linux-pam-kernel`, `linux-pam`, `openrc`, `polkit`, `security`, `shadow`, `shared-mime-info`, `systemd`
- **`core/tooling`** (10): `cbindgen`, `cmake`, `cython`, `libyaml`, `llvm`, `mako`, `pyyaml`, `rust-bindgen`, `rustc`, `tooling`
- **`qol`** (6): `binary`, `gamemode`, `gamepad-kernel`, `gamepad`, `inih`, `qolintro`
- **`steam`** (1): `steamsec`
- **`steam/steam`** (2): `steam-kernel`, `steamchpt`
- **`steam/steamdepsinst`** (3): `libgpg-error`, `steamdepsinst`, `xdg-user-dirs`
- **`steam/steampre`** (3): `steamdeps`, `steampre`, `whatissteam`
- **`wine`** (1): `winesec`
- **`wine/gs`** (13): `dav1d`, `fdk-aac`, `ffmpeg`, `gs`, `gstreamer`, `lame`, `libaom`, `libvpx`, `mpg123`, `nasm`, `svt-av1`, `x264`, `x265`
- **`wine/mingw-w64`** (7): `mingw-w64-binutils`, `mingw-w64-gcc-static`, `mingw-w64-gcc`, `mingw-w64-headers`, `mingw-w64`, `mingw`, `whatis-mingw-w64`
- **`wine/misc`** (4): `libxkbcommon`, `misc`, `sdl2`, `sdl3`
- **`wine/wine`** (3): `dxvk`, `vkd3d-proton`, `winechpt`
- **`wine/winepre`** (3): `whatiswine`, `winedeps`, `winepre`

## Full Upstream SLFS Catalog (for Next Batches)

- **`emu/com-emu`** (5): `com-emu`, `freebee`, `idle`, `p20-emu`, `xhomer`
- **`emu/game-emu`** (7): `dolphin`, `game-emu`, `m64plus-components`, `melonds`, `mgba`, `pcsx-redux`, `pcsx2`
- **`gaming/mc`** (3): `mc-intro`, `mc`, `prism-launcher`
- **`gaming/ttd`** (2): `openttd`, `ttd`
- **`general/genlib`** (45): `anthy`, `asio`, `capstone`, `cglm`, `cjson`, `enet`, `fuse2-kernel`, `fuse2`, `genlib`, `glaze`, `hidapi-kernel`, `hidapi`, `iniparser`, `jemalloc`, `libbacktrace`, `libdatachannel`, `libev`, `libime`, `libjuice`, `libmspack`, `libsodium`, `libsrtp`, `libunbound`, `libutempter`, `libx86emu`, `libzip`, `libzmq`, `m17n`, `mbedtls`, `minizip`, `msgraph`, `plutosvg`, `pugixml`, `qrcodegencpp`, `quazip`, `rapidyaml`, `re2`, `sdbus-cpp`, `sdl2_net`, `simde`, `tllist`, `tomlplusplus`, `uthash`, `websocketpp`, `yajl`
- **`general/genutils`** (34): `btop`, `cava`, `cldr-emoji-annotation`, `cmark`, `evdevhook2`, `fastfetch`, `flatpak`, `fluidsynth`, `genutils`, `gkermit`, `htop`, `hwinfo`, `imv`, `inxi`, `jstest-sdl`, `lotus123`, `lrzsz`, `minicom`, `monero`, `ncdu`, `ncompress`, `neofetch`, `ostree`, `rpmextract`, `rtmpdump`, `scdoc`, `tmux`, `typst`, `w3m`, `wgetpaste`, `winetricks`, `wlr-randr`, `xmlstarlet`, `yt-dlp`
- **`general/mm-lib`** (5): `ladspa-sdk`, `mm-lib`, `noise-suppression`, `rubberband`, `sdl`
- **`general/prog`** (17): `autoconf-archive`, `byacc`, `go`, `java-header`, `java`, `mipsel`, `ojdk-conf`, `openjdk`, `prog`, `python-dependencies`, `python-modules`, `samurai`, `shaderc`, `socat`, `strace`, `wev`, `xtrace`
- **`general/prog/python-dependencies`** (9): `installer`, `packageurl-python`, `platformdirs`, `pycurl`, `python-sbom`, `structlog`, `toml`, `tornado`, `zipremove`
- **`general/prog/python-modules`** (1): `nvchecker`
- **`general/shells`** (4): `fish`, `ksh`, `mksh`, `shells`
- **`general/sysutils`** (15): `dmidecode`, `dunst`, `eza`, `fd`, `iputils`, `jaq`, `libtree`, `limine`, `mtools`, `ripgrep`, `sysutils`, `sysv-fsmod`, `tealdeer`, `tinyxxd`, `waypipe`
- **`general/txt`** (2): `helix`, `txt`
- **`graph/app`** (9): `app`, `awww`, `grim`, `libvpl-tools`, `mesa-demos`, `obs-studio`, `slurp`, `wbg`, `xeyes`
- **`graph/fcitx`** (10): `fcitx`, `fcitx5-anthy`, `fcitx5-chinese-addons`, `fcitx5-configtool`, `fcitx5-gtk`, `fcitx5-lua`, `fcitx5-m17n`, `fcitx5-qt`, `fcitx5-table-extra`, `fcitx5`
- **`graph/launch`** (3): `launch`, `rofi`, `wofi`
- **`graph/lib`** (9): `fcft`, `glfw`, `intel-mediasdk`, `intel-onevpl`, `lib`, `libdecor`, `libspng`, `libvpl`, `xdg-desktop-portal-hyprland`
- **`graph/term`** (3): `alacritty`, `foot`, `term`
- **`graph/tk`** (7): `libxp`, `motif`, `printproto`, `scenefx`, `tk`, `xcb-imdkit`, `xcb-util-xrm`
- **`servers/major`** (2): `major`, `nginx`
- **`svr4/svr4-tools`** (10): `heirloom-devtools`, `heirloom-doctools`, `heirloom-ex-vi`, `heirloom-ng`, `heirloom-sh`, `pkgsuite`, `s-nail`, `star`, `svr4-tools-intro`, `svr4-tools`
- **`wm/cde`** (2): `cde-de`, `cde`
- **`wm/hypr`** (3): `hypr`, `hyprland`, `hyprlib`
- **`wm/i3`** (2): `i3-wm`, `i3`
- **`wm/mango`** (2): `mango-wm`, `mango`
- **`wm/sxwm`** (2): `sxwm-wm`, `sxwm`
