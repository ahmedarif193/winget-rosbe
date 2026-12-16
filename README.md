# RosBE

[![Validation](https://github.com/ahmedarif193/winget-rosbe/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/ahmedarif193/winget-rosbe/actions/workflows/validate.yml)
[![Publish](https://github.com/ahmedarif193/winget-rosbe/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/ahmedarif193/winget-rosbe/actions/workflows/release.yml)

The cross-build toolchain of [LiberNT](https://github.com/LiberNT/LiberNT) for Windows, Linux, and macOS. It is not published by ReactOS.

- Windows: `winget` installs the small `rosbe` bootstrapper, then `rosbe install` downloads and verifies the toolchain bundle.
- Linux / macOS: a single bootstrap script auto-detects the host OS and architecture and installs the toolchain tree under `~/.local/opt/rosbe`.
- Release tags use daily snapshot versions like `v20260424`.

## Install

Windows:

```powershell
winget install LiberNT.toolchain
rosbe install
rosbe enable
```

Linux (Docker variant):

Requires `podman` or `docker` on the host.

```bash
sudo apt install -y podman          # Debian / Ubuntu
sudo pacman -S --needed podman      # Arch / Manjaro
sudo dnf install -y podman          # Fedora / RHEL

wget -qO- https://raw.githubusercontent.com/ahmedarif193/winget-rosbe/main/rosbe-linux-docker-bootstrap.sh | sh
rosbe enable
```

The Docker bootstrap wires `~/.bashrc` / `~/.zshrc` so new terminals get the
`rosbe` command; `exec $SHELL` reloads the current terminal.

Linux or macOS (host install):

```bash
curl -fsSL https://raw.githubusercontent.com/ahmedarif193/winget-rosbe/main/rosbe-unix-bootstrap.sh | sh
```

The bootstrap detects:

- **Linux x86_64 / aarch64** — installs LLVM-MinGW plus the ct-ng MinGW-GCC toolchains for `i686`, `x86_64`, and `aarch64` Windows targets.
- **macOS Intel / Apple Silicon** — installs the LLVM-MinGW universal binary (Clang + lld + libc++). The ct-ng GCC bundle has no upstream macOS host build; if you need GCC, run `brew install mingw-w64` (separate version, MSVCRT default).

On hosts with a published build it also installs the LLVM toolchain as
`~/.local/opt/rosbe/llvm`: plain Clang and lld for x86, ARM, AArch64, RISC-V
and PowerPC, with the LLVM runtime sources in `src/llvm-project`. LiberNT's
`configure.sh` selects it by path for every Clang build and compiles libc++,
libc++abi, libunwind and the compiler-rt builtins from those sources against
its own SDK. It is not added to `PATH`. Older LiberNT revisions still use
`llvm-mingw` and the LLVM-MinGW RISC-V toolchain at
`~/.local/opt/rosbe/llvm-mingw-riscv24`, which the bootstrap keeps installing
during the transition. A host without a published build skips a toolchain
with a warning and keeps the rest of the install.

The script always replaces any previous tree at `~/.local/opt/rosbe` with a
fresh toolchain. On macOS, `com.apple.quarantine` is cleared after extraction
as a defensive measure for offline (Safari-downloaded) installs — the typical
`curl | sh` flow doesn't set the xattr in the first place.

The Windows bundle carries the same toolchains as `llvm` and
`llvm-mingw-riscv24` next to `llvm-mingw`, also off `PATH`.

On Windows, `rosbe install` verifies the downloaded bundle against
`SHA256SUMS.txt` and the release's GitHub artifact attestation before
activating it under `%LOCALAPPDATA%\RosBE`.

Useful Windows commands:

```powershell
rosbe status
rosbe update
rosbe disable
rosbe remove
```

Useful Linux Docker commands:

```bash
rosbe enable
rosbe status
rosbe update
rosbe disable
```

For the Linux / macOS host install, run `~/.local/bin/rosbe-shell` or source
`~/.local/opt/rosbe/rosbe-env.sh` before configuring your build. The host
bootstrap installs only the toolchains; use your distro / Homebrew packages
for CMake, Ninja, Flex, and Bison.

## What you get

| Component | Version |
|-----------|---------|
| LLVM-MinGW (Clang + lld + libc++) | 24.0.0git (20261007) |
| LLVM-MinGW RISC-V (Clang + lld, kept off `PATH`) | 24.0.0git (20261007) |
| MinGW-GCC (crosstool-NG Canadian-cross, UCRT) | 16.2.0 |
| CMake | 3.31.6 |
| Ninja | 1.12.1 |
| Flex + Bison (winflexbison) | 2.6.4 / 3.8.2 |
| QEMU (Windows bundle) | 11.1.0 |

Both LLVM toolchains are built from one LLVM fork
([sjljeh/llvm-project](https://github.com/sjljeh/llvm-project), branch
`libernt`). LLVM-MinGW also carries the PowerPC Windows NT backend
(`powerpcle-pc-windows-msvc`, compiler and linker only).

Targets: `i686`, `x86_64`, and `aarch64` (Windows UCRT). The RISC-V toolchain
targets `riscv64-w64-windows-gnu` and ships the compiler, linker, and binary
utilities only — no MinGW-w64 CRT or headers.

## Repository layout

- `bootstrapper/`: Rust source for the Windows `rosbe.exe` bootstrapper.
- `scripts/package.sh`: produces the Windows toolchain ZIP, `rosbe.exe`, the
  winget bootstrapper ZIP, and `SHA256SUMS.txt`.
- `scripts/build-llvm.sh`: builds and packs the LLVM host toolchain pinned in
  `scripts/versions.env` (`LLVM_NATIVE_*`). The archives live on the
  `llvm-<version>` release; `.github/workflows/riscv-toolchain.yml` builds them
  for each host platform (Linux x86_64 / aarch64, macOS universal, and Windows
  x86_64, which is cross-compiled on Linux and then tested on a Windows runner
  with `scripts/smoke-llvm.sh`).
- `.github/workflows/riscv-toolchain.yml` also builds the LLVM-MinGW toolchain
  for each host platform from the LLVM fork and build recipe pinned in
  `scripts/versions.env`, and publishes it on the `llvm-mingw-<version>` release.
- `winget/`: local manifest templates used when publishing to `winget-pkgs`.

## Links

- Maintainer documentation: [wiki](https://github.com/ahmedarif193/winget-rosbe/wiki)
- Issues / feedback: [issue tracker](https://github.com/ahmedarif193/winget-rosbe/issues)

## License

MIT. Bundled third-party toolchains keep their own licenses.
