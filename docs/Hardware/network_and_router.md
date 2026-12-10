# Network Overview and Configuration

## Possible Network Configurations

OPXes & Octaves shipped before October 2026 included an external router for network management, pre-configured by QM (hereafter, the QM router).
Starting from October 2026, the OPX1000 is no longer shipped with a QM router, and the network infrastructure is provided by the customer, with one Ethernet port per chassis.

!!! Important
    A router provided by the customer is not a replacement for the QM router.
    The QM router is delivered pre-configured for QM devices, and the configurations and instructions on this page that involve it apply to that unit only.
    If your system does not include a QM router, use Option A below, in which the devices are connected directly to your own network.

There are a few possible network configurations, and each modifies how we access the cluster. 
We list below four possible configurations and details on accessing the cluster. Please choose your relevant configuration by clicking on the tabs under the figure. 
Option A applies to any system. Options B, C and D require a QM router, and are therefore relevant only for systems that were shipped with one.

![Networkconfig_options](assets/Network_configuration.svg)

!!! Note
    If you plan to connect the system to your institution's network, please check if it requires whitelisting the MAC address.
    In Option A, the MAC addresses of the individual devices need to be whitelisted. In Option B, the QM router's MAC address needs to be whitelisted.
    All QM devices have their MAC address printed on them. To find the QM router MAC address, follow the [guide](#configuring-the-qm-router) below or contact your QM representative.

## Accessing the Cluster

=== "Option A"

    In this scenario, no QM router is used, and all QM devices are connected directly to your own network (typically a router).
    This is the configuration for OPX1000 systems that were shipped without a QM router, and it requires one Ethernet port per chassis.  
    
    !!! Note
        All QM devices shipped after June 2023 are configured to DHCP. Devices shipped before were configured with a static IP - 192.168.88.XXX.

    **Network Setup:**  
   
    1. Determine the IP requirements of your network, and set the devices' IPs accordingly, as described in [OPX1000 Device Network Settings](#opx1000-device-network-settings).
       If a static IP is required, it must be provided by the institution's IT department.
       Do not assign a static IP in the link-local range `169.254.0.0/16`. This range is reserved for automatic self-assignment. If an OPX1000 has a static IP in this range, the Admin Panel may still be reachable, but other operations, such as connecting from Python and running programs, fail. See [Recovering Access via a Link-Local Address](#recovering-access-via-a-link-local-address).
       Note that this frequently requires whitelisting the MAC addresses of all QM devices in advance.
   
    Accessing the Admin Panel and connecting to the cluster using Python can be done in the following way:  

    To access the Admin Panel, type any device's IP address or hostname in a web browser to access all clusters on the network.
    To find the address of a device, see [Finding and Addressing a Device](#finding-and-addressing-a-device).
    
    To open a communication with the cluster in Python, use the following:

    ``` python
    qmm = QuantumMachinesManager(host='MAIN_OPX_IP') # Connect to a cluster by using the cluster's main OPX IP address
    qmm = QuantumMachinesManager(host='ANY_QM_OPX_IP', cluster_name='My_cluster_name') # Alternatively, you can type the IP of any OPX, and use the `cluster_name` argument
    qmm = QuantumMachinesManager(host='qm-fa00e70104a0', cluster_name='My_cluster_name') # A device hostname can be used instead of its IP
    ```


=== "Option B"

    In this scenario, both the QM router and the client PC are connected to the institute's network, with the QM router listed as a device on the network. 
    All QM devices are in a local area network (LAN) behind the QM router.
   
    **Network Setup:** 
   
     1. If necessary, ensure the QM router is whitelisted with the institution's IT department.
   
     2. Connect the QM router to the network through port 1. By default, it will be assigned an IP through DHCP (Automatic).
    If a static IP is required, the IT department at the institution needs to provide it.
    More information on configuring the QM router can be found [here](#configuring-the-qm-router).  

    Accessing the Admin Panel and connecting to the cluster using Python can be done in the following way:  

    There is one Admin Panel for all devices and clusters that is accessible by typing the IP address of the QM router in a web browser. 
    If you are unsure what is the QM router's IP address is, see [here](#configuring-the-qm-router).
    Moreover, all clusters behind the router must have the same version for the Admin Panel to control them.
    
    To open a communication with the cluster in Python, use the following with the name of the cluster, as defined in the Admin Panel.

    ``` python
    qmm = QuantumMachinesManager(host='QM_Router_IP', cluster_name='My_cluster_name')
    ```


=== "Option C"

      In this scenario the QM router and the client PC are connected to a local unmanaged switch.
      All QM devices are in a local area network (LAN) behind the QM router.

      **Network Setup:**

     1. Connect the QM router to the switch through **port one** .

     2. Set the QM router's IP to a static one, as required by the switch's LAN. Instructions can be found [here](#configuring-the-qm-router). 

    Accessing the Admin Panel and connecting to the cluster using Python can be done in the following way:  

    There is one Admin Panel for all devices and clusters that is accessible by typing the IP address of the QM router in a web browser. 
    If you are unsure what is the QM router's IP address is, see [here](#configuring-the-qm-router).
    Moreover, all clusters behind the router must have the same version for the Admin Panel to control them.
    
    To open a communication with the cluster in Python, use the following with the name of the cluster, as defined in the Admin Panel.

    ``` python
    qmm = QuantumMachinesManager(host='QM_Router_IP', cluster_name='My_cluster_name')
    ```


=== "Option D"

    In this scenario, the client PC is directly connected to the QM router.  
    The QM devices and the PC are in a local area network (LAN) behind the QM router.

    **Network Setup:**  

      1. Ensure that **port 1 is unused** on the QM router.

      2. Connect the other ports to the PC and QM devices.  
    
    !!! Note
        If your PC is connected to another network (for example, for internet access) with a proxy server, this may result in conflicts and may require excluding the QM router network (192.168.88.xxx) from the proxy. 
        To accomplish this, you can follow [this guide](network_and_router.md#proxy-settings) and ask for assistance from the institution's IT personnel.
        It is recommended to set all QM devices (for example, OPXes and Octaves) to static IP addresses. Do not use the link-local range `169.254.0.0/16` for these addresses.  

    Accessing the Admin Panel and connecting to the cluster using Python can be done in the following way:  

    To access the Admin Panel, type any device's IP in a web browser to access all clusters on the network.
    To find the IP of the devices connected, follow the steps [below](#configuring-the-qm-router)
    
    To open a communication with the cluster in Python, use the following:

    ``` python
    qmm = QuantumMachinesManager(host='MAIN_QM_OPX_IP') # If you have multiple clusters in the network, use the main OPX of each cluster 
    qmm = QuantumMachinesManager(host='ANY_QM_OPX_IP', cluster_name='My_cluster_name')
    ```

## OPX1000 Device Network Settings

This section describes the network settings of an OPX1000 on its 1 GbE port, which is the port used to access the Admin Panel and to connect to the cluster from Python.

### Default IP Assignment

By default, the OPX1000 gets its IP address from a DHCP server on your network.
If no DHCP server responds, the device falls back to a link-local address, as described in [Recovering Access via a Link-Local Address](#recovering-access-via-a-link-local-address).
The device IP can be changed to a static address from the Admin Panel, as described in [Changing to a Static IP](#changing-to-a-static-ip).

### Finding and Addressing a Device

Every OPX1000 has the hostname `qm-<mac-address>`, where `<mac-address>` is the MAC address of the 1 GbE port written as 12 hexadecimal digits without separators. For example, a device with the MAC address `fa:00:e7:01:04:a0` has the hostname `qm-fa00e70104a0`. The MAC address is printed on a sticker on the device.

A device can be reached in the Admin Panel, or from Python, using any of the following addresses:

| Address | Example | Condition |
|---|---|---|
| IP address | `192.168.37.10` | Always available. When the device uses DHCP, find its IP in the DHCP lease table of your network, by its MAC address or by its `qm-<mac-address>` hostname. |
| Hostname | `qm-fa00e70104a0` | The device uses DHCP, and your network's DHCP server registers client hostnames in DNS. This depends on your network configuration; ask your IT department. With a static IP, the hostname resolves only if a DNS entry is added for it manually. |
| mDNS hostname | `qm-fa00e70104a0.local` | Your network does not block mDNS, and your operating system supports it. |
| Recovery IP or link-local address | `169.254.4.160` | For recovery and management access only. See [Recovering Access via a Link-Local Address](#recovering-access-via-a-link-local-address). |

### Changing to a Static IP

{{ requirement("QOPA", "2") }}

To change the IP address of an OPX1000:

1. Obtain the static IP address, netmask, gateway, and DNS servers from your institution's IT department.
2. Open the Admin Panel in a web browser using the device's current address, and go to the **Devices** page in the left sidebar.
3. Select the device in the table, and open its **Network Preferences**.
4. Select a static IP, and enter the IP address, netmask, gateway, and DNS servers.
5. Apply the change, and confirm it when prompted.
6. Reconnect to the Admin Panel using the new IP address. The connection to the previous address is lost once the change takes effect.

The following apply when changing the network settings:

- Only IPv4 addresses are supported.
- The network settings cannot be changed while a cluster operation or a device update is in progress.
- The device does not reboot. Its network connection restarts with the new settings.
- If the new settings are incorrect, the device may become unreachable. If a [Recovery IP](#recovery-ip-configurable-secondary-static-address) is enabled, you can use it to reach the device and correct the settings.
- To switch the device back to DHCP, use the same **Network Preferences** page.

Contact QM support if you need assistance with changing the device IP.

### Multiple Clusters on the Network

The Admin Panel discovers the QM devices and clusters on the network automatically.
Accessing the Admin Panel through any device lists all the devices and clusters it discovers, so there is no need to know the address of each device.

## Recovering Access via a Link-Local Address

{{ requirement("OPX1000", 3) }}

If an OPX1000 is set to DHCP but no DHCP server responds, the device falls back to a **link-local** address in the `169.254.0.0/16` range. This lets you regain access to the device without performing a factory reset.

!!! Note
    Link-local access is intended for **recovery and management access only**. You can reach the Admin Panel through a web browser over the link-local address, but full system functionality is not guaranteed. After regaining access, restore a valid IP address for normal operation. Do not set the device's primary static IP to a `169.254.x.x` address.

To connect to an OPX1000 over its link-local address:

1. Connect the OPX1000 directly to your computer with an Ethernet cable, or place both on an isolated network segment that has no DHCP server. With no DHCP lease available, your computer also self-assigns a `169.254.x.x` link-local address, placing it on the same subnet as the device.

    The device or your computer's network interface may need to be restarted for the link-local address to take effect. On Windows, you can release your computer's current DHCP lease by running `ipconfig /release`.

2. Open the Admin Panel in a web browser, using either the device's link-local IP address or its mDNS hostname `qm-<mac-address>.local` (for example, `qm-fa00e70104a0.local`). Depending on your operating system, the `.local` suffix may or may not be required. See [Finding and Addressing a Device](#finding-and-addressing-a-device) for the hostname format.

3. From the Admin Panel, set the device back to a valid IP address so it can be reached normally.

!!! Note
    From QOPA 2.1.0, the DHCP-failure link-local fallback can be turned off, for environments where a link-local address is not desired.

### Recovery IP (Configurable Secondary Static Address)

{{ requirement("OPX1000", 3) }} {{ requirement("QOPA", "2.1.0") }}

Starting from QOPA 2.1.0, the OPX1000 can keep a permanent **secondary static IP** in the `169.254.0.0/16` link-local range, in addition to its primary IP (DHCP or static). This is called **Recovery IP** in the Admin Panel—like the link-local fallback above, it's intended for recovery and management access only, not normal use—and provides a known, always-available recovery address, so you no longer need to discover a self-assigned link-local address as described above, even when the primary IP is a static address rather than a failed DHCP lease.

Starting from {{ requirement("BSP", "1.4.0") }}, Recovery IP is enabled by default, and its default octets are derived automatically from the device's MAC address (see below). On earlier BSP versions, Recovery IP must be enabled and configured manually, with no MAC-derived default.

The secondary address is configurable:

- The first two octets are fixed at `169.254`. The **third and fourth octets** can be changed.
- The **netmask** is configurable; the default is `255.255.0.0` (a `/16`), with the first two octets fixed at `255.255`.
- {{ requirement("BSP", "1.4.0") }} The default third and fourth octets are derived deterministically from the **fifth and sixth bytes** of the interface MAC address (converted from hexadecimal to decimal), so they are predictable per device while minimizing address collisions when multiple OPX1000 devices share a network. If a resulting octet would be a reserved value (`0` or `1`), it is incremented by 4—so `0` becomes `4`, and `1` becomes `5`.

For example, an OPX1000 with the MAC address `fa:00:e7:01:04:a0` is assigned the default secondary static IP `169.254.4.160` (`0x04` → `4`, `0xa0` → `160`). A MAC ending in `00:01` instead yields `169.254.4.5`, because the reserved values `0` and `1` are each incremented by 4.

This applies to both the 1 GbE and the 100 GbE interfaces.

!!! Note
    Like the link-local fallback above, Recovery IP is intended for **recovery and management access only**; full system functionality is not guaranteed over it.

!!! Note
    Recovery IP can be turned off independently of the link-local fallback, for example, in enterprise networks that do not permit a device to hold more than one IP address.

## Configuring the QM Router

This section applies to the QM router only, which is shipped pre-configured with the default password, IP address, and network described below.
It does not apply to a router provided by the customer, which must be configured according to the vendor's own instructions.

??? Router password
    
    The default username for the router is `admin` and he default password for the router, when received from QM, is blank.
    Some routers, when factory reset, will return to a default password which can be found on a sticker on the router.
    In order for the OPX to be able to configure the router, the password must be blank. 
    This can be changed via the GUI, or by using the command line interface (CLI) of the router:
        
    ```shell
    ssh -o "UserKnownHostsFile=/dev/null" -o "StrictHostKeyChecking=no" -m hmac-sha1,hmac-md5 admin@192.168.88.1
    # enter current password when prompted
    user set admin password=""
    ```

??? Information "Configuring the router to static IP"

    If static IP is needed for your system, follow these steps:

    1. Connect a computer to the router (to any port 2-10).
    2. Connect to the router web interface by typing in the browser `http://192.168.88.1:81`
    3. Click cancel in the change password dialog.
    4. Click **"Quick Set"** at the top banner.
    5. Set up the Static IP:

    ![staticIP](assets/staticIP.png)

    6. Click **"apply configuration"** to save changes.
    7. Disconnect the computer from the router.

    !!! Note
        The router's IP and MAC addresses can also be seen on this page.

??? Information "View the router's IP and MAC addresses"

    Use the touch screen on the router's front panel to view information and optional configuration. At any stage you
    can click back and return to the previous screen.

    1. Click on **"Interfaces"** once

    2. Click on **"ether1"**

    3. To view the IP address press **"Addresses"** and to view the MAC address press **"Info"**


??? Information "Check Devices IP"
    
    1. Connect the devices and a computer to the local network of the QM router (ports 2-10)
    2. In CMD run: 
    ```
    ssh -o "UserKnownHostsFile=/dev/null" -o "StrictHostKeyChecking=no" -m hmac-sha1,hmac-md5 admin@192.168.88.1 ip arp print
    ```
    3. Identify the IP of the device using its MAC addresses. The MAC address is printed on a sticker on the device.

## Proxy Settings

### Introduction

This guide is tailored for environments where network access and proxy configurations may interfere with normal operations.
And in which the computer connected to the OPXes via a LAN (as shown in [configurations C & D above](#possible-network-configurations)) and is also connected to another network with a proxy server.
These are common in academic institutions, corporate environments, and other organizations with strict network policies.

[![Network With Proxy](assets/Network_configuration_proxy.png)](assets/Network_configuration_proxy.png)

This guide provides instructions for configuring the proxy settings on the PC, by adding an exception for the LAN. 
These settings ensure uninterrupted communication with the OPX for both HTTP (Admin Panel) and gRPC protocols (Python job execution).

!!! Note
    All of the values that are written below (for example, `192.168.88`, `192.168.88.0/24`) are for the default MikroTik network, as appears in [Option D](#possible-network-configurations).
    Please adjust these values according to your network configuration.

---

=== "Windows"
    
    ### Browser Access to the Admin Panel
    
    Follow these steps to configure proxy settings for browser access:
    
    1. Open **Control Panel > Network and Internet > Internet Options**.
    2. Go to the **Connections** tab and click **LAN settings**.
    3. In the **Proxy server** section, click on **Advanced**:
        - Add `192.168.88` under **Exceptions**. (Replace `192.168.88` with your LAN prefix, if it is different)
        - Click **OK**.
        - [![Proxy settings](assets/proxy_http_windows.png)](assets/proxy_http_windows.png)
    
    ### Job Execution through Python
    
    1. Open the Start menu, search for **Environment Variables**, and click **Edit the system environment variables**.
    2. Click on  **Environment Variables**:
    3. Under **System variables**, click **New** and add the following:
        - Variable name: `no_proxy`
        - Variable value: `192.168.88.0/24` (Replace `192.168.88.0/24` with your LAN subnet, if it is different)
        - [![Proxy settings](assets/proxy_grpc_windows.png)](assets/proxy_grpc_windows.png)
    
    ### Command Line Tools (Advanced Usage)
    
    For connecting with a terminal (for example, PowerShell, CMD), set environment variables temporarily for the session:
    
    ```powershell
    $env:NO_PROXY = "192.168.88.0/24"
    ```
     (Replace `192.168.88.0/24` with your LAN subnet, if it is different)

=== "macOS"

    ### Browser Access to the Admin Panel
    
    1. Open **System Preferences > Network**.
    2. Select the active network interface (for example, Wi-Fi or Ethernet) and click **Advanced**.
    3. Go to the **Proxies** tab.
    4. If a proxy is enabled:
        - Uncheck the **Use Passive FTP Mode (PASV)** box.
        - Add your system’s LAN addresses to the **Bypass proxy settings for these Hosts & Domains** field (for example, `192.168.88.*` or `192.168.88.0/24`).
    
    ### Job Execution through Python
    
    1. Open the Terminal and edit the shell configuration file (for example, `.zshrc` or `.bash_profile`).
    2. Add the following lines:
    
        ```bash
        export no_proxy="192.168.88.0/24"
        ```
         (Replace `192.168.88.0/24` with your LAN subnet, if it is different)
    3. Save the file and run `source ~/.zshrc` or `source ~/.bash_profile`.

    !!! Note
        If you are using PyCharm, ensure these variables are explicitly added under: Run → Edit Configurations → EnvirVariables.

=== "Linux"

    ### Browser Access to the Admin Panel
    
    1. Open the network configuration tool for your desktop environment:
        - **GNOME**: Open **Settings > Network > Network Proxy**.
        - **KDE**: Open **System Settings > Network Settings > Proxy**.
    2. Set the **Proxy Method** to **Manual** if a proxy is enabled.
    3. Add your system’s LAN addresses to the **Ignore Hosts** or **No Proxy for** field (for example, `192.168.88.*` or `192.168.88.0/24`).

    ### Job Execution through Python
    
    1. Open a terminal and edit the shell configuration file (for example, `~/.bashrc`, `~/.bash_profile`, or `/etc/environment` for system-wide settings).
    2. Add the following lines:

        ```bash
        export no_proxy="192.168.88.0/24"
        ```
         (Replace `192.168.88.0/24` with your LAN subnet, if it is different)
    3. Save the file and run `source ~/.bashrc` or `source ~/.bash_profile`.

    !!! Note
        If you are using PyCharm, ensure these variables are explicitly added under: Run → Edit Configurations → EnvirVariables.

!!! Note
    The `no_proxy` environment variable is used globally by many applications, to determine which addresses should bypass the proxy.
    Configuring `no_proxy`, as shown above, is typically sufficient.
    It is also possible to set `no_grpc_proxy` in case Python (gRPC) related issues persist; when both are defined, `no_grpc_proxy` takes precedence for Python-based gRPC clients.
    
!!! Note
    It is also possible to force the Python client to ignore the proxy set by the environment variables by setting the `async_trust_env` parameter of the `QuantumMachinesManager` to `False`.
