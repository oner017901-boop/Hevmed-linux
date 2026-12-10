# HevMed Linux

HevMed Linux is a Debian Bookworm i386 live system with a lightweight Openbox desktop, LightDM, Firefox ESR, and i2pd. Its visual style uses a dark purple night sky, a moonlit mountain background, and a wolf silhouette.

The desktop is intentionally kept small for older hardware, including Atom-class systems with around 512 MB RAM. This is a design target, not a measured memory guarantee; available memory, graphics hardware, and workload affect actual use.

## Build the ISO

Build on a Debian/Ubuntu x86_64 host with root access, internet, and at least 15 GB of free disk space. Install the build tools and run:

```sh
sudo apt-get install live-build debootstrap xorriso squashfs-tools isolinux syslinux-common
sudo ./build-iso.sh
```

The generated image is `build/HevMed-Linux-i386.iso`. The build refuses to overwrite an existing output, so an older ISO in the repository root remains untouched.

The `Build i386 live ISO` GitHub Actions workflow runs only on pushes to the dedicated `oner017901-boop-hevmed-linux-iso-workflow` branch. It checks free disk space, validates the shell/configuration inputs, builds in a Debian Bookworm container, checks the ISO filesystem and BIOS boot metadata, and runs a headless QEMU boot smoke test with 512 MB RAM. The workflow artifact is temporary and retained for seven days; this does not certify graphical startup on physical hardware.

## Desktop and startup

LightDM is the only graphical session manager. The live user is started in the Openbox session; `xinit`, `startx`, nodm, and the custom display-manager service are not used. The existing VM report records the black-screen result from the earlier build. A new build and boot test are needed to verify the fix.

## Firefox and I2P

i2pd starts automatically and listens only on loopback. Firefox ESR is locked to the local i2pd HTTP proxy at `127.0.0.1:4444` for HTTP and HTTPS, with direct failover, DNS prefetch, speculative connections, and WebRTC disabled. Firefox requests should fail rather than use the direct network when the proxy is unavailable; other applications are not routed through I2P by this policy.

I2P sites can take time to load while tunnels establish. Clearnet sites may fail or be slow when the configured I2P outproxy is unavailable. This is a browser policy, not a browser add-on.

## `love` command

- `love` prints `Hevi ❤️` once per second until interrupted with Ctrl+C.
- `love me` prints “HevMed loves you” in Turkish, English, Kurdish, Arabic, German, French, Spanish, Russian, Chinese, and Japanese, then exits.

## Source snapshot

`HevMed-Linux-github.zip` and `HevMed-Linux-source-code.txt` are historical supplied snapshots and contain pre-fix configuration. Do not use those archives as build inputs; the extracted repository files are authoritative.
