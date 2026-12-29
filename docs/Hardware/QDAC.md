# QDAC

The QDAC is an extremely stable 24-channel voltage source, specifically designed to output low-noise (<10 nV/$\sqrt{Hz}$), high-resolution (25-bit), and ultra-stable ($\pm$2 $\mu$V over 2 weeks) voltages.
Each channel has five voltage generators working in parallel at a sample rate of 1 MS/sec: DC, sine, triangle, square, and an arbitrary waveform generator.
Additionally, each channel is equipped with a DC current sensor with a resolution down to a few
tens of pA, and three switchable low-pass filters (10 Hz, 10 kHz, 300 kHz).

![QDAC-II Compact image](assets/QDAC II compact product.png "QDAC-II Compact")

## Manuals and Firmware

Below are links to the manuals and firmware updates for the QDAC-II, QDAC-II Compact, and QDAC-I.

=== "QDAC-II / QDAC-II Compact"

    - [QDAC-II User Manual](assets/QDAC-II%20User%20Manual.pdf)
    - [QDAC-II Compact User Manual](assets/QDAC-II%20Compact%20Operation%20Manual.pdf)
    - [QDAC-II Compact Command Reference](assets/QDAC-II%20Compact%20Command%20Reference.pdf)
    - Firmware update version 14-1.70:
        - [Windows firmware updater*](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-14-1.70/1790165373-a10nd1/qdac2-fw-update_14-1.70.exe)
            - *SHA-256 checksum:* `bd1f929b9e8878fe48c2c446a604bbd7506424e494ac00e3cc611ae8a5861f30`
        - [MacOS firmware updater*](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-14-1.70/1790165373-a10nd1/qdac2-fw-update-macos_14-1.70)
            - *SHA-256 checksum:* `8f89e55dce728264446ef5dcbf6d1541ac1a540046ba429f20a0cc9110ebdcf5`
        - [Linux firmware updater*](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-14-1.70/1790165373-a10nd1/qdac2-fw-update-linux_14-1.70)
            - *SHA-256 checksum:* `340112cc9b488a84d0a974df9c37bd08f1b31beadebc2c3f888eb25aee4d435c`
    - [Firmware release notes](assets/QDAC-II%20Firmware%20Release%20Notes.pdf)
    
    !!! Important
        $*$ Please follow the instructions in the user manual for performing a firmware update.
        You'll need to tell Windows and MacOS that it is safe to run the executables.
        For MacOS, go to Preferences -> Security&Privacy / General and allow execution of the updater.

=== "QDAC-I"

    - [QDAC-I User Manual](assets/QDAC-I%20User%20Manual.pdf)
    - Firmware update version 1.07:
        - [Windows firmware updater](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/firmware-1.07/1765369755-gv9y4j/firmwareUpdaterWin_V_1.07.exe)
            - *SHA-256 checksum:* `b80a51258cc60f280e8dff8279852783c8b61c61fd85f94e02444bd382bba567`
        - [MacOS firmware updater](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/firmware-1.07/1765369755-gv9y4j/firmwareUpdaterMac_V_1.07)
            - *SHA-256 checksum:* `82b6a34c75a5ae86c07bc95a00e4f61952b43b3527a9ea8c9a8ff1923346f343`
        - [Linux firmware updater](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/firmware-1.07/1765369755-gv9y4j/firmwareUpdaterLin_V_1.07)
            - *SHA-256 checksum:* `4a1300bf5bca2ca7bb6af2faef0e4f06306ce778a623e6430b1ee8d491e92c84`
    - [Firmware update instructions](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/firmware-1.07/1765369755-gv9y4j/Updating+the+QDAC+firmware.pdf)
    - [Firmware release notes](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/firmware-1.07/1765369755-gv9y4j/QDAC+firmware+release+notes+v1.07%2B1.06.pdf)
    

=== "Previous firmware versions (QDAC-II)"

    - 13-1.57
        - [Windows 13-1.57 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-13-1.57/1790165373-nokarr/qdac2-fw-update_13-1.57.exe)
            - *SHA-256 checksum:* `b2abf1bd8b0ead51af6f21d34e2e783c43f0411e7ca77bb9208cb149e320051f`
        - [MacOS 13-1.57 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-13-1.57/1790165373-nokarr/qdac2-fw-update-macos_13-1.57)
            - *SHA-256 checksum:* `04452e8e0a8d170c35f34313b662379259c3bada03be64539de916caad33c7b5`
        - [Linux 13-1.57 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-13-1.57/1790165373-nokarr/qdac2-fw-update-linux_13-1.57)
            - *SHA-256 checksum:* `4badac115ace1418ee813ce8b4c311590c0577b98abb722259507bf8ecba1ed3`
    - 13-1.54
        - [Windows 13-1.54 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-13-1.54/1790165373-12m8hs/qdac2-fw-update_13-1.54.exe)
            - *SHA-256 checksum:* `3bcc389449e90e2acd9a3fbf05cd99f099d532419955ea16727c9828269a19c4`
        - [MacOS 13-1.54 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-13-1.54/1790165373-12m8hs/qdac2-fw-update-macos_13-1.54)
            - *SHA-256 checksum:* `adb058094dc11ca48df567cbb289df3819f1f7f00a582aee6156142af68d437d`
        - [Linux 13-1.54 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-13-1.54/1790165373-12m8hs/qdac2-fw-update-linux_13-1.54)
            - *SHA-256 checksum:* `5d0176fa936ec0f98fa84a68697c9636891db982fb33cf5b4e03ab30e784fbc2`
    - 11-1.21
        - [Windows 11-1.21 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-11-1.21/1790165373-wr2d16/qdac2-fw-update_11-1.21.exe)
            - *SHA-256 checksum:* `731a5394fd85a42fb6379561acd1a4fb575527cbb8f2a7351959a419773a819b`
        - [MacOS 11-1.21 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-11-1.21/1790165373-wr2d16/qdac2-fw-update-macos_11-1.21)
            - *SHA-256 checksum:* `95385ca5bb0c2139e7ef35495f5062e224c36648f9f248efa36cab31a6707aea`
        - [Linux 11-1.21 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-11-1.21/1790165373-wr2d16/qdac2-fw-update-linux_11-1.21)
            - *SHA-256 checksum:* `3b9d8072849e2dc1ef04cc9ea4ad38fa166372593f965f894703dff38a630a79`
    - 7-0.17.5
        - [Windows 7-0.17.5 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-7-0.17.5/1790165373-qlllme/qdac2-fw-update_7-0.17.5.exe)
            - *SHA-256 checksum:* `59cf3250898d3dca35cd69c7921151b46697a5bd4be49f9e0b79c719bae3847a`
        - [MacOS 7-0.17.5 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-7-0.17.5/1790165373-qlllme/qdac2-fw-update-macos_7-0.17.5)
            - *SHA-256 checksum:* `185ce68e82a2f7dfd3cb73202b8f5123d29e11acecaa3f2504ca752f37926296`
        - [Linux 7-0.17.5 firmware updater](https://qmpublic.s3.amazonaws.com/QDAC_II/firmware-7-0.17.5/1790165373-qlllme/qdac2-fw-update-linux_7-0.17.5)
            - *SHA-256 checksum:* `e19dcba2b265ea160d7c5aa8dd8e8b9354033d5b0071788c27561b38e54a33ad`


## Drivers and Code Examples

=== "QDAC-II / QDAC-II Compact"
    
    - The [QDAC-II QCoDeS driver](https://github.com/QCoDeS/Qcodes_contrib_drivers/tree/main/src/qcodes_contrib_drivers/drivers/QDevil) is located in the _QCoDeS_contrib_drivers_ repository.
    - QCoDeS coding examples can be found [here](https://qcodes.github.io/Qcodes_contrib_drivers/examples/QDevil/index.html).
    - Other miscellaneous Python applications and snippets can be found [here](https://github.com/QDevil/qdac2-tools).

=== "QDAC-I"

    - The [QDAC-I QCoDeS driver](https://github.com/QCoDeS/Qcodes_contrib_drivers/tree/main/src/qcodes_contrib_drivers/drivers/QDevil) is located in the _QCoDeS_contrib_drivers_ repository.
    - QCoDeS coding examples can be found [here](https://qcodes.github.io/Qcodes_contrib_drivers/examples/QDevil/index.html).
    - [Python driver 1.22 for firmware version 1.07](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/python-1.22-for-firmware-1.07/1765369755-0p0nye/qdac.py)
    - Labber driver v1.01:
        - [QDevil_QDAC.py](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/labber-driver-1.01/1765369755-efnp86/QDevil_QDAC.py)
        - [QDevil+QDAC.ini](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/labber-driver-1.01/1765369755-efnp86/QDevil+QDAC.ini)
        - [QDevil+QDAC+SW+Ramping.ini](https://qmpublic.s3.us-east-1.amazonaws.com/QDAC/labber-driver-1.01/1765369755-efnp86/QDevil+QDAC+SW+Ramping.ini)

## Front Panel

=== "QDAC-II Compact"

    ![QDAC-II Compact Front](assets/QDAC II compact front.jpg "QDAC-II Compact Front Panel")

    The front panel features a indicator status LED as well as a monitor port that can be connected in parallel to any of the 24 output channels to monitor the applied output.

=== "QDAC-II"

    ![QDAC-II Front](assets/QDAC II front.jpg "QDAC-II Front Panel")

    The front panel has 24 BNC connectors as the voltage outputs.
    Their shields are connected to the common chassis ground and the output series resistance is 50 Ω.
    In addition, three trigger outputs (no. 1-3) are in the right most column.
    Their shields and signals are galvanically isolated from the rest of the QDAC, to avoid ground loops.

## Back Panel

=== "QDAC-II Compact"

    ![QDAC-II Compact Back](assets/QDAC II compact back.png "QDAC-II Compact Back Panel")

    On the left side of the back panel is the 24 channel Fischer connector carrying the QDAC-II Compact voltage outputs. The shields of all channels are connected to the common chassis ground and the output series resistance is 50 Ω for each channel.
    Furthermore, you can find the power, the USB, and LAN connectors on the back panel.
    The power is supplied by the Quantum Machines QPSU, which is a linear power supply with galvanic isolation to mains ground.
    Both the LAN and USB connectors feature galvanic isolation for both ground and signals, to avoid ground loops.
    
    There are four trigger inputs (no. 1-4) on the back panel, all galvanically isolated.
    No. 3 and 4 are also used as inputs for clock and synchronization to connect multiple QDAC-II Compact units.
    Furthermore there are five trigger outputs (no. 1-5) on the back panel, of which 3 are galvanically isolated and 2 are not galvanically isolated.
    These last two trigger outputs (no. 4-5) can also be used to synchronize multiple QDAC-II units.

=== "QDAC-II"

    ![QDAC-II Back](assets/QDAC II back.jpg "QDAC-II Back Panel")

    Most important on the back panel are the power, the USB, and LAN connectors.
    The power is supplied by the Quantum Machines QPSU, which is a linear power supply with galvanic isolation to mains ground.
    Both the LAN and USB connectors feature galvanic isolation for both ground and signals, to avoid ground loops.
    
    There are four trigger inputs (no. 1-4) on the back panel, all galvanically isolated.
    No. 3 and 4 are also used as inputs for clock and synchronization to connect multiple QDAC-II units.
    Furthermore there are two trigger outputs (no. 4-5) on the back panel, which are **not** galvanically isolated.
    These trigger outputs can also be used to synchronize multiple QDAC-II units.
    
!!! important
    - If you are using the device rack-mounted, please ensure that it is galvanically isolated from the rack to avoid ground loops.
    - Preferably place the QPSU power supply as far away from the QDAC instrument as the cable permits, and preferably not on the same vertical axis, to minimize 50/60 Hz noise.
