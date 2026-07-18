# LT6911UXE NanoKVM DKMS module

This repository packages the LT6911UXE HDMI-to-CSI-2 V4L2 subdevice driver
used by NanoKVM PCIe as a DKMS module.

The module is named `lt6911uxe-nanokvm.ko` and registers the I2C driver as
`lt6911uxe-nanokvm`, so it does not overwrite the upstream `lt6911uxe.ko`.
It intentionally does not export an OF or ACPI module alias. This prevents it
from racing the upstream driver during automatic module loading.

Load it explicitly after ensuring that the upstream driver is not bound:

```sh
modprobe lt6911uxe-nanokvm
```

The existing `lontium,lt6911uxe` Device Tree node is supported once the module
is loaded. Installing the package registers the module with DKMS but does not
configure it to load automatically.

Build the package with:

```sh
dpkg-buildpackage -us -uc -b
```
