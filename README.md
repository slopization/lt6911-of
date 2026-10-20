# LT6911UXE Debian recipe

Recipe-only repository for `lt6911uxe-nanokvm-dkms`, using `3.0 (quilt)`.
Driver source lives in [lt6911-of](../lt6911-of/README.md); this tree contains no
driver source. DKMS configuration is packaging
metadata under [debian](debian/dkms.conf).

Non-Debian fixes are source commits. Debian-only patches belong in
`debian/patches/`.

Local migration is committed, not pushed. Existing Git history is preserved,
including older commits with the combined source/recipe layout.

## Recipe-driven CI

The GitHub App bridge dispatches [build.yml](.github/workflows/build.yml) on this
repository’s default `main` branch for source `master` pushes and version tags.
It supplies string inputs `source-repository`, `source-sha` (full 40-character
commit SHA), and optional `source-tag` (raw tag, empty for snapshots). The caller
allowlists `slopization/lt6911-of`; arbitrary source repositories are skipped.
Sources contain no Debian workflows. The shared workflow verifies the checked-out
source SHA, exports committed source, and overlays the pinned recipe; changelog
updates exist only in the temporary build tree.

The literal packaging pin is `e8f32bfb1bd28b9ca6349de01395ded578e89f5e`. To change packaging,
commit it first, then manually update the caller to that existing SHA in a second
commit. A packaging pin preceding caller-only changes is intentional; do not
attempt a cyclic self-reference to the caller commit.

[Publish](.github/workflows/publish.yml) is manual with `build-run-id` and
`artifact-name` from a successful build in this recipe repository; it never
rebuilds. Default build artifacts are `debs-<source-sha>-trixie`. Provenance records
build/source/recipe repositories, source and recipe SHAs, raw source tag, suite,
and run ID. Source SHA is not the recipe workflow run’s `head_sha`.

Builds have no publishing secrets. Publication uses repository variable
`DEB_S3_COMPONENT` and organization secret `DEB_CREDENTIALS`. Default checkout
supports public sources; private sources require explicitly wiring the optional
shared `SOURCE_READ_TOKEN` secret in the recipe caller (never a bridge token in
workflow inputs). No remote, secret, or push is configured by this local migration;
release shared CI `v2` and deploy the bridge before remote use.
