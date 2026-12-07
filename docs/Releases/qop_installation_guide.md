# QOP Installation Guide 
This guide outlines the steps for installing a QOP package on either an OPX+ or OPX1000 device.

If you are looking for the hardware installation guides, please follow the following links: 

- [OPX+](../Hardware/opx+installation.md)
- [OPX1000](../Hardware/OPX1000_installation.md)

!!! Warning
    Please allow the booting process to finish after each step, and only move on to the next step once the device has finished booting (Appears green and in the "Operational" state).


## Installation Procedure
1. Open a web browser on a computer that has network access to the device you wish to update.
1. In the address bar, enter the IP address typically used to connect to your device.
This should open the Admin Panel.
1. Refer to the instructions below for your QOPA version and OPX type, and install each intermediate version until
you reach the desired release.

### OPX1000

#### Check the Current QOP Version

??? info "How to check the QOP version"

    === "QOPA 2.0.0 and higher"

        Select the cluster from the **Clusters Overview** page or from the sidebar. The current QOP version appears in the left sidebar.

    === "QOPA 1.x"

        The current QOP version appears in the upper-right corner of the Admin Panel.

#### Check the Current BSP Version

??? info "How to check the BSP version"

    === "QOPA 2.0.0 and higher"

        Open **Devices** from the left sidebar. The **BSP** column shows the BSP version for each device.

        ![BSP column on the Devices page in QOPA 2.x](../../hidden_pages/assets/bsp_qopa2.png)

    === "QOPA 1.x"

        On the topology page, click the controller icon in the upper-right corner. The controller details show the BSP version.

        ![BSP version in the controller details in QOPA 1.x](assets/BSP_132.png)

#### Find Your Upgrade Steps

Select your current QOP and QOPA versions and the QOP version you want to install. The tool lists the packages to install in order.

QOP_INSTALL_TOOL_OPX1000

#### Updating QOP, QOPA, or QOPF

=== "QOPA 2.0.0 and higher"

    The update flow is the same for all packages:

    1. Select the cluster from the sidebar.
    1. Navigate to the **Versions** page.
    1. Click the **Upload Version** button in the top right corner.
    1. Follow the on-screen instructions to upload the desired package. It will be automatically detected as QOP, QOPA, or QOPF.
    1. Once the version is uploaded, hover over the newly uploaded version and click `Install`.
    1. If installing QOPF, read the instructions in the pop-up window before proceeding.

=== "QOPA 1.x"

    === "QOP"
        1. In the Admin Panel, navigate to `Preferences > QOP`.
        1. Click the blue `Upload` button and follow the on-screen instructions to upload the desired QOP package.
        1. Once the version is uploaded, select the target cluster (if applicable) from the drop-down menu.
        1. Hover over the newly uploaded version and click `Install`.
    === "QOPA"
        1. In the Admin Panel, navigate to `Preferences > QOPA`.
        1. Click the blue `Upload` button and follow the on-screen instructions to upload the desired QOPA package.
        1. Once the version is uploaded, select the target cluster (if applicable) from the drop-down menu.
        1. Hover over the newly uploaded version and click `Install`.
    === "QOPF"
        1. In the Admin Panel, navigate to `Preferences > QOPF`.
        1. Click the blue `Upload` button and follow the on-screen instructions to upload the desired QOPF package.
        1. Once the version is uploaded, select the target cluster (if applicable) from the drop-down menu.
        1. Select the desired devices according to their hostnames.
        1. Hover over the newly uploaded version and click `Install`.
        1. Carefully read the instructions in the pop-up window. Once ready, follow the on screen instructions to start the installation.

### OPX+

=== "QOPA 2.0.0 and higher"

    Select the cluster from the **Clusters Overview** page or from the sidebar. The current QOP version appears in the left sidebar.

    === "QOP>=2.5.0"
        ![QOP_Versions_Flowchart](assets/QOP_Upgrade_flowchart_250_and_above.png)

        1. Select the cluster from the sidebar.
        1. Navigate to the **Versions** page.
        1. Click the **Upload Version** button in the top right corner.
        1. Follow the on-screen instructions to upload the desired QOPA package.
        1. Once the version is uploaded, hover over the newly uploaded version and click `Install`.
        1. Once the QOPA update is finished, repeat the steps above to upload and install the desired QOP package.

            !!! Note "Important note"
                For the best performance, please make sure to update the QOPA version to the latest one.

    === "QOP<=2.4.4"

        ![QOP_Versions_Flowchart](assets/QOP_Upgrade_flowchart_244_and_below.png)

        1. Select the cluster from the sidebar.
        1. Navigate to the **Versions** page.
        1. Click the **Upload Version** button in the top right corner.
        1. Follow the on-screen instructions to upload the desired QOP package.
        1. Once the version is uploaded, hover over the newly uploaded version and click `Install`.

=== "QOPA 1.x"

    The current QOP version appears in the upper-right corner of the Admin Panel.

    === "QOP>=2.5.0"
        ![QOP_Versions_Flowchart](assets/QOP_Upgrade_flowchart_250_and_above.png)

        1. In the Admin Panel, navigate to `Preferences > QOPA`
        1. Click the blue `Upload` button and follow the on-screen instructions to upload the desired QOPA package.
        1. Once the version is uploaded, select the target cluster from the drop-down menu.
        1. Hover over the newly uploaded version and click `Install`.
        1. Once the QOPA update is finished, navigate to `Preferences > QOP`
        1. Click the blue `Upload` button and follow the on-screen instructions to upload the desired QOP package.
        1. Once the version is uploaded, select the target cluster from the drop-down menu.
        1. Hover over the newly uploaded version and click `Install`.

            !!! Note "Important note"
                For the best performance, please make sure to update the QOPA version to the latest one.

    === "QOP<=2.4.4"

        ![QOP_Versions_Flowchart](assets/QOP_Upgrade_flowchart_244_and_below.png)

        1. In the Admin Panel, navigate to `Preferences > Versions`.
        1. Click the blue `Upload` button and follow the on-screen instructions to upload the desired QOP package.
        1. Once the version is uploaded, select the target cluster from the drop-down menu.
        1. Hover over the newly uploaded version and click `Install`.

!!! Note "Important notes"
    - The exact steps may vary slightly depending on your QOP Admin (QOPA) version.
    - Some versions may not display a progress bar during installation.
    - After installation is complete, press `Ctrl + F5` to refresh the page and clear the cache.
    - If any step fails, try repeating it a few times. If the issue persists, please contact QM support for assistance.
