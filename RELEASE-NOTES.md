# HevMed Linux i386 ISO

Debian Bookworm-based i386 live ISO with a lightweight Openbox desktop, LightDM, Firefox ESR, and i2pd.

## Verification

- BIOS and UEFI boot entries and the live squashfs filesystem are present.
- Headless QEMU smoke test: 512 MiB RAM, 90 seconds.
- GitHub Actions: [run 48630759681](https://github.com/oner017901-boop/Hevmed-linux/actions/runs/48630759681).

The smoke test does not confirm graphical LightDM startup or physical-hardware compatibility; these remain unverified.
