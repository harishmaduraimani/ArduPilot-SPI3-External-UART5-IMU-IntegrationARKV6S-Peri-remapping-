# ArduPilot External SPI3 Integration by Repurposing UART5

### ARKV6S | STM32H743 | ArduPilot | ChibiOS | Embedded Firmware Development

![Platform](https://img.shields.io/badge/Platform-ArduPilot-blue)
![MCU](https://img.shields.io/badge/MCU-STM32H743-orange)
![Interface](https://img.shields.io/badge/Interface-SPI3-green)
![Firmware](https://img.shields.io/badge/Firmware-ChibiOS-lightgrey)
![Status](https://img.shields.io/badge/Status-Firmware%20Configuration-yellow)

---

# 1. Project Overview

This project focuses on modifying the existing ArduPilot firmware configuration for the ARKV6S flight controller, based on the STM32H743 microcontroller, to enable an additional external SPI3 communication interface.

The implementation explores repurposing GPIO pins originally assigned to UART5 and configuring them for SPI3 communication.

The objective is to establish the firmware-level foundation required to connect an external SPI-based peripheral, such as an IMU, to the flight controller.

Instead of creating an entirely new board definition, this project modifies the existing ARKV6S hardware definition within the ArduPilot ChibiOS architecture.

**Primary configuration file:**

```text
libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/hwdef.dat
```

---

# 2. Problem Statement

Flight controllers require multiple communication interfaces to support external peripherals such as:

- Inertial Measurement Units (IMUs)
- Accelerometers and gyroscopes
- Barometers
- Magnetometers
- External sensor modules
- Other SPI-compatible devices

However, available communication interfaces and GPIO pins are limited.

This project investigates how an existing STM32H743-based ArduPilot board can be configured to expose SPI3 by repurposing pins previously assigned to UART5.

## Main objectives

1. Understand the existing ARKV6S hardware definition.
2. Identify UART5 pin assignments.
3. Remove UART5 assignments from the board configuration.
4. Preserve logical serial-port ordering using `EMPTY`.
5. Configure GPIO pins for SPI3 communication.
6. Configure a dedicated GPIO chip-select signal.
7. Register an external SPI device using `SPIDEV`.
8. Understand ArduPilot's ChibiOS hardware configuration.
9. Maintain modifications in an independent Git branch.
10. Publish the modified configuration to GitHub.

---

# 3. Hardware Platform

| Parameter | Specification |
|---|---|
| Board configuration | ARKV6S |
| Microcontroller | STM32H743 |
| MCU architecture | ARM Cortex-M7 |
| Firmware | ArduPilot |
| Hardware abstraction layer | ChibiOS |
| Original peripheral | UART5 |
| New peripheral | SPI3 |
| External device | SPI-compatible sensor |
| Chip select | PC8 |

---

# 4. Original UART5 Configuration

The original ARKV6S board definition assigned these pins to UART5.

```text
PC8 UART5_RTS UART5
PC9 UART5_CTS UART5
PC12 UART5_TX UART5
PD2 UART5_RX UART5
```

| STM32 Pin | Original Function |
|---|---|
| PC8 | UART5_RTS |
| PC9 | UART5_CTS |
| PC12 | UART5_TX |
| PD2 | UART5_RX |

These assignments were removed to make the required GPIO pins available for the SPI3 configuration.

---

# 5. UART Serial Ordering Modification

ArduPilot uses `SERIAL_ORDER` to establish the logical ordering of serial interfaces.

### Original configuration

```text
SERIAL_ORDER OTG1 UART7 UART5 USART1 UART8 USART2 UART4 USART3 USART6 OTG2
```

### Modified configuration

```text
SERIAL_ORDER OTG1 UART7 EMPTY USART1 UART8 USART2 UART4 USART3 USART6 OTG2
```

### Why was EMPTY used?

The UART5 entry was replaced with `EMPTY` rather than simply removing the entry.

This preserves the logical position of the other serial interfaces and avoids unintentionally shifting their serial-port indices.

---

# 6. SPI3 Pin Configuration

The following configuration was added to `hwdef.dat`.

```text
# SPI3 - Practice external SPI

PC10 SPI3_SCK SPI3
PC11 SPI3_MISO SPI3
PC12 SPI3_MOSI SPI3
PC8 PRACTICE_SPI3_CS CS
```

### Pin mapping

| Signal | STM32 Pin | Function |
|---|---|---|
| SPI3_SCK | PC10 | Serial Clock |
| SPI3_MISO | PC11 | Master In Slave Out |
| SPI3_MOSI | PC12 | Master Out Slave In |
| SPI3_CS | PC8 | GPIO Chip Select |

### SPI communication signals

- **SCK:** Supplies the SPI clock.
- **MISO:** Transfers data from the peripheral to the controller.
- **MOSI:** Transfers data from the controller to the peripheral.
- **CS:** Selects the SPI peripheral.

---

# 7. SPI Device Registration

The following device entry was added:

```text
SPIDEV practice_spi3 SPI3 DEVID1 PRACTICE_SPI3_CS MODE0 1*MHZ 1*MHZ
```

### Parameter explanation

| Parameter | Value | Meaning |
|---|---|---|
| Device name | practice_spi3 | SPI device identifier |
| Bus | SPI3 | Hardware SPI bus |
| Device ID | DEVID1 | Device identifier |
| Chip Select | PRACTICE_SPI3_CS | Chip-select GPIO |
| Mode | MODE0 | SPI clock polarity and phase |
| Low speed | 1 MHz | Initial SPI speed |
| High speed | 1 MHz | Maximum configured SPI speed |

These are provisional practice settings. Actual communication settings must follow the external sensor datasheet.

---

# 8. Development Environment

The project was developed using:

| Tool | Purpose |
|---|---|
| ArduPilot | Autopilot firmware |
| ChibiOS | Real-time operating system and HAL |
| STM32H743 | Target microcontroller |
| Ubuntu WSL | Linux development environment |
| Visual Studio Code | Source-code editor |
| Git | Version control |
| GitHub | Repository hosting |
| Waf | Firmware configuration and build |
| ARM GCC | Embedded cross-compiler |
| Bash | Command-line operations |

---

# 9. Complete Development Workflow and Commands

This section documents the terminal commands used during the project and explains their purpose.

## 9.1 Navigate to the ArduPilot repository

```bash
cd ~/ardupilot
```

**Meaning:**

- `cd` means Change Directory.
- `~` represents the user's home directory.
- `~/ardupilot` is the local ArduPilot repository.

This command ensures all subsequent Git and build operations are performed inside the correct repository.

---

## 9.2 Check the current Git branch

```bash
git branch --show-current
```

**Meaning:**

Displays the name of the currently active Git branch.

Example:

```text
practice-arkv6s-spi3
```

This was used to identify which branch contained the ARKV6S modifications.

---

## 9.3 Check modified files

```bash
git status --short
```

**Meaning:**

Displays modified, deleted and untracked files in a compact format.

Example:

```text
 M libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/hwdef.dat
```

Here:

- `M` means modified.
- The remaining text identifies the modified file.

This command helps identify which files are going to be committed.

---

## 9.4 Inspect recent Git history

```bash
git log --oneline --decorate -8
```

**Meaning:**

Displays the latest eight commits in a compact format.

- `--oneline` displays one line per commit.
- `--decorate` displays branch and tag references.
- `-8` limits the output to eight commits.

This was important because the original practice branch shared history with the IIS3DWB driver project.

The history was inspected to prevent accidentally publishing the wrong project commits.

---

## 9.5 Inspect Git remotes

```bash
git remote -v
```

**Meaning:**

Displays configured remote repositories.

Example:

```text
origin    https://github.com/harishmaduraimani/DRIVER_INTEGRATION_IIS3DWB_ARDUPILOT_STM32H7411.git
upstream  https://github.com/ArduPilot/ardupilot.git
```

Remote explanation:

| Remote | Purpose |
|---|---|
| origin | Personal IIS3DWB repository |
| upstream | Official ArduPilot repository |
| spi3-practice | New ARKV6S practice repository |

The remote configuration was inspected before pushing to ensure the correct GitHub repository was selected.

---

# 10. Git Branch Isolation

One of the important parts of this project was separating the ARKV6S practice work from the previous IIS3DWB driver integration.

The original practice branch contained an IIS3DWB commit in its history.

To avoid publishing that project history, a separate branch was created from the official ArduPilot master branch.

## 10.1 Save modifications as a patch

```bash
git diff --binary -- libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/hwdef.dat > /tmp/arkv6s-spi3.patch
```

**Meaning:**

- `git diff` generates a difference between the working file and its Git version.
- `--binary` preserves binary-compatible patch information.
- The file path limits the patch to the ARKV6S hardware definition.
- `>` redirects the output into a patch file.
- `/tmp/arkv6s-spi3.patch` is the temporary patch location.

The purpose was to preserve only the ARKV6S modification.

## 10.2 Create a clean branch

```bash
git switch -c arkv6s-spi3-publish upstream/master
```

**Meaning:**

- `git switch` changes the active branch.
- `-c` creates a new branch.
- `arkv6s-spi3-publish` is the new branch name.
- `upstream/master` is the starting point.

This creates a clean development branch based on official ArduPilot master.

## 10.3 Apply the patch

```bash
git apply /tmp/arkv6s-spi3.patch
```

**Meaning:**

Applies the saved patch to the current working tree.

During this project, Git reported that the patch could not be applied because the uncommitted modifications had already carried over when switching branches.

The changes were already present, so applying the patch again was unnecessary.

**Important Git concept:** Switching branches does not automatically discard uncommitted changes. Git can carry compatible working-tree modifications into the new branch.

---

# 11. Inspect and Validate Changes

## 11.1 Display the complete hardware-definition diff

```bash
git --no-pager diff libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/hwdef.dat
```

**Meaning:**

Displays the complete difference between the current working file and the committed version.

- `git diff` shows modifications.
- `--no-pager` prints the output directly in the terminal.
- The file path limits the inspection to `hwdef.dat`.

This was used to verify the UART5 removal, serial-order update and SPI3 configuration.

## 11.2 Check whitespace errors

```bash
git diff --check
```

**Meaning:**

Checks the changes for common whitespace problems, including:

- Trailing whitespace.
- Whitespace errors in added lines.
- Certain formatting issues that can affect patch quality.

An empty result means Git did not detect these whitespace problems.

## 11.3 Inspect change statistics

```bash
git diff --stat
```

**Meaning:**

Displays a summary of modified files and the number of inserted and deleted lines.

Example:

```text
libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/hwdef.dat | 32 +++++++----------------
```

This helps understand the size of the modification without displaying the full diff.

---

# 12. Firmware Configuration and Build Commands

ArduPilot uses the Waf build system to process board-specific hardware definitions and compile firmware.

## 12.1 Configure the ARKV6S board

```bash
./waf configure --board ARKV6S
```

**Meaning:**

- `./waf` executes the Waf build script.
- `configure` prepares the build configuration.
- `--board ARKV6S` selects the ARKV6S target.

This step processes the board configuration and prepares the generated firmware build environment.

## 12.2 Compile Copter firmware

```bash
./waf copter
```

**Meaning:**

Compiles the ArduCopter firmware using the previously selected board configuration.

This invokes the build process for the selected target.

A successful build should finish without compiler errors.

**Note:** The final successful compilation status of this project still requires verification.

## 12.3 Inspect generated SPI3 configuration

```bash
grep -n "HAL_SPI3_CONFIG\|STM32_SPI_USE_SPI3" build/ARKV6S/hwdef.h
```

**Meaning:**

- `grep` searches for text patterns.
- `-n` displays matching line numbers.
- `HAL_SPI3_CONFIG` searches for the generated SPI3 configuration.
- `\|` separates alternative search patterns.
- `build/ARKV6S/hwdef.h` is the generated hardware configuration header.

This helps verify whether SPI3 appears in the generated configuration.

## 12.4 Inspect SPI3 pin definitions

```bash
grep -n "PRACTICE_SPI3_CS\|SPI3" build/ARKV6S/hwdef.h
```

**Meaning:**

Searches the generated hardware header for:

- The practice chip-select GPIO.
- SPI3 pin definitions.
- Other SPI3-related macros.

This is useful for checking whether the board definition was translated into generated configuration.

---

# 13. Opening the Project in Visual Studio Code

## 13.1 Open the complete ArduPilot repository

```bash
code .
```

**Meaning:**

- `code` launches Visual Studio Code.
- `.` represents the current directory.

When executed from `~/ardupilot`, it opens the entire ArduPilot source repository.

## 13.2 Open the ARKV6S hardware definition directly

```bash
code libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/hwdef.dat
```

**Meaning:**

Opens the specific board hardware-definition file directly in Visual Studio Code.

This is useful when modifying peripheral assignments.

---

# 14. Git Commit and Publishing Workflow

After completing the ARKV6S configuration, the changes were prepared for publishing to a separate GitHub repository.

## 14.1 Stage the complete ARKV6S directory

```bash
git add libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/
```

**Meaning:**

Stages changes within the entire ARKV6S directory.

This includes tracked modifications and any new unignored files within that directory.

It does not automatically copy the directory into a standalone repository. The other ARKV6S files were already part of the ArduPilot source history.

## 14.2 Inspect staged changes

```bash
git status --short
```

**Meaning:**

Checks which files have been staged for the next commit.

Staged files normally appear with `A`, `M` or other status indicators in the first column.

## 14.3 Create a commit

```bash
git commit -m "ARKV6S: configure external SPI3 using UART5 pins"
```

**Meaning:**

- `git commit` records the staged changes in Git history.
- `-m` supplies a commit message.

The commit message describes the purpose of the modification.

Published commit:

```text
623196a864
ARKV6S: configure external SPI3 using UART5 pins
```

## 14.4 Add the new GitHub repository

```bash
git remote add spi3-practice https://github.com/harishmaduraimani/ArduPilot-SPI3-External-UART5-IMU-IntegrationARKV6S-Peri-remapping-.git
```

**Meaning:**

- `git remote add` registers a new remote repository.
- `spi3-practice` is the local remote name.
- The remaining argument is the GitHub repository address.

This creates a separate destination for the ARKV6S project without replacing the existing `origin` or `upstream` remotes.

## 14.5 Verify the new remote

```bash
git remote -v
```

**Meaning:**

Confirms that the new repository has been registered correctly.

Expected remote:

```text
spi3-practice
```

## 14.6 Push the branch to GitHub

```bash
git push -u spi3-practice arkv6s-spi3-publish
```

**Meaning:**

- `git push` uploads local commits to the remote repository.
- `-u` establishes upstream tracking.
- `spi3-practice` is the destination remote.
- `arkv6s-spi3-publish` is the branch being uploaded.

After this operation, the local branch tracks the corresponding GitHub branch.

## 14.7 Verify the latest commit

```bash
git show --stat --oneline HEAD
```

**Meaning:**

Displays:

- The latest commit ID.
- The commit message.
- The files modified.
- The number of inserted and deleted lines.

This was used to confirm that the project-specific commit changed `hwdef.dat`.

## 14.8 List files in the ARKV6S directory

```bash
git ls-tree HEAD libraries/AP_HAL_ChibiOS/hwdef/ARKV6S/
```

**Meaning:**

Lists the Git-tracked entries in the specified directory at the current commit.

This verifies which board files exist in the published Git tree.

The directory contains:

```text
README.md
bottom.png
defaults.parm
hwdef-bl.dat
hwdef.dat
pinout.png
```

The complete directory is present because the branch is based on the official ArduPilot master history.

---

# 15. Git Concepts Learned

| Git command/concept | What it does |
|---|---|
| `git branch` | Lists or manages branches |
| `git branch --show-current` | Shows active branch |
| `git switch` | Changes branches |
| `git switch -c` | Creates and switches to a new branch |
| `git status` | Shows working-tree status |
| `git diff` | Compares file changes |
| `git diff --check` | Checks whitespace problems |
| `git log` | Displays commit history |
| `git add` | Stages changes |
| `git commit` | Records changes |
| `git remote -v` | Lists remote repositories |
| `git remote add` | Adds a remote |
| `git push` | Uploads commits |
| `git show` | Inspects a commit |
| `git ls-tree` | Lists files in a Git tree |
| `git apply` | Applies a patch |

---

# 16. Troubleshooting and Errors Encountered

## Issue 1: UART5 configuration error

During the build process, an error indicated that `SD5` was not declared.

The reason was that UART5 had been removed from the GPIO assignments, but it was still present in `SERIAL_ORDER`.

### Solution

Replace:

```text
SERIAL_ORDER OTG1 UART7 UART5 USART1 UART8 USART2 UART4 USART3 USART6 OTG2
```

With:

```text
SERIAL_ORDER OTG1 UART7 EMPTY USART1 UART8 USART2 UART4 USART3 USART6 OTG2
```

This prevents the build configuration from expecting the removed UART5 serial peripheral at that position.

## Issue 2: Ethernet compiler warning

An unrelated compiler warning was encountered in the ChibiOS Ethernet MAC driver.

The warning involved comparisons between array addresses and NULL pointers and was promoted to an error by the compiler settings.

This was separate from the SPI3 configuration.

The Ethernet configuration was temporarily removed in the ARKV6S practice changes during development.

A production-ready implementation should review this separately and avoid removing Ethernet functionality unless that is an intentional board requirement.

## Issue 3: Git patch application failure

The command:

```bash
git apply /tmp/arkv6s-spi3.patch
```

reported that the patch could not be applied.

The reason was that the uncommitted ARKV6S changes had already carried over when switching to the clean branch.

The changes were already present, so no second patch application was necessary.

## Issue 4: Nothing to commit

Git reported:

```text
nothing to commit, working tree clean
Everything up-to-date
```

This indicated that the changes had already been committed and pushed to the new repository.

---

# 17. Current Project Status

| Activity | Status |
|---|---|
| ARKV6S board analysis | Completed |
| UART5 pin identification | Completed |
| UART5 GPIO removal | Implemented |
| SERIAL_ORDER modification | Implemented |
| SPI3 pin assignment | Implemented |
| GPIO chip-select assignment | Implemented |
| SPIDEV registration | Implemented |
| Separate Git branch | Completed |
| GitHub publishing | Completed |
| Complete ARKV6S directory in repository | Verified |
| Final successful firmware build | Pending verification |
| Physical SPI communication | Not tested |
| External IMU identification | Not tested |
| Dedicated IMU driver | Future work |

**Important:** This project currently demonstrates board-level firmware configuration. It does not yet demonstrate successful physical sensor communication or a complete IMU driver.

---

# 18. Future Development

The next stages are:

1. Verify the final ARKV6S firmware build.
2. Understand the ArduPilot SPI device access APIs.
3. Connect a compatible external SPI sensor.
4. Implement register read and write operations.
5. Read the sensor identification register (WHO_AM_I).
6. Configure the sensor operating modes.
7. Implement sensor data acquisition.
8. Integrate the sensor with the appropriate ArduPilot backend.
9. Validate sensor detection and measurements on hardware.

---

# 19. Skills Demonstrated

### Embedded Systems

- STM32H743 microcontroller architecture
- GPIO configuration
- UART communication
- SPI communication
- Peripheral reassignment
- Embedded firmware configuration

### Flight Controller Firmware

- ArduPilot source-code structure
- ChibiOS hardware abstraction
- Board-specific hardware definitions
- Serial-port configuration
- SPI device registration

### Firmware Development Tools

- Ubuntu WSL
- Visual Studio Code
- Git and GitHub
- Waf build system
- ARM GCC toolchain
- Bash terminal

### Version Control

- Branch creation
- Branch isolation
- Patch generation and application
- Staging and committing
- Remote repository configuration
- GitHub publishing

---

# 20. Project Conclusion

This project demonstrates a practical approach to modifying an existing ArduPilot flight-controller configuration to expose an additional SPI communication interface.

By deconfiguring UART5, preserving logical serial-port ordering, assigning SPI3 GPIO functions and registering an external SPI device, the project establishes the firmware-level foundation for future external sensor integration.

It provides practical experience in STM32 peripheral configuration, ArduPilot ChibiOS hardware definitions, embedded firmware workflows and Git-based project management.

The next major milestone is to verify the final firmware build and demonstrate communication with an actual SPI sensor.

---

## Project Information

**Project:** ArduPilot External SPI3 Integration by Repurposing UART5

**Board:** ARKV6S

**Microcontroller:** STM32H743

**Firmware:** ArduPilot

**Interface:** SPI3

**Development Environment:** Ubuntu WSL and Visual Studio Code

**Version Control:** Git and GitHub

**Git Branch:** `arkv6s-spi3-publish`

**Commit:** `623196a864`

**GitHub Repository:**

https://github.com/harishmaduraimani/ArduPilot-SPI3-External-UART5-IMU-IntegrationARKV6S-Peri-remapping-
# ArduPilot Project

[![Discord](https://img.shields.io/discord/674039678562861068.svg)](https://ardupilot.org/discord)

[![Test Copter](https://github.com/ArduPilot/ardupilot/workflows/test%20copter/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_sitl_copter.yml) [![Test Plane](https://github.com/ArduPilot/ardupilot/workflows/test%20plane/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_sitl_plane.yml) [![Test Rover](https://github.com/ArduPilot/ardupilot/workflows/test%20rover/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_sitl_rover.yml) [![Test Sub](https://github.com/ArduPilot/ardupilot/workflows/test%20sub/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_sitl_sub.yml) [![Test Tracker](https://github.com/ArduPilot/ardupilot/workflows/test%20tracker/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_sitl_tracker.yml)

[![Test AP_Periph](https://github.com/ArduPilot/ardupilot/workflows/test%20ap_periph/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_sitl_periph.yml) [![Test Chibios](https://github.com/ArduPilot/ardupilot/workflows/test%20chibios/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_chibios.yml) [![Test Linux SBC](https://github.com/ArduPilot/ardupilot/workflows/test%20Linux%20SBC/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_linux_sbc.yml) [![Test Replay](https://github.com/ArduPilot/ardupilot/workflows/test%20replay/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_replay.yml)

[![Test Unit Tests](https://github.com/ArduPilot/ardupilot/workflows/test%20unit%20tests%20and%20sitl%20building/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_unit_tests.yml)[![test size](https://github.com/ArduPilot/ardupilot/actions/workflows/test_size.yml/badge.svg)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_size.yml)

[![Test Environment Setup](https://github.com/ArduPilot/ardupilot/actions/workflows/test_environment.yml/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_environment.yml)

[![Cygwin Build](https://github.com/ArduPilot/ardupilot/actions/workflows/cygwin_build.yml/badge.svg)](https://github.com/ArduPilot/ardupilot/actions/workflows/cygwin_build.yml) [![Macos Build](https://github.com/ArduPilot/ardupilot/actions/workflows/macos_build.yml/badge.svg)](https://github.com/ArduPilot/ardupilot/actions/workflows/macos_build.yml)

[![Coverity Scan Build Status](https://scan.coverity.com/projects/5331/badge.svg)](https://scan.coverity.com/projects/ardupilot-ardupilot)

[![Test Coverage](https://github.com/ArduPilot/ardupilot/actions/workflows/test_coverage.yml/badge.svg?branch=master)](https://github.com/ArduPilot/ardupilot/actions/workflows/test_coverage.yml)

[![Autotest Status](https://autotest.ardupilot.org/autotest-badge.svg)](https://autotest.ardupilot.org/)

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/10598/badge)](https://www.bestpractices.dev/projects/10598)

ArduPilot is the most advanced, full-featured, and reliable open source autopilot software available.
It has been under development since 2010 by a diverse team of professional engineers, computer scientists, and community contributors.
Our autopilot software is capable of controlling almost any vehicle system imaginable, from conventional airplanes, quad planes, multi-rotors, and helicopters to rovers, boats, balance bots, and even submarines.
It is continually being expanded to provide support for new emerging vehicle types.

## The ArduPilot project is made up of

- ArduCopter: [code](https://github.com/ArduPilot/ardupilot/tree/master/ArduCopter), [wiki](https://ardupilot.org/copter/index.html)

- ArduPlane: [code](https://github.com/ArduPilot/ardupilot/tree/master/ArduPlane), [wiki](https://ardupilot.org/plane/index.html)

- Rover: [code](https://github.com/ArduPilot/ardupilot/tree/master/Rover), [wiki](https://ardupilot.org/rover/index.html)

- ArduSub : [code](https://github.com/ArduPilot/ardupilot/tree/master/ArduSub), [wiki](http://ardusub.com/)

- Antenna Tracker : [code](https://github.com/ArduPilot/ardupilot/tree/master/AntennaTracker), [wiki](https://ardupilot.org/antennatracker/index.html)

## User Support & Discussion Forums

- Support Forum: <https://discuss.ardupilot.org/>

- Community Site: <https://ardupilot.org>

## Developer Information

- Github repository: <https://github.com/ArduPilot/ardupilot>

- Main developer wiki: <https://ardupilot.org/dev/>

- Developer discussion: <https://discuss.ardupilot.org>

- Developer chat: <https://discord.com/channels/ardupilot>

## Top Contributors

- [Flight code contributors](https://github.com/ArduPilot/ardupilot/graphs/contributors)
- [Wiki contributors](https://github.com/ArduPilot/ardupilot_wiki/graphs/contributors)
- [Most active support forum users](https://discuss.ardupilot.org/u?order=post_count&period=quarterly)
- [Partners who contribute financially](https://ardupilot.org/about/Partners)

## How To Get Involved

- The ArduPilot project is open source and we encourage participation and code contributions: [guidelines for contributors to the ardupilot codebase](https://ardupilot.org/dev/docs/contributing.html)

- We have an active group of Beta Testers to help us improve our code: [release procedures](https://ardupilot.org/dev/docs/release-procedures.html)

- Desired Enhancements and Bugs can be posted to the [issues list](https://github.com/ArduPilot/ardupilot/issues).

- Help other users with log analysis in the [support forums](https://discuss.ardupilot.org/)

- Improve the wiki and chat with other [wiki editors on Discord #documentation](https://discord.com/channels/ardupilot)

- Contact the developers on one of the [communication channels](https://ardupilot.org/copter/docs/common-contact-us.html)

## License

The ArduPilot project is licensed under the GNU General Public
License, version 3 or (at your option) any later version
(SPDX identifier `GPL-3.0-or-later`).

- [Overview of license](https://ardupilot.org/dev/docs/license-gplv3.html)

- [Full Text](https://github.com/ArduPilot/ardupilot/blob/master/COPYING.txt)

## Maintainers

ArduPilot is comprised of several parts, vehicles and boards. The list below
contains the people that regularly contribute to the project and are responsible
for reviewing patches on their specific area.

- [Andrew Tridgell](https://github.com/tridge):
  - ***Vehicle***: Plane, AntennaTracker
  - ***Board***: Pixhawk, Pixhawk2, PixRacer
- [Francisco Ferreira](https://github.com/oxinarf):
  - ***Bug Master***
- [Grant Morphett](https://github.com/gmorph):
  - ***Vehicle***: Rover
- [Willian Galvani](https://github.com/williangalvani):
  - ***Vehicle***: Sub
  - ***Board***: Navigator
- [Michael du Breuil](https://github.com/WickedShell):
  - ***Subsystem***: Batteries
  - ***Subsystem***: GPS
  - ***Subsystem***: Scripting
- [Peter Barker](https://github.com/peterbarker):
  - ***Subsystem***: DataFlash, Tools
- [Randy Mackay](https://github.com/rmackay9):
  - ***Vehicle***: Copter, Rover, AntennaTracker
- [Siddharth Purohit](https://github.com/bugobliterator):
  - ***Subsystem***: CAN, Compass
  - ***Board***: Cube*
- [Tom Pittenger](https://github.com/magicrub):
  - ***Vehicle***: Plane
- [Bill Geyer](https://github.com/bnsgeyer):
  - ***Vehicle***: TradHeli
- [Emile Castelnuovo](https://github.com/emilecastelnuovo):
  - ***Board***: VRBrain
- [Georgii Staroselskii](https://github.com/staroselskii):
  - ***Board***: NavIO
- [Gustavo José de Sousa](https://github.com/guludo):
  - ***Subsystem***: Build system
- [Julien Beraud](https://github.com/jberaud):
  - ***Board***: Bebop & Bebop 2
- [Leonard Hall](https://github.com/lthall):
  - ***Subsystem***: Copter attitude control and navigation
- [Matt Lawrence](https://github.com/Pedals2Paddles):
  - ***Vehicle***: 3DR Solo & Solo based vehicles
- [Matthias Badaire](https://github.com/badzz):
  - ***Subsystem***: FRSky
- [Mirko Denecke](https://github.com/mirkix):
  - ***Board***: BBBmini, BeagleBone Blue, PocketPilot
- [Paul Riseborough](https://github.com/priseborough):
  - ***Subsystem***: AP_NavEKF2
  - ***Subsystem***: AP_NavEKF3
- [Víctor Mayoral Vilches](https://github.com/vmayoral):
  - ***Board***: PXF, Erle-Brain 2, PXFmini
- [Amilcar Lucas](https://github.com/amilcarlucas):
  - ***Subsystem***: Marvelmind
- [Samuel Tabor](https://github.com/samuelctabor):
  - ***Subsystem***: Soaring/Gliding
- [Henry Wurzburg](https://github.com/Hwurzburg):
  - ***Subsystem***: OSD
  - ***Site***: Wiki
- [Peter Hall](https://github.com/IamPete1):
  - ***Vehicle***: Tailsitters
  - ***Vehicle***: Sailboat
  - ***Subsystem***: Scripting
- [Andy Piper](https://github.com/andyp1per):
  - ***Subsystem***: Crossfire
  - ***Subsystem***: ESC
  - ***Subsystem***: OSD
  - ***Subsystem***: SmartAudio
- [Alessandro Apostoli](https://github.com/yaapu):
  - ***Subsystem***: Telemetry
  - ***Subsystem***: OSD
- [Rishabh Singh](https://github.com/rishabsingh3003):
  - ***Subsystem***: Avoidance/Proximity
- [David Bussenschutt](https://github.com/davidbuzz):
  - ***Subsystem***: ESP32,AP_HAL_ESP32
- [Charles Villard](https://github.com/Silvanosky):
  - ***Subsystem***: ESP32,AP_HAL_ESP32
