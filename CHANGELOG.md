# Changelog

English | [Italiano](CHANGELOG.it.md)

This changelog records notable Home Hub OS versions. It is not a complete history of every development change. Version numbers identify the system, not edits to this documentation.

## In development

No changes have been announced here yet.

## 0.7.717

Prepared and tested on a PC. The development documentation reports that version 0.7.715 remained installed on the Jetson Nano A02 at the time.

### Changes

- Continued the GPU startup work from 0.7.716, with checks for both engines and command transfers.
- Added context reset, timing configuration, and L2 cache synchronization around FECS context saving.

### Verification

- The project suite reported 310 passing checks, including 35 simulated GPU startup checks. An independent verifier passed seven additional comparisons with NVIDIA definitions.
- A PC-side simulation verified an APP partition update from 0.7.715 and 0.7.716 and a return to each version.

### Known limitations

- GPU authentication and the first SM 5.3 computation still required testing on the Nano. Simulated tests do not establish that they work on the device.
- GPU startup requires local keyboard input; the diagnostic report to the microSD is disabled.

## 0.7.710–0.7.716 · GPU diagnostics and startup

- Work focused on Maxwell GPU power, reset, clock, memory controller, and startup. Version 0.7.716 added free-channel selection and additional checks.
- On the Nano, 0.7.712 detected that the GPU was accessible; 0.7.715 reported a stop during the channel check. Detection does not confirm GPU computation. Version 0.7.716 was prepared on a PC and still required testing on the board.

## 0.7.709 · Networking on the Nano

- Testing on the Nano A02 confirmed Ethernet, 1 Gbit/s link negotiation, and DHCP assignment. A PC received the web page and status responses.
- The HTTP dashboard is read-only and has no authentication; it is intended for a trusted test network.

## 0.7.1–0.7.7 · TLS and sensor experiments

- Version 0.7.1 introduced a keyboard-initiated outbound TLS 1.3 test without transmitting sensor readings. Version 0.7.2 introduced an experimental local TLS server with pairings stored in RAM.
- Later versions developed experimental pairing and protection features. Version 0.7.7 was installed on the Nano's microSD and verified by reading it back; this does not amount to a complete on-device security assessment.

## 0.6–0.7 · Ethernet and dashboard

- Version 0.6 introduced work on Ethernet and DHCP; 0.7 added TCP and a local HTTP status page.
- Images and tests were prepared on a PC. Confirmation of Ethernet and DHCP on the Nano is documented later, in 0.7.709.

## 0.5–0.5.3 · USB and keyboard

- Versions 0.5–0.5.2 continued USB power and configuration diagnostics on the Nano.
- On December 13, 2026, 0.5.3 recognized a physical keyboard and responded to commands on the HDMI console. High-temperature tests were performed only in emulation.

## 0.3–0.4 · Timer and temperature

- Version 0.3 booted on the Nano in EL2. With 0.3.1, periodic interrupts were observed on the primary core.
- Version 0.4 showed an active MMU and updated temperature readings on the Nano. Its internal HID test did not yet demonstrate a working physical keyboard.

## 0.2 · First boot

- On December 13, 2026, the first boot on the Nano was confirmed with the Home Hub screen and a successful small RAM test. The test did not check all memory; keyboard and Ethernet support were not yet present.
