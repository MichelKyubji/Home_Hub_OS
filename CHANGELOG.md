# Changelog

English | [Italiano](CHANGELOG.it.md)

This changelog records notable Home Hub OS versions. It is not a complete history of every development change. Version numbers identify the system, not edits to this documentation.

## In development

No changes have been announced here yet.

## 0.7.727 · RAM map and optional CPU pool

- The parser reads all active memory banks and combines Device Tree, boot, and GPU reservations without double-counting, distinguishing fixed, held, candidate, and undeclared pages.
- The optional 64 MiB CPU pool is separate from the existing 4 MiB driver pool and is disabled at boot. Activation requires a valid map, a WPR check through GPU ACR, MMU checks, and the local `RAM ON` command. With the dashboard enabled, `WEB RAM` makes the inventory readable on the LAN for 60 seconds without exposing memory contents. The dashboard is updated in Italian and English.
- On the PC, 391 checks passed, including 14 memory checks. ARM64 emulation allocated and freed 16,384 pages together, tested MMU and readback errors, and simulated 16 GPU jobs. Verification also covered 72 maps against an independent bitmap, the static A02 reference, both slots, and an in-memory TLS transfer from 0.7.726.
- Development corrected a potential double-count of the video window and the simulator's limit for large Device Trees; no outstanding errors were reported in the final checks.
- Nano testing is deferred: no contact with the device or microSD update occurred. The actual Device Tree, reservations, availability of a suitable window, and physical activation still require verification. The last version tested on the Nano remains 0.7.725.

## 0.7.726 · GPU job series and FP32 test

- The local `GPU SERIES` command prepares three synthetic masks with different thresholds and an FP32 test. Up to four series and 16 consecutive jobs are planned, one at a time, with one authenticated startup and one channel; each job has its own output area and completion signal. Session closure is planned via `GPU END`, after 120 seconds of inactivity between series, or at the sixteenth job. DMA pages remain reserved until power-off; `GPU START` retains single-job mode.
- The timed peak test uses 32 warps on the single SM, checks 8,192 results across 1,024 threads, and calculates a lower bound on cycles under a Maxwell model with four full FP32 warps. This inference depends on the model and has no per-core counters; a zero result is inconclusive.
- The first build passed 371 suite checks on the PC. Disassembled SM53 code contains 64 FFMA instructions per iteration.
- The real PC GPU, using an SM86 executable, verified twelve masks and four numerical tests. PC and synthetic timings do not demonstrate peak performance on the Nano.
- A later review found that the first build could submit another job with an error pending, falsely confirm release, or accept impossible timing. Fixes are now integrated: the driver stops on three additional GR/FIFO errors, distinguishes the result from release, and rejects impossible FP32 timing; the reader rejects contradictory confirmations.
- On the PC, the integrated build passed 376 suite checks, 61 APP checks, and 15 browser checks. The A/B comparison reproduced five differences on the first build and passed 140 checks on the integrated build; test groups overlap. Extended verification covered 384 bit/phase combinations, 128 timing cases, and 16 jobs on additional simulated channels. All 48 contradictory simulated responses remained unconfirmed.
- A later PC comparison passed 8 visibility checks and 44 SM53/CUDA checks. Across the 16 jobs, the SM53 model and real PC GPU matched on 196,608 pixels, 4,096 thread indices, and 32,768 FP32 sums; timing and SM identifiers were excluded. The four SM53 and SM86 modules were recompiled identically.
- In ARM64 emulation, 399,360 result and marker bytes were read in order. A ninth job with missing data despite signaled completion did not launch job 10; eight altered results were rejected. An external verifier detected nine alterations to simulated tables. No new kernel errors were found; real DMA visibility still requires Nano testing.
- A later PC comparison of three builds led to further fixes: rechecking completion, ownership, and timeout after reading; checking again before submission; and sampling IRQs read-only after release. The reader now requires `gpuFinalIrq` to confirm 0.7.726 closure; earlier builds without that field remain unconfirmed.
- ARM64 emulation rejected 160 results invalidated during reading and 150 anomalous submissions across the 15 transitions; 132 final IRQ samples were classified and the normal 16-job sequence succeeded. A Unicorn interruption during simulated injection and an initial APP hash rejection were resolved; the hash was updated after comparing the local copies. Events between reads or after the last sample may still be missed.
- An offline comparison of four builds reproduced a defect in the previous one with clean IRQs: a `FAULTED` or unreadable GR or CE engine state could allow another submission or a false closure confirmation. The kernel now checks engines during work, before submission, and at closure; `BUSY` remains allowed during computation. The reader also checks consistency of the engine path, FIFO, GET, and engine summary; after unbinding the final engine state remains a textual diagnosis.
- ARM64 emulation reproduced and corrected 4 cases before the first submission, 64 during comparison, 60 in later transitions, and 16 during closure; 12 combined-fault cases preserved the initial cause. The reader rejected 105 additional contradictions. With numerical data from the PC RTX GPU, the kernel rejected 144 result substitutions and 96 page substitutions and ignored 272 incorrect signals; only timely corrections were accepted.
- The initial package check detected the previous APP hash. After comparing the local copies and updating the hash, the 376 suite checks, 61 APP checks, and local package verification passed again. No physical Nano testing or update was performed in this activity.
- A further PC comparison of five builds extended checks on channel ownership, PBDMA association, submission, and release. The previous build attempted a write in 255 simulated alterations before submissions; the updated build blocks all of them without retries and preserves the 16 normal submissions. During release, 15 alterations now stop writes or prevent final confirmation; five DMA mapping losses could previously produce a false confirmation.
- All four waits were tested at and beyond the local 4 ms limit; the reader preserves 12 distinct outcomes without confirming peak performance when release is uncertain. The five-build comparison, 376 image checks, and 61 APP checks passed on the PC. Nano registers and timings remain simulated; no image was sent to the device during this activity.
- A new PC comparison of six builds verified the `GET REGRESSED` stop in all 16 simulated positions when the BAR1 index moves backward during the wait; normal delays remain permitted. The rule applies to this test's maximum of 16 submissions on a 512-entry queue: a full wrap would require separate handling.
- The RAM-only `gpuPeakHistory` records FP32 windows for accepted jobs 4, 8, 12, and 16. The reader compares repeatability using warp and scalar models: these are inferences, not per-core measurements. On the PC, 7 valid summaries, 16 discarded probes, and 56 alterations were checked. The new build passed 377 image checks and 61 APP checks; the complete series and four windows still require measurement on the Nano.
- On the PC GPU, 16 launches in one stream and execution synchronized after each job produced identical numerical results. Nano registers and timings were simulated; no device update or test was performed.
- Under the timing model, 349,525 synthetic cycles give a lower bound of one full cycle; from 349,526 cycles onward duration alone is inconclusive. This inference does not measure peak performance on the physical Maxwell GPU.
- Further PC verification passed 16 NVIDIA counter-comparison checks, 8 monitor regression checks, and 9 RAM checks; the package was checked read-only, without changing the ARM64 image. The review examined 42 nvgpu/open-gpu-doc references and the global Windows CUPTI catalog without profiling a device; PTX probes for PM registers were assembled and disassembled only.
- No verified public event was identified that directly counts all 128 FP32 cores operating simultaneously on GM20B. In the model, equal duration and per-partition totals can correspond to either zero or 131,072 full cycles: `FULL` remains a model-dependent lower bound.
- The 4 MiB dynamic pool is included in the 6,132 KiB RAM image; the 4,092 MiB outside the pool also include occupied or reserved areas. There are 8 KiB of aligned growth before the A/B validation limit. With 16 jobs and 1080p HDMI simulated, 2,288 or 1,456 KiB remain free depending on the FECS context; fragmentation can prevent contiguous allocations.
- An initial device-tree test was corrected by running the parser before MMU activation; three synthetic DTBs with and without reservations produce the same boot structure. The 0.7.726 parser could not safely select additional RAM. At that stage, a separate 64 MiB CPU area was proposed subject to an inventory of actual reservations; 0.7.727 prepares optional activation.
- Version 0.7.726 still needs installation and testing on the Nano: the dashboard did not respond to the read request and no card write was performed. The last successful hardware test remains the single job in 0.7.725; simultaneous occupancy of all 128 cores has not been confirmed.

## 0.7.725 · First verified Maxwell computation

- After submission, the driver reads GP_GET through BAR1, retaining RAM USERD as diagnostics. Generation and ownership checks, timeouts, event stops, and the single-attempt limit remain active. `GPU VERIFY` and status fields show the result; the Nano compares every byte against the CPU reference and checks 128 markers.
- On the PC, 357 checks passed, including 59 GPU-path checks, plus 56 APP checks and 42 extended comparison checks against 33 verified NVIDIA files. Three known interrupt-classification differences remain. A real CUDA test using an SM86 executable produced all 16,384 pixels matching the CPU reference on the PC GPU. ARM64 simulation distinguished correct results, edge errors, missing signatures, and late signals.
- On the Nano A02, the first update session timed out with 0.7.724 still active; the second TLS transfer succeeded and 0.7.725 booted from B. After an initial request timed out, the dashboard responded normally.
- On December 15, 2026, one Maxwell SM53 job was verified on the Nano: authentication succeeded, the generation was correct, and all 128 markers and 16,384 pixels matched the CPU reference. The FNV-1a hash `A5C506C9` matched the PC CPU and GPU references. The two readings describe the same attempt; no events were observed in the sampled stages and the channel was released.
- Reuse and consecutive jobs remain to be tested. The test does not measure simultaneous occupancy of individual CUDA cores; DMA pages remain reserved until power-off.

## 0.7.724 · Copy engine and channel suspension

- The driver reads the GM20B TOP table and, before channel setup, enables CE2 if held in reset on the runlist shared with GR. Six RAM diagnostic fields were added for read-only LAN access; GPU startup remains local and the SD report disabled. Events are not forcibly cleared: the PBDMA stop and 4 ms limit remain.
- On the PC, 354 suite checks passed, including 56 GPU-path and 16 TCP/HTTP checks. Separately, 51 APP checks, 16 interrupt combinations, and 41 final comparison checks against 33 verified NVIDIA files passed; the 41 include the initial 39. Three known classification differences remain. Both the earlier stall and the new post-submission stop were reproduced in simulation.
- On December 15, 2026, the TLS update from B to A and boot on the Nano A02 succeeded. After two initial requests timed out, the dashboard responded normally. Two readings of the same attempt confirmed authentication, the shared GR/CE2 runlist, and CE2 leaving reset. Bit 24 was absent in the observed stages; suspension and channel release succeeded. This strongly supports the engine-in-reset hypothesis, but the specific bit name is absent from the GM20B header.
- The command was submitted: the GET index advanced through BAR1 and in the engine, but not in the RAM copy. The final sample showed the completion signal; the disagreement caused a timeout before verification of the 128 blocks and 16,384 pixels. No job was verified in this test, and USERD visibility remained to be established.

## 0.7.723 · GPU diagnostics over LAN

- Diagnostics retain in RAM the first check that blocks submission and complete register samples from subsequent stages reached. The local dashboard exposes the data read-only; HTTP reads do not access hardware or send GPU commands. Protections and DMA constraints remain unchanged.
- On December 15, 2026, the fifth slot transition over TLS succeeded, from 0.7.722 in A to 0.7.723 in B, confirmed by the console and LAN after two initial requests timed out.
- In one GPU attempt, read twice from the PC, authentication succeeded but PBDMA blocked submission before GP_PUT. Only bit 24 of the first PBDMA interrupt register was active in the three captured samples. Channel 1 was disabled; after 4 ms, group 1 context saving and suspension were still pending. The idle-channel check was not reached. No job was submitted and no computation was confirmed.
- The origin of bit 24 on GM20B remains unknown; suspension, submission, completion, and release still require verification. The bit does not establish an engine reset.
- On the PC, 351 suite checks passed, including 53 channel and 16 TCP/HTTP checks, plus 46 separate APP checks. The reader recognizes the 16 variants of the previous B24 diagnosis. Comparison against 28 fixed-revision NVIDIA files rose from 36 checks before installation to 37 after the hardware test, including reproduction of the observed states in a model distinguishing channel disable from the suspension request. The installed kernel remained unchanged.

## 0.7.722 · GPU queue scheduling and control

- Implemented six Maxwell queue changes: a single-channel TSG; verification that the runlist is active before binding and enabling the instance; comparison of GP_GET through BAR1 and RAM; read-only PBDMA0 inspection with cautious stops and no retry; final FIFO, GR, and PBDMA sampling at timeout; and confirmed TSG suspension before runlist removal and channel unbinding. A possible change in the RAM reading during sampling was also addressed.
- Diagnostics are available from the console and read-only local dashboard. DMA pages remain reserved until physical power-off. Medium-priority investigations into firmware, PIO, and semaphore events remain open.
- On the PC, 348 checks passed, including 50 simulated GPU-path checks. Separately, 27 extended comparison checks against 25 NVIDIA files at fixed revisions, 41 APP checks, and a simulated-platform test passed. The 27 include the ordinary comparison.
- On December 15, 2026, the TLS LAN update from 0.7.721 in B to 0.7.722 in A succeeded; B is the next target. The dashboard responded on the second attempt.
- In the single GPU test, observed twice, ACR succeeded and PBDMA reported a context for the selected TSG on channel 1. The driver stopped at `PUT GUARD` before submission; suspension was not confirmed within 4 ms. No Maxwell computation was confirmed. Submission, completion, and channel release require further testing on the Nano.
- The accumulated diagnosis identifies bit 24 as the lowest set bit in the first PBDMA register, but leaves 16 possible combinations for other events. It does not establish an engine reset; a separate measurement at the stopping point is needed to isolate the cause.
- After the hardware test, without changing the kernel or image, tests, comparison, and documentation were extended: the PC passed 349 checks, including 51 channel checks, and separately 35 comparison checks across 28 sources and headers with verified hashes. Simulation covered all 128 positions across four registers. The earlier APP check remains at 41 tests. Three differences involving PIO, semaphore, and firmware method remain under investigation; no bit was ignored in the driver.

## 0.7.721 · GPU diagnostics

- Improved diagnostics for GPU submission, result, and channel release. On a PC, 339 checks passed, including 41 with simulated registers, plus 9 NVIDIA comparisons and 36 separate APP checks.
- The third LAN update succeeded on the Nano A02, from 0.7.720 in A to 0.7.721 in B. After reboot, the layout was valid, A was the target, and the dashboard confirmed the version.
- The GPU passed ACR authentication, received the expected FECS response, and selected channel 1. The submission index was written and read back in RAM; at timeout, neither the read index nor the completion signal had advanced. Subsequent release did not confirm an idle channel: the instance and DMA pages remain reserved until power-off. No Maxwell computation was verified.
- After the hardware test, the PC suite passed 340 checks, including 42 simulated GPU startup checks. The extended comparison, based on 25 files pinned to fixed revisions and hashes, passed 22 groups of checks, including 11 ordinary groups, and documented 8 differences. The installed image remained unchanged.
- Differences include the scheduling group, enable order, and reading the index through BAR1 or RAM. These remain hypotheses to test on the Nano using separate BAR1, RAM, and internal PBDMA readings; the final diagnosis may precede a late event. Simulation does not demonstrate execution on the GPU.

## 0.7.720 · GPU and return to copy A

- The LAN update from 0.7.719 in copy B to 0.7.720 in copy A succeeded on the Nano. Recovery after power loss was not verified.
- The first GPU ACR authentication was confirmed on the Nano; a channel-release error obscured the initial cause and verified jobs remained at zero. On a PC, 337 checks passed, plus 9 NVIDIA comparisons and 31 separate APP checks.

## 0.7.719 · First update to copy B

- The Nano received 0.7.719 over the LAN from 0.7.718, wrote copy B, and booted from B. GPU diagnostics detected a transient during channel checks; no computation was launched.
- On a PC, 335 checks passed, plus 8 NVIDIA comparisons and 24 separate APP checks.

## 0.7.718 · LAN update

Prepared on a PC, installed on the microSD using a card reader, and booted on the Nano A02 from copy A.

### Changes

- Prepared a local-network update path to the inactive kernel copy, using a one-time code. Installation and reboot require commands from the local keyboard.
- Included the Maxwell GPU changes from 0.7.716 and 0.7.717.

### Verification and limitations

- The general suite reported 333 passing checks, including 23 update checks. Another 17 APP checks covered transitions and integrity in memory.
- On December 15, 2026, the PC updated the physical microSD directly from 0.7.715 to 0.7.718, changing 279 blocks of 4 KiB in APP only. Reading back 63 MiB confirmed the expected SHA-256; GPT and NVIDIA partitions remained unchanged. This verification covers writing the card.
- Earlier tests used OpenSSL on a PC, ARM64 emulation, and simulated sectors; reboot was checked by intercepting the PSCI request.
- On the physical Nano on December 15, 2026, `UPDATE CHECK` identified A as active and B as the target with a valid layout. The Nano received the same version from the PC over TLS 1.3 and confirmed RAM verification without writing to the microSD. The local `REBOOT` command restarted from copy A and the layout check passed again.
- The later write and first boot from B were verified with 0.7.719; return to A was verified with 0.7.720.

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
