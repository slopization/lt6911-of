# LT6911UXE Debian recipe

Recipe-only repository for `lt6911uxe-nanokvm-dkms`, using `3.0 (quilt)`.
Driver source lives in [lt6911-of](../lt6911-of/README.md); this tree contains no
driver source and no build/publish workflow. DKMS configuration is packaging
metadata under [debian](debian/dkms.conf).

The source repository's reusable build CI selects this repository by name and
pins a full recipe commit SHA. Recipe updates do not automatically affect builds:
update the source caller's pin manually. CI overlays this recipe onto an exported
source commit and changes the changelog only in the temporary build tree.

Non-Debian fixes are source commits. Debian-only patches belong in
`debian/patches/`. Source pushes/tags build artifacts; APT publication is a
separate manual source-repository workflow with no rebuild.

Local migration is committed, not pushed. Existing Git history is preserved,
including older commits with the combined source/recipe layout.
