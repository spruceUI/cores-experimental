# Standalone emulators

Some emulators spruce ships are executables rather than libretro cores. Each
variant is a recipe in [`manifests/standalone-builds.json`](../manifests/standalone-builds.json):
pinned sources, a pinned toolchain image, the build commands, what it ships, and the
hashes of the files spruce ships today.

```bash
python3 scripts/cores.py standalone list
python3 scripts/cores.py standalone script flycast-standalone   # the build script
python3 scripts/cores.py standalone toolchain flycast-standalone  # its image and archive
python3 scripts/cores.py standalone build flycast-standalone --out results
```

On GitHub, the *Build a standalone* workflow builds one recipe by name. It stops
straight away if the recipe's image archive is not on the `toolchains` release.

A build leaves the shipped files in `results/<name>/dist/`, laid out as the
recipe's `output.spruce` map puts them on the card. Next to `dist/` are the build
script, `build.log`, `elf.tsv` (every shipped ELF's SONAME and NEEDED entries) and
`record.json`.

## Recipe fields

| field | meaning |
|---|---|
| `extends` | start from another recipe's fields; any top-level key given here replaces the parent's whole |
| `abstract` | a base for `extends` only, never built |
| `description` | which emulator, version and devices |
| `source` | repository `url`, full `commit`, its `tree` (checked after checkout), `requested_ref`, `submodules: true` to fetch them, and `path` to check it out somewhere other than `/src` (some builds embed their paths) |
| `extra_sources` | more repositories, the same fields plus an absolute `path` to check out into |
| `downloads` | files fetched at build time: `url`, `sha256` (checked before use) and an absolute `path` |
| `patches` | `{"diff": "patches/standalone/..."}`, applied with `git apply` (which fails if the diff no longer applies); `{"script": ...}`, run with Python; or `{"mail": ..., "committer": "Name <email>", "commit": ...}`, `git format-patch` mails applied with `git am` as that committer at the mails' dates, which recreates their commits: `HEAD` must then be `commit`. `dir` picks the tree (default `/src`) |
| `toolchain` | the image in `manifests/toolchains.json` |
| `source_date_epoch` | fixed build date, so the output does not depend on when it was built |
| `env` | variables exported before the build |
| `cmake` | `target`, `cross_defines` and `defines` for an arm64 CMake build of one target |
| `steps` | shell commands instead of `cmake`, run in `/src` with `$CROSS` (the toolchain's target triplet), `$SOURCE`, `$BUILD_DIR` and `$DIST` set |
| `output.files` | what ships: `from` (a path in the container), `to` (under `dist/`), `strip` (`-s` or `--strip-unneeded`), `mode`, or `dir: true` to copy a directory |
| `output.spruce` | where `dist/` paths go on the card: a key ending in `/` maps a folder, and a file's own key wins over its folder's |
| `needed` | `device`: libraries the target devices provide; `forbidden`: libraries no shipped ELF may need (some devices lack them, or they must be opened at run time) |
| `shipped` | the spruceOS commit and the sha256 of each file spruce ships, to compare a build with (`match`, `differs` or `missing` in `record.json`). `unverified: true` until a build has matched them: coverage then counts the files as `recipe`, not `reproduces`. `differs` names files spruce ships that the build is known not to reproduce, with the reason: compared as `differs, as known`, never counted as reproduced. `retired` names files spruce no longer ships, with the spruceOS commit that removed them: the [nightly audit](waves.md#nightly-audit) leaves them out. A record of a package outside spruceOS has `source` instead of `spruceos` |

Python patch scripts from the spruceUI wrapper repositories are kept as diffs,
generated once against the pinned source: a script that no longer matches does
nothing and still succeeds, while a diff that no longer applies stops the build.

## What passes

There is no load test: a standalone emulator needs a display. A build passes when
every output exists and every library a shipped ELF needs is either on the
`device` list or shipped by the build itself, and nothing is `forbidden`. SDL2 is
never shipped: each device's SDL2 carries its own video driver. Whether the bytes
match what spruce ships is recorded, not required.

## Images

Each recipe builds in the environment its spruceUI wrapper repository used, rebuilt
from pinned parts (`Dockerfile.standalone.<name>`, loaded by `manifests/toolchains.json`):

| image | used by | built on |
|---|---|---|
| `arm64-standalone` (v2) | `flycast-standalone`, `flycast-standalone-t3-lto`, `yabasanshiro-standalone`, `mupen64plus-standalone` | the arm64 image, with OpenSSL, curl and SDL2 built in (v1); v2 adds Arm's GNU Toolchain 10.3-2021.07 at `/opt/arm-gnu-10.3`, focal's arm64 boost, freetype and EGL, and a link-only SDL2 2.28.5 and SDL2_ttf 2.0.15 in `/opt/standalone-deps-arm64` ([Saturn and N64](#saturn-and-n64-the-way-flycast-builds)) |
| `standalone-vtree`, `-pcsx_rearmed`, `-moonlight`, `-gl4es`, `-ppsspp`, `-mupen64plus`, `-scummvm` | the 64-bit build of that emulator (`gl4es`: BigPEmu; `ppsspp`: H700) | the pinned arm64 base plus the wrapper's package list |
| `standalone-dsperate`, `standalone-yabasanshiro` | `dsperate-arm64`, `gametank-arm64`, `yabasanshiro-arm64` | the same, plus the Kitware CMake release the wrapper's build used |
| `standalone-armhf` | every `-a30` recipe | the pinned armhf base (the A30 GCC 13.2 toolchain and its glibc 2.23 sysroot) plus the tools the wrappers' `Dockerfile.a30` install |
| `standalone-flip` | `ppsspp-flip`, `ppsspp-darkmoss3566`, `ppsspp-darkmoss3326` | Debian bookworm (by digest) with steward-fu's Flip toolchain (GCC 13.3) |
| `standalone-trimui` | `ppsspp-trimui` | the arm64 base's GCC 9.4 over Linaro 7.5's glibc and TrimUI's tg5040 SDK |
| `standalone-tsps` | `ppsspp-smartpros` | the compiler and sysroot of TrimUI's tg5050 SDK (GCC 10.3) |
| `standalone-yabasanshiro-pgo` | `yabasanshiro-arm64-pgo`, `yabasanshiro-libretro`, `flycast-libretro-t3` | `standalone-yabasanshiro` plus Arm's GNU Toolchain 10.3-2021.07, a generic sysroot (its glibc 2.33, Khronos GLES headers, a stub libGLESv2) and the two builds' PGO profiles ([Saturn](#saturn-builds-spruceos-455)) |
| `standalone-mini` | `pcsx_rearmed-mini`, `scummvm-mini` | the armhf base (Ubuntu 24.04) with steward-fu's Onion toolchain (GCC 8.3, glibc 2.28) |
| `standalone-miyoomini` | `vtree-mini` | `aemiii91/miyoomini-toolchain`, by the digest its `latest` tag has had since 2026-01-20 |
| `standalone-azahar` | `azahar-libretro` | ArkOS's Debian trixie build chroot as an amd64 cross toolchain: the dated image and snapshot.debian.org of 2026-10-27, clang 19, and trixie's arm64 glibc, libstdc++ and binutils |
| `standalone-xroar` | `xroar` | native arm64 Debian buster, run under qemu: the dated `buster-20240612` image and `snapshot.debian.org` of that day, with buster's own gcc-8 8.3.0-6, which the binary's banner names |
| `standalone-trixie` | `yabasanshiro-pirry-darkos-v1.6.4`, `-v1.6.3` | native arm64 Debian trixie, run under qemu on GitHub: the dated `trixie-20261123` image and `snapshot.debian.org` of 2026-11-27 (13.8), gcc-14 14.2.0-19, binutils 2.44, CMake 3.31.6, glibc 2.41, and the packages yabasanshiro-pirry's README installs (built as B452 in the richese Lima VM) |
| `standalone-gvu-arm64`, `-a30` | `gvu-arm64`, `gvu-a30` | Sundownersport/GVU's GHCR builder images (`gvu-builder-brick`, `gvu-builder-a30`, created 2026-04-11), which its workflow says can no longer be rebuilt: their `debian:bullseye-20260406` base by digest and their apt install from `snapshot.debian.org` at 2026-04-11 19:00 UTC (GCC 10.2.1-6cross1, binutils 2.35.2) |
| `standalone-mupen64plus-pow2` | `mupen64plus-pow2` | plain focal, with `gcc-10-aarch64-linux-gnu` (the `gcc-10-cross` source package, focal `6ubuntu6`) instead of the default gcc-9 cross: the shipped binary's GCC banner and its statically linked libgcc's build path both name that package |
| `cores-spruce-arm64`, `-armhf` | the 30 recipes that repeat a Cores-spruce run (`pokedaisy-*`, `picodrive-*`, `easyrpg-*`, `armn64-*`, `armnes_arcade-*`, `gamate-*`, `mgba-*`, `freej2me-plus-core-*` and more) | not rebuilt: Cores-spruce's own core images (its `build-docker.yml` run 36087575366 at 871d60759, 2026-09-25; Ubuntu 20.04 with the GCC 9.4 aarch64 cross, and the A30 buildroot GCC 13.2), copied from its release and retagged, because its core builds ran in them |
| `standalone-advmame` | `advmame-arm64-20260328` | not rebuilt: wakeboxer's GHCR image `ljhmd0825/advmame-builder-64` by digest, the one his Build_Spruce_Advmame run 23674203493 built and then built spruce's advmame in (Ubuntu 20.04, the GCC 9.4 aarch64 cross, focal's arm64 dev packages, SDL 2.26.2 from source, and his `/patches/iremga20_fix.patch`), with its `ENTRYPOINT` cleared |
| `standalone-openbor-fflns` | `openbor-fflns-arm64-20260512`, `gametank-libretro-1.0.3` (for its python3: zig is downloaded, not installed) | wakeboxer's OpenBoR-spruce `Dockerfile` (53ba4100), which his workflow never pushed: `ubuntu:focal-20250404` by digest, the GCC 9.4 aarch64 cross and focal's arm64 SDL2, SDL2_gfx, Vorbis, libvpx 6 and libpng from focal and focal-updates, plus python3 for the recipe's download. Reproducible in practice: apt resolves on the build day |
| `standalone-mkxpz` | `mkxp-z-libretro-20260114` | the environment of mkxp-z's libretro CI jobs of 2026-01-14 (PR #255 run 21002574259): `ubuntu:noble-20251013` by digest with apt from snapshot.ubuntu.com 20260114T170000Z (clang/LLD 18.1.3, meson 1.3.2, binaryen 108), wasi-sdk 29, and Xenial armhf/arm64 cloud-image sysroots with the toolchain PPA's gcc-9 (its two signing keys pinned by fingerprint), built under qemu in the richese Lima VM |
| `standalone-lakka-focal` | `uae4arm-lakka-rpi3-composite-20240502` | Lakka's own build environment (ToKe79/Lakka-LibreELEC v4.x/rpi-composite faf53a97 `tools/docker/focal`), focal by digest, kept root so recipes run Lakka's scripts as its `docker` user; Lakka then builds its own GCC 10.2.0 toolchain |
| `standalone-buster-gcc85` (v1), `-v2` | `mednafen_pcfx-arm64-20230110` | christianhaitian's second build environment of 2022-11 to 2023-01: native arm64 Debian buster (`buster-20230109` by digest, snapshot.debian.org of 2023-01-10) with a vanilla GCC 8.5.0 from the release tarball, default configure, C and C++, next to buster's bfd ld 2.31.1 and glibc 2.28 (no pkgversion, both hash styles, no build ID: what his files show), run under qemu. v2 bootstraps GCC and gives the same bytes as v1, so v1 stays. Calibrated on two more of his 8.5.0 uploads, bluemsx and mednafen_ngp: both match |
| `standalone-ctng65-v2` (`standalone-ctng65` v1 kept) | `mednafen_pcfx-armhf-20251008` | cobaltgit's unpublished armhf crosstool-NG 1.25.0 GCC 6.5.0 toolchain (the 69 `cores/` files of spruceOS `f033f8ee8`), rebuilt from ct-ng defaults with the settings those files show: hard float, GCC's default FPU and no default CPU, glibc 2.23 (`powf`@GLIBC_2.4: below 2.27), binutils 2.32. Their dynamic tables need ld 2.30 to 2.34 (both hash styles from 2.30; DT_NEEDED names added at load until 2.34; version index 0 for unversioned undefined symbols until 2.36); v1 has ct-ng's default 2.38, whose link differs only there |
| `standalone-dsperate-v2` | `dsperate-arm64-v3.4.0`, `dsperate-arm64-v4.0.1` | v1 plus Kitware CMake 4.4.5, `libvulkan-dev:arm64` and Vulkan-Headers 1.4.363.0 by commit, as DSperate-spruce 0610b1fa2's Dockerfile has. Built with `DOCKER_BUILDKIT=0`: BuildKit reads `FROM sha256:…` as a registry name |

A toolchain with a `platform` (`standalone-xroar`: `linux/arm64`) is an image for another architecture: Build a
standalone registers qemu for it first, and the build runs it with `docker run --platform`.

The arm64 base is Ubuntu 20.04, whose archive no longer changes, so a package list
pins its versions. Libraries a wrapper built from source inside its image are built
by the recipe instead, from pinned sources or checked downloads.

## Reproducing a wrapper's build

- **Paths.** Build in the wrapper's paths: `__FILE__`, RUNPATH and install
  prefixes end up in binaries.
- **Build times.** A file that embeds `__DATE__ __TIME__` needs the original time as
  `source_date_epoch`. When two files embed different times (pcsx_rearmed's
  `main.c` and `menu.c`, ScummVM's `base/version.cpp` and
  `engines/bagel/spacebar/master_win.cpp`), the recipe builds at the earlier one,
  deletes the later object and runs `make` again at the later time.
- **Revisions.** `git config core.abbrev N` keeps an embedded `git describe` hash
  at the length the wrapper's shallow clone produced.
- **autoconf.** On a build host where qemu runs foreign binaries (`binfmt_misc`),
  a `configure` given only `--host` runs its target test programs, decides it is
  not cross-compiling and configures differently. Recipes always pass `--build`.
- **Link order.** Ubuntu 20.04's make 4.2.1 does not sort the glob in ScummVM's
  `-include engines/*/module.mk`, so the detection objects link in whatever order
  the build host's filesystem lists `engines/`. `scummvm-arm64` pins the order the
  wrapper's runner had (`arm64-1-detection-order.patch`); make 4.3 (Ubuntu 24.04)
  sorts it.
- **Which run shipped.** A wrapper's latest release asset is not always what spruce
  ships: spruceOS's import commit dates the run it took. spruce's 64-bit
  mupen64plus mixes two runs, so it takes two recipes. A per-core run and a
  build-all run of the same commit can differ: spruce's armN64 and armNES_arcade
  came from Cores-spruce's build-all run.
- **Pull-request CI** builds the merge commit, not the PR's head, and a version string
  embeds that merge commit's hash (mkxp-z PR #255: `402a68bc`). Info-ZIP archives
  record their entries' directory order, times and owners.
- **Stripping.** The stripping tool shows in the bytes: `zig objcopy --strip-all`
  keeps the names of removed sections in `.shstrtab`, and GNU strip does not.
- **The A30 toolchain's `python3`** comes first on that image's PATH and has no SSL
  module; downloads use the system one.
- **PGO builds** need the compiler at the path their training build used: GCC
  resolves a symlinked install to its real path, and header paths go into the
  profile's function ids, so a different path matches the profile differently
  and changes inlining and LTO partitioning. `standalone-yabasanshiro-pgo` keeps
  the compiler at both paths its two builds were trained with. DSperate keeps its
  profiles in its tree, keyed on the compiler version and the compile flags, so
  `dsperate-arm64-v3.4.0` passes only `-pthread`, as the training build did.
- **A restored ccache** can put objects compiled against an older PGO profile into
  a build. Focal's ccache 3.7.7 looks for `<profile dir>/<object>.gcda`, not GCC's
  mangled `src#…#file.cpp.gcda`, so it hashes no profile; in preprocessed mode it
  also skips `-D`, so DSperate's `-DDSPERATE_PGO_PROFILE` stamp does not help. The
  wrapper's actions/cache key changes only with the wrapper's commit:
  `dsperate-arm64-v4.0.1` rebuilds the three builds that cache held before v4.0.1.
  The A30 job's ccache (noble's 4.9.1) found 204 of its 218 calls uncacheable on
  11-23, so that build is cold in effect.

## Status

A row that names no spruceOS commit was compared with `73bb91a19` (2026-10-11); "match" is byte for byte.
Whether the newest nightly still ships these bytes is each spruce wave's `records` ([nightly audit](waves.md#nightly-audit)).

| recipe | ships | result |
|---|---|---|
| `flycast-standalone` | `Emu/DC/flycast`, `lib64/` | 3 of 4 match; `libcrypto.so.1.1` differs only in OpenSSL's build date |
| `flycast-standalone-t3-lto` | `Emu/DC/flycast`, `lib64/` of spruceOS `e6bcaae8c` (4.5.5, Development) | the same: 3 of 4 match |
| `yabasanshiro-standalone` | would replace `Emu/SATURN/yabasanshiro`, `lib64/` | built (2026-10-16); `lib64/` matches what spruce ships, the executable is a new build |
| `mupen64plus-standalone` | would replace all of `Emu/N64/mupen64plus/` | built (2026-10-16); a new build, not shipped yet |
| `flycast-libretro-t3` | `RetroArch/.retroarch/cores64/flycast_libretro.so` of spruceOS `d3f48c1cf` (4.5.5, Development) | match |
| `flycastrophe-libretro-t3` | nothing: preliminary, Flycastrophe 0.4.0 (`74e60f16`) built as `flycast-libretro-t3` is, GLES 3 only | built (run 46590413214), not run on a device |
| `vtree-arm64`, `vtree-a30`, `vtree-mini` | `App/FileManagement/vtree.*`, `lib-A30/` | match |
| `azahar-libretro` | `RetroArch/.retroarch/cores64/azahar_libretro.so` of spruceOS `7592638d0` | match (run 44416076138) |
| `pcsx_rearmed-arm64`, `-a30`, `-mini` | `Emu/PS/pcsx_64`, `pcsx_a30`, `pcsx_mini`, the `libSDL-1.2.so.0` copies | match |
| `moonlight` | `App/Moonlight/.../moonlight` and 32 libraries | match |
| `bigpemu` | `Emu/JAGUAR/bigpemu/` (134 files, gl4es included) | match |
| `dsperate-arm64`, `dsperate-a30` | `Emu/NDS/dsperate`, `dsperate.a30` | match |
| `ppsspp-h700`, `-a30`, `-trimui`, `-smartpros` | `Emu/PSP/PPSSPPSDL_*` | match |
| `ppsspp-flip`, `-darkmoss3566`, `-darkmoss3326` | `Emu/PSP/PPSSPPSDL_Flip` (Vulkan), `_dArkMoss3566`, `_dArkMoss3326` of spruceOS `7592638d0` | match (runs 44403715782, 44403753952, 44403735142) |
| `yabasanshiro-arm64` | `Emu/SATURN/yabasanshiro`, `lib64/` | match |
| `yabasanshiro-arm64-pgo` | `Emu/SATURN/yabasanshiro`, `lib64/` of spruceOS `fcd5aca3d` (4.5.5, Development) | match, all four (run 44992120474): the 7 patches of the build spruce took. The executable had differed on GitHub only because the recipe had taken on 8 later Saturn patches; those are now `yabasanshiro-arm64-pgo-next` |
| `yabasanshiro-arm64-pgo-next` | nothing yet: the Saturn fixes of 2026-10-16/17 (default prefs, analog axes, 3D-pad triggers, config and state dirs, save-and-quit, safe teardown) over `yabasanshiro-arm64-pgo` | not shipped |
| `yabasanshiro-pirry` | nothing: preliminary ([yabasanshiro-pirry](#yabasanshiro-pirry-preliminary)) | built (run 46591355818): needs glibc 2.29 and only libraries the devices have or `lib64/` ships; not run on a device |
| `yabasanshiro-pirry-darkos-v1.6.4` | nothing: pirry's own v1.6.4 dArkOS binary, outside spruceOS | differs, as known: natively in the richese Lima VM (B453 from the clone, B455 without `.git`) and under qemu on GitHub (run 46680917335), the same bytes; records `20261201-0123-ce-yabasanshiro-pirry-v164` and `20261201-0924-ce-yabasanshiro-pirry-nogit` in the spruce wrapper): the same size, sections, banner and strings, every fetched dependency at its pin, but `.text` is 1,952 B larger: 42 of 7,102 functions inline differently (e.g. `std::string` construction) in pirry's menu and input code, nanogui and stb_image. Both builds agree function for function |
| `yabasanshiro-pirry-darkos-v1.6.3` | nothing: the control, pirry's v1.6.3 dArkOS binary, whose source commit predates its upload | differs the same way, as known (B454, B455, run 46680923949), so v1.6.4's tag is not the cause |
| `yabasanshiro-libretro` | `RetroArch/.retroarch/cores64/yabasanshiro_libretro.so` of spruceOS `0a8405c67` (Development; shipped as `yabasanshiro_generic_libretro.so` from `fcd5aca3d`, 4.5.5) | match |
| `mupen64plus-arm64-gliden64-ovl` | `Emu/N64/mupen64plus/mupen64plus-video-GLideN64.so` of spruceOS `f21a6faa5` (4.5.5, Development) | match |
| `mupen64plus-arm64-20260404`, `mupen64plus-arm64` | `Emu/N64/mupen64plus/`: frontend, core, audio, input and RSP plugins from the first, video plugins and overlay settings from the second | match |
| `mupen64plus-a30` | `Emu/N64/mupen64plus-a30/` | match |
| `scummvm-a30`, `scummvm-mini` | `Emu/SCUMMVM/scummvm.a30`, `scummvm.mini` and its 96 plugins (inside spruceOS's 7z files), `liba30/`, `fixjoy`, `libmini/libfluidlite.so` | match |
| `scummvm-arm64` | `Emu/SCUMMVM/scummvm.64` (inside spruceOS's 7z), 12 libraries of `lib/` | match |
| `gametank-arm64`, `gametank-a30` | `Emu/GAMETANK/gametank/GameTankEmulator`, `gametank-a30/GameTankEmulator` of spruceOS `7592638d0` | match (runs 44416840843, 44416866778) |
| `openbor-trimui` | `Emu/OPENBOR/OpenBOR_TrimUI` of spruceOS `7592638d0` | differs, as known (run 44990618053): built with the same Linaro GCC 7.5-2019.12 now (imports, NEEDED and RPATH match), but TrimUI changed its tree: a `%dx%d\n` string by the video-mode strings that b8303cc lacks, and 6,792 B more code; no CFLAGS variant closes it |
| `openbor-new` | `Emu/OPENBOR/OpenBOR_new` of spruceOS `7592638d0` (steward-fu's A30 port, rel_openbor-v1.2) | match (run 44677757936) |
| `openbor-lns-a30` | `Emu/OPENBOR/OpenBOR_mod` of spruceOS `d7ce3dc52` (steward-fu's A30 LNS port, rel_openbor-v1.1) | match (run 44679626406) |
| `openbor-fflns-arm64-20260512` | `Emu/OPENBOR/OpenBOR_64_mod`, `lib64mod/` of spruceOS `d7ce3dc52` (wakeboxer's OpenBoR-spruce build) | match, all three (run 44678882412) |
| `advmame-arm64-20260328` | `Emu/ARCADE/advmame.7z` of spruceOS `d7ce3dc52` (wakeboxer's Build_Spruce_Advmame build) | match, the archive and the binary in it (run 44678878851) |
| `xroar` | `Emu/COCO/xroar` of spruceOS `7592638d0` | one byte off (run 44992112346): with SDL2 2.26.5 built into `/usr` (`--disable-rpath`), as the original machine had, only the suffix of a local symbol differs (`__PRETTY_FUNCTION__.33467` vs `.33461`: six more declarations in the original's `ui_sdl2.c`) |
| `gvu-arm64`, `gvu-a30` | `Emu/MEDIA/bin64/gvu`, `bin32/gvu` of spruceOS `7592638d0` | match (runs 44440415230, 44440434774) |
| `pokedaisy-{arm64,armhf}-20261112`, `-20261113` | `RetroArch/.retroarch/cores{64,}/pokedaisy_{ds,gbc}` (11-12) and `pokedaisy_gba` (11-13) of spruceOS `7592638d0` | match, all six (runs 44571273959, 44571303318, 44571331513, 44571360523): Cores-spruce runs 43141364046 and 43467900814 at pokedaisy-lr 7af02b6, armGBA b1c4a69 / 4bd15f1, with the tree owned by the runner's uid as there |
| `yabasanshiro-libretro-trimui` | `RetroArch/.retroarch/cores64/yabasanshiro_a133p_libretro.so`, `yabasanshiro_libretro.so` of spruceOS `7592638d0`; both retired in `0a8405c67` (#2088) | differs, as known: TrimUI's own changes (no libchdr, no Musashi) are not published; NEEDED list and compiler match (run 44567232442) |
| `mupen64plus-pow2` | `Emu/N64/pow2/mupen64plus`, `data/` of spruceOS `7592638d0` | `data/` matches; the executable has the same code, data and build ID, and differs only in four linker veneer names (run 44447436936) |
| `armn64-arm64-20261115`, `armnes_arcade-{arm64,armhf}-20261117` | `cores64/armn64_libretro.so`, `cores{64,}/armnes_arcade_libretro.so` of spruceOS `d7ce3dc52` (Cores-spruce's 11-18 'Build All Cores (3/3 — Custom)' run 44392754831: armN64 49d1298c, armNES 13f04b0b) | match, all three (runs 44693682545, 44693686345, 44693689950) |
| `dsperate-a30-v3.4.0` | `Emu/NDS/dsperate.a30` of spruceOS `504e78012` (DSperate-spruce 0610b1fa2's A30 run) | match (run 44693693813) |
| `dsperate-arm64-v3.4.0` | `Emu/NDS/dsperate` of spruceOS `504e78012` (DSperate-spruce 0610b1fa2's aarch64 run 42516048883: DSperate 109ecfd5, upstream's PGO profile `aarch64-gcc10.5.0`) | match (run 44748218492) |
| `dsperate-a30-v4.0.1` | `Emu/NDS/dsperate.a30` of spruceOS `c6e34cf9e` (DSperate-spruce 74fff8f3c's 'Build All' run 45103425815: DSperate v4.0.1 5ad9c21b, upstream's PGO profile `armv7l`, its trained flags `-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -pthread`) | match (run 45532408153) |
| `dsperate-arm64-v4.0.1` | `Emu/NDS/dsperate` of spruceOS `c6e34cf9e` (the same run's universal job) | match (run 45534760747), with the run's ccache rebuilt first: 109ecfd5 (menu patch), 109ecfd5 (menu and DS_CHEEVOS_HOST patches), v3.4.1 ecb27c96, as runs 42435550778, 42516048883 and 42528347767 left it; the last build then had 96 preprocessed hits, as the run did. Built cold, the same flags give other code (runs 45532410875, 45533267083; CMake 4.4.5 and 4.5.0 alike) |
| `dsperate-{a30,arm64}-v4.1.0` | `Emu/NDS/dsperate{.a30,}` of spruceOS `c32e7f18a` (DSperate-spruce 74fff8f3c's 'Build All' run 46085301164: v4.1.0 53a06857, refreshed PGO profiles) | match, both (runs 46309614735, 46309621836). The run restored the same ccache key, so the aarch64 build replays v4.0.1's three 11-08 builds first (95 preprocessed hits) |
| `gamate-{arm64,armhf}-20261124` | `cores{64,}/gamate_libretro.so` of spruceOS `0d619dc59` (Cores-spruce's 'Build gamate' run 45314331528: evolver79/nextui-gamate-pak v1.0.0 8c7352e, `make` with the run's `CC` and `CFLAGS`, then the image's strip) | match, both (runs 45547183104, 45547187135) |
| `mednafen_pcfx-arm64-20230110` | `cores64/mednafen_pcfx_libretro.so` of spruceOS `995c64f30` (christianhaitian's retroarch-cores c855e585ba: rk3326_core_builds `pcfx.sh` 9ca1fa3, beetle-pcfx 14294f9, `make platform=SM1` after a sed that turns its cortex-a55 into cortex-a35) | match (run 45659087730). With cortex-a55 the size and layout match but 99 of 1203 functions schedule differently: cortex-a35 differs from cortex-a53/a55's tuning only in issue rate |
| `mednafen_pcfx-armhf-20251008` | `cores/mednafen_pcfx_libretro.so` of spruceOS `f033f8ee8` (cobaltgit's crosstool-NG 6.5 batch: libretro-super 7dc2615d, beetle-pcfx dd04cef) | match (run 45655610942): LTO, function/data sections and `--gc-sections,--strip-all`, found by flag search; no `-ffast-math` (OwlResampler refuses it) and no `-Wl,-O1` (the `.hash` bucket counts are ld's untuned ones) |
| `armn64-arm64-20261120` | `cores64/armn64_libretro.so` of spruceOS `91c8cfa63` (Cores-spruce's 11-20 'Build All Cores (3/3 — Custom)' run 44656296759: armN64 v1.4.1 10141dbe, armulators 0944d074) | match (run 45549416669) |
| `armn64-arm64-20261129` | `cores64/armn64_libretro.so` of spruceOS `ce080a7c7` (Cores-spruce's 11-29 'Build All Cores (3/3 — Custom)' run 46222167143: armN64 d9b14809, armulators 3dc61ccb) | match (run 46309599016) |
| `fbneo-{arm64,armhf}-20261125` | `cores{64,}/fbneo_libretro.so` of spruceOS `46845acd1` (Cores-spruce's 'Build fbneo' run 45540078550, PR #19: FBNeo 1f769447) | match, both (runs 46309603818, 46311458315). The run strips only arm64; spruce's armhf copy is its output stripped |
| `stella2014-*-20261129`, `stella2023-*-20261129` | `cores{64,}/` stella2014 (`50a85e8cd`, 3.9.3 7d1361e) and the new stella2023 (`3abddf97b`, Cores-spruce's 'Build stella2023' run 46286581103: 7.0_pre ba52c43b9) | match, all four (runs 46309628307-46309649108) |
| `mgba-{arm64,armhf}-20261120` | `cores{64,}/mgba_libretro.so` of spruceOS `761cf1db1` (the 11-20 'Build All Cores (2/2)' run 44656293737: libretro-super's build of 6dce57eef, its 9-character short hash) | match, both (runs 45549419889, 45549422429) |
| `gametank-libretro-1.0.3` | `cores{,64}/gametank_libretro.so` of spruceOS `f71fa7877` (Sundownersport/gametank-libretro b9d0436, zig 0.14.1) | match, both (run 44989835863, `zig objcopy --strip-all`). The arm64 build hides Ubuntu's aarch64 `gcc-cross`: clang, inside `zig c++`, turns on outline atomics when it finds aarch64 libgcc 9.3.1 or later, and the CI runner had none |
| `mkxp-z-libretro-20260114` | `cores{,64}/mkxp-z_libretro.so` of spruceOS `f32f064ab` (mkxp-z PR #255 run 21002574259, merge commit 402a68bc) | differs (parked): same code and the same embedded ZIPs (rebuilt in the runner's order, times and owner by `patches/standalone/mkxp-z/rezip.py`), but ~300 KB of unnamed .rodata differs (run 44693737469) |
| `uae4arm-lakka-rpi3-composite-20240502` | `cores64/uae4arm_libretro.so` of spruceOS `275a89035` (Lakka-v4.x RPi3-Composite, via metallic77) | match (run 44695265600): Lakka's build of its toolchain, flac, mpg123, zlib and uae4arm 177c2f0e, with gmp, alsa-lib and configtools seeded where Lakka can no longer fetch them |
| `picodrive-*`, `easyrpg-*`, `ardens-armhf`, `gambatte-*`, `gloopy-*`, `gpsp-*`, `swanstation-*`, `virtualjaguar-*`, `yabadabadoo-armhf`, `freej2me-plus-core-*` | `cores{64,}/` files built by Cores-spruce workflows (each recipe's `shipped` names its spruceOS commit) | match, each in its recipe's `shipped.note` |
| `<core>-arm64-20250506` (36, on `batch1-arm64-20250506`) | `cores64/` files of cobaltgit's 2025-05-06 libretro-super build (spruceOS `327c258ee`) | 35 match; `px68k` differs only in its build ID, as known ([how](waves.md#notes)) |

Some files next to these in spruceOS come from elsewhere and are not compared:
ScummVM's `lib/` extras and seven of `libmini/`'s libraries, among others.

## Flycast v2.7

`flycast-standalone` is the `Emu/DC/flycast` spruce ships (Dreamcast, NAOMI and
Atomiswave on every 64-bit device). It builds in the `arm64-standalone` image
([`Dockerfile.arm64.standalone`](../Dockerfile.arm64.standalone)): the arm64 image
plus ALSA and udev headers, and OpenSSL 1.1.1w, curl 8.7.1 and SDL2 2.28.5 in
`/opt/flycast-standalone-deps-arm64`. It reproduces the shipped executable,
`libcurl.so.4` and `libssl.so.1.1` byte for byte. `libcrypto.so.1.1` differs only
in OpenSSL's embedded build date and the build ID derived from it (33 bytes):
spruce's copy comes from an earlier build of the same image recipe.

## Flycast with GCC 10.3 (spruceOS 4.5.5)

`flycast-standalone-t3-lto` is the `Emu/DC/flycast` spruceOS 4.5.5 ships: the same
source, CMake line and dependencies as `flycast-standalone`, compiled with Arm's GNU
Toolchain 10.3-2021.07 and `-O3 -flto=8` instead of Ubuntu 20.04's GCC 9.4. On the
lab boards it ran Sega Rally's demo 14.5 to 17.5 % faster than the GCC 9.4 build,
ahead of the same build without LTO and of GCC 13.3 (the Dreamcast benchmarks,
outside this repository). A compiler wrapper puts the flags last on every call and adds
what Ubuntu's cross GCC does by default (PIE, `--as-needed`), so the binary needs the
same libraries as before and glibc 2.30 at most. It was first built in the research
record `20261014-0002-flycast-sa-fanout` and reproduces it byte for byte.

`flycast-libretro-t3` is the `RetroArch/.retroarch/cores64/flycast_libretro.so`
spruceOS 4.5.5 ships, the Dreamcast, NAOMI and Atomiswave default on every 64-bit
device but the Pixel 2. It is Flycast v2.6 with GLES and Vulkan as before, built with
the same Arm toolchain at CMake's Release flags instead of Ubuntu 20.04's GCC 9.4,
and picked by the same benchmarks. It links that toolchain's glibc, so devices need
glibc 2.33. It was first built as `t3-rel` in the research record
`20261013-1817-flycast-fanout-A5` with TrimUI's tg5050 SDK, whose compiler and glibc
are Arm's. The recipe builds in `standalone-yabasanshiro-pgo`, which has them at the
SDK's paths and the same CMake 4.4.3, and reproduces that core byte for byte.

## Saturn and N64 the way Flycast builds

`yabasanshiro-standalone` and `mupen64plus-standalone` build the Saturn and N64
standalones the way Flycast's are built: in `arm64-standalone`, from sources and
patches in this repository, with Arm's GNU Toolchain 10.3-2021.07, the compiler the
shipped Flycast and Saturn builds use (the same wrapper as `flycast-standalone-t3-lto`,
over focal's arm64 packages). Neither needs its spruceUI wrapper repository; the
reproductions of what those repositories built stay as `yabasanshiro-arm64` and the
`mupen64plus-*` recipes.

- **`yabasanshiro-standalone`**: the source and patches of `yabasanshiro-arm64-pgo`
  (spruceOS 4.5.5), `-O3 -flto`, plus `json-local.patch`: nlohmann/json v3.2.0 is a
  pinned checkout instead of the GitHub zip the build downloaded unpinned. No PGO:
  that recipe's profiles were trained on its own build, so this one needs a new
  training run before it can match it. `lib64/` keeps the three focal libraries the
  wrapper bundled (libpng16, zlib, boost filesystem), byte for byte the files spruce
  ships.
- **`mupen64plus-standalone`**: the frontend, core and all six plugins from one set of
  sources (each Mupen64Plus repository at its 2026-09-11 master, GLideN64 `c8ef81c`),
  where spruce ships a mix of two builds. Patches 1-8: save and quit, the centred
  viewport, the overlay hooks and the 2026-10-15 GLideN64 fixes. The overlay menu's
  sources are in `patches/standalone/mupen64plus/overlay/` (mupen64plus-spruce
  `cbff82e`, which includes patch 9's fix). The wrapper's `-O3 -flto=auto`.

Both link SDL2 2.28.5 (the lowest any 64-bit device has) instead of focal's 2.0.10;
YabaSanshiro configures with the arm64 image's CMake, not Kitware's 4.4.3. Neither is
tested on devices yet. The A30 builds stay on their wrapper recipes. v2 still builds
both Flycast recipes byte for byte as v1 and `standalone-flycast-t3` did.

## Saturn builds (spruceOS 4.5.5)

spruceOS 4.5.5 (Development, `fcd5aca3d`, merged in #1873) ships two Saturn
builds picked by device benchmarks. Both were first built for those benchmarks, in
the research records `20261013-1113-yabasanshiro-rbgfix` and
`20261013-1351-saturn-sa-pgo-rbgfix` (outside this repository); these recipes
rebuild them.

- **`yabasanshiro-libretro`**: `RetroArch/.retroarch/cores64/yabasanshiro_libretro.so` (named
  `yabasanshiro_generic_libretro.so` until spruceOS `0a8405c67`).
  libretro/yabause `f448097` plus two mails that recreate commit `892985a4`, so the
  core reports `v3.4.2 892985a`:
  - the GLES 3.1/3.2 entry points the libretro build declared but never
    resolved (the compute-shader and tessellation options called NULL);
  - the compute-shader rotation background (RBG): the window and CRAM buffers
    bound on every dispatch, which Mali and PowerVR drivers need or they drop the
    dispatch; a texture-fetch barrier and an orphaned VRAM map; `uint` literals
    in the 16bpp palette fetch.

  Then `dynarec-fix-nopragma.patch`: the AArch64 dynarec's templates kept
  values in caller-saved registers across memory-handler calls; it renames them
  and drops the 2020 `-O1` pragma that hid the bug. Built with Arm's GNU Toolchain
  10.3-2021.07 (GCC 10.3), `-O3 -flto` and PGO. The core catalog builds every core in its own
  image and takes no profile, so this build is a recipe here.
- **`yabasanshiro-arm64-pgo`**: `Emu/SATURN/yabasanshiro`. `yabasanshiro-arm64`
  plus the same dynarec fix and RBG fix for devMiyax's tree (whose `getTexture`
  already uses `GL_ALL_BARRIER_BITS`), and `bench-framelimit-env.patch`:
  `YB_FRAMELIMIT=1` switches the 60 Hz limiter off, and unset it limits as before.
  Built with the same GCC 10.3, `-O3 -flto=8` and PGO, against the image's focal
  arm64 packages; `cc-wrapper-t3.sh` adds what Ubuntu's cross GCC does by default
  (PIE, `--as-needed`), so the binary needs only the libraries the CI build needs.

**No vendor SDK.** Both were first built with the compiler from TrimUI's tg5050 SDK, and the core
also with its sysroot. That compiler is Arm's GNU Toolchain 10.3-2021.07, unmodified, and the
sysroot's C library is that toolchain's glibc 2.33, so the image takes the toolchain from Arm and
builds the core's sysroot from it, the Khronos GLES headers the core was compiled against, and a
stub `libGLESv2.so.2`.

**Profiles.** `toolchain-inputs/yabasanshiro-pgo/` holds gcov counters of the
emulator's own code (no game data), written by `-fprofile-generate` builds of the
same sources running Sega Rally from power-on to frame 1680 on four lab boards
(Smart Pro S, Brick Pro, two RG XX; the libretro set adds the Flip). Each recipe
sums its set with the toolchain's `gcov-tool` (`pgo-merge.sh`). GCC drops the
profile of a function whose code changed after training: `context_reset`,
`retro_run` and the RBG generator's `init` and `update` in the core, the RBG
generator's `init` and `update` in the standalone. The other
`-Wcoverage-mismatch` warnings are line shifts, whose profiles GCC still uses.

## Saturn on the Pixel 2

The Pixel 2's Saturn option (spruceOS 32e36c798, 2026-02-15) selects `cores64/yabasanshiro_libretro.so`. Since
spruceOS `0a8405c67` (#2088, 2026-11-30) spruce ships its generic core under that name, and TwigUI-Next still
writes its own build over it:

| core | where it comes from | pin | here |
|---|---|---|---|
| spruce's card file (from `0a8405c67`) | spruce's generic core, on every other 64-bit device since 2026-10-13 | libretro/yabause f448097, T3 PGO | `yabasanshiro-libretro`: reproduces. It loaded and ran on the lab Pixel 2 on 2026-10-18 (51-52 % game speed in one race) and on TwigUI-Next 1.2.0 on 2026-11-30 (Sega Rally, 30.66 presented fps over two runs). It fits there: glibc 2.33 against 2.41, ARMv8.0-safe atomics, GLES 3.1 against the default libmali g29p1 driver's 3.2 (Panfrost is opt-in) |
| spruce's card file (until `0a8405c67`, retired) | TrimUI's own build (raymanfeng, Linaro GCC 7.5, tg5040 SDK), via tenlevels' Brick paks; the stripped copy of `yabasanshiro_a133p` | libretro/yabause 7513c8459 plus TrimUI's unpublished changes | `yabasanshiro-libretro-trimui`: builds, differs as known. It links TrimUI's PowerVR libraries and `libtmenu`, so it could not load on the Pixel 2 |
| TwigUI-Next's card file | TwigUI-Next 1.2.0 (twig-base 0d4954c435) builds `yabasanshiro-lr` and writes it over spruce's: 5b669a8c…, GCC 15.2 | libretro/yabause 39535a6 with its `01-optimization.patch`, `FORCE_GLES=1` | built with TwigUI-Next's own toolchain, not here: B412 (salusa, 2026-11-19, `scripts/build_mt yabasanshiro-lr` at 0d4954c435) reproduced it byte for byte (record `devices/builds/20261119-1042-twigui-next-mpv-yaba-repro`). On 2026-11-30 it crashed (SIGSEGV) about 35 s into Sega Rally, right after the game set its geometry, whenever `yabasanshiro_rbg_use_compute_shader` was enabled (the shipped option), with or without the bench's shims; with it disabled it ran (24.95 presented fps). The generic core ran with it enabled |

TwigUI-Next is to take spruce's file (user, 2026-11-30). The bench that was to decide it (TwigUI-Next 1.2.0, libmali
g29p1, compute RBG on) ran the generic core and saw 5b669a8c crash; the record is `devices/builds/20261130-1300-bench-rk3326-pixel2-d3r2` in the spruce wrapper, and
`20261130-1321-bench-rk3326-pixel2-d3x` isolates compute RBG as the trigger.

## yabasanshiro-pirry (preliminary)

[yabasanshiro-pirry](https://github.com/pirrypirrypirry/yabasanshiro-pirry) is a YabaSanshiro tuned for RK3326
handhelds (R36S class, the Pixel 2's chip): devMiyax's retro_arena port (`pi4` branch `f6f41dd6`, an ancestor of the
sydarn tree spruce builds) with SH-2 dynarec and video speed work, game fixes, `.m3u` multi-disc, per-game menu
settings and RetroAchievements. Its own releases are built natively on Debian trixie (GCC 14) for dArkOS, where the
binary needs glibc 2.38, or for ArkOS, where it needs 2.29.

The `yabasanshiro-pirry` recipe builds v1.6.4 the way `yabasanshiro-standalone` builds spruce's tree: the same image,
compiler wrapper and host-tool steps, so it needs glibc 2.29 (run 46591355818) and the same device libraries; its
list adds `libdl` (it opens libcurl at run time) and `libEGL`.
It takes pirry's release flags (`-O3 -mcpu=cortex-a35 -fno-strict-aliasing`, LTO), turns OpenAL off as spruce's builds
do, and applies only `fix-libpng-neon.patch`: the tree already has the libchdr target fix, and nlohmann/json is
pinned by its tag. It also compiles with `-DEGL_NO_X11`: focal's EGL headers (libglvnd 1.3.1) include `X11/Xlib.h`
unless told not to, while trixie's (1.7) need `USE_X11`, and Xlib's `None` macro breaks nanogui's `textbox.h`, which
pirry's `MenuScreen.h` includes after `ygl.h`. None of spruce's Saturn fixes are in it. Not run yet; the card paths
are placeholders.

`yabasanshiro-pirry-darkos-v1.6.4` rebuilds pirry's own v1.6.4 dArkOS binary (release `v1.6.4_dArkOS`, 4,892,040 B,
sha256 `4c73fc9b…`) in `standalone-trixie`: native trixie arm64 with gcc-14 14.2.0-19 (the binary's banner) and
glibc 2.41, the source at `/build/release-164-2711` (the binary's RUNPATH), and the README's release line verbatim.
The binary holds no build date. It was uploaded at 23:44 UTC on 2026-11-27, before the tag's commit (00:12 UTC the
next day), so a match also shows the tag is the tree that was built.

The binaries hold `GITDIR-NOTFOUND` where yabause's CMake puts the git revision (`GIT_SHA1` in `config.h`): pirry builds
from a copy of the tree without `.git`, so both recipes move `.git` away first. That fixed the string, not the 42
functions. Built under qemu on GitHub, as pirry's README builds (an arm64 chroot under QEMU user emulation on an x86
PC), the recipes give the same bytes as in the Lima VM (runs 46680917335, 46680923949), and the headers the build
reads are the same from trixie 13.0 to 13.8 but for comments. What differs is pirry's own build, its command or its
tree, which the published source does not show: both recipes record it as `differs`.

## OpenBOR standalones (DCurrent and LNS)

`openbor-trimui` and `openbor-new` rebuild two of the three DCurrent/OpenBOR commits spruce
ships (`openbor_functions.sh` picks the binary). `OpenBOR_mod` and `OpenBOR_64_mod` are the
"LNS" engine that Final Fight LNS needs (below). No spruceUI wrapper repository for OpenBOR was
found, so the DCurrent build flags are inferred from the engine's `Makefile`
(`BUILD_LINUX_LE_arm`) and from each binary's NEEDED list.

- **The LNS engine.** Both banners say "OpenBOR v3.0 Build 6330 LNS v0.10g". That is
  [gonzalomvp/openbor](https://github.com/gonzalomvp/openbor), a DCurrent fork, branch
  `v6330-fflns` (its default), whose tip has been `4c8677c2` since 2024-01-07; it grew out of
  `v6330-fflns_v10g`. Its `version.sh` hardcodes `VERSION_BUILD "6330 LNS v0.10g"`, so the banner
  does not depend on the clone's depth. In its `Makefile`, `BUILD_OPENGL=0` still turns OpenGL
  on: the switches are tested with `ifdef`, which any non-empty value passes.
- **`OpenBOR_64_mod`** (arm64, since 0cd1a7fa2, PR #1537 "OpenBOR for fflns"). wakeboxer built it
  in [ljhmd0825/OpenBoR-spruce](https://github.com/ljhmd0825/OpenBoR-spruce) at `53ba4100`
  (`build_fflns.sh`, CI run 25722043280, 2026-05-12): a focal image with the GCC 9.4 aarch64
  cross and focal's arm64 SDL2, SDL2_gfx, Vorbis, libvpx 6 and libpng, his
  `patches/fflns/001-default-fflns-cfg.patch`, and `make BUILD_LINUX=1 BUILD_OPENGL=0
  BUILD_LOADGL=0 BUILD_AMD64=1 ARCHFLAGS="" NO_STRIP=1 SDKPATH=/usr
  LIBRARIES=/usr/lib/aarch64-linux-gnu`. The workflow never pushed its image, so
  `Dockerfile.standalone.openbor-fflns` rebuilds it from focal by digest; the script also copied
  the `libpng16.so.16` and `libz.so.1` that spruce ships in `lib64mod/`.
- **`openbor-lns-a30`** rebuilds `OpenBOR_mod` (armhf, in spruceOS since c3606d213), which is
  steward-fu's A30 port: `rel_openbor-v1.1.zip` of the
  [steward-fu/website `miyoo-a30`](https://github.com/steward-fu/website/releases/tag/miyoo-a30)
  release (2024-06-13; v1.2 has the same binary), found by the Emu Inventory session. Its source,
  `src_openbor-v1.1.zip`'s `src_openbor_mod`, is the same commit with six files changed. The
  `Makefile` gains `BUILD_A30` (and `BUILD_MMIYOO`) targets, which set SDL, GFX and Tremor, an
  empty `LIBRARIES` (hence the binary's empty RPATH) and `CC = arm-linux-gcc` from `/opt/a30/bin`;
  `openbor.c` starts the options menu at entry 0; and `sdl/control.c`, `control.h`,
  `joysticks.h` and `source/openborscript/constants.c` change the controls. The zip also holds
  that tree's own build, whose `engine/OpenBOR` is spruce's file byte for byte. The recipe
  downloads that zip (pinned by sha256), takes those six files from it and runs
  `make BUILD_A30=1` with steward-fu's A30 toolchain. A first try with only the `Makefile` and
  `openbor.c` (run 44677755329) gave the right size but code 56 bytes shorter: `clearbuttons`,
  the joystick functions in `sdl/control.c` and `SB_setvolume`/`SB_updatevolume` differed.
- **The A30 toolchain's own wrapper.** steward-fu's builds call `arm-linux-gcc`, which in
  `a30_toolchain-v1.0.tar.gz` links to its Buildroot `toolchain-wrapper`. That wrapper adds
  `-fstack-protector-strong`, `-fPIE`/`-pie` and `-Wl,-z,now -Wl,-z,relro`, so both shipped LNS
  and DCurrent A30 binaries are PIE with BIND_NOW and the stack protector. `standalone-armhf`
  replaced only the `arm-a30-linux-gnueabihf-*` names with a `--sysroot`-only script, which the
  other A30 recipes use. These two recipes keep the archive's `arm-linux-gcc`, and check that it
  still links to the wrapper.

- **No `OpenBOR_Flip` recipe.** It is Miyoo's own binary from the stock Flip card (steward-fu's
  card dump, release `miyoo-flip`, has it byte for byte), DCurrent's tag v7142 (7f6f175) built
  with the Flip's RK3566 Buildroot SDK (GCC 11.3.0, Buildroot 2021.11), linking Vorbis, libvpx 7
  and libpng16. steward-fu's Flip sysroot in `standalone-flip` has none of those, so it cannot
  build here.
- **Version banners.** `engine/version.sh` writes `#define VERSION_BUILD "<n>"` from
  `git rev-list --count HEAD`. That gives b8303cc's shipped "Build 7144", so `openbor-trimui`
  runs it and checks the define. At b00efbc it would give 7141, not the shipped "v4.0 Build
  0": `OpenBOR_new`'s builder wrote `version.h` by hand, and `openbor-new` takes that file.
- **`openbor-trimui`.** The shipped RPATH
  `/home/raymanfeng/work/a133p/app/openbor/engine/../../../sdk//usr/lib` is the Makefile's
  `-Wl,-rpath,"$(SDKPATH)/usr/lib"`. The recipe builds at that path, with a copy of the
  sysroot three directories up. `CC` carries `--sysroot` for that copy (with its `lib/`), because
  the `libpthread.so` and `libc.so` scripts name absolute paths, which ld maps only inside the sysroot. The shipped binary was built with TrimUI's
  Linaro GCC 7.5, not this image's GCC 9.4, so it is not expected to match.
- **`openbor-new`.** `OpenBOR_new` is steward-fu's A30 port too: `rel_openbor-v1.2.zip` of the
  same release (2024-06-20; v1.1's is another build). `src_openbor-v1.2.zip`'s `src_openbor_new`
  is b00efbc7 with `engine/Makefile` (a `BUILD_A30` target: SDL, GFX, Tremor, `source/webmlib` on
  the include path, `-Wno-error=address -Wno-error=enum-int-mismatch` for GCC 13),
  `sdl/control.c`, `sdl/menu.c` and `sdl/video.c` changed, and the hand-written `version.h`.
  The zip also holds that tree's own build, whose `engine/OpenBOR` is spruce's file byte for
  byte. The recipe takes those five files from the zip and runs `make BUILD_A30=1`, as
  `openbor-lns-a30` does. (Before this source was found, the recipe inferred a
  `BUILD_LINUX_LE_arm` build from the binary, which differed: run 44431121128.)
