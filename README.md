# Home Hub OS

English | [Italiano](README.it.md)

Home Hub OS is an experimental operating system for a home sensor hub. The goal is to collect and manage readings from household sensors, make them accessible remotely, and connect to external services such as HomeKit, Google Home, and remote servers.

The prototype is developed for the NVIDIA Jetson Nano 4 GB A02 and includes an ARM64 kernel, an on-screen console, and a status dashboard available on the local network. Remote access, sending data to servers, and HomeKit and Google Home integrations are future goals, not features currently available.

This repository describes the project and its progress. It does not contain source code, firmware, or installable images.

See the [changelog](CHANGELOG.md) for notable version changes and verification results.

## Preview

![Home Hub OS HDMI console preview](images/console-preview.png)

*HDMI console generated in emulation with simulated data.*

![Home Hub status dashboard mobile preview in English](images/dashboard-preview-en.png)

*Mobile dashboard preview in English, shown paused with simulated data and a simulated network address. This is not a measurement from the Nano.*

## The project

The Nano uses its existing NVIDIA boot chain. After U-Boot, it runs the Home Hub kernel, written in C and ARM64 assembly and incorporating Zig cryptographic primitives. The running system does not use Ubuntu, a system C library, or external services.

The work explores operating system building blocks including memory management, interrupts, periodic tasks, video, USB keyboard input, Ethernet networking, and hardware diagnostics. Experiments with access to the GM20B GPU are also underway.

## Project status

| Area | Status |
|---|---|
| Boot and console | Kernel booted on the Nano A02; HDMI console and physical keyboard verified. |
| Network and local dashboard | Ethernet, DHCP, and status page verified on the Nano in the versions noted below. |
| CPU and GPU memory | The Nano verified release and reuse of the 3,628 MiB pool on 0.7.755. Terminal shutdown in 0.7.756 is verified on the PC only. |
| Home sensors | Experimental reception and pairing; further device and security testing is needed. |
| GPU | With 0.7.730 the Nano verified 16 consecutive Maxwell jobs and channel release; individual core activity was not directly measured. |
| LAN updates | A → B and B → A transitions verified on the Nano; recovery from power loss has not been tested. |
| LAB test session | Authenticated USB resume and concurrent web and LAB at idle verified on the Nano with 0.7.750. |
| Remote access and data delivery | Future goals; not available as complete features. |
| HomeKit and Google Home | Proposed integrations to assess; not yet available. |

## Observations so far

Version 0.7.793 booted in A. INA observed BUSY with packet mode enabled and stopped before sensor access. See the [changelog](CHANGELOG.md).

Version 0.7.792 booted in B. INA observed BUSY throughout its bounded window before sensor access. See the [changelog](CHANGELOG.md).

Version 0.7.791 booted in A on the Nano. INA stopped at the I2C_STATUS precheck before the interrupt-mask write. See the [changelog](CHANGELOG.md).

Version 0.7.790 booted in B. INA passed HIDREV but stopped before sensor packets; restoration remains incomplete. See the [changelog](CHANGELOG.md).

Version 0.7.789 booted in A on the Nano. INA stopped on FUSE visibility before sensor access. See the [changelog](CHANGELOG.md).

Version 0.7.788 booted in B on the Nano. INA stopped at APB verification before sensor access. See the [changelog](CHANGELOG.md).

Version 0.7.787 booted in A on the Nano. INA stopped at the first input check; no channels were read. See the [changelog](CHANGELOG.md).

Version 0.7.786 booted in B on the Nano. INA stopped at the SCL/SDA precheck before sensor access. See the [changelog](CHANGELOG.md).

Version 0.7.785 booted in A on the Nano. INA stopped on the inherited I2CSLOW source before acquisition. See the [changelog](CHANGELOG.md).

Version 0.7.784 booted on the Nano in B. INA stopped at I2CSLOW reset before channel acquisition. See the [changelog](CHANGELOG.md).

Version 0.7.783 booted in A on the Nano. INA stopped at the inherited VI clock source before channel acquisition. See the [changelog](CHANGELOG.md).

Version 0.7.782 booted on the Nano in B. INA stopped with VI I²C in reset before sensor access. See the [changelog](CHANGELOG.md).

Version 0.7.781 booted on the Nano in A. INA stopped at the disabled VI I²C clock before any channel transfer. See the [changelog](CHANGELOG.md).

Version 0.7.780 reports the first VI bus prerequisite failure through LAB STATUS. Nano testing stopped at the disabled I2CSLOW clock; channel acquisition remains unverified. See the [changelog](CHANGELOG.md).

Version 0.7.779 adds read-only INA3221 console diagnostics. Real controller availability and channel mapping remain unverified; see the [changelog](CHANGELOG.md).

The subsequent PC-only GPIO6 study for 0.7.779 leaves 0.7.778 unchanged. Separate or intermittent signals can escape sampling; electrical discharge and exclusive control remain unverified. See the [changelog](CHANGELOG.md).

- Home Hub OS booted on the Jetson Nano A02 with an HDMI console, USB keyboard and local web dashboard.
- Slot updates and LAB USB resume have been verified on the device.
- Version 0.7.755 completed five Maxwell sessions in one boot and returned the 3,628 MiB shared pool after each test.
- Version 0.7.778 booted on the Nano in B. The preventive check blocked GPU ON on PV4 PARKED. See the [changelog](CHANGELOG.md) for details.

See the [changelog](CHANGELOG.md) for the history, detailed results and limits of individual tests.

## Status and limitations

This is a work in progress intended for supervised experiments. Simulated tests help verify individual paths, but they do not replace testing on real hardware or an independent security review. Features and results may change between versions.

The test HTTP dashboard has no authentication and is intended for a trusted local network; it is not designed for exposure to the internet. Experimental communications and protection features require further verification before practical use.

## Roadmap

These milestones describe the project's direction; they are not a promise of availability or a fixed sequence.

1. **Home sensors:** develop and verify collection and management of readings on the Nano.
2. **Security and data:** verify networking, pairing, and protections; define control over shared data.
3. **Remote access:** design remote viewing and delivery of data to external servers.
4. **Integrations:** assess HomeKit and Google Home, including their technical and access requirements.
5. **Hardware and distribution:** continue GPU testing, improve diagnostics, and assess third-party distribution terms before offering any installable images.

## Availability

This page presents the project; it is not an installation guide. Files for installing or running Home Hub OS are not currently distributed here.
