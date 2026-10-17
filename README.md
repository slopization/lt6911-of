# LT6911UXE NanoKVM DKMS module

This repository packages the LT6911UXE HDMI-to-CSI-2 V4L2 subdevice driver
used by NanoKVM PCIe as a DKMS module.

The module is named `lt6911uxe-nanokvm.ko` and registers the I2C driver as
`lt6911uxe-nanokvm`, so it does not overwrite the upstream `lt6911uxe.ko`.
It exports the standard `lontium,lt6911uxe` OF alias and therefore loads and
binds automatically for a matching Device Tree node.

Do not enable or install another LT6911UXE driver on the same system. In
particular, the kernel used with this package must have
`CONFIG_VIDEO_LT6911UXE` disabled. Two drivers matching the same I2C device
make binding dependent on module registration order.

For manual testing, it can still be loaded explicitly:

```sh
modprobe lt6911uxe-nanokvm
```

The package does not install a `modules-load.d` entry. Normal OF modalias
handling loads it when the matching I2C device is instantiated.

Build the package with:

```sh
dpkg-buildpackage -us -uc -b
```

CI builds the native source package and validates its binary output in an
isolated `sbuild` environment. The `build` workflow runs on pushes to `main`
and only uploads build artifacts. The `publish` workflow has no push trigger:
it is started manually from the Actions tab, rebuilds `main`, signs, and
publishes through `deb-s3`.

Both workflows call the shared `slopization/debian-ci` workflow. The build
implementation is not stored in this repository.
