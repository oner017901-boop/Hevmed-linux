# GitHub upload guide

The project source is already pushed to the repository's `oner017901-boop-hevmed-linux-iso-workflow` branch. The repository description and `main` branch were not changed.

## Recommended: attach the ISO to a GitHub Release

1. Open the existing `Hevmed-linux` repository and choose **Releases**.
2. Create a release with a tag such as `hevmed-linux-i386-2026.12.11`.
3. Attach `HevMed-Linux-i386.iso` and `SHA256SUMS.txt` as release assets.
4. Use `RELEASE-NOTES.md` as the release notes if desired.

Do not try to commit the ISO as a regular repository file: it is about 1.14 GB and exceeds GitHub's 100 MB per-file limit. `HevMed-Linux-source.zip` is a convenience archive of the tracked source at the current branch HEAD; the actual source is already available in the branch.
