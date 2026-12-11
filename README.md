# HevMed Linux

HevMed Linux is a Debian Bookworm i386 live system with a lightweight Openbox desktop, LightDM, Firefox ESR, and i2pd. Its visual style uses a dark purple night sky, a moonlit mountain background, and a wolf silhouette.

The desktop is designed for older hardware, including Atom-class systems with around 512 MB RAM. This is a design target, not a measured memory guarantee; actual use depends on hardware and workload.

## Included features

- LightDM is the sole graphical session manager; Openbox provides the desktop session.
- Firefox ESR is configured to use the local i2pd HTTP proxy. Direct fallback is disabled; other applications are not routed through I2P.
- `love` prints `Hevi` with a heart until interrupted. `love me` prints the requested translations once and exits.
- Clearnet sites may fail or load slowly if the I2P outproxy is unavailable.

## Build

On a Debian or Ubuntu x86_64 host with root access, internet, and at least 15 GB free disk space, install `live-build`, `debootstrap`, `xorriso`, `squashfs-tools`, `isolinux`, and `syslinux-common`, then run `sudo ./build-iso.sh`. The output is `build/HevMed-Linux-i386.iso`; the script refuses to overwrite an existing ISO.

## Verification status

GitHub Actions run [48630759681](https://github.com/oner017901-boop/Hevmed-linux/actions/runs/48630759681) successfully built this i386 ISO. ISO checks confirmed BIOS and UEFI boot entries and `/live/filesystem.squashfs`. A headless QEMU smoke test with 512 MiB RAM remained running for 90 seconds.

The smoke test does not verify the LightDM graphical login screen, desktop usability, or physical hardware compatibility. Those remain unconfirmed and require graphical/physical testing.

## Source archive note

The supplied `HevMed-Linux-github.zip` and `HevMed-Linux-source-code.txt` are historical pre-fix snapshots. The extracted source tree is authoritative; do not use those old snapshots as build inputs.
