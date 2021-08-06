# disk-cartographer

A framework for probing storage devices, managing filesystem topology, and integrating low-level system volume interactions.

Disk Cartographer is a comprehensive framework designed to provide deep introspection into storage hardware and operating system structures. It functions as a core library for discovering physical block devices, analyzing partition layouts, managing complex volume relationships (such as LVM), and interfacing with various system-level hardware and network features.

## Features

*   **Storage Device Probing:** Facilitates the discovery and analysis of physical storage devices by probing low-level system information.
*   **Filesystem Topology Management:** Provides modules for deep inspection, dumping, and managing the topology of various filesystems (e.g., exFAT, F2FS, CramFS).
*   **Volume and LVM Integration:** Includes logic for mapping and managing complex volume structures and LVM topology within a storage environment.
*   **Low-Level System Interactions:** Manages system volume data, handles disk resizing operations, and interfaces with system kernel/BIOS settings for hardware tuning.
*   **System & Network Interfaces:** Incorporates shims and interfaces (e.g., Wayland interaction) to bridge physical disk data with graphical and system environment functionalities.
*   **Core System Utilities:** Provides utilities for analyzing magnetic forms, calculating geometric properties, and managing disk state based on event notifications and descriptors.

## Getting Started

### Prerequisites

This project requires a modern compilation environment (C/C++, TypeScript context implied by file structure) and access to low-level system APIs for proper operation.

### Installation

The repository contains source code intended for compilation into a larger framework. Setup involves compiling the core components, filesystem parsers, and device probing modules. Detailed compilation instructions are provided within the project documentation structure (e.g., using `src/main.c` as the entry point).

### Core Functionality Overview

The framework operates by:
1. **Device Identification:** Using functions like `disk_dump.c` and internal probes (`eventfdprobe.c`, `drbdmanage_probe.c`) to identify physical devices.
2. **Metadata Parsing:** Utilizing structures defined in files like `superblock_parser.c` and `superblock_descriptor.c` to interpret volume headers and partition data.
3. **Topology Management:** Implementing logic, such as `lvm_topology.c`, to represent and manage nested volume structures.
4. **Interface Layer:** Employing network shims (`wayland_shim.c`) to expose discovered disk information into a higher-level system interface.

### Project Structure Overview

*   **`src/`**: Contains all core source files, including filesystem drivers (`f2fs_probe.c`, `exfat_probe.c`), device classes (`bdev_class.c`), database structures (`db/*`), and network integration modules.
*   **`tests/`**: Includes testing utilities to ensure the accuracy and robustness of the disk probing and parsing logic.
*   **Utility Modules**: Specific modules handle geometric analysis (`fmag_analyzer.c`), resize management (`resize_handle.tsx`), system hooks, and I/O synchronization (`libmount_lock.c`).