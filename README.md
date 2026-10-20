# LT6911UXE NanoKVM driver

Source-only repository for the NanoKVM PCIe HDMI-to-CSI-2 V4L2 subdevice driver.
The module and I2C driver are named `lt6911uxe-nanokvm`; the standard
`lontium,lt6911uxe` OF alias permits automatic device binding.

**Disable `CONFIG_VIDEO_LT6911UXE` in the host kernel.** Do not enable another
LT6911UXE driver matching the same I2C device. For manual testing:

```sh
modprobe lt6911uxe-nanokvm
```

Debian packaging and DKMS configuration live separately in
[lt6911-of-debian](../lt6911-of-debian/README.md). This repository has no
`debian/` directory. Source fixes belong here as Git commits; Debian-only
patches belong in the recipe.

This source repository contains no Debian build or publish workflows. The GitHub
App bridge observes pushes to `master` and version tags, then dispatches the
recipe repository’s `build.yml` on `main` with this repository, the exact source
SHA and optional raw tag. The recipe caller pins an immutable packaging SHA.
Publishing is manual in the recipe repository and reuses an existing artifact;
it never rebuilds.

The existing GitHub repository was renamed to `slopization/lt6911-of`; no code
was pushed, so the local split is not yet reflected remotely. Shared CI `v2`,
the new recipe repository, and the App installation must be activated before
remote builds. Historical commits retain the old combined layout.
