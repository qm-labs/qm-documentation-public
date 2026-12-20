# NVQLink & CUDA-Q

**Quick links:** [Overview](#overview) · [Roles](#roles)
· [Prerequisites](#prerequisites) · [Installation](#installation)
· [Usage](#usage) · [No Classical Compute](#__tabbed_1_1) · [Device Calls](#__tabbed_1_2) · [Decoding Server](#__tabbed_1_3)
· [AI Assistant](#generating-a-flow-with-an-ai-assistant) · [Troubleshooting & Logging](#troubleshooting-logging)
· [Further resources](#further-resources) · [Release notes](#appendix-release-notes)

For what changed in each release, see the [release notes](#appendix-release-notes) at the end of this page.

## Overview

**QM Backend** is the layer that lets you run high-level quantum
programs written in [NVIDIA CUDA-Q](https://developer.nvidia.com/cuda-q) on a
OPX1000 controller. It implements Quantum Machines' side of
[NVIDIA NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/), the
open architecture for real-time orchestration between quantum and classical
computing resources—see the
[Quantum Machines NVQLink integration announcement](https://www.quantum-machines.co/press-release/quantum-machines-announces-nvidia-nvqlink-integration-extending-real-time-quantum-classical-computing-solution/)
for background on the partnership.

QM Backend consists of three services:

| Service | Role |
|---|---|
| `config-server` | Stores the device's **QUAM config** (wiring + gate implementations). |
| `ir-transpiler` | **Transpiles** gate-level programs into pulse-level QUA, using the config. |
| `cudaq-frontend` | Accepts **CUDA-Q** programs and drives transpilation + execution. |

These services run on a **dedicated QM Backend host**, separate from the QOP / OPX1000
device, which executes the resulting pulse program on the hardware.

![NVQLink / CUDA-Q data flow: on the QM Backend host, a calibrator publishes the
QUAM config to the config-server, and a client submits CUDA-Q programs to the
cudaq-frontend. The cudaq-frontend gets qubit data from the config-server and
the QUA program from the ir-transpiler, which gets the config and gates from the
config-server. The cudaq-frontend runs the job on the OPX1000, which drives the QPU. The OPX1000 connects over NVQLink, with
microsecond-latency communication, to the OPNIC card in the accelerator server.
There, in CUDA-Q Realtime, the OPNIC bridge (QM bridge plug-in) passes device
calls to either custom CPU or GPU device calls, written and deployed by a
classical code developer, or the CUDA-Q QEC decoding server, whose config the
developer generates, which receives syndromes and sends back corrections.](assets/nvqlink_cudaq_flow.png)

!!! Note "Relation to the OPNIC Hybrid Link"
    QM Backend's CUDA-Q path (publish config → submit program → transpile → run) does
    **not** go through the OPNIC link—`cudaq-frontend` talks directly to the
    OPX1000 controller. The OPNIC link is exercised at runtime when a kernel
    uses `cudaq::device_call` to invoke classical compute on the accelerator
    server—see the [Customized device calls](#__tabbed_1_2) flow below and the
    [OPNIC Hybrid Link Guide](OPNIC_Guide.md).

## Roles

| Role | Responsibility | Runs from |
|---|---|---|
| **Calibrator** | Publishes the QUAM config (device model + gate macros) to `config-server`. | The calibrator machine. |
| **Classical Code Developer** | Authors, compiles, deploys, and runs CPU/GPU device calls, or generates the decoder configuration and starts the decoding server. | The accelerator server. |
| **CUDA-Q Developer** | Writes and submits CUDA-Q programs to `cudaq-frontend`. | The client machine. |

The **data flow** is: calibrator → `config-server`; then client →
`cudaq-frontend`, which gets the QUA program from `ir-transpiler` (which fetches the
config and gates from `config-server`) → the OPX1000 controller → QPU → results.

## Prerequisites

- An **OPX1000 controller**, network-reachable from the QM Backend host, running QOP {{ requirement("QOP", "3.10") }} or later
  for release 0.3 (QOP 3.7 or later for release 0.2).
- A **classical accelerator with OPNIC installed**, connected to the
  OPX1000 controller over the low-latency OPNIC link. Release 0.3 requires
  [OPNIC 1.1.0](../Releases/opnic_releases.md#opnic-110) or later.
<!-- TODO: add the QUAM and quam_config_generator versions required on the calibrator machine for release 0.3. -->
- A **QM Backend host** running Ubuntu 22.04 or 24.04, with Python 3.11.
- SSH access to the QM Backend host and to the accelerator server, for
  installing/deploying software and reading logs.
- An access token for the QM package repository, provided by Quantum Machines.
- For the decoding server flow only: podman or Docker, and the NVIDIA driver, on the accelerator server.

Up to five machines are involved. The QM Backend host can be a dedicated system, or share a machine with the accelerator server or the calibrator machine:

| Machine | Role | Installed here |
|---|---|---|
| **OPX1000 controller** | Executes the pulse-level program on the hardware and produces measurement results. | QOP, at a supported version. |
| **QM Backend host** | Accepts CUDA-Q programs, transpiles them against the published config, and runs them on the OPX1000 controller. | `config-server`, `ir-transpiler`, `cudaq-frontend`. |
| **Accelerator server** | Runs the classical code that kernels call: your RPC handlers or the decoding server. Connected to the OPX1000 controller over the OPNIC link. | OPNIC driver, SDK, service, and CLI; the OPNIC bridge; cudaq-realtime; your RPC handlers or the decoding server container. |
| **Calibrator machine** | Builds and publishes the QUAM config that describes the device's wiring and gate implementations. | A Python environment with `quam` and `quam_config_generator`. |
| **Client machine** | Where the CUDA-Q developer writes and submits CUDA-Q programs. | The CUDA-Q client (`cudaq`, `nvq++`). |

See the [OPNIC Hybrid Link Guide](OPNIC_Guide.md) for the physical connection and pairing between the accelerator server and the OPX1000 controller.

---

## Installation

??? "Installation steps"

    <!-- TODO: add the link to the NVQLink repository on packages.quantum-machines.co (Cloudsmith) once it is published. -->

    **QM Backend host**

    1. Set up access to the QM package repository. You need an access token from Quantum Machines.
       [Installing QM Software Packages](../Releases/package_access.md) explains how to get a token, run the setup script, and install packages.

    2. Make sure the host runs Ubuntu 22.04 or 24.04 and has Python 3.11 installed. Backend services are compiled for Python 3.11, so they need exactly this version, even if the host also has a newer Python. If Python 3.11 isn't installed, one way to get it is the deadsnakes PPA:

        ```bash
        sudo add-apt-repository ppa:deadsnakes/ppa
        sudo apt update
        sudo apt install python3.11
        ```

    3. Install the release with the `nvqlink-be` package, which installs the release's three services:

        ```bash
        sudo apt update
        sudo apt install nvqlink-be
        ```
        Services installed by the package:

        | Package | systemd service | Port | Environment file |
        |---|---|---|---|
        | `qm-config-server` | `config-server` | 8050 | `/data/qm/config-server.env` |
        | `qm-ir-transpiler` | `irgwd` | 9511 | `/data/qm/ir-gateway.env` |
        | `qm-cudaq-frontend` | `cudaq-frontend` | 8000 | `/data/qm/cudaq-frontend.env` |

    4. During the installation, `apt` asks where to find the other components. Type each value, or press Enter to keep the default:

        | Question | What to enter | Default |
        |---|---|---|
        | `gw-host`, `gw-port` | The OPX1000 address and its gateway port | `localhost`, `9510` |
        | `opnic-host`, `opnic-port` | The address of the accelerator server, where the OPNIC service runs, and the service port | `localhost`, `8080` |
        | `opnic-serial` | The OPNIC serial number, shown by `opnic status` on the accelerator server. Enter `none` if there's no OPNIC | `none` |
        | `start-quam-config-client` | Whether `ir-transpiler` loads the QUAM config from the config-server. Keep `true` | `true` |
        | `quam-config-server-host`, `quam-config-server-port`, `quam-config-profile` | The config-server address and port, and the config profile to use. Keep the defaults when the config-server runs on this host | `localhost`, `8050`, `default` |

        `cudaq-frontend` uses the OPNIC service to check and connect a kernel's `cudaq::device_call`s before the kernel runs. Without an OPNIC, kernels that don't use `cudaq::device_call` still run normally.

        The answers are saved in the services' environment files. To change them later, run `sudo dpkg-reconfigure qm-cudaq-frontend-0.3.0` (or `qm-ir-transpiler-0.3.0`), or edit the environment file, and then restart the service.

    ??? "Unattended installation"

        Set the answers before running `apt install`. The question names use the package names without the version:

        ```bash
        sudo debconf-set-selections <<'EOF'
        qm-cudaq-frontend qm-cudaq-frontend/gw-host string <opx-host>
        qm-cudaq-frontend qm-cudaq-frontend/gw-port string 9510
        qm-cudaq-frontend qm-cudaq-frontend/opnic-host string <opnic-host>
        qm-cudaq-frontend qm-cudaq-frontend/opnic-port string 8080
        qm-cudaq-frontend qm-cudaq-frontend/opnic-serial string <opnic-serial>
        qm-ir-transpiler qm-ir-transpiler/start-quam-config-client boolean true
        qm-ir-transpiler qm-ir-transpiler/quam-config-server-host string localhost
        qm-ir-transpiler qm-ir-transpiler/quam-config-server-port string 8050
        qm-ir-transpiler qm-ir-transpiler/quam-config-profile string default
        EOF
        sudo DEBIAN_FRONTEND=noninteractive apt install nvqlink-be
        ```

    **Moving to another release:** install its package, for example `sudo apt install nvqlink-be-<new version>`. It replaces the installed release's packages.

    **Without internet access:** download the packages from the QM package repository on another computer and copy them to the host, as described in [Download a file directly](../Releases/package_access.md#download-a-file-directly).

    **Accelerator server**

    1. Make sure the server has CUDA 12.8 and the NVIDIA *open* kernel drivers installed, for example `nvidia-dkms-<version>-open`.

    2. Set up access to the QM package repository, as on the QM Backend host. See [Installing QM Software Packages](../Releases/package_access.md).

    3. If an earlier OPNIC bridge was installed from the `opnic-nvqlink-release-*.tar.gz` bundle, remove it first. Run the uninstall script from the extracted bundle folder:

        ```bash
        cd opnic-nvqlink-release-<tag>-<arch>
        sudo ./uninstall.sh
        ```

        Skip this step on a new installation.

    4. Install the OPNIC software, as described in the [OPNIC Installation Guide](../Hardware/OPNIC_Installation.md#opnic-drivers-installation-and-update):

        ```bash
        sudo apt update
        sudo apt install opnic-toolkit
        ```

    5. Install the OPNIC bridge:

        ```bash
        sudo apt update
        sudo apt install libopnic-cudaq-bridge-dev
        ```

        The package installs the static library `/usr/lib/libopnic-cudaq-bridge.a`, which you link into your RPC application, and the provider library `/usr/lib/libcudaq-realtime-bridge-opnic.so`, which the [decoding server](#__tabbed_1_3) loads.

    6. Check the OPNIC status:

        ```bash
        opnic status
        ```

        The installation is complete when the service is operational and the device is ready:

        ```
        Service: Operational
        =====OPNIC-1234AB=====
        Status: Operational
        Device: Ready
        Cluster state: Operational
        ```

        Right after the service starts, the device can show `Calibrating` and `Cluster state: Booting` for a minute or two. Then pair the OPNIC with the OPX1000 in the Admin Panel, as described in the [OPNIC Installation Guide](../Hardware/OPNIC_Installation.md#opnic-drivers-installation-and-update).

    7. Install cudaq-realtime 0.17.0, following NVIDIA's [cudaq-realtime installation guide](https://nvidia.github.io/cuda-quantum/0.17.0/using/realtime/installation.html).

    **Calibrator machine**

    1. Install the QUAM config generator in the Python environment you use for calibration:

        ```bash
        pip install quam-config-generator
        ```

        You use it to [create and publish the config](#1-create-and-publish-config-calibrator) to the config-server.

---

## Usage

Run the steps in this order:

1. [Create and publish the config](#1-create-and-publish-config-calibrator) (calibrator).
2. [Run the program](#2-run-the-program-client-and-accelerator-server), following the flow that matches what it needs from the accelerator server.

To generate the commands and code of a flow with an AI assistant, see [Generating a Flow with an AI Assistant](#generating-a-flow-with-an-ai-assistant).

### 1. Create and Publish Config (Calibrator)

Run from the **calibrator machine**, which needs `quam` and
`quam_config_generator` installed. Publishing pushes a QUAM
config to `config-server`. There are **three ways**, from most explicit (you
supply the gate macros) to fully automated.

??? "1. From a QuAM machine with implemented gates (macros)"

    Build your QuAM machine with its gate macros already defined (see the
    [QuAM documentation](https://qua-platform.github.io/quam/) on macros). Use the
    **`HLSWQuam`** class as your machine's root (or mirror its structure) so it
    serializes/loads the way `config-server` and `ir-transpiler` expect, then push it
    **as-is**—no gate injection, so you control exactly which gate each qubit/pair
    implements:

    ```python
    from quam_config_generator import generate_and_push_from_machine

    generate_and_push_from_machine(
        quam_machine=machine,                # your QuAM machine, gate macros already attached
        store_url="http://<host>:8050",
        profile="default",
    )
    ```

??? "2. From an existing QUAM state, injecting default gates"

    `generate_and_push` reads a **QUAM root** and adds the **default gate
    implementations to every active qubit and pair**—no hand-authored macros
    needed (the simplest path):

    ```python
    from quam_config_generator import generate_and_push

    generate_and_push(quam_root="/path/to/QUAM_ROOT", store_url="http://<host>:8050", profile="default")
    # add_default_gates_to_all_qubits / _pairs default to True
    ```

    `quam_config_generator` also ships a **CLI** wrapping this same path (generate +
    push from a QUAM root, no code)—the `qm-config-push` console script:

    ```bash
    qm-config-push --quam-root /path/to/QUAM_ROOT --store-url http://<host>:8050 --profile default
    # omit --profile to push every profile found under <quam_root>/config
    # --watch keeps it running, re-pushing on every source-file change (see method 3)
    ```

    **Expected QUAM-root structure**—one **profile** per device (for example, `default`):

    ```
    <quam_root>/
    ├── config/<profile>/
    │   ├── state.json     # the serialized QuAM machine (qubits, channels, params)
    │   └── wiring.json    # hardware wiring (controllers / FEMs / ports)
    ├── gates/<profile>/
    │   ├── single_qubit_gates.py   # default 1-qubit gate macros
    │   └── two_qubit_gates.py      # default 2-qubit gate macros
    └── quam_classes/<profile>/
        └── <your_pkg>/…            # importable package with your custom QuAM classes
    ```

    - **`config/<profile>/state.json` (+ `wiring.json`)**—your device's QuAM state.
      Its top-level `"__class__"` names your custom QuAM **root class**, which
      subclasses `quam.core.QuamRoot` and declares `active_qubit_names` /
      `active_qubit_pair_names`—the qubits/pairs the default gates are applied to.
    - **`quam_classes/<profile>/<your_pkg>/`**—an importable package providing that
      root class + any custom components the state references. `generate_and_push` adds
      it to the import path for you (from `<quam_root>/quam_classes`, overridable via
      `QUAM_CLASSES`).
    - **`gates/<profile>/*.py`**—the default gate macros: each a subclass of
      `SingleQubitGate` / `TwoQubitGate` (from `quam_config_generator.gates.gate_base`)
      with a `name` and an `apply()` that emits QUA.

??? "3. Watch & auto-push on change (`watch_generate_and_push`)"

    Same as (2)—**same QUAM-root structure**—but it **keeps the server in sync
    while you work**: it pushes once on start, then polls the profile's `config/` +
    `gates/` dirs every `poll_interval` seconds (default 60) and re-runs
    `generate_and_push` whenever a source file changes. It runs on a background
    daemon thread and returns a `ConfigWatcher`—call `.stop()` to end it.

    ```python
    from quam_config_generator import watch_generate_and_push

    watcher = watch_generate_and_push(
        quam_root="/path/to/QUAM_ROOT", store_url="http://<host>:8050", profile="default",
        poll_interval=60,     # seconds between checks
        push_on_start=True,   # push immediately, then on every change
    )
    # ... edit files under config/<profile>/ or gates/<profile>/ to trigger re-pushes ...
    watcher.stop()
    ```

**Verify the config landed** (any of the three):

```bash
curl "http://<host>:8050/version?profile=default"              # -> {"profile":"default","last_updated":…}
curl -o /dev/null -w "%{http_code}\n" \
     "http://<host>:8050/quam/config_and_gates?profile=default"   # -> 200 (what ir-transpiler fetches)
```

### 2. Run the Program (Client and Accelerator Server)

Choose the flow that matches your program:

| Flow | When to use it | What runs on the accelerator server | Available from |
|---|---|---|---|
| [No classical compute](#__tabbed_1_1) | The kernel runs only quantum operations and measurements | Nothing | All releases |
| [Customized device calls](#__tabbed_1_2) | The kernel calls your own classical functions with `cudaq::device_call` | Your own CPU or GPU RPC handlers (C++ / CUDA), built against cudaq-realtime | All releases |
| [Decoding server](#__tabbed_1_3) | The kernel sends syndromes to a QEC decoder and reads back corrections | NVIDIA's CUDA-Q QEC decoding server | Release 0.3 |

In the two device-call flows, start the server on the accelerator server first, then run the program from the client.

=== "No classical compute"

    #### No Classical Compute

    In this flow, the kernel runs only quantum operations and measurements, with no `cudaq::device_call`.
    It needs only the QM Backend services and the published config. The accelerator server isn't used.

    #### Usage (Client)

    Run from the **client machine**, which needs the CUDA-Q client installed. Point the target at the device's
    `cudaq-frontend`; the frontend transpiles the program (via `ir-transpiler`,
    using the config you published) and executes it on the device—from either
    **Python** or **C++**, below.

    **Target options**—same meaning whether set via Python's `set_target()`
    keyword arguments or C++'s `--quantum_machines-<argument>` compiler flags:

    | Arg | Values | Meaning |
    |---|---|---|
    | `qubit_mapping_mode` | **`backend`**—qubits assigned by the backend at compile time · `local_get_latest`—the *default* if omitted; the client fetches the latest qubit map and maps locally · `local_file`—read a previously fetched mapping from a local file | How logical qubits (`q[0]`, `q[1]`, …) map to physical device qubits. |
    | `executor` | **`sim`** / `simulator`—the *default* if omitted; runs on the gateway's pulse-level simulator · `qpu`—runs on the actual QPU/hardware · `mock`—a test-only path that doesn't reach the gateway at all | Whether the job actually executes on hardware. |
    | `simulator_duration` | an integer, for example, `3000` | How long the simulated run lasts—only relevant when `executor="sim"`. |
    | `api_key` | a string | Only needed if your `cudaq-frontend` deployment enforces authentication. |

    ##### Python

    Write the program to a **file**—`@cudaq.kernel` reads the kernel's source with
    `inspect`, so it must be an on-disk file (not stdin / `python -c`):

    ??? example "`bell.py`: Bell state with `cudaq.sample()`"

        ```python
        # bell.py
        import cudaq

        cudaq.set_target(
            "quantum_machines",
            url="http://<host>:8000",      # the device's cudaq-frontend
            qubit_mapping_mode="backend",  # qubits assigned by the backend at compile time
            executor="sim",                # run on the gateway's simulator
        )

        @cudaq.kernel
        def bell():
            q = cudaq.qvector(2)
            h(q[0])
            x.ctrl(q[0], q[1])

        result = cudaq.sample(bell, shots_count=100)
        result.dump()                                    # e.g. { 00:52 11:48 }
        counts = {bits: result.count(bits) for bits in result}
        print(counts)
        ```

    ```bash
    python3 bell.py
    ```

    **`cudaq.run()` is also supported** (API-wise), alongside `cudaq.sample()` above.
    Where `sample()` collects measurements into a histogram, `run()` requires the
    kernel to declare an explicit return type/value and returns the **raw per-shot
    return values** instead:

    ```python
    @cudaq.kernel
    def all_h() -> bool:
        q = cudaq.qvector(5)
        for i in range(4):
            h(q[i])
        mz(q[0])
        return mz(q[1])

    cudaq.run(all_h).dump()   # one bool per shot, instead of a bitstring histogram
    ```

    Supported return types: `bool` and `list[bool]` (for example, return every qubit's
    measurement)—with either `qubit_mapping_mode` (`backend`, or the client-side
    `local_get_latest`/`local_file` modes).

    ##### C++

    Pass target arguments on the `nvq++` compiler as
    `--quantum_machines-<argument> <value>`:

    ??? example "`bell.cpp`: Bell state in C++"

        ```cpp
        // bell.cpp
        #include <cudaq.h>

        __qpu__ void bell() {
          cudaq::qvector q(2);
          h(q[0]);
          cx(q[0], q[1]);
          mz(q);
        }

        int main() {
          auto result = cudaq::sample(bell);
          result.dump();                                    // e.g. { 00:512 11:488 }
        }
        ```

    ```bash
    nvq++ --target quantum_machines \
          --quantum_machines-url "http://<host>:8000" \
          --quantum_machines-executor "sim" \
          bell.cpp -o out.x
    ./out.x
    ```

    Notes:

    - **Publish the profile's config first** (see
      [Create and publish config](#1-create-and-publish-config-calibrator))—otherwise the frontend returns HTTP 500 (no config to transpile against).
    - The available qubits/gates come from the **published config**, so the
      number of qubits your kernel allocates must not exceed the qubits the
      device exposes.
    - **Results**—expected output types and the API for inspecting them:
      `cudaq.sample()` / `cudaq::sample()` return a `SampleResult` histogram
      (`.dump()`, `.count(bitstring)`, or iterate it directly, as shown above);
      `cudaq.run()` returns the raw per-shot return values instead (`bool` or
      `list[bool]`, per the supported types above). Both calls are synchronous
      and return only once the job completes on the device.

=== "Customized device calls"

    #### Customized Device Calls

    In this flow, you write the classical functions yourself, as CPU or GPU RPC handlers on the accelerator server, and a CUDA-Q kernel calls them with `cudaq::device_call`.

    ##### Device Call

    A kernel calls an RPC handler on the accelerator server with `cudaq::device_call`. The call travels over the OPNIC and is synchronous: the kernel waits for the handler's result.

    - `cudaq::device_call` is only supported from **C++**. There is no Python equivalent.
    - The kernel and the handler identify an RPC by its name: the handler is registered under the FNV-1a hash of the name the kernel declares.
    - Arguments and results are 32-bit words. Pass and return a 64-bit value as two `uint32` words, low word first.
    - From release 0.3, a handler can also return `void` (the kernel waits for the handler's acknowledgement) or two 32-bit words (`std::vector<std::uint32_t>` of size 2).

    #### Server (Accelerator Server)

    Run from the **accelerator server**:

    1. Write the RPC handlers: the classical functions the kernel calls, as GPU (`__device__`) or CPU functions. Start from the [examples](#device-call-examples).
    2. Register each handler in a function table, under the FNV-1a hash of its RPC name, and pass the table to the cudaq-realtime dispatcher and to the OPNIC bridge.
    3. Build the program against cudaq-realtime and the OPNIC bridge:

        ```bash
        cmake -B build -G Ninja -DCMAKE_PREFIX_PATH=<cudaq-realtime-path> .
        cmake --build build
        ```

    4. Run the program **as root**, since CUDA requires root to create the memory maps the OPNIC bridge uses. Keep it running while the client runs its kernels:

        ```bash
        sudo ./build/<your_executable>
        ```

    ##### Device Call Examples

    The release installs complete examples. A classical program on the accelerator server registers two RPC handlers, an increment and an add, and a CUDA-Q client kernel chains both through `device_call`.

    <!-- TODO: confirm the installed location of the examples. -->

    | Example | File | Runs on |
    |---|---|---|
    | GPU RPC handlers | `/usr/share/doc/nvqlink-be-0.3.0/examples/opnic-side/gpu/main.cu`, with its `CMakeLists.txt` | Accelerator server |
    | CPU RPC handlers | `/usr/share/doc/nvqlink-be-0.3.0/examples/opnic-side/cpu/main.cpp`, with its `CMakeLists.txt` | Accelerator server |
    | CUDA-Q client kernel | `/usr/share/doc/nvqlink-be-0.3.0/examples/cudaq-side/cudaq-side.cpp` | Client machine |

    ##### GPU Device Call RPC Handlers (Accelerator Server)

    `main.cu` registers the handlers as `CUDAQ_DISPATCH_DEVICE_CALL` entries, served by a persistent GPU kernel.
    In cudaq-realtime 0.17.0 (release 0.3), a GPU handler receives the request slot and the response slot: it reads its arguments after the `RPCHeader`, writes its result words after the `RPCResponse`, and sets `result_len`.
    Release 0.2 used cudaq-realtime 0.16.0, where a handler received `input`, `output`, `arg_len`, `max_result_len`, and `result_len` instead.

    ??? example "`main.cu`: GPU handler and function-table registration"

        ```cpp
        __device__ int rpc_add_one_handler(const void* rx_slot, void* tx_slot, std::size_t slot_size)
        {
            const auto* header = static_cast<const cudaq::realtime::RPCHeader*>(rx_slot);
            const std::uint32_t v = reinterpret_cast<const std::uint32_t*>(header + 1)[0];

            auto* response = static_cast<cudaq::realtime::RPCResponse*>(tx_slot);
            reinterpret_cast<std::uint32_t*>(response + 1)[0] = v + 1;
            response->result_len = sizeof(std::uint32_t);
            return 0;
        }

        // Function table entry: the function ID is the FNV-1a hash of the name the kernel calls.
        entries[0].handler.device_fn_ptr = reinterpret_cast<void*>(&rpc_add_one_handler);
        entries[0].function_id = cudaq::realtime::fnv1a_hash("rpc_add_one");
        entries[0].dispatch_mode = CUDAQ_DISPATCH_DEVICE_CALL;

        // Register the table with the dispatcher and with the OPNIC bridge.
        CUDAQ_CHECK(cudaq_dispatcher_set_function_table(dispatcher, &table));
        CUDAQ_CHECK(opnic_set_function_table(bridge_handle, &table));
        ```

    Build and run it on the accelerator server:

    ```bash
    cp -r /usr/share/doc/nvqlink-be-0.3.0/examples/opnic-side/gpu ~/gpu-example && cd ~/gpu-example
    cmake -B build -G Ninja -DCMAKE_PREFIX_PATH=<cudaq-realtime-path> .
    cmake --build build
    sudo ./build/<executable>
    ```

    ##### CPU Device Call RPC Handlers (Accelerator Server)

    `main.cpp` serves the same two RPCs as `CUDAQ_DISPATCH_HOST_CALL` entries, in the CPU dataplane's host dispatch loop. It needs no GPU.
    A host handler gets the raw slots, so it also fills the response header and echoes `request_id` and `ptp_timestamp`:

    ??? example "`main.cpp`: CPU handler and function-table entry"

        ```cpp
        void rpc_add_handler(const void* rx_slot, void* tx_slot, const size_t slot_size)
        {
            const auto* header = static_cast<const cudaq::realtime::RPCHeader*>(rx_slot);
            const auto* args = reinterpret_cast<const int32_t*>(header + 1);

            auto* response = static_cast<cudaq::realtime::RPCResponse*>(tx_slot);
            response->magic = CUDAQ_RPC_MAGIC_RESPONSE;
            response->status = 0;
            response->result_len = sizeof(int32_t);
            response->request_id = header->request_id;
            response->ptp_timestamp = header->ptp_timestamp;
            reinterpret_cast<int32_t*>(response + 1)[0] = args[0] + args[1];
        }

        entry.handler.host_fn = &rpc_add_handler;
        entry.function_id = cudaq::realtime::fnv1a_hash("rpc_add");
        entry.dispatch_mode = CUDAQ_DISPATCH_HOST_CALL;
        ```

    Build and run it the same way as the GPU example, from the `opnic-side/cpu` folder.

    #### Usage (Client)

    Run from the **client machine**, with the RPC handlers running on the accelerator server.

    ##### CUDA-Q Client Kernel (Client Machine)

    `cudaq-side.cpp` declares the RPCs with the names the handlers are registered under, and chains them in a kernel:

    ```cpp
    extern "C" {
      extern std::int32_t rpc_add_one(std::uint32_t value);
      extern std::int32_t rpc_add(std::int32_t a, std::int32_t b);
    }

    struct simple {
      auto operator()(std::int32_t input) __qpu__ {
        std::int32_t incremented = cudaq::device_call(rpc_add_one, static_cast<std::uint32_t>(input));
        return cudaq::device_call(rpc_add, incremented, incremented + 1);
      }
    };
    ```

    Compile and run it in the client container, with one of the accelerator-side examples running:

    ```bash
    docker cp cudaq-side.cpp <cudaq-client>:/tmp/cudaq-side.cpp
    docker exec <cudaq-client> nvq++ --target quantum_machines --quantum_machines-url "http://<host>:8000" \
      --quantum_machines-executor "qpu" --quantum_machines-qubit_mapping_mode "backend" \
      /tmp/cudaq-side.cpp -o /tmp/cudaq-side
    docker exec <cudaq-client> /tmp/cudaq-side
    ```

    ??? "Develop inside the client container with VS Code"

        For an interactive loop
        (editing, running, debugging with `cudaq` and the target already
        installed), attach VS Code to the running client container instead of
        copying files in and out:

        **1. Install the Dev Containers extension** in VS Code.

        **2. Make sure the client container is running**—either your
        already-running container, or start one yourself (a
        CUDA-Q client image):

        ```bash
        docker run -d --name cudaq-client <your-cudaq-client-image> sleep infinity
        ```

        **3. Attach to it.** Open the Command Palette (`F1`) → **Dev Containers:
        Attach to Running Container…** and pick the client container. VS Code
        opens a window running *inside* it; use **File → Open Folder** (for example,
        `/tmp` or `/work`) and the integrated terminal to edit and `python3
        your_program.py` right there.

        > If the client container shares a Docker network with `cudaq-frontend`,
        > reach it by service name (for example, `http://cudaq-frontend:8000`);
        > otherwise use `http://<host>:8000`.

        Notes:

        - **Publish the profile's config first** (see
          [Create and publish config](#1-create-and-publish-config-calibrator))—otherwise the frontend returns HTTP 500 (no `SystemData` to transpile
          against).
        - `executor="sim"` (the default) uses the gateway's pulse-level
          simulator; it returns well-formed readout but doesn't model gate
          logic, so treat the histogram as a path/shape check, not a physical
          distribution. Set `executor="qpu"` to run on actual hardware.
        - `api_key` is omitted here—the frontend runs with
          `AUTHENTICATION_MODE=ALLOWED`, so no key is required (pass
          `api_key="…"` only if your frontend enforces it).
        - The available qubits/gates come from the **published config** (for example,
          the `default` profile's `qP0…`), so the number of qubits your kernel
          allocates (`cudaq.qvector(n)`) must not exceed the qubits the device
          exposes.

=== "Decoding server"

    #### Using the CUDA-Q QEC Decoding Server

    Available from release 0.3.

    NVIDIA's CUDA-Q QEC **decoding server** (`decoding_server`) decodes syndromes in real time.
    A CUDA-Q kernel running on the OPX1000 sends it syndromes and reads back corrections with `cudaq::device_call`. The calls travel over the OPNIC.

    The release installs a complete client example, `decoding_server_rpcs.h` and `decoders.cpp`, in `/usr/share/doc/nvqlink-be-0.3.0/examples/decoding-server/`. See [Decoding Server Examples](#decoding-server-examples).

    ```
    OPX1000 (CUDA-Q kernel)  <-- OPNIC streams -->  decoding_server (NVIDIA container, accelerator server)
                                                     transport: libcudaq-realtime-bridge-opnic.so
    ```

    NVIDIA's [CUDA-Q QEC decoding server guide](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/11/16/cudaq-qec-decoding-server/) covers the server, its configuration, and its RPCs.

    #### Server (Accelerator Server)

    Follow NVIDIA's guide to bring the server up, with the following choices for a QM system:

    | NVIDIA's guide | On a QM system |
    |---|---|
    | Run the server from NVIDIA's container | Same image, `nvcr.io/nvidia/quantum/cudaq-decoding:cu12-0.9.0`. Run it with podman or Docker on the **accelerator server** |
    | `--transport` | The OPNIC bridge provider library, `/usr/lib/libcudaq-realtime-bridge-opnic.so` |
    | `--host-loop` | `unified` |
    | `--bit-packed-bits` | `64` (each bit-packed field is two 32-bit words) or `32` (one word). The kernel's RPC declarations must match it |
    | Decoder configuration | One decoder per server. Each decoder registers the same RPC streams with the OPNIC, so a second one fails with `ALREADY_REGISTERED` |
    | Container access | The bridge runs inside NVIDIA's image, so the container needs the host's OPNIC libraries, devices (`/dev`), OPNIC service socket (`/run/opnic`), and CUDA driver |

    **Prerequisites on the accelerator server:**

    - The OPNIC bridge from release 0.3, including `/usr/lib/libcudaq-realtime-bridge-opnic.so`, `/usr/lib/libopnic.so.1`, and `/usr/lib/libopnic-cuda.so.1`. See [Installation](#installation).
    - The OPNIC service running (port 8080), and the OPNIC paired with the OPX1000.
    - podman or Docker, and the NVIDIA driver.
    - The QM Backend services installed and configured with the OPNIC serial number.

    ##### 1. Generate the Decoder Configuration

    The commands below use podman. With Docker, replace `podman` with `docker`; the flags are the same.

    The server needs a model of the experiment it decodes. Generate it with NVIDIA's `memory-experiment-generator`, which ships in the same image.
    See NVIDIA's [memory experiment generator](https://nvidia.github.io/cudaq-qec/components/qec/memory_experiment_generator.html) and [decoding server](https://nvidia.github.io/cudaq-qec/components/qec/decoding_server.html) pages for all its options.
    On the accelerator server:

    ```bash
    IMAGE=nvcr.io/nvidia/quantum/cudaq-decoding:cu12-0.9.0
    mkdir -p ~/decoder && cd ~/decoder
    rm -f memory.yaml                    # the generator never overwrites a file
    sudo podman run --rm -v "$PWD:/configs" --entrypoint memory-experiment-generator "$IMAGE" \
      --distance=3 --rounds=26 --basis=Z --decoder=pymatching --error-rate=0.001 \
      --output=/configs/memory.yaml
    ```

    | Option | Meaning |
    |---|---|
    | `--distance` | Odd code distance of at least 3 |
    | `--rounds` | Stabilizer-measurement rounds, at least 4, not counting the final data readout |
    | `--basis` | `Z` or `X`: the basis the logical qubit is prepared and read in |
    | `--decoder` | `pymatching`, `nv-fusion-decoder`, `nv-qldpc-decoder`, `single_error_lut`, or `multi_error_lut` |
    | `--error-rate` | The circuit's CNOT depolarizing probability, which weights the decoder's error model |
    | `--output` | Where to write the YAML file. Its folder must exist |

    The generator writes one decoder, which is what the OPNIC allows. For these options, `memory.yaml` defines what the kernel sends in each shot:

    | Step | RPC | Bits | Syndrome mapping |
    |---|---|---|---|
    | Start a shot | `reset_decoder` | | |
    | Each of the 26 rounds | `enqueue_syndromes` | The 8 ancilla measurements | `0` (bulk) |
    | Final readout | `enqueue_syndromes` | The 9 data-qubit measurements | `1` (closes the shot) |
    | Read the result | `get_corrections`, `return_size` 1 | The logical correction bit | |

    Bit *i* of a call is measurement *i*. The correction is the flip to apply to the logical readout (`d0^d3^d6` for this layout, with the data qubits row-major in a 3x3 grid).
    Other `--distance` values change the bit counts: `distance*distance-1` per round, and `distance*distance` for the final readout.

    ##### 2. Start the Server

    On the accelerator server, from the folder that holds `memory.yaml`:

    ??? example "Start the decoding server"

        ```bash
        IMAGE=nvcr.io/nvidia/quantum/cudaq-decoding:cu12-0.9.0
        BITS=64                      # or 32; the kernel must match
        CUDA_DRV=$(readlink -f /lib/x86_64-linux-gnu/libcuda.so.1)

        sudo podman pull "$IMAGE"
        sudo podman rm -f qec-decoding 2>/dev/null   # a leftover server holds the streams
        sudo podman run -d --name qec-decoding --privileged --network host --ipc host --pid host \
          -v /dev:/dev -v /run/opnic:/run/opnic \
          -v /usr/lib/libcudaq-realtime-bridge-opnic.so:/usr/lib/libcudaq-realtime-bridge-opnic.so:ro \
          -v /usr/lib/libopnic-cuda.so.1:/usr/lib/libopnic-cuda.so.1:ro \
          -v /usr/lib/libopnic.so.1:/usr/lib/libopnic.so.1:ro \
          -v "$CUDA_DRV:$CUDA_DRV:ro" \
          -v "$PWD:/work" -w /work --entrypoint bash "$IMAGE" -c \
          "ln -sf $CUDA_DRV /usr/lib/x86_64-linux-gnu/libcuda.so.1 && ldconfig && \
           exec decoding_server --config=memory.yaml --host-loop=unified \
             --transport=/usr/lib/libcudaq-realtime-bridge-opnic.so \
             --bit-packed-bits=$BITS --timeout=3600"

        sudo podman logs -f qec-decoding     # wait for QEC_DECODING_SERVER_READY
        ```

    | Option | Meaning |
    |---|---|
    | `--config` | The decoder configuration from step 1 |
    | `--host-loop=unified` | Serve the RPCs on the CPU, over the bridge's host data plane |
    | `--transport` | The transport library the server loads. For the OPNIC, the bridge's provider library |
    | `--bit-packed-bits` | Capacity, in bits, of every bit-packed field (a syndrome, a correction). It sets the size of the OPNIC streams, so the kernel's RPC declarations must match it: the OPNIC rejects streams whose signature differs |
    | `--timeout` | Seconds the server stays up before it stops |

    The server passes options it doesn't know, such as `--bit-packed-bits`, on to the bridge.

    - The example mounts the NVIDIA driver library and links it into the container, for hosts without a CDI configuration for the NVIDIA driver.
    - The server prints `QEC_DECODING_SERVER_READY` slightly before it registers its streams with the OPNIC. A kernel started in that gap fails with `NOT_REGISTERED`. Before running a kernel, check that `curl http://<opnic-host>:8080/v1/streams/<opnic-serial>` lists the `q2h_` and `h2q_` stream pairs of all the server's RPCs.
    - To stop the server, run `sudo podman rm -f qec-decoding` (or `sudo docker rm -f qec-decoding`).

    #### Usage (Client)

    ##### 3. Call the Server from a CUDA-Q Kernel

    **Declare the RPCs.** The `decoding_server_rpcs.h` [example](#decoding-server-examples) declares the server's RPCs for `--bit-packed-bits=64`, with `__qpu__` wrappers that take plain arguments and pack a `std::vector<bool>` syndrome into the bit field.
    The declarations follow these rules:

    - **Names:** the `extern "C"` names must be the server's RPC names (`reset_decoder`, `enqueue_syndromes`, `get_corrections`). The OPNIC streams are named by their FNV-1a hash.
    - **64-bit integers:** each `int64` field of an RPC is two `uint32` arguments, low word first.
    - **`void` RPCs** (`reset_decoder`, `enqueue_syndromes`) wait for the server's one-word acknowledgement.
    - **Bit-packed fields** are one `uint32` word with `--bit-packed-bits=32`, and two words (`w0`, `w1`) with `64`. With `64`, `get_corrections` returns a `std::vector<std::uint32_t>` of 2 words. With `32`, it returns one `std::uint32_t`.
    - **`num_bits`** in `enqueue_syndromes` is the number of syndrome bits sent. The server rejects more than the decoder's `syndrome_size`.

    **Write the kernel.** The `decoders.cpp` [example](#decoding-server-examples) runs the memory experiment of step 1: 9 data qubits and 8 ancillas, 26 rounds of stabilizer measurements, each round's measurements sent to the decoder, then the final readout, with the decoder's correction applied to the logical readout:

    ??? example "`decoders.cpp`: kernel excerpt"

        ```cpp
        reset_decoder_wrapper(/*decoder_id*/ 0U);
        std::vector<bool> syndromes(8);   // declared outside the loop, see Known limitations
        for (std::uint32_t round = 0; round < 26U; ++round) {
          // ... measure the 8 stabilizers onto the ancillas ...
          for (std::uint32_t i = 0; i < 8U; ++i)
            syndromes[i] = mz(ancilla[i]);
          enqueue_syndromes_wrapper(/*decoder_id*/ 0U, /*tag*/ 0U, /*syndrome_mapping_id*/ 0U, syndromes);
          for (std::uint32_t i = 0; i < 8U; ++i)
            reset(ancilla[i]);
        }
        std::vector<bool> readout = cudaq::to_bools(mz(data));
        enqueue_syndromes_wrapper(/*decoder_id*/ 0U, /*tag*/ 0U, /*syndrome_mapping_id*/ 1U, readout);
        std::vector<std::uint32_t> corrections = get_corrections_wrapper(/*decoder_id*/ 0U, /*reset*/ 1U);
        // corrected logical = (readout[0] ^ readout[3] ^ readout[6]) ^ (corrections[0] & 1)
        ```

    The example needs a device with 17 qubits.

    **Compile and run** from the client machine, with the server started with `--bit-packed-bits=64` and the `memory.yaml` of step 1. Copy the installed `decoding-server` [example folder](#decoding-server-examples) to the client machine first:

    ```bash
    docker cp decoding-server <cudaq-client>:/tmp/decoding-server
    docker exec <cudaq-client> bash -lc '
      cd /tmp/decoding-server &&
      nvq++ --target quantum_machines \
            --quantum_machines-url "http://<host>:8000" \
            --quantum_machines-executor "qpu" \
            --quantum_machines-qubit_mapping_mode "backend" \
            decoders.cpp -o decoders &&
      ./decoders'
    ```

    The program prints the corrected logical value of each shot and the number of logical errors.

    ##### Known Limitations

    - A syndrome passed to `cudaq::run` as a `std::vector<bool>` argument arrives empty, because of a CUDA-Q client issue. Measure the syndrome inside the kernel, as the example does, or pass it as `uint32` words.
    - A vector declared inside a loop body fails in `cudaq-frontend` with `Cannot call .result on operation cc.scope which has 0 results`. Declare it before the loop and fill it in each iteration.
    - An unsigned right shift (`bits >> i` on an unsigned value) isn't supported by `cudaq-frontend`. Test bits with a left shift instead: `(bits & (1U << i)) != 0`.
    - `enqueue_syndromes` returns no status, so a rejected call is silent, and `get_corrections` then returns the decoder's previous result.

    For errors from the server or the kernel, see [Decoding Server Troubleshooting](#decoding-server-troubleshooting).

    ##### Decoding Server Examples

    The release installs the client side of the steps above, in the `decoding-server` folder:

    <!-- TODO: confirm the installed location of the examples. -->

    | File | Contents |
    |---|---|
    | `/usr/share/doc/nvqlink-be-0.3.0/examples/decoding-server/decoding_server_rpcs.h` | The server's RPCs for `--bit-packed-bits=64`, and `__qpu__` wrappers that pack a `std::vector<bool>` syndrome into the bit field |
    | `/usr/share/doc/nvqlink-be-0.3.0/examples/decoding-server/decoders.cpp` | The distance-3 memory experiment of step 3 |

    They need the server started with `--bit-packed-bits=64` and the `memory.yaml` from [Generate the decoder configuration](#1-generate-the-decoder-configuration). The RPC declarations in `decoding_server_rpcs.h` look like this:

    ??? example "`decoding_server_rpcs.h`: RPC declarations excerpt"

        ```cpp
        extern "C" {
          extern void reset_decoder(std::uint32_t decoder_id_lo, std::uint32_t decoder_id_hi);
          extern void enqueue_syndromes(std::uint32_t decoder_id_lo, std::uint32_t decoder_id_hi,
            std::uint32_t tag_lo, std::uint32_t tag_hi,
            std::uint32_t syndrome_mapping_id_lo, std::uint32_t syndrome_mapping_id_hi,
            std::uint32_t num_bits_lo, std::uint32_t num_bits_hi, std::uint32_t w0, std::uint32_t w1);
          extern std::vector<std::uint32_t> get_corrections(std::uint32_t decoder_id_lo, std::uint32_t decoder_id_hi,
            std::uint32_t return_size_lo, std::uint32_t return_size_hi, std::uint32_t reset);
        }

        __qpu__ void reset_decoder_wrapper(std::uint32_t decoder_id) {
          cudaq::device_call(reset_decoder, /*decoder_id_lo*/ decoder_id, /*decoder_id_hi*/ 0U);
        }
        ```

    To compile and run them, copy the folder to the client machine and follow [Call the Server from a CUDA-Q Kernel](#3-call-the-server-from-a-cuda-q-kernel).

---

## Generating a Flow with an AI Assistant

This section summarizes, in one place, what an AI coding assistant (or a person) needs to generate the commands and code for a complete NVQLink flow: the values to collect, the order of the steps with a check for each, and the rules the generated code must follow. Give the assistant this page, and state which flow you want.

### Values to Collect

| Placeholder | Meaning | Where to find it |
|---|---|---|
| `<host>` | Address of the QM Backend host. `config-server` listens on port 8050 and `cudaq-frontend` on port 8000 | Your deployment |
| `<opx-host>` | Address of the OPX1000 controller, with gateway port 9510 | Your deployment. Entered at installation as `gw-host` |
| `<opnic-host>` | Address of the accelerator server, where the OPNIC service listens on port 8080 | Your deployment. Entered at installation as `opnic-host` |
| `<opnic-serial>` | The OPNIC serial number | `opnic status` on the accelerator server |
| `<profile>` | The config profile | `default`, unless you publish several devices |
| `/path/to/QUAM_ROOT` | The QUAM root on the calibrator machine | Your QUAM project. See [the expected structure](#1-create-and-publish-config-calibrator) |
| `<cudaq-client>` | The client container, if the CUDA-Q client runs in a container | `docker ps` on the client machine |
| `<cudaq-realtime-path>` | The cudaq-realtime installation prefix on the accelerator server | Your cudaq-realtime installation |
| `executor` | `sim` for the gateway's simulator, `qpu` for the hardware | Your choice |
| `--bit-packed-bits` | `32` or `64`, for the decoding server flow only. The server and the kernel must use the same value | Your choice. The installed examples use `64` |

### Steps and Checks

Run the steps of one flow in order. Don't start a step until the check of the previous step passes.

=== "No classical compute"

    | Step | Machine | Action | Check |
    |---|---|---|---|
    | 1 | Calibrator machine | Publish the config with `generate_and_push`, `generate_and_push_from_machine`, or `qm-config-push` | `curl "http://<host>:8050/version?profile=<profile>"` returns the profile and its `last_updated` time |
    | 2 | Client machine | Write the kernel, set the `quantum_machines` target with `url="http://<host>:8000"`, and run it with `cudaq.sample()` or `cudaq.run()` | The program prints the results. On HTTP 500, read the `cudaq-frontend` log |

=== "Customized device calls"

    | Step | Machine | Action | Check |
    |---|---|---|---|
    | 1 | Calibrator machine | Publish the config | `curl "http://<host>:8050/version?profile=<profile>"` returns the profile |
    | 2 | Accelerator server | Write the RPC handlers, register them in a function table, build the program against cudaq-realtime, and run it as root | The program keeps running and reports no errors |
    | 3 | Client machine | In C++, declare each RPC as `extern "C"` with the name the handler is registered under, call it with `cudaq::device_call`, compile with `nvq++ --target quantum_machines`, and run | The kernel returns the values the handlers compute |

=== "Decoding server"

    | Step | Machine | Action | Check |
    |---|---|---|---|
    | 1 | Calibrator machine | Publish the config. The device needs enough qubits for the code: 17 for distance 3 | `curl "http://<host>:8050/version?profile=<profile>"` returns the profile |
    | 2 | Accelerator server | Generate `memory.yaml` with `memory-experiment-generator` | The file exists and defines one decoder |
    | 3 | Accelerator server | Start the decoding server with podman or Docker, with `--bit-packed-bits` set | The log shows `QEC_DECODING_SERVER_READY`, and `curl http://<opnic-host>:8080/v1/streams/<opnic-serial>` lists the `q2h_` and `h2q_` streams of `reset_decoder`, `enqueue_syndromes`, and `get_corrections` |
    | 4 | Client machine | In C++, include `decoding_server_rpcs.h`, write the kernel, compile with `nvq++ --target quantum_machines --quantum_machines-executor qpu`, and run | The program prints the corrected logical value of each shot |

### Rules for Generated Code

- Publish the config before running any kernel. Allocate no more qubits than the published config defines.
- Write a Python kernel in a file, not in `python -c` or stdin, because `@cudaq.kernel` reads the kernel's source.
- Use `cudaq::device_call` only from C++.
- Declare each RPC as `extern "C"`, with exactly the name the handler or the server registers.
- Pass every argument and result as 32-bit words. Split a 64-bit value into two `uint32` words, low word first.
- Run accelerator-server programs that use the OPNIC bridge as root.
- In the decoding server flow, match the kernel's RPC declarations to `--bit-packed-bits`, run one decoder per server, and start the kernel only after the server's streams are listed.
- In kernels, declare vectors before loops, not inside them, and test bits with `(bits & (1U << i)) != 0` instead of an unsigned right shift. See Known Limitations in the [Decoding server](#__tabbed_1_3) flow.

### Example Prompt

```text
Using the NVQLink & CUDA-Q guide, generate the commands and code for the
decoding server flow:
- QM Backend host: 10.0.0.5. OPNIC service host: 10.0.0.6. OPNIC serial: OPNIC-1234AB.
- Config profile: default. QUAM root: /home/calibrator/quam_root.
- Distance-3 memory experiment, 26 rounds, Z basis, pymatching decoder.
- --bit-packed-bits=64, executor qpu, CUDA-Q client in the container cudaq-client.
List the steps in order, with the machine each step runs on and the check
that confirms it worked.
```

---

## Latency Test

The latency test measures the round-trip time of a device call over the OPNIC.
The OPX1000 sends a request to an echo handler on the accelerator server, the handler replies, and the OPX1000 timestamps both ends.
The test runs 1000 device calls and prints the minimum, median, mean, P99, and maximum latency, in ns.

Run the test on the accelerator server:

1. Copy the test folder to a working folder, for example `~/test/latency`, and go to it.
   The OPNIC bridge package installs the test in a read-only folder, `/usr/share/doc/opnic-cudaq-bridge/examples/device-call-latency/`, and the test writes its results next to the script:

    ```bash
    mkdir -p ~/test
    cp -r /usr/share/doc/opnic-cudaq-bridge/examples/device-call-latency ~/test/latency
    cd ~/test/latency
    ```

2. Install the Python prerequisites from `requirements.txt` in a virtual environment. The test needs Python 3.10 or later and qm-qua 1.x:

    ```bash
    python3 -m venv .venv
    ./.venv/bin/pip install -r requirements.txt
    ```

3. Run the test with `sudo`, because the script needs to run the decoder server kernels:

    ```bash
    sudo ./.venv/bin/python3 ./device_call_latency.py
    ```

??? example "Example output"

    ```text
    found OPX <opx_ip> (cluster <cluster>) holding OPNIC-1234AB
    using con1 FEM 1 (MW); OPNIC OPNIC-1234AB at <opnic_host>
    [cpu] building and starting the rpc_latency_echo bridge on <opnic_host>
    [cpu] wired {'h2q_2651261527': 1, 'q2h_2651261527': 1}; running 1001 device calls
    [cpu] stopping the bridge

    === NVQLink Round-Trip Latency: CPU ===

      Packet size:          4 B
      Payload errors:       0
      Samples:              1000
      Min:                  1716 ns
      Median:               1716.0 ns
      Mean:                 1754.3 ns
      P99:                  2116 ns
      Max:                  7652 ns
      RESULT:               PASS
    ...

    === NVQLink Round-Trip Latency: GPU ===

      Packet size:          4 B
      Payload errors:       0
      Samples:              1000
      Min:                  2900 ns
      Median:               3300.0 ns
      Mean:                 3169.6 ns
      P99:                  3300 ns
      Max:                  3300 ns
      RESULT:               PASS
    ```


The test writes the per-call CSV files to the `results` folder next to the script.

| Option | Default | Description |
|---|---|---|
| `--help` | | Show all the options and their defaults |
| `--opx-ip` | Found automatically | The OPX1000 IP address. By default, the OPX1000 whose cluster holds this server's OPNIC |
| `--mode` | `both` | `cpu`, `gpu`, or `both`: which dispatch to measure. `both` prints one report for each |
| `--packet-size` | `4` | Payload bytes per packet, a multiple of 4. The request and the reply are the same size |
| `--repetitions` | `1000` | The number of measured device calls |

---

## Troubleshooting & Logging

### Inspect the Service Logs

When the frontend returns a 500 or a transpile fails, the cause is in the
service logs **on the QM Backend host** (the client receives only an opaque error):

```bash
ssh root@<host> "journalctl -u cudaq-frontend -n 50 --no-pager"   # or config-server / irgwd / gwd
# follow live (e.g. while you submit a CUDA-Q program):
ssh root@<host> "journalctl -u cudaq-frontend -f"
# all three QM Backend services interleaved by time:
ssh root@<host> "journalctl -u config-server -u irgwd -u cudaq-frontend -n 200 --no-pager"
```

Note: the unit names are the **service** names (`cudaq-frontend`, `config-server`,
`irgwd`), not the package names.

### Decoding Server Troubleshooting

To read the server log, run `sudo podman logs qec-decoding` (or `sudo docker logs qec-decoding`).

| Symptom | Cause and fix |
|---|---|
| `Syndrome volume exceeds decoder measurement capacity` in the server log | `num_bits` is larger than the decoder's `syndrome_size` |
| Corrections never change, or repeat an earlier result | The server rejected the enqueue, or `return_size` differs from the number of `O_sparse` rows in the configuration |
| `opnic validate failed (409): ... NOT_REGISTERED` from `cudaq-frontend` | The server isn't up, or it failed to register its streams. Wait for `QEC_DECODING_SERVER_READY`, and check the server log for `ALREADY_REGISTERED` |
| `ALREADY_REGISTERED` in the server log | Another server, or a second decoder in the configuration, holds the streams. Remove the old container, and keep one decoder |
| `SIGNATURE_MISMATCH` | The kernel's RPC declarations don't match the server's `--bit-packed-bits` |
| `ALREADY_WIRED` | An earlier run left the streams wired. Unwire them with `curl -X DELETE "http://<opnic-host>:8080/v1/streams/<opnic-serial>/wire?name=q2h_<id>&name=h2q_<id>"`, which returns 204 |
| No reply on the first attempts | Expected right after a new pair of streams is wired. Retry for up to about a minute |

### Logging the Published Gates

All three push functions (`generate_and_push`, `generate_and_push_from_machine`,
`watch_generate_and_push`, plus `generate_and_push_all`) take a
`log_published_gates` argument for visibility into what got compiled/pushed:

```python
from quam_config_generator import generate_and_push
from quam_config_generator.gates.gate_models import LogPublishedGates

generate_and_push(
    quam_root="/path/to/QUAM_ROOT", store_url="http://<host>:8050", profile="default",
    log_published_gates=LogPublishedGates.GATES,   # or "gates" (a plain string also works)
)
```

| `log_published_gates` | Logs |
|---|---|
| `LogPublishedGates.DEFAULT` (`"default"`, the default) | Nothing. |
| `LogPublishedGates.GATES` (`"gates"`) | Each target's gate names. |
| `LogPublishedGates.GATES_CONTENT` (`"gates_content"`) | Gate names **and** each gate's compiled script body (verbose). |

Same flag on the CLI: `qm-config-push ... --log-published-gates gates`.

---

## Further Resources

- [NVIDIA NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/)
- [NVIDIA CUDA-Q documentation](https://nvidia.github.io/cuda-quantum/latest/)
- [CUDA-Q `quantum_machines` hardware backend](https://nvidia.github.io/cuda-quantum/latest/using/backends/hardware/qcontrol.html#quantum-machines)
- [CUDA-Q Quantum Machines examples](https://nvidia.github.io/cuda-quantum/latest/using/examples/hardware_providers.html#quantum-machines-examples)
- [QuAM documentation](https://qua-platform.github.io/quam/)
- [Quantum Machines NVQLink integration announcement](https://www.quantum-machines.co/press-release/quantum-machines-announces-nvidia-nvqlink-integration-extending-real-time-quantum-classical-computing-solution/)
- [OPNIC Hybrid Link Guide](OPNIC_Guide.md)
- [OPNIC Installation Guide](../Hardware/OPNIC_Installation.md)

---

## Appendix: Release Notes

Here you can find release notes for the QM Backend for NVQLink and CUDA-Q (`nvqlink-be`).
Each release installs the three QM Backend services, `config-server`, `ir-transpiler`, and `cudaq-frontend`, pinned to the versions it was released with.

### NVQLink 0.3.0

#### Compatibility

* QOP: {{ requirement("QOP", "3.10") }} or later.
* OPNIC: {{ requirement("OPNIC", "1.1.0") }} or later.
* OPNIC toolkit (`opnic-toolkit`): 1.1.0, on the accelerator server.
* OPNIC bridge (`libopnic-cudaq-bridge-dev`): 0.3.1, on the accelerator server.
* cudaq-realtime: 0.17.0, on the accelerator server.
<!-- TODO: add the QUAM and quam_config_generator versions that NVQLink 0.3.0 requires. -->

#### Changes

The following changes are relative to NVQLink 0.2.0.

**Added**

- `cudaq::device_call` can call a function that returns `void`. The call is synchronous, like any other device call.
- `cudaq::device_call` can call a function that returns two 32-bit words (`std::vector<std::uint32_t>` of size 2). A 64-bit value is passed and returned as two `uint32` words, low word first.
- Added support for NVIDIA's CUDA-Q QEC decoding server over the OPNIC. A CUDA-Q kernel can send syndromes to the decoding server and read back corrections in real time. The server runs with podman or Docker. See [Decoding server](#__tabbed_1_3).
- `cudaq-frontend` supports `cc.address_of`, so a vector literal can be used in a kernel.
- Added a latency test, `device_call_latency.py`, that measures the round-trip time of a device call over the OPNIC. It measures CPU and GPU dispatch. See [Latency Test](#latency-test).

**Changed**

- The release is installed with one package per release, `nvqlink-be-<version>`. `apt upgrade` never replaces one release with another.
- The OPNIC bridge is installed on the accelerator server from the QM package repository, as the `libopnic-cudaq-bridge-dev` package, instead of from a release bundle.
- The accelerator server uses cudaq-realtime 0.17.0. The signature of GPU device-call handlers changed: see the GPU example in the [Customized device calls](#__tabbed_1_2) flow.

**Fixed**

- Fixed `device_call` streams that could be unwired before they were wired.

**Known Issues**

- The decoding server runs one decoder over the OPNIC. A second decoder in the same configuration fails to register its streams.

### NVQLink 0.2.0

#### Compatibility

* QOP: {{ requirement("QOP", "3.7") }} or later.
* cudaq-realtime: 0.16.0, on the accelerator server.

#### Changes

The following changes are relative to NVQLink 0.1.0.

**Added**

- Added support for custom gates.
- The allocated physical qubits are returned with the results.
- Kernels support `switch` statements and `Math.abs` on integers.
- Arbitrary-waveform sample counts are validated.
- The installation asks for the gateway and OPNIC addresses (`cudaq-frontend`) and for the QUAM config-server host, port, and profile (`ir-transpiler`).

**Changed**

- `qm-ir-gateway` is renamed `qm-ir-transpiler`. Its service (`irgwd`), environment file, and install paths are unchanged.

**Fixed**

- Scalar and vector results are returned with their real type and width (`i8`, `i16`, `i32`, `f32`) instead of the default type.
- Fixed requests with an empty options dictionary failing.
- Fixed qubit lists and gate inlining in the transpiler.
