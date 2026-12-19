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
| CPU and GPU memory | Version 0.7.755 verified release and reuse of the 3,628 MiB shared pool on the Nano. |
| Home sensors | Experimental reception and pairing; further device and security testing is needed. |
| GPU | With 0.7.730 the Nano verified 16 consecutive Maxwell jobs and channel release; individual core activity was not directly measured. |
| LAN updates | A → B and B → A transitions verified on the Nano; recovery from power loss has not been tested. |
| LAB test session | Authenticated USB resume and concurrent web and LAB at idle verified on the Nano with 0.7.750. |
| Remote access and data delivery | Future goals; not available as complete features. |
| HomeKit and Google Home | Proposed integrations to assess; not yet available. |

## Observations so far

The following observations come from the project's development documentation and apply to the device and versions identified below:

- The kernel booted on the Jetson Nano A02 and displayed the Home Hub screen and a successful small RAM test. This test does not check all of the board's memory.
- In tests of versions 0.7.709 and 0.7.710, the Nano provided status information over Ethernet and through a local web page. The dashboard is read-only and is enabled from the console.
- In version 0.7.712, diagnostics detected GPU accessibility and reported information about its state. Detecting the device does not demonstrate successful GPU computation.
- LAN updates succeeded on the Nano from 0.7.718 to 0.7.719 in copy B, and from 0.7.719 to 0.7.720 in copy A. Recovery after power loss has not been verified.
- With 0.7.721, the Nano completed a third LAN update, from A to B. The GPU passed ACR authentication, but the job did not show completion before timeout; channel release did not confirm an idle state. No Maxwell computation was verified. After the hardware test, the PC suite passed 340 checks, including 42 simulated GPU startup checks; an extended NVIDIA comparison identified differences still to be investigated on the Nano.
- Version 0.7.722 was installed on the Nano over the LAN. In the single GPU test, observed twice, ACR succeeded but the driver stopped before submitting the job; computation and channel release were not verified in that test. After the test, with the image unchanged, the PC suite passed 349 checks, including 51 simulated channel checks, and the extended comparison passed 35 separate checks.
- Version 0.7.723 was installed and booted on the Nano. In one GPU attempt, observed twice, authentication succeeded but the PBDMA check stopped submission; no computation was confirmed. On the PC, 351 suite checks and 46 separate APP checks passed; the NVIDIA comparison passed 37 checks after the hardware test.
- With 0.7.724 on the Nano, one GPU attempt submitted the command, showed a completion signal in the final sample, and released the channel. A disagreement between index readings stopped verification before the result comparison: no computation was confirmed. On the PC, 354 suite checks and 51 separate APP checks passed; the final NVIDIA comparison passed 41 checks.
- With 0.7.725, a first Maxwell SM53 job was verified on the Nano: all 128 markers and 16,384 pixels matched the CPU reference, and the channel was released. The test covers one job and does not measure simultaneous occupancy of individual CUDA cores. On the PC, 357 suite checks, 56 separate APP checks, and 42 NVIDIA comparison checks passed.
- Version 0.7.726 introduces GPU job series and an FP32 test. On the PC, 377 image checks and 61 APP checks passed; a later Nano test of the series is described under 0.7.730.
- Version 0.7.729 activated the optional 64 MiB CPU pool on the Nano; it is disabled at each boot. The test sampled 64 points and exercised two pages; it did not verify every cell or every firmware reservation. On the PC, 401 suite checks and separate targeted checks passed.
- On the Nano, 0.7.730 completed a combined session with six passes over 64 MiB and 16 verified Maxwell jobs. The test recorded samples of overlap with the GPU engine for every job. FP32 estimates depend on a model and do not directly measure individual cores. Earlier, 421 checks passed on the PC with ARM64 emulation and a simulated GPU.
- Version 0.7.731 automatically activated additional memory on the Nano, but the GPU reservation check isolated the pool before ACR. Version 0.7.732 prepared a fix and a locally authorized LAB test session.
- On the Nano, 0.7.742 detected the SuperSpeed drive and verified exFAT, but LAB USB stopped at the clock bus check. The physical cause is unidentified. Version 0.7.743 was installed in B: the clock check passed, and two consecutive LAB USB reboots produced authenticated reconnections with ticket consumption and slot confirmed. The hardware test covers the normal path; on the PC, 751 checks and 92 targeted scenarios passed, including simulated faults.

The 0.7.743 startup profile measured 901 ms for the SuperSpeed hub on the Nano and reproduced dashboard clock jumps on the PC. Version 0.7.744 corrected wait and deadline handling.

Version 0.7.744 is installed in A on the Nano. Two warm boots confirmed regular dashboard, keyboard and thermal services, with local LAB verification finishing at 4,655 and 4,706 ms. The PC passed 751 checks, 92 driver tests and 12 startup profiles. Cold boot, boot without a disk, optical HDMI timing and physical key-to-pixel latency remain to be measured.

Version 0.7.748 passed 800 checks on the PC. In the A02 model, VPR selection brings the pool to 3,644 MiB at 480p and 3,636 MiB at 1080p. Six passes and simulated GPU sessions verified zeroing and reuse. Capacity depends on the boot map. Physical testing remains pending.

The earlier 0.7.747 study evaluated isolated fragment prototypes for another 6 MiB or about 8.5–9.7 MiB. These alternatives remain experimental.

 A separate 0.7.748 study simulated reversible lending of up to 368 MiB from the VPR reservation with hardware protection inactive and locked. The installable version retains the full 400 MiB reservation. Lending still requires Nano verification.

On the Nano, 0.7.749 confirmed 2,272 MiB free at idle and 60 valid web samples. RAM INFO and web agreed. Peak usage was 4 KiB. Version 0.7.750 booted in A and verified concurrent read-only dashboard and LAB USB operation at idle. The PC passed 817 standard checks. Coexistence under GPU load or RAM stress and independent service shutdown remain unverified on the Nano.

Version 0.7.751 booted on the Nano in B with successful LAB USB resume. The NVIDIA monitor confirmed the 400 MiB VPR reservation, bringing shared RAM to 3,628 MiB (+1,356). On the Nano, `RAM GPU` passed six full-pool passes and 16 Maxwell jobs in 18 minutes 40 seconds with no errors. Samples confirm CPU/GPU overlap without measuring individual CUDA cores. The channel was released and the pool was free again. Direct GPU use of the pool during ordinary CPU allocations remains to be tested. The PC passed 846 standard checks and independent result verification.

Version 0.7.752 booted on the Nano in A. `RAM DIRECT` verified a series of 16 Maxwell jobs with ordinary CPU allocations on distinct pages of the same 3,628 MiB pool. The GPU pinned 432 KiB, with results confirmed twice by the PC. No RAM errors were observed. The PC passed 852 checks. The test does not measure instantaneous occupancy of individual CUDA cores or establish GPU access to the entire pool. Software reboot after DMA remains blocked.

Version 0.7.754 passed `GPU SWEEP` on the Nano in 199.787 s. Maxwell inverted data in place and the CPU verified 951,058,432 words without differences. In that version the pool remains DMA-pinned until physical power-off. The PC passed 871 checks. The 86.35% FP32 estimate at four warps depends on the model and applies to the probes only. It does not directly measure individual cores or simultaneity during RAM access.

Version 0.7.755 completed five sessions in one Nano boot, with 80 Maxwell jobs. After four sessions, a second manually authorized LAB USB connection verified the already active GPU and completed another `RAM DIRECT`. The PC confirmed `PC DIRECT MATCH`. Shared RAM was free after each test. The PC passed 887 checks. Tests do not directly measure simultaneous activity of individual CUDA cores. Reboot and update restrictions remain after computation.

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
