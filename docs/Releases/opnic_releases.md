# OPNIC Releases

Here you can find release notes for the OPNIC software release package.
Each release bundles the OPNIC driver, SDK, and service (including the OPNIC CLI tool) into a single package with an installation script.
For installation and upgrade instructions, see the [OPNIC Installation Guide](../Hardware/OPNIC_Installation.md).

You can install OPNIC in one of two ways:

- **Server with internet access (recommended):** install from the QM package repository.
    1. Set up access with the [setup script](package_access.md#set-up-with-the-setup-script-linux).
    2. Install the OPNIC toolkit with `apt-get`: `opnic-toolkit`, or `opnic-toolkit-no-cuda` for a server without CUDA GPU support.
- **Server without internet access:** download the release zip for your server from the **Download** section of the release below, and run its installation script.
  From 1.1.0, the zips are on [packages.quantum-machines.co](https://packages.quantum-machines.co), as described in [Download a File Directly](package_access.md#download-a-file-directly).

## OPNIC 1.1.0

Released: December 2026

!!! Note
    When upgrading to 1.1.0 from OPNIC 1.0.x, first run `uninstall.sh` from the 1.0.x release package you installed from, whether you then install with `apt-get` or with the installation script.
    Upgrades from 1.1.0 and later do not need this step.
    See [OPNIC Drivers Installation and Update](../Hardware/OPNIC_Installation.md#opnic-drivers-installation-and-update) in the OPNIC Installation Guide.

### Download

??? Information "Download the release bundle manually"
    Choose the bundle that matches your server architecture and CUDA GPU support requirement. The files are on [packages.quantum-machines.co](https://packages.quantum-machines.co). Sign in with your token, then open the link again, because the site does not return you to the file after sign-in.

    | Bundle | Architecture | CUDA GPU Support |
    |---|---|---|
    | [opnic-release-v1.1.0-amd64-cuda.zip](https://packages.quantum-machines.co/opnic/bxbyw8H8x8C3) | x86_64 | Yes |
    | [opnic-release-v1.1.0-amd64-no-cuda.zip](https://packages.quantum-machines.co/opnic/DHTSQ9UESkJL) | x86_64 | No |
    | [opnic-release-v1.1.0-arm64-cuda.zip](https://packages.quantum-machines.co/opnic/8RSTAdkuUCGX) | ARM64 | Yes |
    | [opnic-release-v1.1.0-arm64-no-cuda.zip](https://packages.quantum-machines.co/opnic/VPiYfbd86sO4) | ARM64 | No |

The OPNIC SDK and service in the bundle are version 1.1.0. The other components, as shown by `opnic -vv version`, are:

| Component | Version |
|---|---|
| OPNIC driver | 2.0.0 |
| OPNIC CLI tool | 1.3.1 |
| OPNIC FPGA image | 05.01.06 |

### Compatibility

* QOP: {{ requirement("QOP", "3.10") }} or later.
* QOPA: {{ requirement("QOPA", "2.3.0") }} or later.
* qm-qua: {{ requirement("QUA", "1.6.0") }} or later.

### Release Notes

The following changes are relative to OPNIC 1.0.1.

**Added**

- Added support for multiple OPX1000s: a single OPNIC can exchange streams with a cluster of OPX1000s. More than 2 OPX1000s require a patch panel, and for more than 8 OPX1000s, contact Quantum Machines for the connection scheme. See [Multi-OPX1000 Support](../Guides/OPNIC_Guide.md#multi-opx1000-support).
- Added time-bounded receive from OPNIC streams. With `is_valid` and `duration`, `receive_from_stream()` waits a fixed number of clock cycles for a packet, and then sets `is_valid` to indicate whether a packet arrived, so the program timing stays deterministic. See [Time-Bounded Receive](../Guides/OPNIC_Guide.md#time-bounded-receive).
- Added the OPNIC FPGA image (bitfile) to the release bundle. The installer copies the image to `/opt/qm/images/qm-<version>.bit` and points `/opt/qm/images/qm.bit` at it. If the OPNIC runs a different image version, the installer flashes the bundled image and then resets the cards. Use `--skip-flash` to install the image without flashing it, or `--skip-bitfile` to skip the image entirely.
- The OPNIC service now checks the version of the loaded OPNIC driver on startup, and reports an incompatible driver in its status.
- `opnic version` now compares the installed version of each OPNIC component with the version that is running, including the FPGA image on each card, and shows a warning when they differ.

**Changed**

- Replaced the `opnic reset-card` command with `opnic reset`. The new command performs a PCIe hard reset of all OPNIC cards in the server together. Use `--yes` to skip the confirmation prompt.
- `opnic flash` now resets the OPNIC cards after flashing a new image. Use `--no-reset` to skip the reset.
- The installer now updates the OPNIC FPGA image, the Avahi publisher, the OPNIC driver, and the OPNIC CLI tool automatically.

**Fixed**

- Fixed corrupted and lost packets between the server and QUA, including with multiple outgoing streams. <!-- PB-1034, OPXK-29790 -->
- Fixed OPNIC sync failures and hangs, including after a chip signature mismatch, a software reset, or a large packet burst. <!-- OPXK-30226, OPXK-30169, OPXK-31909 -->
- Fixed QUA programs with OPNIC streams that compiled on one OPX1000 but failed on another. <!-- PB-917 -->
- Fixed `opnic status` hanging, and permission errors right after installation or boot.
- Fixed the first OPNIC sync failing after installing the OPNIC service with QOPA 2.x. Fixed in QOP 3.10.0. <!-- PB-1151 -->

**Known Issues**

- The first round-trip in a program is slower than the rest. Run a warm-up round-trip at the start of the program. <!-- PB-1166 -->
- Installing a new QOP version disconnects a paired OPNIC. Pair it again after the installation. <!-- PB-1245 -->
- Losing the Ethernet connection to the OPNIC host server for more than 1 second puts the cluster in a failed state. <!-- PB-1322 -->
- OPNIC's server-side programs must be started before the QUA program. If the QUA program starts first, the handshake fails and the OPNIC pipeline can get stuck. Run `opnic clear` to clean the pipeline. <!-- NA -->
- Streaming issues may occur between OPNIC's server and the QOP. <!-- PB-825 -->
- A stream from OPNIC's server to the QOP recycles all values after the first 1,024 when the data struct has three or more fields. Use data structs with fewer than 1,024 values. <!-- PB-668 -->

## OPNIC 1.0.1

Released: November 2026

### Download

??? Information "Download the release bundle manually"
    Choose the bundle that matches your server architecture and CUDA GPU support requirement:

    | Bundle | Architecture | CUDA GPU Support | SHA-256 Checksum |
    |---|---|---|---|
    | [opnic-release-v1.0.1-amd64-cuda.zip](https://qmpublic.s3.us-east-1.amazonaws.com/OPNIC/opnic-release-v1.0.1-amd64-cuda.zip) | x86_64 | Yes | `a484ed7aebfa926639afe1b4da02732dd735d33393fa3faf5b74b757c0c31684` |
    | [opnic-release-v1.0.1-amd64-no-cuda.zip](https://qmpublic.s3.us-east-1.amazonaws.com/OPNIC/opnic-release-v1.0.1-amd64-no-cuda.zip) | x86_64 | No | `167e2383d629402dd5e780541c4e66bd961bd1a23cf04bd39f4e76b2ba585032` |
    | [opnic-release-v1.0.1-arm64-cuda.zip](https://qmpublic.s3.us-east-1.amazonaws.com/OPNIC/opnic-release-v1.0.1-arm64-cuda.zip) | ARM64 | Yes | `cb85dbf93a910aa0ef363510ae9e4242cdac32bcf9a03724f7095778425c86cf` |
    | [opnic-release-v1.0.1-arm64-no-cuda.zip](https://qmpublic.s3.us-east-1.amazonaws.com/OPNIC/opnic-release-v1.0.1-arm64-no-cuda.zip) | ARM64 | No | `adc1e7b6de5c7129db6c2ed0c088cc9d2456af9858018551dc78669c4c117e60` |

### Compatibility

* QOP: {{ requirement("QOP", "3.7") }} or later.
* QOPA: {{ requirement("QOPA", "2.0.0") }} or later.

!!! Note
    To upgrade from an earlier release, run `uninstall.sh` from the new release package before running the installer.
    See [OPNIC Drivers Installation and Update](../Hardware/OPNIC_Installation.md#opnic-drivers-installation-and-update) in the OPNIC Installation Guide.

### Release Notes

The following changes are relative to OPNIC 0.9.

**Added**

- Added an installation script that installs the OPNIC driver, SDK, service, and CLI tool in one step, with separate CUDA and no-CUDA bundles for x86_64 and ARM64 servers.
- Added CUDA-Q support through the OPNIC bridge. See the [NVQLink CUDA-Q Guide](../Guides/NVQLink_CUDAQ_Guide.md).
- Added the `opnic status` command to the OPNIC CLI tool.
- Added automatic rebuild of the OPNIC driver on kernel updates.
- Added stable device names for OPNIC cards.

**Changed**

- Increased the OPNIC sync timeout to 5 minutes. <!-- PB-886, PB-1120 -->

**Fixed**

- Fixed several issues that could cause OPNIC sync with the OPX1000 to hang or fail, including after an OPNIC reset or link re-calibration. <!-- PB-1124 -->
- Fixed cases where the OPNIC service did not start after an unclean shutdown.
- Fixed I2C timeouts when accessing the OPNIC.
- Fixed data transfer issues on servers with an IOMMU enabled and in GPU stream kernels. <!-- PB-1129, PB-1136 -->
