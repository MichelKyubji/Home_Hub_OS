# Changelog

English | [Italiano](CHANGELOG.it.md)

This changelog records notable Home Hub OS versions. It is not a complete history of every development change. Version numbers identify the system, not edits to this documentation.

## In development

No changes have been announced here yet.

## 0.7.744 · Dashboard continuity during startup

- Startup fixes refresh network timestamps, cancel LAB resume when prerequisites fail, and yield during USB, PCIe, Ethernet and disk startup waits. Keyboard input is serviced during enumeration and xHCI events are consumed in order. Long operations yield while protecting resources and stopping on uncertain outcomes. Eight times are retained in RAM through `RAM INFO` and, when space permits, `STATUS`.
- The PC passed 751 suite checks, 92 driver checks, 12 startup profiles with digits 0 through 4 in order, and three full-loop tests. LAB response limits, DMA isolation, reproducible images and NVIDIA references were verified. Preliminary checks led to separate DMA areas and a corrected disk-absent expectation.
- On the Nano, 0.7.744 was installed and read back in A, retaining 0.7.743 in B. Two warm boots confirmed automatic LAB USB reconnections and verified handoff clearing. Maximum dashboard and thermal service intervals were 1,000 ms on both boots, with HID at 107 and 108 ms. Local verification finished at 4,655 and 4,706 ms from kernel origin. The additional 64 MiB were online without errors and the GPU remained in reset. These are software intervals.
- Cold boot, boot without a disk, optical HDMI timing and key-to-pixel latency remain to be verified on the Nano. Faults were tested on the PC.

## 0.7.743 · Clock diagnostics and controlled reboot

- A read-only LAB check on the Nano in B measured 901 ms for the SuperSpeed hub phase. Individual frame timings were unavailable. The investigation involved no reboot or firmware change.
- On the PC, nine ARM64 scenarios reproduced the 0 → 1 → 2 → 4 digit sequence at both resolutions. The model totals 3.353 s of explicit waits from the first second, including 750 ms for the second USB 2.0 scan and 1 s for the drive. Waits delay keyboard and thermal checks, and the loop reuses its entry timestamp. With slow reads the model reproduces an early TX timeout. During prolonged WARM, the pending LAB handoff remains in RAM until return and is cleared without opening a session.
- The 92 previously documented driver checks and release-file verification passed. Static comparison with NVIDIA R32.7.1 covers 31 files and 68 ranges, including 18 files beyond the shutdown analysis. Deadline-based waits, refreshed timestamps, immediate cancellation of interrupted handoffs, and per-phase Nano measurements still need implementation and testing.

- `USB RTC` and LAB's `rtcBus` field expose RAM diagnostics. The bus configuration is compared with that observed during PCIe startup and idle state is checked before accessing the clock. No clock adjustment or Internet service is enabled.
- A comparison with NVIDIA Linux and U-Boot for Tegra210 led to integrated xHCI halt and reset verification before reboot. The kernel requires `HCHalted` without errors before `HCRST`, then verifies reset completion, cleared `CNR`, a halted controller, and zero `MaxSlotsEn`. If confirmation is missing it blocks reboot, reports `POWER OFF NANO`, and retains DMA buffers. After TLS closure it neither retries the write nor cancels the verified slot selection; a second enumeration attempt after STALL also requires confirmed halt.
- An earlier PC analysis of 50 ARM64 scenarios recorded 25 confirmed properties, 20 cases attributable to three gaps, and five differences for assessment. The comparison checked two NVIDIA archives, 46 files, and 19 source sequences. The same review reran 105 existing checks, some already included in the earlier suite; they must not be added to the new results.
- The gaps were fixed on the PC: I²C5 retains the first error after GO; the Realtek driver checks queues, halt, reset, and PCIe DMA revocation; xHCI distinguishes USB 2.0 and SuperSpeed ports and rechecks the disk's hub port before writes and after readback. Reboot waits for the cores whose startup was accepted and is blocked if a confirmation is missing, without repeating a completed USB write.
- microSD operations require a DAT0 check and also use CMD13 only when the card's relative address can be verified. An uncertain completion blocks further operations. Readback does not establish persistence after power loss.
- An initial build reached the unchanged 6 MiB boot limit; descriptor alignment and code optimization brought the image below it with 4 KiB of headroom. The timing and USB port models were also corrected.
- The final PC suite passed 751 checks, including 44 xHCI shutdown checks. Another 92 targeted scenarios passed with identical results on two independent builds; they include the initial 50 and must not be counted twice. The kernel, ELF, and APP and MBR images were byte-identical across the two builds.
- Simulation completed an update from 0.7.742 in A to 0.7.743 in B while preserving A, followed by two LAB USB resumes in B with different keys and restoration of the virtual file.
- On the Nano, 0.7.742 in A received 0.7.743, wrote and read back B, and accepted reboot. Version 0.7.743 was confirmed in B with the SuperSpeed drive, the GPU in reset, and additional memory online without errors. The `rtcBus` field showed `PACKET`, and the clock check allowed LAB USB to open.
- Two consecutive reboots requested through LAB USB each produced an authenticated reconnection, `CLEAR OK`, and `BOOT B TARGET A SD LAYOUT OK`. The server created a new successor code for each reboot; the codes were neither recorded nor compared. LAB was still responding over two minutes after the second reboot.
- The first LAB attempt remained waiting for the network, and a later attempt with the previous code led to a rejected negotiation; a new code allowed installation and testing. The cause of the earlier `RTC BUS` on 0.7.742 remains uncertain: register details were not captured, and the I²C5 fix after GO operates later. The Nano test covers the normal path; driver fault cases remain verified on the PC. The report does not document a separate test of the local `USB RTC` command.

## 0.7.742 · Clock and exFAT verification

- The kernel uses the MAX77620 clock on the A02, comparing it with the CPU timer and authenticating the source without setting the date, changing alarms or power settings, or synchronizing over the Internet. It verifies checksums of both exFAT boot regions and extended signatures. On the PC, 646 checks passed, including 31 calendar and 26 exFAT checks; two automatic resumes were simulated with different keys.
- On the Nano, the version was written and read back in A, retaining 0.7.741 in B, and confirmed through ordinary LAB after the installation reboot. The SuperSpeed drive passed exFAT checks; the process stopped at I²C5 access before reading the calendar. Two requests read the same diagnosis, with no USB test reboot. Five simulated conditions reproduce the result on the PC; the physical cause remains unknown.

## 0.7.740–0.7.741 · Write handling and resume diagnostics

- Version 0.7.740 checks the drive identity and cache state before and after saving and clearing, with a full-sector readback. On the Nano, reboot and clearing were verified, but reconnection within 90 seconds was not. A software reboot test does not measure persistence after power loss. On the PC, 567 checks passed.
- Version 0.7.741 added resume diagnostics; on the Nano it confirmed software reboot and clearing and found that the Tegra clock had moved backward relative to the saved sample. The attempt stopped before networking and the second test was suspended. Synthetic-volume tests also found that the parser accepted some damaged exFAT boot regions. On the PC, 589 checks passed.

## 0.7.737–0.7.739 · SuperSpeed connection

- On the Nano, 0.7.737 re-enabled the SuperSpeed root port without detecting the downstream disk. Version 0.7.738 added four-port readings and a stabilization wait: the SuperSpeed drive and paired exFAT file were recognized, but the first LAB USB reboot was blocked by write verification. No resume completed; the exact error stage remains uncertain.
- Version 0.7.739 separated writing, synchronization, and readback, passing 535 PC checks. On the Nano, a preliminary USB test observed synchronization rejected with write cache declared disabled; no write or test reboot occurred in that session.

## 0.7.736 · LAB drive over USB 3.0

- Added the A02 hub's USB 3.0 branch after PCIe startup. Support is limited to one SCSI Bulk-Only device with 512-byte logical sectors and the LAB exFAT profile; it does not include general mounting, hotplug, or UAS. New `USB SS` and `USB DISK` commands and diagnostics are available through `USB INFO` and LAB.
- On the PC, 468 checks passed, including 72 targeted USB checks, 18 of them for LAB USB. Simulations covered the USB 2.0 keyboard, two reboots with key renewal, and write, synchronization, and readback failures. The virtual update from 0.7.735 in B to A and comparison of builds succeeded. An isolated verification initially rejected the package because its script retained an earlier hash; repeating it with the final script succeeded with all 468 results matching.
- After an initial LAB timeout, a new ordinary session verified the package in RAM, wrote and read back 0.7.736 in A while preserving B, and accepted reboot. On the Nano the USB 2.0 keyboard works, but the disk is not detected: the SuperSpeed root port remained `SS.Disabled`, before hub enumeration, capacity reading, and exFAT access. The installation reboot is not a USB resume test.
- On the PC, the ARM64 model reproduced the stop; an isolated candidate requested an RxDetect transition, checked link stability, and separated disk errors from keyboard handling. It passed 475 checks, including 79 USB checks. The subsequent Nano test is described under 0.7.737.

## 0.7.734–0.7.735 · LAB USB resume

- LAB USB requires initial local consent; after each reboot requested through the session, the PC generates a one-time authorization. The dedicated exFAT drive contains one preallocated 512-byte resume file; no resume secret is written to the microSD. Reconnection to the same PC requires fresh TLS within 90 seconds and verified ticket consumption. The drive can be copied. Each session restarts with up to 100 minutes and 64 requests; ordinary LAB ends at reboot.
- On the PC, the suites passed 458 and 463 checks respectively; two physical drives were prepared and read back without formatting. Ordinary LAB updated and booted both versions on the Nano. USB tests stopped before filesystem access: the keyboard was present, but no disk was detected on the USB 2.0 branch. Version 0.7.735 uses the second drive and rescans initially empty ports.

## 0.7.733 · LAB session duration

- Prepared on the PC with 450 passing checks; the session limit increases to 100 minutes, while the initial code remains valid for 5 minutes.

## 0.7.732 · GPU reservation and LAB session

- The kernel preserves the controller's full locked reservation and permits the specific A02 GM20B case of 256 KiB reserved and 128 KiB for firmware at the same base. It rereads the boundaries and isolates the pool if they change.
- The initial `LAB01` is an optional TLS 1.3 session opened by the Nano to a PC on the same LAN and authorized from the keyboard with a one-time code. It permits up to 10 minutes and 64 requests, can be stopped with Esc or `LAB OFF`, and accepts a fixed list of tests and diagnostics. The web dashboard remains read-only and is disabled during LAB; in LAB01 updates and reboot required the local keyboard. Credentials remain local.
- On the PC, 438 checks passed, including 8 LAB checks. In ARM64 emulation, two combined tests completed 32 synthetic GPU jobs with one authentication; duplicate and interruption protections were also verified. A separate model test ran 32 single sessions and rejected a corrupted result on the 33rd. An A → B slot change with local confirmation was simulated. There are 4 KiB of aligned margin before the boot limit.
- Initially the Nano transfer was not confirmed. Subsequently, on the Nano in B, LAB02 verified the same version in RAM without writing and completed an ordinary reboot. LAB02 also supports Nano-initiated TLS transfer, a separate `UPDATE APPLY`, and `REBOOT`; later versions were installed using ordinary LAB. No new direct test of simultaneous use of all 128 cores is documented here.

## 0.7.731 · Automatic RAM and GPU reuse

- The version enables the volatile 64 MiB CPU pool at boot after GPU reservation checks. After clean closure, `GPU REARM` allows new sessions while retaining the authenticated context and reserved DMA pages. On the PC, 429 checks passed.
- On the Nano, the 64 MiB pool activated with the GPU off. At the GPU check, a WPR boundary different from the physical 256 KiB reservation caused the kernel to isolate the pool and stop before ACR; no new computation was run.

## 0.7.730 · Combined RAM and GPU test

- The local `RAM TEST`, `RAM GPU`, and `RAM STATUS` commands prepare and monitor six passes over all 16,384 pages of the additional 64 MiB, writing and reading 384 MiB each. RAM is reserved exclusively for the test, zeroed at the end, and isolated on memory error; GPU DMA areas remain separate.
- The combined test includes 16 Maxwell jobs: twelve over 16,384 pixels and four FP32 jobs. `COMBINED PASS` requires RAM coverage, verified results, clean release, and at least one 256-byte block checked with the GR engine busy before and after the read while completion remains pending. This is sampled overlap, not a direct measurement of all 128 cores. Details are readable for 60 seconds with `WEB RAM`; the microSD report is disabled.
- On the PC, 421 suite checks passed, including 15 integrated-test checks. With ARM64 emulation and a simulated GPU, complete passes, fault isolation, and 16 results succeeded, with 14 jobs sampled. Additional tests ruled out false positives when GR was busy on only one side of the read or release had a DMA error; the independent monitor recognized the expected signature and rejected an altered one.
- Another 23 NVIDIA reservation checks, 72 maps, and a simulated update from 0.7.729 in A passed, with B verified and A unchanged. A version limit in the script that prevented boot-report checks was corrected.
- In the subsequent physical test, the TLS update from 0.7.729 in A and boot of 0.7.730 in B succeeded. One `RAM GPU` session returned `COMBINED PASS` in 11.390 seconds: six passes over 64 MiB, 384 MiB written and 384 MiB read without errors, and 16 consecutive Maxwell jobs verified in the same session.
- The test recorded 1,144 valid 256-byte comparisons with sampled overlap with the GR engine, at least one per job. The channel was released; two subsequent readings confirmed the CPU pool entirely free and reservations unchanged. DMA pages remain reserved until physical power-off. A second session was not run during the same boot.
- On the PC, signatures from the physical test matched the reconstructed references. The four FP32 tests are compatible with simultaneous use of 128 units under the warp model; the scalar-results bound remains inconclusive. There is no direct per-core measurement, and GR samples do not measure total overlap duration.

## 0.7.729 · CPU pool activation on the Nano

- After LAN updates, 0.7.729 booted in slot A, retaining 0.7.728 in B. It recognizes an empty initrd when both boundaries match, are valid, and fall within a declared bank; malformed-interval and overlap checks remain active.
- On the Nano, the preliminary GPU check moved the map from `WAIT WPR` to `READY`; the local `RAM ON` command activated the 64 MiB CPU pool, left free after a two-page test. The MMU uses 4 KiB of the original pool. Two readings after `GPU OFF` confirmed an unchanged map, GPU in reset, zero errors, and no GPU jobs. The extension remains optional at each boot.
- The boot declares 4,064 MiB of 4,096 MiB. WPR1 and BPMP fall within the first of two undeclared gaps and must not be subtracted twice. Another 2,208 MiB remain candidates outside the allocators. The physical test sampled 64 points: it did not verify every cell or every firmware reservation; a subsequent GPU test is described under 0.7.730.
- On the PC, 401 suite checks, five targeted initrd tests, and 23 supplementary NVIDIA checks passed, along with a simulated B → A transfer and independent comparison of the maps received from the Nano.

## 0.7.728 · RAM interval diagnostics

- After 0.7.727 blocked the extension, 0.7.728 added `RAM WHY` and limited interval diagnostics in the local `WEB RAM` window. On the Nano it identified an empty initrd with matching boundaries, addressed in 0.7.729.

## 0.7.727 · RAM map and optional CPU pool

- The parser reads all active memory banks and combines Device Tree, boot, and GPU reservations without double-counting, distinguishing fixed, held, candidate, and undeclared pages.
- The optional 64 MiB CPU pool is separate from the existing 4 MiB driver pool and is disabled at boot. Activation requires a valid map, a WPR check through GPU ACR, MMU checks, and the local `RAM ON` command. With the dashboard enabled, `WEB RAM` makes the inventory readable on the LAN for 60 seconds without exposing memory contents. The dashboard is updated in Italian and English.
- On the PC, 391 checks passed, including 14 memory checks. ARM64 emulation allocated and freed 16,384 pages together, tested MMU and readback errors, and simulated 16 GPU jobs. Verification also covered 72 maps against an independent bitmap, the static A02 reference, both slots, and an in-memory TLS transfer from 0.7.726.
- Development corrected a potential double-count of the video window and the simulator's limit for large Device Trees; no outstanding errors were reported in the final checks.
- A later PC comparison against 30 NVIDIA T210 R32.7.1 files verified in the original archives identified risks in the first build involving overlaps with video LUTs and boot data, and between WPR1 and other reservations. The parser was corrected for surfaces, LUTs, diagnostic data, nvdumper, and the LP0 vector. The corrected build blocks conflicts, rereads WPR1 before `RAM ON`, and withdraws the mapping if a later check detects changes or loss of validity.
- The 64 MiB remain optional, CPU-only, and separate from Linux CMA. The static reference's VPR placement window is conservatively excluded; GM20B WPR1 is distinct from VPR and other engines' areas. On the PC, 23 separate dedicated checks passed, including 6 source checks and 17 emulated groups. The additional GPU-to-memory-controller comparison uses synthetic values, with no new Nano readings.
- In the first Nano test, 0.7.727 blocked the extension because of an interval error. The diagnosis and later activation are described under 0.7.728 and 0.7.729.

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
- During this activity, 0.7.726 was not installed on the Nano: the dashboard did not respond to the read request and no card write was performed. At that time the verified GPU computation was the single job in 0.7.725; the subsequent 16-job test is described under 0.7.730.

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
