# Renode Installation and Bring-up Guide

This guide documents the Renode setup used on Ubuntu 24.04 and two working examples:
1. Bare-metal STM32F4 Discovery LED Blinky.
2. Two-node nRF52840 BLE Central–Peripheral communication.

The guide establishes the basic Renode workflow before beginning the Baikal EVU-BA-2.5 virtual-platform work.

---

## 1. Host environment

| Component | Configuration |
|---|---|
| Operating system | Ubuntu 24.04.4 LTS |
| Installation type | Linux portable package |
| Installation directory | `~/renode_portable` |

Record the exact Renode version used in your environment:

```bash
cd ~/renode_portable
./renode -v
```

## 2. Download links

- Renode source repository: <https://github.com/renode/renode>
- Renode releases: <https://github.com/renode/renode/releases>
- Renode portable/nightly builds: <https://builds.renode.io/>
- Renode documentation: <https://renode.readthedocs.io/>

The commands below use the Linux portable archive named `renode-latest.linux-portable.tar.gz`.

> `latest` points to a moving build. For repeatable team setups, record the version and prefer a fixed release/build when one is available.

## 3. Install Renode on Ubuntu

### 3.1 Update package information

```bash
sudo apt update
```

### 3.2 Install supporting packages

```bash
sudo apt install screen uml-utilities policykit-1 \
    libc6-dev libicu-dev gcc python3 python3-pip
```

On Ubuntu 24.04, the GTK2 runtime package used in this setup was:

```bash
sudo apt install libgtk2.0-0t64
```

Package names can vary across Ubuntu releases. If you use the console-only interface, you do not need the graphical monitor window.

### 3.3 Download and extract the portable package

```bash
mkdir -p ~/renode_portable
cd ~/renode_portable

wget https://builds.renode.io/renode-latest.linux-portable.tar.gz

tar xf renode-latest.linux-portable.tar.gz \
    -C ~/renode_portable --strip-components=1
```

### 3.4 Verify the installation

```bash
cd ~/renode_portable
./renode -v
```

Display command-line options:

```bash
./renode -h
```

## 4. Start Renode

### Start the normal monitor

```bash
cd ~/renode_portable
./renode
```

### Start in terminal/console mode

```bash
cd ~/renode_portable
./renode --console
```

### Start Renode with a simulation script

```bash
cd ~/renode_portable
./renode scripts/single-node/stm32f4_discovery.resc
```

The exact script determines which platform and firmware are loaded. Some scripts start execution automatically; others leave the machine ready for you to issue `start`.

## 5. Important Renode concepts and files

| Item | Purpose |
|---|---|
| Machine | An emulated system instance containing a CPU, memory and peripherals. |
| Platform | The hardware configuration loaded into a machine. |
| `.repl` | Describes the virtual hardware: CPU, memory, peripherals, mappings and connections. |
| `.resc` | A Renode script that creates/configures machines, loads platforms and firmware, and controls simulation. |
| `.elf` | A compiled firmware file with program sections and metadata used by the loader. |

A typical manual setup looks like this:

```text
mach create "MyMachine"
machine LoadPlatformDescription @path/to/board.repl
sysbus LoadELF @path/to/firmware.elf
start
```

`LoadELF` loads the firmware. `start` begins CPU execution. They are separate operations.

## 6. Useful monitor commands

| Command | Purpose |
|---|---|
| `help` | Show available commands. |
| `mach create "Name"` | Create a machine. |
| `machines` | List machines. |
| `machine LoadPlatformDescription @file.repl` | Load a platform description. |
| `sysbus LoadELF @file.elf` | Load an ELF firmware file. |
| `start` | Start simulation/CPU execution. |
| `pause` | Pause execution. |
| `resume` | Resume execution. |
| `peripherals` | List peripherals in the current machine. |
| `cpu IsStarted` | Check whether CPU execution has started. |
| `cpu IsHalted` | Check whether the CPU is halted. |
| `cpu PC` | Read the program counter. |
| `showAnalyzer uart` | Open a UART analyzer when a UART is available. |
| `quit` | Exit Renode. |

Commands are context-sensitive: commands that inspect a CPU or peripheral apply to the currently selected machine and to peripherals that exist in its loaded platform.

## 7. Example 1 — STM32F4 Discovery bare-metal LED Blinky

### Objective

Run a bare-metal STM32F4 firmware image on Renode's STM32F4 Discovery platform and observe the virtual LED connected to GPIOD pin 12.

### Platform and firmware used

Platform description:

```text
platforms/boards/stm32f4_discovery-kit.repl
```

Firmware project used in this setup:

```text
~/renode_projects/stm32f4_led_blink/
```

ELF file:

```text
~/renode_projects/stm32f4_led_blink/stm32f4_led_blink.elf
```

The firmware configures GPIOD pin 12 as an output and toggles it.

### Run the example

Start Renode:

```bash
cd ~/renode_portable
./renode
```

At the Renode monitor, create a machine:

```text
mach create "STM32F4_Blinky"
```

Load the board platform:

```text
machine LoadPlatformDescription @platforms/boards/stm32f4_discovery-kit.repl
```

Load the firmware. Replace the home-directory path if your project is stored elsewhere:

```text
sysbus LoadELF @/home/packetp/renode_projects/stm32f4_led_blink/stm32f4_led_blink.elf
```

Start execution:

```text
start
```

### Inspect the LED

Read the virtual LED state:

```text
gpioPortD.UserLED State
```

Repeated reads should show the state changing between `True` and `False` as the firmware toggles the GPIO.

Example output:

```text
False
True
False
True
```

### What this example demonstrates

- Creating a Renode machine.
- Loading a board-level platform description.
- Loading an ELF firmware image.
- Starting firmware execution.
- Inspecting a GPIO-connected virtual LED.

The example uses a pre-existing Renode platform description but a separately built bare-metal firmware ELF.

## 8. Example 2 — nRF52840 BLE Central and Peripheral

### Objective

Run two virtual nRF52840 devices and observe BLE communication between them without physical development boards.

### Existing Renode script

```text
scripts/multi-node/nrf52840-ble-zephyr.resc
```

This example configures two virtual devices, one acting as the BLE Central and the other as the BLE Peripheral. The script provides the platform and prebuilt Zephyr firmware setup.

### Run the example

Start Renode:

```bash
cd ~/renode_portable
./renode
```

At the Renode monitor, load the script:

```text
i @scripts/multi-node/nrf52840-ble-zephyr.resc
```

The script creates the virtual devices and opens their UART output windows.

Start the simulation from the Renode monitor:

```text
start
```

### Expected observations

The Peripheral UART output includes messages similar to:

```text
Bluetooth initialized
Advertising successfully started
Connected
```

The Central output includes messages related to GATT discovery and notifications, such as:

```text
ATTRIBUTE
SUBSCRIBED
NOTIFICATION
```

Repeated notification messages indicate that the Central is receiving data from the Peripheral.

### Communication sequence

```text
BLE Peripheral                  BLE Central
      |                              |
      |------ Advertising ---------->|
      |                              |
      |<----- Connection ------------|
      |                              |
      |       GATT discovery         |
      |<----- Subscription ----------|
      |                              |
      |------ Notifications -------->|
      |                              |
```

### What this example demonstrates

- Multi-machine simulation.
- Running firmware on two virtual devices.
- BLE advertising, connection and GATT notification exchange.
- Observing device logs through UART windows.

No physical nRF52840 boards are required for this example.

## 9. Explore the examples supplied with Renode

Renode includes many platform descriptions and simulation scripts.

From the Renode installation directory:

```bash
cd ~/renode_portable
```

List all `.resc` scripts:

```bash
find scripts -type f -name "*.resc"
```

Search for STM32, RISC-V and nRF examples:

```bash
find scripts -type f -name "*.resc" \
    | grep -Ei 'stm32|riscv|nrf'
```

Useful directories:

| Directory | Contents |
|---|---|
| `platforms/` | Platform descriptions (`.repl`) |
| `scripts/single-node/` | Single-machine examples |
| `scripts/multi-node/` | Multi-machine examples |
| `tests/` | Automated tests and test resources |

## 10. General workflow

The usual workflow for a manually configured simulation is:

```text
Start Renode
    |
    v
Create a machine
    |
    v
Load platform description (.repl)
    |
    v
Load firmware (.elf)
    |
    v
Start execution
    |
    v
Inspect CPU and peripherals
    |
    v
Observe firmware behaviour
```

For repeatable setups, put the machine creation, platform loading, firmware loading and other configuration commands in a `.resc` script.

## 11. Next objective — Baikal EVU-BA-2.5 virtual platform

The next stage is to investigate and model the Baikal EVU-BA-2.5 board.

Planned work:

1. Confirm the exact BE-U1000 CPU core and RISC-V ISA variant.
2. Check whether Renode has a compatible CPU model.
3. Collect the board's memory map and peripheral addresses.
4. Create the initial CPU and memory platform description.
5. Add the peripherals required by the existing firmware.
6. Investigate UART and PWMA3 modelling.
7. Load and validate the existing Baikal firmware where the model supports its requirements.

The existing Baikal PWM application will be a reference use case. A Renode platform description does not automatically reproduce real hardware: each required peripheral must have a suitable Renode model or a model that we implement.

## 12. References

- Renode repository: <https://github.com/renode/renode>
- Renode releases: <https://github.com/renode/renode/releases>
- Renode build downloads: <https://builds.renode.io/>
- Renode documentation: <https://renode.readthedocs.io/>

---

**Status:** Renode installed and basic single-node and multi-node examples exercised on Ubuntu 24.04. Baikal EVU-BA-2.5 modelling is the next planned activity.
