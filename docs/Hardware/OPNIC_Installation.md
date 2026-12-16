# OPNIC Installation Guide
The following page describes the installation procedure of an OPNIC - including connectivity to the OPX1000, configuration, and initialization as part of the QM Open Acceleration Stack.

## Components
### OPNIC Hybrid Link - Physical Components
- **OPNIC**: OP Network Interface Card, installed in the host server's PCIe port
- **Server**: Server / Computer driving the classical computation. Also referred to as the "**OPNIC host server**"
- **OPX1000**: Ultra low latency Quantum control and readout controller

### Server Installation
**Important**: Before proceeding with OPNIC installation, you must first complete the server setup. Follow the detailed instructions [here](#appendix-1-server-installation) to install all required dependencies.

### OPNIC Hybrid Link Software & Firmware Components
Software on the server consists of three open-source software components that are required to be installed on the server:

1. OPNIC Driver: A kernel driver for the OPNIC PCIe card
2. OPNIC SDK: A shared library that is used by user’s application on the server
3. OPNIC CLI tool: A CLI interface for managing the OPNIC (for example, a one-time sync with QOP, updating card FW, etc.)

For the changes in each OPNIC software release, see [OPNIC Releases](../Releases/opnic_releases.md).

!!! Warning
    Avoid running `sudo apt upgrade` on the server, as it may trigger unintended driver updates that are incompatible with the provided OPNIC drivers.

## OPNIC Installation in the Host Server

??? "OPNIC Mechanical Assembly"

    1. Power down the server completely and disconnect it from all power sources, then install the OPNIC in the server's designated PCIe slot
        * Mechanical assembly manual example for tray-based riser server [OPNIC Assembly Guide](assets/opnic_installation_in_a_server.pdf)
        * Server types and PCIe mounts may differ; always follow the manufacturer’s instructions for your model.

    2. Power on the server and update the PCI device database:

        * Connect the server to the internet.
        * Run the following command: `sudo update-pciids`
        * Verify the OPNIC is properly recognized by running `lspci` and confirm you see the device listed as: **Serial controller: Quantum Machines OPNIC**

??? "OPNIC Connection Schema"

    OPNIC communication requires an Ethernet connection between the OPX1000 and the server and an optical connection between the OPNIC and the OPX1000. Please follow these guidelines:

    * Make sure slot 1 is populated by an FEM or contact Quantum Machines support for an alternative connectivity configuration.
    * Optical connection - connect the OPNIC to the OPX1000s according to the [Cluster with OPNIC](OPX1000_installation.md#__tabbed_2_7) tab of the OPX1000 connectivity diagrams, under the section for your number of OPX1000s.

    * Network Communication - Ethernet connections should be based on the specific site/IT connectivity guidelines.

        **Make sure you can ping the OPX1000 from the server. The easiest way is to ensure they are on the same subnet. Alternatively, routing can be defined, please contact your IT department for support.**

### OPNIC Drivers Installation and Update

=== "Release>=1.1.0"

    Starting from OPNIC release 1.1.0, the OPNIC software is installed from the QM package repository with `apt-get`. For a server without internet access, use the installation script from the release zip instead.
    Before installing, complete the server setup described in [Appendix 1](#appendix-1-server-installation).

    1. If you are upgrading from OPNIC 1.0.x, remove the existing installation first, whichever installation method you use next. Skip this step for a new installation, or when upgrading from 1.1.0 or later.

        Run the uninstall script from the 1.0.x release package that you installed from. Replace `<release_number>` with that release number:

        ```bash
        cd opnic-release-<release_number>
        sudo ./uninstall.sh
        ```

    2. Install the OPNIC software using one of the following methods. Both methods also install the OPNIC FPGA image, and flash it if the OPNIC runs a different version.

        === "Server with internet access (recommended)"

            Set up access to the QM package repository with the [setup script](../Releases/package_access.md#set-up-with-the-setup-script-linux), then install the OPNIC toolkit:

            ```bash
            sudo apt-get update
            sudo apt-get install opnic-toolkit
            ```

            For a server without CUDA GPU support, install `opnic-toolkit-no-cuda` instead.

        === "Server without internet access"

            Download the release zip that matches your server architecture and CUDA GPU support requirement from [OPNIC Releases](../Releases/opnic_releases.md), copy it to the server, and unzip it.
            Enter the extracted release directory and run the installer for your selected variant:

            ```bash
            cd opnic-release-<release_number>
            sudo ./install.sh            # CUDA variant
            sudo ./install-no-cuda.sh    # No-CUDA variant
            ```

    3. Wait for the installation to finish, then update the PCI device database:

        ```bash
        sudo update-pciids
        ```

    4. Verify the installation by running:

        ```bash
        opnic -vv version
        ```
        Example output should look like:

        ```bash
        Cli Version: x.x.x.x
        SDK Version: x.x.x.x
        Service version: x.x.x.x
        Driver version: x.x.x.x
        FPGA version [OPNIC-262xyz]: x.x.x.x
        PLL version [OPNIC-262xyz]: x.x.x.x
        ```
        Where `OPNIC-262xyz` is the OPNIC's serial number, used to  identify it for pairing with the OPX1000.

    5. Pair the OPNIC via the Admin Panel - select the correct OPNIC from "Available devices" according to its S/N found in step 4, and click "Connect":
        ![OPNIC Pairing](assets/OPNIC_Pair_QOPA2.png)
    6. Pairing and synchronization complete automatically after the cluster restarts:
        ![OPNIC Connection](assets/OPNIC_Connected_QOPA2.png)

=== "Release 1.0.x"

    Starting from OPNIC release 1.0.0, the package now includes an automatic installation script that installs all the necessary OPNIC drivers, services, and components.
    Before installing, complete the server setup described in [Appendix 1](#appendix-1-server-installation).

    1. Download the OPNIC software package that matches your server architecture and CUDA GPU support requirement from [OPNIC Releases](../Releases/opnic_releases.md). Copy the directory into the server and unzip it.

    2. Enter the extracted release directory and add execute permissions to the scripts. Replace `<release_number>` with the downloaded release number:

        ```bash
        cd opnic-release-<release_number>
        chmod +x install.sh
        chmod +x uninstall.sh
        ```

        For the no-CUDA variant, also add execute permission to its installer:

        ```bash
        chmod +x ./install-no-cuda.sh
        ```

    3. If your server already has an earlier OPNIC release installed, run the uninstall script from the new release package to remove the existing installation. Skip this step for a new installation:

        ```bash
        sudo ./uninstall.sh
        ```
    4. Run the installer for your selected variant:

        **CUDA variant:**

        ```bash
        sudo ./install.sh
        ```

        **No-CUDA variant:**

        ```bash
        sudo ./install-no-cuda.sh
        ```

        Wait for the installation to finish, then update the PCI device database:

        ```bash
        sudo update-pciids
        ```
    5. Verify the installation by running:

        ```bash
        opnic -vv version
        ```
        Example output should look like:

        ```bash
        Cli Version: x.x.x.x
        SDK Version: x.x.x.x
        Service version: x.x.x.x
        Driver version: x.x.x.x
        FPGA version [OPNIC-262xyz]: x.x.x.x
        PLL version [OPNIC-262xyz]: x.x.x.x
        ```
        Where `OPNIC-262xyz` is the OPNIC's serial number, used to  identify it for pairing with the OPX1000.

    6. Pair the OPNIC via the Admin Panel - select the correct OPNIC from "Available devices" according to its S/N found in step 5, and click "Connect":
        ![OPNIC Pairing](assets/OPNIC_Pair_QOPA2.png)
    7. Pairing and synchronization complete automatically after the cluster restarts:
        ![OPNIC Connection](assets/OPNIC_Connected_QOPA2.png)

## Appendix 1: Server Installation

### Minimum OPX1000 Configuration

For the minimum QOP, QOPA, and qm-qua versions that each OPNIC release requires, see the Compatibility section of that release in [OPNIC Releases](../Releases/opnic_releases.md).

### Minimum OPNIC Host Server Configuration

OPNIC host server minimal configuration:

* OS: Ubuntu Ver. 24.04
* GCC13
* CMake ≥ 3.25.5
* make
* NVIDIA Open kernel drivers compatible with GPU installed
* CUDA toolkit 12-8

### Recommended Installation Steps
!!! Warning
    * Server‑specific installation procedures may vary by vendor and hardware configuration. When in doubt, consult the system vendor.
    * The following installation notes apply to Ubuntu on Aarch64 or x64 systems. Make sure to install the NVIDIA drivers that match your configuration. Applying the wrong configuration may stall your system.

=== "Ubuntu 24.04 **ARM64**"
    ??? "1. Linux installation"
        - Download and install Ubuntu 24.04 ARM64 Server from: [link](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/)
        - Create a bootable USB drive (disk‑on‑key) and install the OS using a preferred USB imaging tool (for example, Rufus or Ventoy).

    ??? "2. Install GCC13"

        Run the following commands:
        ```bash
        sudo apt install software-properties-common -y
        sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
        sudo apt update
        sudo apt install gcc-13 g++-13 -y
        # make gcc13 the default version
        sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
        sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100
        # verify
        gcc --version
        cc --version
        ```

        Update and run bashrc:
        ```bash
        grep -qxF 'export CC=gcc' ~/.bashrc || echo 'export CC=gcc' >> ~/.bashrc
        source ~/.bashrc
        ```

    ??? "3. Install cmake"

        Run the following commands:
        ```bash
        # download cmake installer
        wget https://github.com/Kitware/CMake/releases/download/v3.31.6/cmake-3.31.6-linux-aarch64.sh

        # grant execution permission
        sudo chmod +x cmake-3.31.6-linux-aarch64.sh

        # run it. agree to the license and type 'Y' when it asks if you want to install it in the default folder
        ./cmake-3.31.6-linux-aarch64.sh

        # move it to /opt
        sudo mv cmake-3.31.6-linux-aarch64/ /opt/cmake-3.31.6

        # add symbolic links in /usr/local/bin to point to the cmake you just installed
        sudo ln -sf /opt/cmake-3.31.6/bin/ccmake /usr/local/bin/ccmake
        sudo ln -sf /opt/cmake-3.31.6/bin/cmake /usr/local/bin/cmake
        sudo ln -sf /opt/cmake-3.31.6/bin/cmake-gui /usr/local/bin/cmake-gui
        sudo ln -sf /opt/cmake-3.31.6/bin/cpack /usr/local/bin/cpack
        sudo ln -sf /opt/cmake-3.31.6/bin/ctest /usr/local/bin/ctest

        # test
        cmake --version
        ```

    ??? "4. Install Ninja and make"

        Run the following command:
        ```bash
        sudo apt install ninja-build -y
        sudo apt install make
        ```

    ??? "5. Install and update NVIDIA driver"
        !!! Warning
            Make sure to install the NVIDIA drivers that match your configuration. Applying the wrong configuration may stall your system.
        Run the following commands to update the system and install the NVIDIA optimized Ubuntu kernel variant and reboot:
        ```bash
        sudo DEBIAN_FRONTEND=noninteractive apt purge linux-image-$(uname -r) linux-headers-$(uname -r) linux-modules-$(uname -r) -y
        sudo apt update
        sudo apt install linux-nvidia-64k-hwe-24.04 -y
        sudo reboot now
        ```

        !!! Note
            Running GH200 may require GPU memory onlining (required for unified memory architecture) - consult vendor:
            ```bash
            sudo sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT="\(.*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 memhp_default_state=online_movable"/' /etc/default/grub
            sudo update-grub
            sudo reboot now
            ```

        Updating NVIDIA driver:
        ```bash
        sudo apt-get install linux-headers-$(uname -r)
        wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/sbsa/cuda-keyring_1.1-1_all.deb
        sudo dpkg -i cuda-keyring*.deb
        sudo apt-get update
        sudo apt-get install cuda-toolkit-12-8 -y
        sudo apt install nvidia-driver-590-server-open -y
        sudo reboot
        ```

        Check installation with:
        ```bash
        nvidia-smi
        ```

        To check and determine whether the CPU and GPU memory subsystems are up and functional, run the following commands
        ```bash
        lsmem
        ```

        map nvcc:
        ```bash
        grep -q 'export PATH=/usr/local/cuda-12.8/bin:$PATH' ~/.bashrc || echo 'export PATH=/usr/local/cuda-12.8/bin:$PATH' >> ~/.bashrc && source ~/.bashrc
        ```

    ??? "6. Validate correct gcc version"

        This step ensures the correct GCC version is used, as certain installations may inadvertently trigger a rollback to an earlier version
        ```bash
        # make gcc13 the default version
        sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
        sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100
        # verify
        gcc --version
        ```

=== "Ubuntu 24.04 **X86_64**"

    ??? "1. Linux installation"
        - Download and install Ubuntu 24.04.4 AMD64 Server from: [link](https://releases.ubuntu.com/noble/)
        - Create a bootable USB drive (disk‑on‑key) and install the OS using a preferred USB imaging tool (for example, Rufus or Ventoy).

    ??? "2. Install GCC13"

        Run the following commands:
        ```bash
        sudo apt install software-properties-common -y
        sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
        sudo apt update
        sudo apt install gcc-13 g++-13 -y
        # make gcc13 the default version
        sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
        sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100
        # verify
        gcc --version
        cc --version
        ```

        Update and run bashrc:
        ```bash
        grep -qxF 'export CC=gcc' ~/.bashrc || echo 'export CC=gcc' >> ~/.bashrc
        source ~/.bashrc
        ```

    ??? "3. Install cmake"

        Run the following commands:
        ```bash
        # CMake 3.31.6 Installation
        wget https://github.com/Kitware/CMake/releases/download/v3.31.6/cmake-3.31.6-linux-x86_64.tar.gz
        tar -xzf cmake-3.31.6-linux-x86_64.tar.gz

        # move it to /opt
        sudo mv cmake-3.31.6-linux-x86_64 /opt/cmake-3.31.6

        # Create System-wide CMake Symlinks
        sudo ln -sf /opt/cmake-3.31.6/bin/cmake /usr/local/bin/cmake
        sudo ln -sf /opt/cmake-3.31.6/bin/cpack /usr/local/bin/cpack
        sudo ln -sf /opt/cmake-3.31.6/bin/ctest /usr/local/bin/ctest
        sudo ln -sf /opt/cmake-3.31.6/bin/ccmake /usr/local/bin/ccmake
        sudo ln -sf /opt/cmake-3.31.6/bin/cmake-gui /usr/local/bin/cmake-gui

        # test
        cmake --version
        ```

    ??? "4. Install Ninja and make"

        Run the following commands:
        ```bash
        sudo apt install ninja-build -y
        sudo apt install make
        ```

    ??? "5. Install and update NVIDIA driver"
        !!! Warning
            Make sure to install the NVIDIA drivers that match your configuration. Applying the wrong configuration may stall your system.
        NVIDIA CUDA Repository Setup
        ```bash
        wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
        sudo dpkg -i cuda-keyring_1.1-1_all.deb
        sudo apt update
        ```

        NVIDIA Drivers 575 Installation
        ```bash
        sudo apt-get install nvidia-kernel-open-575 cuda-drivers-575 -y
        # CUDA Toolkit 12.8 Installation
        sudo apt install cuda-toolkit-12-8 -y
        ```

        CUDA Environment Setup
        ```bash
        grep -qxF 'export PATH=/usr/local/cuda-12.8/bin:$PATH' ~/.bashrc || echo 'export PATH=/usr/local/cuda-12.8/bin:$PATH' >> ~/.bashrc
        grep -qxF 'export LD_LIBRARY_PATH=/usr/local/cuda-12.8/lib64:$LD_LIBRARY_PATH' ~/.bashrc || echo 'export LD_LIBRARY_PATH=/usr/local/cuda-12.8/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
        source ~/.bashrc
        ```

        Check installation with:
        ```bash
        nvidia-smi
        ```

        To check and determine whether the CPU and GPU memory subsystems are up and functional, run the following commands
        ```bash
        lsmem
        ```

    ??? "6. Validate correct gcc version"

        This step ensures the correct GCC version is used, as certain installations may inadvertently trigger a rollback to an earlier version
        ```bash
        # make gcc13 the default version
        sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
        sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100
        # verify
        gcc --version
        ```

