Android Automotive Operating System (AAOS) - Project Jafari

## Description

This is the initial build of Project Jafari's main OS. Project Jafari is an implementation and research project focused on Electric Vehicle (EV) platforms, with a special emphasis on lightweight, modular, and developer-friendly designs.This repository documents experiments, builds, and tooling for integrating AAOS into next-generation EV systems, including:

* Infotainment systems
* Vehicle OS integration
* Automotive Ethernet communication
* Custom EV platform development

## Projects' Features

* AAOS Source Build Setup – Scripts and docs to build AAOS from scratch.
* EV Integration Layer – Early work on connecting AAOS to vehicle subsystems (BMS, VCU, MCU).
* Localization Ready – Configurations and UX tuning for regional EV adoption (Kenya & beyond).
* Developer Tooling – Build scripts, emulator setups, and test harnesses.
* Networking – Exploration of Automotive Ethernet and CAN over Ethernet in AAOS.

## Repo Structure

├── docs/               # Documentation, build notes, diagrams
├── device/             # Device-specific configs
├── kernel/             # Custom kernel modifications
├── overlays/           # AAOS UI/UX overlays
├── scripts/            # Helper scripts for build & testing
└── README.md           # This file

## Getting Started

* Host OS: Linux (Ubuntu 22.04 / Arch Linux tested)
* JDK: OpenJDK 11+
* Repo tool: Google repo
* Storage: ~200GB free disk space
* RAM: 16GB minimum (32GB recommended)

## Build Instructions

### Install repo
* sudo apt install repo

### Initialize AOSP/AAOS manifest
* repo init -u https://android.googlesource.com/platform/manifest -b android-14.0.0_rXX

### Sync sources
* repo sync -j$(nproc)

### Apply local patches (from this repo)
* ./scripts/apply_patches.sh

### Build
* source build/envsetup.sh
* lunch aosp_car_x86_64-userdebug
* m

## Documentation

* AAOS Official Docs
* Automotive Ethernet Basics
* CAN & Vehicle Networks

## Roadmap

* Implement CAN-to-AAOS bridge
* Support for 70kW PMSM EV drivetrain integration
* Custom UI layer for EV telemetry
* Localization for African markets
* Hardware-in-the-loop (HIL) testing setup

## Contributing (Tujenge Pamoja)

Contributions are welcome! Please fork the repo and submit a PR, or open an issue for discussions/bug reports.

## License

This project is licensed under the Apache 2.0 License – see the LICENSE file for details.

## Maintainer

FundiwaEV – Advancing EV education and innovation in Kenya.
