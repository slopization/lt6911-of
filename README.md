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

The source build workflow pins an exact recipe commit. Pushes to `master` and
version tags build artifacts only. Publishing is a separate manual workflow
that selects an existing successful build; it never rebuilds.

Local split only: no GitHub source repository has been created or pushed, and
shared CI `v2` must be released before the callers can run remotely. Historical
commits retain the old combined layout; the current branch is source-only.
