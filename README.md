# Home Hub OS

English | [Italiano](README.it.md)

Home Hub OS is an experimental operating system for a home sensor hub. The goal is to collect and manage readings from household sensors, make them accessible remotely, and connect to external services such as HomeKit, Google Home, and remote servers.

The prototype is developed for the NVIDIA Jetson Nano 4 GB A02 and includes an ARM64 kernel, an on-screen console, and a status dashboard available on the local network. Remote access, sending data to servers, and HomeKit and Google Home integrations are future goals, not features currently available.

This repository describes the project and its progress. It does not contain source code, firmware, or installable images.

See the [changelog](CHANGELOG.md) for notable version changes and verification results.

## The project

The Nano uses its existing NVIDIA boot chain. After U-Boot, it runs the Home Hub kernel, written in C and ARM64 assembly and incorporating Zig cryptographic primitives. The running system does not use Ubuntu, a system C library, or external services.

The work explores operating system building blocks including memory management, interrupts, periodic tasks, video, USB keyboard input, Ethernet networking, and hardware diagnostics. Experiments with access to the GM20B GPU are also underway.

## Project status

| Area | Status |
|---|---|
| Boot and console | Kernel booted on the Nano A02; HDMI console and physical keyboard verified. |
| Network and local dashboard | Ethernet, DHCP, and status page verified on the Nano in the versions noted below. |
| Home sensors | Experimental reception and pairing; further device and security testing is needed. |
| GPU | Diagnostics partly verified on the Nano; authentication and computation still require testing. |
| Remote access and data delivery | Future goals; not available as complete features. |
| HomeKit and Google Home | Proposed integrations to assess; not yet available. |

## Observations so far

The following observations come from the project's development documentation and apply to the device and versions identified below:

- The kernel booted on the Jetson Nano A02 and displayed the Home Hub screen and a successful small RAM test. This test does not check all of the board's memory.
- In tests of versions 0.7.709 and 0.7.710, the Nano provided status information over Ethernet and through a local web page. The dashboard is read-only and is enabled from the console.
- In version 0.7.712, diagnostics detected GPU accessibility and reported information about its state. Detecting the device does not demonstrate successful GPU computation.
- Version 0.7.717 was prepared and tested on a PC: the project suite reports 310 passing checks, including simulated GPU startup tests. At the time documented, GPU authentication and the first SM 5.3 computation still required testing on the Nano; version 0.7.715 was installed on the device.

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
