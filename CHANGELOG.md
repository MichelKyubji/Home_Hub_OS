# Changelog

English | [Italiano](CHANGELOG.it.md)

This changelog records notable Home Hub OS versions. It is not a complete history of every development change. Version numbers identify the system, not edits to this documentation.

## In development

No changes have been announced here yet.

## 0.7.793 · INA packet-mode comparison

- Cold A02 compares BUSY with packet mode off before changing bit 10 when free, following NVIDIA i2c-tegra-vi.c. LAB exposes inaCmp. Protections, PARKED and voltage unchanged, CBC disabled.
- PC: 31/31 targeted commands and two identical builds passed; pre-TX injection test indexing corrected.
- Nano: A update/readback and LAB resume succeeded, 0.7.792 retained in B. Seven free samples with the bit off, then seven BUSY samples in about 1.663 ms with it on. Timing and divider already matched. Stopped before INT_MASK and tegra_vi_init, no sensor transfer or validated channels. PC replay reproduced the stop. Internal state versus electrical activity remains unresolved. See GPU-INA3221-793.md.

## 0.7.792 · Bounded INA BUSY observation

- Cold qualified SFIO observes isolated BUSY for up to 2 ms before INT_MASK, requiring two spaced zeros and all checks. LAB exposes inaBusy, inaTicks and inaEnd. BSP programs INT_MASK after CNFG; FIFO and CONFIG_LOAD waits follow. PARKED and voltage unchanged, CBC disabled.
- PC: 29 targeted commands, identical builds, 19 window scenarios, two EL2 faults and virtual update/resume passed. FullRam excluded.
- Nano: 0.7.792 verified and booted in B, 0.7.791 retained in A, LAB resumed. BUSY persisted across seven samples in about 1.639 ms; no mask write, sensor packets or validated channels. RAM confirmation only, no retry. GPU reset. Cause and duration beyond the window remain unknown. See GPU-INA3221-792.md.

## 0.7.791 · I2C interrupt-mask diagnostics

- NVIDIA BSP comparison confirms order, zero write and readback of I2C_INT_MASK. LAB USB inaMask and inaObs distinguish 18 causes before, during and after the write. First-error blocking retained; PARKED and voltage unchanged, CBC disabled.
- PC: 26/26 targeted commands, two identical builds, 22 simulated stops, four complete mask-test scans and virtual B-to-A update/resume passed. FullRam excluded.
- Nano: 0.7.791 verified in A, 0.7.790 retained in B, automatic resume succeeded. One attempt stopped before I2C_INT_MASK write after I2C_CNFG at I2C_STATUS precheck (bit 8 compatible with BUSY). No sensor packets or validated channels. First error confirmed in RAM, no retry, GPU reset. State duration and channels remain unverified. See GPU-INA3221-791.md.

## 0.7.790 · APB_MISC and INA diagnostics

- Cold qualified A02 uses native HIDREV in APB_MISC independently of EFUSE. INA retains initial visibility, checks clock and identity at each APB step, and makes no FUSE writes. LAB inaVis is available only after verified restoration.
- PC: 23 targeted tests and two identical builds passed; FullRam not rerun. Eight subsequent replays reproduced the stop.
- Nano: B update, verification and LAB resume succeeded, 0.7.789 retained in A. HIDREV passed, then INA BUS HOLD at step 30 I2C_INT_MASK before packets. VI and I2CSLOW restoration incomplete; INA blocked until reboot. No channels validated, visibility indeterminate. GPU reset, CBC disabled, voltage and PARKED unchanged. See GPU-INA3221-790.md.

## 0.7.789 · APB diagnostics

- Step 17 distinguishes FUSE clock, visibility and HIDREV, including unexpected values, exceptions and all-ones reads. MMIO order and protections retained.
- PC: 23 targeted tests and reproducible builds passed; 14 MMIO sequences unchanged from 0.7.788. FullRam not rerun.
- Nano: LAB USB update and resume in A verified, 0.7.788 retained in B. INA stopped at the second APB check on disabled FUSE visibility after the clock check passed. HIDREV was not queried; no sensor packets. Channel reads and HIDREV dependence on visibility remain unverified. GPU reset, CBC disabled, PARKED and voltage unchanged. See GPU-INA3221-789.md.

## 0.7.788 · Peripheral input qualification

- Cold A02 INA accepts GPIO_IN 00 in peripheral mode only with coherent samples and repeated controller checks. LAB USB adds inaSf. No forced lines or changes to PARKED, voltage or protections; CBC disabled.
- PC: 21 targeted commands and two identical builds passed. Virtual A-to-B transfer, nine common traces and aligned LAB writes matched 0.7.787. FullRam not rerun with unchanged memory layout.
- Nano: B installation and automatic resume verified, 0.7.787 retained in A. INA stopped at APB verification step 17 after the first sample, before the second. No clock/reset changes or sensor access; zero channels, GPU reset. Six simulated faults across three checks reproduced rejection; positive control passed. FUSE clock, visibility, HIDREV and physical channel reads remain unverified. See GPU-INA3221-788.md.

## 0.7.787 · INA input diagnostics

- The driver retains the first abnormal PS2/SCL or PS3/SDA read, distinguishing location, valid bits, failed access and all-ones register. LAB STATUS optionally exposes inaLine from RAM. Step 15 wording corrected. PARKED, voltage and protections unchanged, CBC disabled.
- PC: two identical builds, 143 FullRam, 49 additional, 46 extended and nine supplementary checks passed. A memory-limited historical PV4 comparison passed separately. Ten rejection cases and ten MMIO sequences verified.
- Nano: update verified in A with 0.7.786 retained in B, LAB USB resume succeeded. One INA scan stopped at the first input check before clocks or sensor access. No channels acquired, GPU reset. GPIO register reliability in peripheral mode and physical switching, restoration and reads remain unverified. See GPU-INA3221-787.md.

## 0.7.786 · I2CSLOW source and line checks

- Cold INA temporarily selects CLK_32K from CLK_M only with both clocks off and resets asserted. Double checks include 64 µs waits in both directions; source restored last, first anomaly retained in inaMux. Home Hub limits this policy to A02; the explicit NVIDIA table covers B01. PARKED, voltage and protections unchanged, CBC disabled.
- PC: two identical builds, 141 FullRam commands, 49 additional, 46 extended and nine supplementary checks passed with historical overlaps. Six passes and zeroing on both simulated memory profiles; 18 corrupt-response cases and line rejection replay passed.
- Nano: B update and LAB USB resume verified, 0.7.785 retained in A. INA stopped at PS2/SCL and PS3/SDA prechecks before clock writes or sensor access. No channels acquired, GPU reset. Eight indistinguishable cases reproduced on PC; first invalid input location and value remain unknown. Physical selection, restoration and reads unverified. See GPU-INA3221-786.md.

## 0.7.785 · I2CSLOW reset handling

- INA temporarily releases and restores I2CSLOW reset around VI I²C reset on the cold path, following NVIDIA BSP order with waits and readbacks. Uncertainty blocks progress; LAB USB retains inaSlow history. PARKED, voltage and protections unchanged, CBC disabled.
- PC: two identical builds, 140 FullRam commands, 49 additional regressions, 46 extended and nine supplementary checks passed. Two simulated scans, 19 fault cases and virtual transition passed. Link overflow was resolved by limiting inlining in INA; an obsolete reset-veto test was corrected.
- Nano: LAB USB update and resume in A verified, 0.7.784 retained in B. Initial reset check passed; the sole scan stopped at step 15 on inherited CLK_M instead of CLK_32K, before INA writes. No channels acquired, GPU reset. PC replay confirmed rejection; expected source and restoration passed only in simulation. Shared source management and physical readings remain unverified. See GPU-INA3221-785.md.

## 0.7.784 · Temporary VI clock source selection

- VI I²C 208 temporarily selects PLLP / 5 from inherited clk_m / 1 only with reset asserted and both clocks off. Divider first, then source; restoration reverses the order after reset and clock release. Double readbacks and waits guard the sequence. LAB adds inaSrc and steps 33–37. PARKED, voltage and protections unchanged, CBC disabled.
- PC: two identical builds, 139 FullRam commands, 49 additional regressions, 46 extended and nine supplementary checks passed with historical overlaps. Six passes and 16 simulated GPU jobs per 2,272 and 3,644 MiB profile. Two simulated LAB scans restored state; 46 pre-write rejections, 21 faults and virtual A-to-B update passed. Link overflow of 26 bytes, VI register model and C constant parser were corrected.
- Nano A02: LAB USB update and readback in B succeeded, 0.7.783 retained in A. Reboot and automatic resume confirmed. INA passed steps 10–13 and stopped at step 14 on I2CSLOW reset, before switching or reading channels. Two RAM queries confirmed the diagnosis.
- PC replay on the same image confirmed rejection without controller writes. With the initial bit cleared, three channels and restoration passed in simulation. Shared reset behavior, later checks and physical acquisition remain unverified. GPU reset, CBC disabled, PARKED, voltage and protections unchanged. See GPU-INA3221-784.md.

## 0.7.783 · Temporary VI I²C reset handling

- INA temporarily releases, initializes and restores VI I²C controller 208 following NVIDIA BSP order, only with inherited reset and both clocks initially off. LAB reports inaRst and steps 27–32. No forced reset on an uncertain bus. Web template compacted within 6 MiB with identical HTML.
- PC: two identical builds, 138 FullRam commands and 49 additional regressions passed, plus extended checks. Six passes and 16 simulated GPU jobs per 2,272 and 3,644 MiB profile. Two simulated LAB scans restored the controller; fault tests passed.
- Nano: LAB USB installation and readback in A and automatic resume succeeded, 0.7.782 retained in B. INA passed step 9 and stopped at step 10: inherited clk_m / 1 instead of PLLP / 5. No channels read or clock/reset switching. PC replay confirmed the stop; the expected profile passed only in simulation. Source selection and physical acquisition remain unverified. GPU reset, PARKED, voltage and protections unchanged, CBC disabled.

## 0.7.782 · Temporary VI I²C clock

- INA acquires missing VI I²C and I2CSLOW clocks in BSP order only when reset is already released. It checks bus state, releases clocks in reverse order and preserves the first cause in LAB USB. The compact web template retains original HTML and DMA layout.
- PC: two identical builds, 137 FullRam commands and 49 additional regressions passed, with extended checks. Six passes and reuse verified on 2,272 and 3,644 MiB simulated profiles. Initial test references, client simulation and fault injection were corrected.
- Nano: LAB USB update verified in B, 0.7.781 retained in A, automatic resume succeeded. Scan stopped at step 9 with VI I²C in reset, before clock switching or INA access. Two RAM queries and PC replay confirmed the block. The simulated released-reset path acquired three channels and restored clocks. Controller initialization and restoration and physical acquisition remain unverified. GPU reset, PARKED, voltage and protections unchanged, CBC disabled.

## 0.7.781 · Temporary I2CSLOW access for INA3221

- Nano A02: installed and verified in A via LAB USB, retaining 0.7.780 in B; automatic resume succeeded. One INA request stopped at step 8, VI I²C clock off, before I2CSLOW switching or sensor transfer. No channel validated. GPU reset, no jobs; CBC disabled and protections unchanged.
- PC client decoded the response; two replays with I2CSLOW initially on or off confirmed rejection before writes. VI clock handling, temporary I2CSLOW cycling and all three physical channels remain unverified. Initial I2CSLOW state and actual voltage cannot be inferred.

- INA diagnostics can temporarily acquire I2CSLOW for a local read or all three channels in one LAB USB request. An already active clock is preserved. A stopped clock requires reset released, undivided 32 kHz source and all VI prerequisites. Verified waits, readbacks and APB completion precede release on a confirmed idle bus. An uncertain transfer can leave the clock on and blocks further INA reads without partial data.
- LAB adds diagnostics for steps 14–21. PARKED, voltage, protections and monitor configuration remain unchanged; CBC disabled.
- PC only: two identical builds, 136 FullRam commands, 49 additional regressions and 46 supplementary checks passed. Six memory passes, zeroing and reuse on both simulated profiles. Driver and LAB faults, 61 unchanged GPU traces and virtual update/resume with consecutive scans verified. Two L2/CBC tests passed after version-table corrections.
- See GPU-INA3221-781.md.

## 0.7.780 · VI bus diagnostics

- LAB USB adds authenticated INA access and optional one-shot PC retrieval after version, slot and GPU-reset checks. STATUS reports the first failed of 13 VI bus prerequisites without repeating hardware access. The PC client can retrieve the reason automatically.
- PC: 28 targeted commands for the 0.7.779 extension and 31 for 0.7.780 passed, including 26 stops, 59 synthetic DT profiles and 61 unchanged GPU traces. Update and resume simulated; FullRam not rerun.
- Nano A02: updates to 0.7.779 in A and 0.7.780 in B and both automatic LAB USB resumes verified. The earlier automatic request stopped before transfer. Manual INA and STATUS on 0.7.780 passed six checks and stopped at disabled I2CSLOW clock on check seven. New client automation was tested only in simulation. Checks 8–13 and all three channels remain unverified. GPU reset; power, clocks, pins, PARKED, voltage and protections unchanged, CBC disabled.

## 0.7.779 · Read-only INA3221 diagnostics

- Added local console INA and INA 0–2 diagnostics using the already powered, configured and idle controller. Channel reads are sequential; an acquisition error discards the pair and blocks further INA access for that boot. No automatic activation, sensor programming or event-consuming register reads.
- Separate DT checks cover PMIC and VI I²C address conflicts, BootROM lists and the A02 profile. INA readings do not authorize GPIO6 drive. PARKED, requested voltage and protections remain unchanged, CBC disabled.
- PC only: two identical builds, 133 FullRam commands, 49 additional checks, 46 extended tests and nine supplementary checks passed. Six memory passes and 16 simulated GPU jobs per 2,272 and 3,644 MiB profile passed with zeroing and reuse. Virtual update from 0.7.778 and three GPU cycles passed.
- The VPR version map and a local Zig retry were resolved during testing. No Nano update or test. Actual controller availability and channel mapping remain unverified; regulator shutdown and absence of electrical conflicts are unproven. See GPU-INA3221-779.md.

## 0.7.778 · Subsequent GPIO6 study for 0.7.779

- Further PC-only feedback analysis verified 63 NVIDIA files from archives and local copies. In 512 simulated GPIO6 sequences, 63 had a high level between reads and 16 had composite states absent at all sample times. The ARM64 replay retained the cold PV4 rejection without driving the pin.
- In 176 VI I²C and INA3221 cases, acquisitions were separate; the PC check rejected 16 apparently valid responses with simulated reset errors. VI I²C was unmapped in emulation. DT tests rejected an explicit second GPIO6 user in 14 cases; two same-bus duplicates and four altered BootROM destinations were found only by PC analysis. None was established in the original profile.
- GPIO6 regressions including 12 virtual boots passed. No new Nano test, image or FullRam run. EN at the recipient, downstream discharge and exclusive line control remain unverified. PARKED blocking, voltage request, protections and disabled CBC unchanged. Report: GPU-GPIO6-FEEDBACK-779.md.
- Further PC-only ARM64 analysis traced GM20B through DVFS, regulators, PWM and GPIO. Software shutdown state can coincide after a successful or failed GPIO write. Active discharge belongs to the disabled alternative regulator; INA3221 placement still needs confirmation. Passive readings cannot prove VDD_GPU discharge or exclusive GPIO6 control.
- Targeted checks passed against 58 BSP files using archives and local copies: 1,536 queries, 48 simulated shutdowns and 192 monitor-request pairs. Independent evidence of wiring, enable, output and current margins across transitions remains necessary. No physical conflict established, no new Nano test, image or FullRam run. See GPU-GPIO6-INDEPENDENT-779.md.
- PC only: 50 NVIDIA R32.7.1 files, PMC lists and the A02 profile confirm active-high enable and a low request at initialization. The alternate function concerns DDR SD1. Output readback can reflect the commanded value; INA3221 cannot establish regulator shutdown.
- Targeted checks passed: 1,536 BSP read cases, 8,192 codes per conversion, ten direction changes and replay of all 22 comparable fields. A simulated transient conflict can escape readback; none was demonstrated on the Nano.
- No new image, kernel change or Nano test; FullRam not rerun. Cold PARKED remains read-only, requested voltage and protections unchanged, CBC disabled. Module wiring and electrical margins remain unverified. Local report: GPU-GPIO6-EXTERNAL-779.md.

## 0.7.778 · GPIO6 inventory and diagnostics

- Nano A02: installation and readback in B succeeded via LAB USB, 0.7.777 retained in A. Reboot and automatic reconnection verified.
- One GPU ON returned the first cause. Two identical diagnostic series: MAX77620 GPIO6 in GPIO mode, low input, internal pulls disabled. PV4 PARKED blocked power-on at step 2 before PWM and GPCPLL. No power-off request or computation; GPU reset in both subsequent checks. Requested voltage and protections unchanged, CBC disabled.
- PC: ARM64 replay matched 22 fields excluding uptime, seven pull and bus restoration variants passed. FullRam ran before installation. Actual voltage, circuit, switching safety and PLL stability remain unverified.

- The A02 parser distinguishes Tegra and MAX77620 lines and rejects competing owners or ambiguous declarations. Cold PARKED diagnostics capture two AME, GPIO6, PUE and PDE series, count bytes and handle pulls. Uncertain I²C5 restoration blocks the sequence; normal OFF requires exact 01 readback.
- Low-output sequencing was verified only with a RAM device. On the board the PARKED path is read-only and power-on remains blocked. Requested voltage and PWM unchanged, protections retained, CBC disabled. Web page re-encoded at build with unchanged content and format.
- PC only: two identical builds, 132 FullRam commands, 49 additional and 46 comparisons and regressions passed, with overlaps and historical versions. Six passes and 16 virtual GPU jobs per 2,272 and 3,644 MiB profile, zeroing and reuse. Virtual A-to-B transfer, LAB USB resumption and three cycles passed.
- During PC preparation, out-of-order DT, incomplete LAB responses and APP registration were corrected. Local build and emulator memory issues resolved on rerun.

## 0.7.777 · PV4 and Device Tree diagnostics

- Subsequent PC-only study for future 0.7.778. Comparison with 43 NVIDIA sources and A02 DT confirms in emulation the MAX77620 GPIO6 sequence from low input to low push-pull output. Shutdown alone does not guarantee push-pull. Clearing PARKED after verification is proposed, without a proven global order across NVIDIA drivers.
- Five targeted commands passed, including 73 DTs and 16 virtual boots. The model stops on 25,632 sampling anomalies, 30 uncertain writes and three restoration errors. The existing check accepts six synthetic DT variants rejected by the independent inventory. No second active GPIO6 consumer identified in the A02 export.
- Kernel, image, voltage and protections unchanged; CBC disabled and PARKED retained. No new Nano or FullRam test. Exclusivity, internal pulls and electrical conditions remain unverified before writes. Digital readbacks cannot exclude interference or pulses.

- Nano A02: verified update from 0.7.776 in B to 0.7.777 in A, reboot and LAB USB resumption succeeded. One supervised power-on returned step 2 rejection on PV4 PARKED. PWM1 selected, port V in peripheral mode; separate GPIO6 was a low input, not confirmed driven-low output.
- Two subsequent checks, the last beyond 100 seconds, confirmed GPU reset, no computation or DMA and no physical power-off request. PARKED unchanged, CBC disabled, no TRIM windows. Actual voltage, waveform and GPCPLL stability remain unverified.
- PC replay matched 19 comparable fields excluding uptime; six simulated variants retained rejection. FullRam ran before installation, no kernel change during testing.

- The kernel checks A02 DT references and conflicts for PV4, PWM1 and GPIO6. It rejects abnormal CNF reads even with the special-function bit zero. On cold start with PV4 at 0x21 it retains GPU OFF CHECK PV4 and the first fault, without clearing PARKED or enabling GPU.
- Authenticated LAB USB exposes pv4Check, pv4Cnf and pv4Gpio6, distinguishing low output, low input and uncertain data. Nominal 1 V request, 121/256 duty and protections unchanged, CBC disabled. HTML compacted at build within 6 MiB, reconstructed content identical.
- PC only: 131 FullRam, 49 additional and 39 extended checks passed. Two identical builds. Verified 73 DTs, 16 startup responses and 61 unchanged normal access sequences. Six passes and zeroing on 2,272 and 3,644 MiB profiles; 49 simulated jobs on 3,628 MiB.
- Virtual B-to-A update, USB resumption and three simulated GPU cycles passed. At PC preparation, actual GPIO6/PV4 configuration, pin ownership, electrical behavior and GPCPLL error cause remained unverified.

## 0.7.776 · Preventive PV4 checks

- Subsequent PC-only study for future 0.7.777. NVIDIA R32.7.1 and A02 DT confirm PWM1 on PV4 and separate regulator enable. Tegra requests clearing only the group PARKED bit; 0.7.776 records it. The report omits pin LOCK and may miss changes after the last capture.
- Completion readback alone misses an ignored write. Two accepted GPIO6 states are low inputs, insufficient to establish a low push-pull output. With PARKED active the code stops before CNF.
- Verified 30 BSP files, 16,420 pinctrl vectors, 1,792 BSP GPIO6 cases, 1,024 ARM64 requests and 12 synthetic parser configurations. The isolated 15,160-test model rejects intervention on available evidence. HIGH remains possible with PARKED cleared.
- No kernel change or image, no new Nano or FullRam test. Ownership, SFIO and low-output checks before and during enable remain recommendations. Electrical link unproven; firmware, requested voltage, protections and disabled CBC unchanged.

- Nano A02: after an attempt without connection, LAB USB verified 0.7.776 in B, retaining 0.7.775 in A. Reboot and automatic resumption succeeded, temporary handoff cleared.
- One GPU ON confirmed the preventive block at step 2: PV4 already PARKED at entry. GPU OFF CHECK PV4, no Nano power-off request. GPU in RESET, no computation, memory free without RAM errors. No PWM samples or TRIM windows. CBC disabled.
- The check stops before SFIO selection and regulator command. PC: ARM64 replay matched 16 diagnostic fields excluding uptime. FullRam not rerun. Waveform, actual voltage, GPCPLL stability and any link to HIGH remain unverified.

- Subsequent PC check: 19/19 simulated LAB scenarios, five rejections before PWM1, four controlled recoveries, nine HOLDs and one verified power-on. In the nine rejection or recovery cases the model stays in RESET, LAB responds and another ON is denied without writes.
- PARKED at step 6 permits recovery at the first check but requires HOLD at the final regulator check. An idle fault invalidates even eight successful measurements. Repeated NVIDIA comparison, 16,388 inputs, 61 valid traces and virtual A/B transfer with three GPU cycles. Previous FullRam verified without rerun.

- With the regulator off, the driver checks PV4 and SFIO selection before preparing PWM1. PARKED, pin LOCK, open-drain or unqualified input stops the sequence. The first fault remains recorded through later phases and idle. LAB USB validates data by version and retains the initial value on new cycles.
- No pin rewrite. Requested voltage, protections and disabled CBC unchanged. Three constant tables relocated within the boot limit without moving vectors, DMA or pools.
- PC only: two identical builds, 178/178 commands passed, 129 FullRam and 49 additional, plus 33/33 extended comparisons. Six passes and 16 simulated GPU jobs per 2,272 and 3,644 MiB profile, zeroing and reuse verified. 16,388 initial combinations, 66 power-on scenarios, six shutdown or rearm faults, 61 identical allowed sequences.
- During PC preparation, link limit, APP fingerprint and test waits were corrected; memory-interrupted tests passed on rerun. A-to-B transfer virtual only. Physical voltage and GPCPLL stability remain unverified.

## 0.7.775 · GPCPLL interlocks

- Subsequent PC-only study for future 0.7.776. A02 NVIDIA R32.7.1 DT confirms PWM1 on PV4 and separate regulator enable. NVIDIA requests PARKED removal; 0.7.775 records it without requiring it cleared. The report omits pin LOCK and may miss changes after the last capture.
- Completion readback alone does not detect an ignored write in the model. Verified 24 BSP files, 16,420 AArch64 pinctrl cases and 72 scenarios on 0.7.775, including 42 rejected faults. PWM and NVIDIA regressions passed. Verified 415 FullRam fingerprints without rerunning the suite.
- Checking the pin before enable and during power-on remains a recommendation to implement. No new Nano test. Firmware, requested voltage, protections and disabled CBC unchanged. Electrical connection between PARKED and the stop is unproven.

- Nano A02: LAB USB update verified from B to A, retaining 0.7.774 in B. Reboot and automatic resumption succeeded. One supervised GPU power-on. Both PWM diagnostic groups matched. SYNC passed, then PLL PRE SEL stopped before VCO. No TRIM window, idle check or computation. LAB closed and physical power-off confirmed. Configured voltage, protections and disabled CBC unchanged.
- PC: image matched the tested build. Replay matched all fields except uptime. Synthetic tests isolate the software decision. PARKED handling of PWM1 versus NVIDIA remains to be evaluated. No electrical cause established; frequency and stability unverified.

- The driver reconfirms DFS and CAL_DONE before ENABLE and SYNC, checks the source again after SYNC and PRE before VCO and at RUN, TRIM and suspension closure before work. Requested voltage, protections and first fault unchanged, CBC disabled.
- LAB USB GPU ON and GPU COLD expose two pwmClock samples before GPIO6 and ENABLE. The client derives theoretical frequencies from the NVIDIA model. LLD shares constant suffixes within the limit and DMA positions. Diagnostics do not measure physical voltage.
- PC only: two identical builds, 177 commands passed, 128 FullRam and 49 additional, plus 30 separate comparisons. Six passes and final zeroing on simulated 2,272 and 3,644 MiB profiles, 16 GPU jobs per map.
- Verified 54 faults before ENABLE/SYNC, 16 before VCO, eight late at idle and 24 at launch. The 61 MMIO sequences retain writes and waits. APP registration, phase recognition and 1 Hz client rounding were corrected; reruns passed.

## 0.7.774 · DFS and TRIM reconfirmation

- Subsequent PC-only study for future 0.7.775, without a new build. Verified 60 NVIDIA R32.7.1 BSP files, ADC calibration and PWM path, 615,401 simulated requests, 126 GPCPLL model startups and 32 steady-state calls. PWM rounding alone does not explain the physical block.
- Three timing issues remain to be corrected: DVFS and CAL_DONE confirmation before ENABLE and SYNC, stable fields before VCO, and TRIM closure before stability or work. Twelve late changes reached L2 in emulation, stopped before execution. All 18 simulated high rejections retained the first error before VCO. PWM pin and PLLP conditions remain to be distinguished.
- Kernel, protections, voltage and disabled CBC unchanged. FullRam integrity verified without rerunning the suite. No Nano update or test. Electrical cause and GPCPLL stability remain unverified.

- Nano A02: LAB USB update verified from 0.7.773 in A to 0.7.774 in B. Reboot and automatic resumption succeeded, B active and layout valid. One GPU ON reported the first block at SYNC step 24, before VCO, as on 0.7.772 and 0.7.773. Zero TRIM windows, no idle check or computation. LAB closed and physical power-off confirmed. CBC disabled, protections unchanged.
- PC: match to the previous FullRam image verified. A02 replay matched 21 comparable fields; two synthetic controls passed eight windows and idle check. Physical cause, frequency and stability remain unverified. PLL LOCK names the phase and does not establish loss of lock.

- Managed GPCPLL reconfirms DFS parameters before SYNC, VCO selection and measurements. A final check after the TRIM pair precedes window acceptance, idle LAB outcome and launch. Checks also run before shutdown bypass. First fault, PWM, requested voltage, thresholds, protections and disabled CBC unchanged.
- PC only: two identical builds, 176 commands passed, 127 FullRam and 49 additional, plus 25 supplementary runs. Six passes with zeroing and reuse on simulated 2,272 and 3,644 MiB profiles. 528 alterations rejected, eight late faults reported in the same LAB response.
- After simulated work, 348 DMA pages returned normally and retained in six fault cases. Existing writes identical across 61 traces. A-to-B installation and LAB USB resumption, three GPU cycles simulated only. Boot limit, valid-sample retention and two historical APP paths corrected.
- Cost of added reads and physical stability remain unverified. Pulses between samples may be missed.

## 0.7.773 · Early power checks

- Subsequent PC-only study for future 0.7.774. NVIDIA R32.7.1 GPCPLL comparison matched local and archived sources. Ran 3,312 regulator cases, 42 simulated monitor reads and 168 arithmetic comparisons.
- In emulation, altered DFS parameters in PRE can be rejected after VCO selection. Late TRIM changes, including CAL_DONE loss, can pass idle confirmation or the pre-job check. Across 506 injections and 88 traces, 44 late startup changes reached L2 entry, where emulation stopped. Independent PWM, bus and mismatched-counter blocks were confirmed. Some late changes on shutdown without DMA go unreported.
- CAL_DONE regression passed, previous FullRam fingerprints verified without rerunning the suite. No GPU jobs, new image or kernel change. Fixes remain proposed. Voltage, protections and disabled CBC unchanged. Nano off, no new physical test. The earlier step 24 stop precedes these issues; electrical cause remains unknown.

- Nano A02: LAB USB update verified from 0.7.772 in B to corrected 0.7.773 in A. Reboot and automatic resumption succeeded, temporary handoff cleared and verified. A active, B retained, valid layout. 3,628 MiB free without reported RAM errors, GPU in reset.
- One supervised power-on returned the first PLL error at SYNC step 24, before VCO and TRIM windows. No computation. LAB closed and physical power-off confirmed. Voltage, protections and disabled CBC unchanged.
- PC: package fingerprints verified. ARM64 replay matched 21 comparable fields excluding uptime. Two synthetic controls passed eight windows and idle check. Electrical cause and physical stability remain unverified; the phase name does not establish loss of lock or overvoltage.

- The driver rechecks PWM1, PV4, PLLP, reset and isolation before GPIO6 and during reset release. Both immediate and deferred paths check client 34 domain and idle after the regulator transaction and recheck before both ID reads. First fault retained, automatic blocking, voltage and limits unchanged, CBC disabled.
- On the Home Hub-powered GPU, the second read requires valid GPU clock and PLL reference and checks the entire PWM1 word with controller clock and reset. The first POWER fault blocks further internal accesses even if the value recovers. Inherited path, voltage, thresholds, protections and disabled CBC unchanged. Reusing the capture routine resolved the initial boot limit without changing linker, memory or Image size.
- PC only, corrected build: two identical compilations, 125 FullRam commands and 48 additional checks passed, plus 24 separate comparisons. Six passes and 16 simulated GPU jobs per 2,272 and 3,644 MiB profile, zeroing and reuse. Ten consecutive simulated B1 cycles without reboot.
- The first build accepted six brief anomalies and reported PLL first in three combined cases. The correction blocks all nine with POWER. Passed 24 injections across eight phases, 64 PWM alterations and 61 access comparisons; six sources verified against NVIDIA R32.7.1 archive. The earlier Supply record covers only the first build.
- Changes entirely between reads may be missed.

## 0.7.772 · First GPU fault in LAB response

- Subsequent PC-only study for future 0.7.773. NVIDIA R32.7.1 comparison on 52 files and A02 DT matched between local sources and archive. Verified 972 regulator scenarios, 256 monitor conversions and 10 regressions.
- Of 77 simulated persistent faults, 69 were caught only after two GPU identity reads. All blocked before firmware and computation. Six transients remain indistinguishable in the LAB response.
- Earlier PWM1, PV4 and PLLP checks and consistent memory-controller paths are proposed, pending implementation. Kernel and images unchanged, no new FullRam or Nano test. Voltage, thresholds and disabled CBC unchanged. Electrical cause and stability remain open.

- Nano A02: LAB USB update verified from 0.7.771 in A to 0.7.772 in B, retaining A. Reboot and automatic resumption succeeded. The single GPU ON response reported the first PLL error at SYNC step 24, before VCO and the first TRIM window. No CAL_DONE loss reported. PLL LOCK does not establish physical loss of lock.
- LAB closed and power disconnected, Nano off. No subsequent command, computation or retry. A separate preliminary read was blocked by automatic review and did not reach the device. Voltage, protections and disabled CBC unchanged.
- PC: package and server fingerprints verified. Local simulation reproduced the captured data in 21 comparable fields excluding uptime. Electrical cause and GPCPLL stability remain unverified; no retroactive attribution of the previous block.

- With updated server and authenticated LAB USB, GPU ON automatically returns the first fault in the same response, distinguishing power and memory controller, bus, PLL and TRIM. It reports the stop point and any power-off request. Success requires eight windows and the first idle check.
- Asynchronous wait up to 15 seconds on Nano. Persistent local HOLD warning takes priority if communication fails. No automatic ACR or computation, no extra USB or SD writes. Ordinary LAB and older kernels retain immediate responses. Voltage, CAL_DONE, protections and disabled CBC unchanged.
- PC only: two identical builds, 168 checks passed, 122 FullRam and 46 additional, plus 22 extended runs. Six passes and zeroing on emulated 2,272 and 3,644 MiB profiles. Verified 35 blocks, 11 CAL_DONE losses, HDMI warning with network lost and 61 unchanged access sequences. Virtual update and three simulated GPU cycles passed.
- During PC preparation, linker limit and test memory, cache and historical image issues were corrected. Previous HOLD cause and actual GPCPLL stability remain unverified.

## 0.7.771 · CAL_DONE reconfirmation

- Nano A02: verified LAB USB update in A, 0.7.770 retained in B. Reboot and automatic resumption succeeded. One GPU power-on: RESET CLEAR and MC WAIT, then GPU HOLD. Physical power-off confirmed and LAB closed. No computation, CBC disabled, voltage and protections unchanged.
- Automatic review stopped subsequent diagnostic reading. First fault, completed windows and CAL_DONE outcome remain unknown. The GPU-off count is not the test outcome. GPCPLL stability unconfirmed.
- PC: package and existing FullRam record integrity verified. In isolated replay the normal control completed eight windows and idle check. Across 35 synthetic cases HOLD appeared after zero to eight windows and persisted for three checks without computation, DMA or CBC. Simulation does not identify the Nano cause; first-fault capture is needed.

- The driver reconfirms CAL_DONE and stable DVFS1 bits after each valid CFG3, before VCO selection and launch permission. Protection covers SYNC, TRIM, idle and suspension. COLD and TIME retain original observations, TRIM the first fault. No second detector read replaces a rejected value. Voltage, limits, waits and blocks unchanged, CBC disabled.
- PC only: 167 checks passed, 121 FullRam and 46 additional, plus 22 extended runs. Two identical builds. Six passes and zeroing on simulated 2,272 and 3,644 MiB profiles, 16 simulated GPU jobs per profile. Writes unchanged across 61 paths.
- Verified 13 calibration loss points, 225 PRE reads and 75 launch confirmations. GPU START remains blocked without final confirmation even after eight valid windows. B-to-A update and USB resumption virtual only. Profile, read order and APP fingerprint tests corrected; two memory-interrupted tests passed on rerun.
- Replay of the previous HIGH retains the block before the first window. Separate reads may miss a short pulse.

## 0.7.770 · GPU COLD diagnostics

- Subsequent PC-only study for future 0.7.771, without a new image. NVIDIA R32.7.1 comparison covers factory and internal calibration, monitoring and Linux regulator voltage requests. AArch64 bench matched with extracted and archived sources; 15 targeted regressions passed. Four artifacts and 285 prior inputs verified. FullRam not rerun.
- The model reproduces late CAL_DONE loss between DVFS1 and CFG3. Blocking at the next read can follow VCO selection or a successful local launch check. A later confirmation after a valid sample remains to be evaluated while retaining the first error. This simulated anomaly is distinct from the physical pre-VCO stop. No new Nano test. Voltage, protections and firmware unchanged, CBC disabled. Electrical cause and stability remain unverified.

- Nano A02: LAB USB update written, read back and booted in B, retaining 0.7.769 in A. Automatic resumption succeeded. At first GPU ON the detector check stopped SYNC at step 24, before PRE and VCO. Calibration reported, no preceding timing, bus or power error. Zero completed TRIM windows. No computation or retry. Physical power-off at driver request confirmed.
- PC: release fingerprints verified, first fault reproduced in ARM64 emulation, 27 targeted tests passed. FullRam belongs to the previous activity. Physical cause of threshold exceedance and GPCPLL stability remain unverified. Voltage, protections and disabled CBC unchanged.

- Authenticated LAB GPU COLD, selector 29, reads RAM only. It records CPU timestamps around DVFS1 and CFG3 in SYNC and PRE, verified PWM command, CAL_DONE and first rejected sample. It distinguishes missing values from zero, retains the first error and blocks timing anomalies. Voltage, thresholds and protections unchanged, CBC disabled.
- PC only: two identical builds, 166 checks passed, 120 FullRam and 46 additional. Six passes and zeroing on simulated 2,272 and 3,644 MiB profiles. Distinguished 49 simulated placements; 256 decisions match 0.7.769 and access order matches on 61 paths. Virtual update and LAB USB resumption, three simulated GPU cycles passed.
- CPU timestamps do not measure analog conversion.

## 0.7.769 · GPCPLL read timing

- Subsequent PC-only study for future 0.7.770. ARM64 bench compared 49 NVIDIA R32.7.1 sources with identical archive and cache results. Passed 288 two-initialization simulations, 1,704 consecutive requests and eight regressions. Reproduced the previous block with 49 read timings, six register or bus faults and five PWM discrepancies.
- The model preserves factory calibration and reprograms the PLL at power-on. In 90 of 120 regulator-fault sequences the final request differs from line state after a second successful action. This concerns future dynamic management, absent in fixed-voltage 0.7.769.
- Version unchanged, no new image or Nano test. FullRam not rerun, 277 previous fingerprints verified. Voltage, thresholds, protections and disabled CBC unchanged. Pre-VCO access timing, physical cause and GPCPLL stability remain open.

- Nano A02: first LAB USB attempt timed out without writes; second succeeded. 0.7.769 verified in A, 0.7.768 retained in B. Reboot and automatic resumption succeeded, memory error-free.
- One GPU power-on without computation. First detector check after SYNC exceeded the upper limit at PLL LOCK step 24, before VCO. Minimum wait met, 0/8 TRIM windows. Periodic reads remain empty because RUN was not reached. Physical power-off confirmed, LAB closed.
- PC: report and package fingerprints verified. TIME and TRIM replay confirmed blocking before switching, even after a later simulated admissible sample. FullRam not rerun. Readings do not establish overvoltage or physical loss of lock; cause and stability remain unverified.

- LAB GPU TIME records CPU timestamps before and after DVFS1 and CFG3 for eight checks from ENABLE_ACK, with PWM command verified. It handles incomplete reads and blocks timer anomalies. Voltage, thresholds and protections unchanged, CBC disabled. Timestamps describe CPU accesses, not actual voltage or detector conversion time.
- PC only: two identical builds, 165 checks passed, 119 FullRam and 46 additional, plus 15 supplementary runs. Six passes and 16 simulated GPU jobs per 2,272 and 3,644 MiB profile, zeroing and reuse. Virtual B-to-A update, LAB USB resumption and three simulated GPU cycles passed.
- In 61 paths access order matches 0.7.768. Reproduced the stop after two windows. Verified 80 timer faults, two POST_END boundaries and 12 PWM anomalies. The second-read constraint and simulator timer were corrected and affected tests rerun.

## 0.7.768 · GPCPLL check history

- PC-only preparatory 0.7.769 study. ARM64 bench compared 49 NVIDIA R32.7.1 BSP files with identical results from archive and verified copies. New comparison and five prior checks passed, including the stop before the third window. Examined 128 codes, 864 frequency requests, 432 thermal combinations, 288 power cases and 768 read sequences. FullRam not rerun.
- The model distinguishes zero from invalid load. At idle a frequency drop may leave requested voltage unchanged; a thermal transition may change it without PLL reprogramming. A successful clock change does not guarantee a successful POST voltage update.
- Project and binary remain 0.7.768, with voltage, protections and firmware unchanged and CBC disabled. No new Nano test. Timestamp capture and independent supply verification are proposals. Electrical cause remains open.

- Nano A02: first transfer interrupted before UPDATE APPLY. Second LAB USB session succeeded, 0.7.768 verified in B with 0.7.767 in A. Reboot and automatic resumption confirmed.
- One GPU power-on. Three initial checks with CAL_DONE active, but only two accepted TRIM windows. HIGH blocked the third count at step 26. Physical power-off confirmed and LAB closed. No computation, CBC disabled, voltage and protections unchanged.
- PC replay reproduced all TIME and TRIM fields; CAL_DONE loss and CFG3 inconsistencies yield different diagnoses. Readings do not prove physical loss of lock or overvoltage. Electrical cause and eight-window stability remain unverified. FullRam not rerun.

- Authenticated LAB GPU TIME retains up to eight initial checks with CAL_DONE and detector code, distinguishing unreliable data from zero and recording the stop point. GPU TRIM retains the first error. No public web data added. Voltage, thresholds, blocks and disabled CBC unchanged. A read-only table moved without changing DMA addresses.
- PC only: two identical builds, 164 checks passed, 118 FullRam and 46 additional, plus 14 extended checks. Six passes and 16 simulated GPU jobs per 2,272 and 3,644 MiB profile, zeroing and reuse. In 61 paths accesses match 0.7.767. Reproduced the three-window stop, distinguished 25 histories and tested 128 fourth-check codes, 123 blocked. Virtual update and LAB USB resumption passed.
- Simulation does not establish electrical cause.

## 0.7.767 · GPCPLL switching timing

- New Nano A02 test via LAB USB: one GPU power-on. VCO transition and initial waits passed. Three of eight TRIM windows were valid, with matching pairs and no drops. Before the fourth, the detector reported HIGH during operation. Shutdown protection triggered and physical power-off was confirmed. No computation, update or reboot. CBC disabled, requested voltage and protections unchanged.
- PLL LOST does not establish physical loss of lock. Eight-window stability and electrical cause remain unverified. PC replay on the same AArch64 image confirmed the stop before the fourth measurement, reboot blocking and distinction from simulated CAL_DONE and CFG3 faults. FullRam not rerun.

- Follow-up Nano check: manual LAB USB reopening succeeded at 100 Mbit/s. Six of six authenticated responses over two minutes, including after 68 seconds idle. Two checks confirmed boot A, target B and valid layout. Kingston ready without LAB writes, GPU reset, 3,628 MiB free without RAM errors. No reboot or update.
- The previous drop did not recur during this brief observation. Cause, long-term stability and 1 Gbit/s operation remain unresolved. PC verified the LAB program fingerprint and updated the local report. No driver change or new FullRam.

- The operator confirmed typing TIME on the hub keyboard after the second automatic resumption. The console responded correctly. During the next check the PC lost connection while Nano still showed LAB ACTIVE. Two new authenticated manual accesses, without Kingston writes, lost the next response. LAB paused on request.
- With only web active, one read succeeded at 100 Mbit/s and four timed out. Nano then showed WEB OFF and three aggregate drops. No additional update or reboot; GPU off. Windows also reported the Ethernet neighbor unreachable. In the code, link loss or DHCP invalidation disables web and closes LAB; ERR combines RX drops and unavailable TX descriptors. Evidence does not establish traffic, cable or driver as the cause. No software fix or new FullRam.

- Nano A02, December 24: keyboard on the external hub enabled LAB USB access. Kingston detected on SuperSpeed. Two consecutive LAB reboots and automatic authenticated resumptions succeeded without a new code. Verified clearing, WT mode, boot from A with B as target and 3,628 MiB free without RAM errors. Second session responded beyond two minutes. No update or slot change. GPU off, CBC disabled.
- PC: 264 previous fingerprints and the image matched the microSD report. FullRam not rerun. Keyboard detection on the tested hub was confirmed without inferring keystrokes after reboot. Multiple hubs, mouse, faults and electrical margins remain untested physically. GPCPLL was outside this test.

- Physical A02 microSD prepared in the PC reader. The mixed APP contained 0.7.765 in A and 0.7.766 in B. Version 0.7.767 was written and read back in A, then A selected by changing only the selection sector. B retains 0.7.766. Read-only reopening and independent reconstruction of 63 MiB succeeded; GPT and NVIDIA boot area unchanged. Boot reporting disabled.

- The new build recognizes USB 2.0 HID Boot keyboards and mice through up to four external hubs beyond U27, within the slot limit. Single TT remains active. Storage, CCID and CDC require direct connection. The paired Kingston must remain directly on the Nano; a second SuperSpeed device can block LAB USB.
- The driver rechecks the first cascaded keyboard's ports and blocks reboot on uncertain verification. Pairing, cache, readback and disabled CBC remain unchanged.
- PC only: 163 commands passed, 117 FullRam and 46 additional, plus 14 extended runs. Two identical builds. 40 targeted cascade outcomes, including virtual LAB USB reboots and keyboard loss during save and clearing. Six passes and reuse on 2,272 and 3,644 MiB models. Old images reproduce the block even with empty ports; the new build detects the keyboard in both tested configurations.

- In the earlier check, original 0.7.766 and 0.7.767 images worked with a direct keyboard but stopped with a second hub. The specific physical cause remains unconfirmed.

- The B1 driver rechecks CAL_DONE and the detector before VCO selection. GPU TRIM includes pllPreDet only on success. PLL PRE SEL identifies a stop before switching.
- Authenticated LAB GPU TIME reads up to 17 relative timestamps and two measured waits from RAM. The PC displays microseconds and distinguishes partial sequences. Requested voltage, thresholds, programmed waits, first-error blocking and disabled CBC remain unchanged.
- PC only: two identical ARM64 builds, 160 checks passed, 116 FullRam and 44 additional, plus 14 extended tests. Six passes and zeroing on simulated 2,272 and 3,644 MiB profiles. Virtual update and LAB USB resumption succeeded after correcting the APP fingerprint.
- Verified 61 paths with unchanged writes and waits. All 150 isolated faults on the added reads blocked selection. Transients between samples remain possible; timing bounds the interval without establishing electrical cause. No Nano test or installation. Physical timing and GPCPLL stability remain unverified.

## 0.7.766 · PLL diagnostic pair

- Subsequent PC-only study for future 0.7.767, with no new image. NVIDIA R32.7.1 comparison confirms 40 µs before SYNC and 2 µs before return to 1/1, with no dedicated subsequent settling wait in the studied branch. Linux reads for diagnostics before SYNC; Home Hub reads afterward.
- Two new checks and six regressions passed. Thirty-two simulated onset times produce the same 23 fields as the previous stop. All 74 read faults between divider writes stopped the sequence. Verified 256 eight-window combinations and 128 detector codes. Emulated 0.7.755 can accept computation without a clock measurement; 0.7.766 requires qualification.
- Manifest and four artifacts unchanged, FullRam not rerun. No voltage, protection or CBC changes. No Nano access. Physical timing, cause of the rise and GPCPLL stability remain unverified. Timing capture is only proposed.

- Nano A02: installation and readback in B succeeded, 0.7.765 retained in A. Automatic reboot and LAB USB resumption confirmed. One GPU power-on: initial synchronization passed, HIGH after VCO selection at step 26 of PLL SWITCH, before the first TRIM window. pllSyncDet and pllDet retained; pllVcoDet omitted. Shutdown protection triggered, LAB closed by PC and physical power-off confirmed. No computation, CBC disabled, no changes to voltage, firmware or protections.
- PC: tested image verified and 23 diagnostic fields reproduced with simulated inputs. Edge cases, distinction from calibration loss and persistent blocking checked. Targeted replay separate from FullRam. With 0/8 windows, frequency, stability and electrical cause remain unverified.

- LAB GPU TRIM retains pllSyncDet and pllVcoDet in RAM, the accepted readings before and after VCO selection. Unpassed phases are omitted; pllDet remains separate for the first fault. POWER OFF NANO retains priority. The PC verifies and displays the pair.
- PC only: 159 checks passed, 115 FullRam and 44 additional, plus 13 extended runs. Two identical builds, six passes and zeroing on emulated 2,272 and 3,644 MiB profiles. Verified 25 pairs, 56 write-boundary faults, 61 access traces identical to 0.7.765 and 960 response capacities. Virtual update and simulated GPU cycles passed.
- During PC preparation, APP fingerprint and simulator sample exhaustion issues were corrected and affected tests rerun. No changes to web, requested voltage or protections.

## 0.7.765 · Power and calibration checks

- Subsequent PC-only study for future 0.7.766. The ARM64 bench with NVIDIA R32.7.1 functions and simulated peripherals passed 18,252 DVFS sequences and 1,014 cancelled changes, with identical results from local and archived sources. Detector and power tests were repeated. FullRam was not rerun.
- A single PWM step difference does not justify changing regulation in the ideal model. The bench reproduced 22 fields of the previous stop and 48 blocking faults. The 25 admissible pairs remain indistinguishable with the installed protocol; two additional fields distinguish them only on the PC.
- No new image, kernel or firmware change, installation or Nano test. Actual voltage, detector behavior and eight complete windows remain unverified.

- Nano A02: verified installation in A, 0.7.764 retained in B, reboot and LAB USB resumption succeeded after an initial timeout. One GPU power-on. Startup and first TRIM window passed; series stopped at 1/8. GPCPLL detector reported HIGH at step 26 with CAL_DONE passed. PLL LOST does not establish physical loss of lock. No ACR or computation, CBC disabled. LAB interrupted and physical power-off confirmed.
- PC: image matched the tested build. ARM64 replay confirmed 22 fields across 375 combinations and distinguished CAL_DONE loss. FullRam not rerun. Eight-window stability, actual voltage and electrical cause remain unverified.

- The driver checks PWM and power waits during shutdown and restoration using a monotonic counter and blocking anomalies. LAB GPU TRIM and GPU PROFILE expose validity, cause, estimate and CAL_DONE phases for the same sample. Failed reads invalidate the previous code.
- CAL_DONE covers both accesses at the reference switch in step 20. The factory profile accepts a continuously high level. Thresholds unchanged, CBC disabled.
- PC only: 158 checks passed, 114 FullRam and 44 additional. Two identical builds, six passes and zeroing on simulated 2,272 and 3,644 MiB profiles, ten B1 cycles. Verified 98 CAL_DONE paths and eight factory sequences. Two test expectations were corrected and rerun.
- No Nano access. The previous out-of-range case remains blocked in simulation. Electrical origin and GPCPLL stability on the board remain unverified.

## 0.7.764 · TRIM fault diagnostics

- Subsequent PC-only study preparing future 0.7.765. Comparison with NVIDIA R32.7.1 examined calibration, CVB curve, PWM regulator, external reference and DET_MAX. The model confirms the precautionary block at step 24 before VCO. PLL LOCK alone does not establish loss of lock or overvoltage.
- Seven targeted runs passed, including 128 synthetic codes, anomalies, GPU cycles, TRIM sequences and access comparisons. Power waits, detector data validity and CAL_DONE completion remain to be qualified. Kernel, images, thresholds and protections unchanged. FullRam not rerun, no new Nano test or 0.7.765 image. Actual voltage, physical cause and GPCPLL stability remain open.

- Nano A02: LAB USB update from A to B verified, reboot and automatic reconnection succeeded. Layout verified, CBC disabled. One GPU power-on. GPU TRIM retained PLL LOCK at step 24 and STOPPED 0/8. The CFG3 detector check exceeded its upper limit before VCO selection. No distinct power or bus error reported. No computation or ACR requested. Session interrupted and physical power-off confirmed.
- PC checked the image and package against the tested build. ARM64 simulation reproduced 18 diagnostic fields, with six comparisons, three accepted and three blocked. The message does not establish loss of lock. Physical cause, actual voltage and GPCPLL stability remain unknown; no retroactive attribution to 0.7.763.

- The kernel retains the first power, bus and GPCPLL anomaly, first source and completed window count in RAM. LAB GPU TRIM reads the copy without new hardware accesses. Early faults are distinguishable from IDLE 0/8. POWER OFF NANO retains priority. CBC disabled.
- PC only: two identical builds, 157 groups passed, including 113 FullRam and 44 additional. Six passes and zeroing on simulated 2,272 and 3,644 MiB profiles. Early faults, interruptions, LAB USB, virtual update and simulated computation passed. Image comparison covered 61 scenarios. APP fingerprint preliminary checks were corrected and rerun.
- Nano is off, last version 0.7.763 in A with IDLE 0/8 and HOLD. No physical 0.7.764 test. Cause and GPCPLL stability remain unverified.

## 0.7.763 · Eight TRIM windows

- Nano A02: LAB USB update from B to A verified, reboot and automatic reconnection succeeded. One GPU power-on. At six seconds GPU TRIM showed IDLE 0/8; at twelve seconds STATUS requested GPU HOLD and physical power-off. No frequency validated, authentication, computation or DMA reservation. CBC disabled, no RAM errors. LAB interrupted and power-off confirmed.
- Separate PC replay: five simulated faults reproduce the two observations, and two controls distinguish a valid series from low-frequency rejection. Physical cause remains unknown. Actual stability and frequency remain unverified.

- GPCPLL B1 now requires eight consecutive independent windows before ACR, nominally one second apart. Each window requires two matching readings. Only 4,533 and 4,534 are accepted; 4,532 blocks computation for the cycle. A separate launch check remains. The first anomaly is retained in RAM for GPU TRIM. CBC disabled.
- PC only: 156 checks passed, including 112 FullRam. Two identical builds, six passes on synthetic 2,272 and 3,644 MiB profiles, zeroing and reuse. Verified 256 allowed orders, 30 interruptions, ten simulated GPU cycles and virtual B-to-A update. The 3,628 MiB profile passed 49 simulated completions.

## 0.7.762 · GPCPLL B1 startup

- Nano A02: verified installation in B, retaining 0.7.761 in A. Reboot and LAB USB resumption succeeded. PLL completed step 26 without bus errors. Two matching TRIM readings indicated 217.536 MHz against 217.600 MHz requested, one count below minimum. PLL RATE and CLOCK HOLD blocked ACR. No computation, private DMA or CBC.
- PC review prevented GPU OFF during CLOCK HOLD. LAB closed and physical power-off was confirmed. ARM64 replay with the NVIDIA routine verified conversion, threshold and first-sample retention, including adjacent and discordant values. Image unchanged. The cause of the deviation, stability under load and return to bypass remain unverified.

- Implemented cold start and shutdown of GM20B B1 GPCPLL on A02 for the profile captured in 0.7.761. Target 217.6 MHz. No change to requested voltage or firmware.
- Detector and two TRIM windows are checked before computation, with readbacks, temporary MMU permissions and LAB GPU PROFILE diagnostics. Bypass is restored before isolation. Anomalies block progress and retain DMA if shutdown is uncertain. CBC disabled.
- PC only: two identical builds, 155 commands passed, 111 FullRam and 44 additional. Six passes on synthetic 2,272 and 3,644 MiB profiles, zeroing and reuse. NVIDIA comparisons covered 1,107 cases and 720 profiles. Ten simulated B1 cycles and virtual update with LAB resumption passed. Shutdown faults retained 348 private pages.
- Nano remains on 0.7.761. Broadcast values, calibration, actual frequency, computation and return to bypass remain to be verified on hardware.

## 0.7.761 · Read-only Maxwell diagnostics

- Nano A02: verified installation in A, 0.7.760 retained in B, reboot and LAB USB resumption succeeded after initial expired or rejected attempts. One GPU power-on. B1 profile, speedo class 2, ADC calibration present. Diagnostic fields remained in RAM after GPU OFF.
- Bus and TRIM timing passed, but GPCPLL was disabled, bypass active, SVOP and override zero, idle factor 5. Two zero counts triggered CLOCK HOLD before ACR. No computation, CBC disabled. GPU returned to reset, no occupied DMA pages, 3,628 MiB free without errors, VPR verified and LAB closed.
- Separate PC ARM64 replay reproduced the block and compared the NVIDIA sequence. 217.6 MHz is a simulated target. Cause of zero and electrical behavior remain unverified; no new PLL or voltage programming.

- GPU PROFILE in console and authenticated LAB, and GPU ADC and GPU IDLE in console expose silicon profile, ADC calibration, PWM and PLL, SVOP and THERM fields with validity. Requests read RAM copies. PWM does not certify actual voltage.
- Late PRI invalidates the field and blocks the sequence; STALE rejects positive counts without TRIM confirmation. Protections remain active, CBC disabled, with no new PLL, voltage or slowdown programming.
- PC only: 69 distinct commands passed, two identical builds, 720 combinations with NVIDIA functions, 64 idle values and 24 faults. The 1,107 prior cases, virtual LAB USB B-to-A update and simulated GPU cycles passed. Build limit and premature validation on late PRI were corrected. FullRam was not rerun.

## 0.7.760 · TRIM timing

- Subsequent PC-only investigation preparing 0.7.761, with project version unchanged. The GPCPLL comparison with NVIDIA R32.7.1 verified 29 files and 1,107 ARM64 cases including simulated faults. Three regressions passed. FullRam was not rerun.
- GPCPLL preparation, bypass, VCO, slowdown and thermal protections remain to be qualified. Synthetic matrices do not authorize a Nano frequency; the zero TRIM count remains unexplained. Kernel and images unchanged, CBC disabled. No new Nano test.

- On Nano A02, 0.7.760 was installed and verified in B, retaining 0.7.759 in A. LAB USB resumed. One GPU power-on passed both waits and 16 bus checks. TRIM returned zero twice, blocking at FIRST ZERO before ACR. No computation or completed cycle. GPU returned to RESET, rearm requires reboot, zero DMA pages, 3,628 MiB free and VPR verified. LAB closed.
- The timer uses one origin and rounded-up thresholds. LAB GPU INFO exposes timer frequency and wait durations. Automatic blocking remains active and CBC disabled.
- PC only: 152 commands passed, including 108 FullRam. Reproducible builds, six passes and 16 simulated jobs per 2,272 and 3,644 MiB profile, ten simulated GPU cycles and virtual A/B update. Separate verification reproduced all 26 physical fields and compared bypass, selector, GPCPLL and slowdown with NVIDIA R32.7.1. The zero-count cause remains unknown. No PLL programming on the Nano.

## 0.7.758 · Clock and bus diagnostics

- Nano A02 test on December 22. Installation to B, verification, reboot and LAB USB resumption succeeded, retaining 0.7.757 in A. VPR verified, 3,628 MiB shared memory free and zero RAM errors. At first GPU ON the initial bus check passed, the clock measurement was rejected and the next check reported a PRI error. Startup stopped before ACR, with no computation or completed cycle. No L2/CBC samples; CBC disabled. LAB closed normally and the Nano was physically powered off.
- Four PC reproductions on the same kernel confirmed all 16 diagnostic fields. The fault-free measurement-window count was corrected. NVIDIA configures PRIV_RING before clock initialization, while Home Hub does so later. Its relation to the block remains unverified on the Nano, along with L2/CBC geometry and GPU cycles.

- Maxwell now retains the first rejected clock measurement and first bus anomaly in RAM per cycle. Local `GPU CLK` and `GPU BUS`, and LAB responses to `GPU INFO`, `GPU ACR` and `GPU OFF`, expose the phase, reason and available fields. A cold rejection does not rearm the counter for another measurement. CBC remains disabled and protections remain active.
- PC only. Two builds matched and 35 selected test groups passed. Three previously indistinguishable error scenarios were separated in emulation. Virtual A-to-B update, LAB USB reconnection, three consecutive GPU cycles and ten independent cycles passed, as did memory reuse with 49 simulated jobs on the 3,628 MiB model. FullRam was not rerun.
- The preceding preparation was PC-only.

## 0.7.757 · Explicit GPU power-on

- On the A02 profile, `GPU ON` can restart Maxwell after verified `GPU OFF DMA RELEASED` or `GPU OFF NO DMA` without rebooting the CPU. The kernel checks power, reset, isolation, memory, WPR and absence of pending DMA. It rebuilds the context, takes fresh clock and temperature samples and repeats authenticated startup. `GPU REARM` remains available with the GPU on. Missing assurances require a controlled reboot or, with uncertain isolation, physical power-off.
- Two identical initial PC builds. The standard suite passed 921 lines; two separate standard-block tests passed 5 lines. One ARM64 boot and LAB USB session covered ten cycles with nine power-ons and 320 private pages zeroed and returned each time. Separate tests covered keyboard, shutdown without DMA, 49 simulated completions across three power-ons and 24 anomalies. Virtual updates from 0.7.755 and 0.7.756, explicit reboot and USB reconnection after the second OFF succeeded.
- The missing APP fingerprint in the utility and simulated HID hub configuration were corrected. The comparison confirmed the old 0.7.756 restriction. No Nano or physical media access occurred. Power, clocks, WPR, authentication and repeated computations with DMA release remain to be tested on hardware.

- Follow-up PC-only audit: 49 static findings across 28 nvgpu, soctherm and A02 DT files. The 79 kernel sources and Image, ELF, FAT and IMG fingerprints remain unchanged. Separate two- and ten-cycle ARM64 simulations succeeded; a previous-cycle confirmation was rejected.
- Two identical runs of 69 additional cases yielded 28 observed blocks, 7 normal checks, 4 observations requiring interpretation and 30 cases with insufficient checks, including timing variants. `--strict` fails. Before hardware testing, check unrelated activity before OFF without computation, PMU errors and messages after ACR, and final BAR1/GR state before DMA release. Reboot, update, clock and launch-identity conditions also need alignment.
- No physical corruption was demonstrated. The preceding audit concerns the initial build.
- The corrected build resolves all five issues: ownership and active engines before OFF without work, PMU errors and queue position until stop, channel and context recheck after FIFO masking before DMA release, electrical and memory checks for ON/update/reboot, and launch identity and clock rechecks. Anomalies block the operation. Compact panel colors save 5,440 bytes within the 6 MiB limit.
- The PC passed 55 groups and 925 lines, the NVIDIA comparison and four identical files across two builds. Two runs of 69 cases matched: 60 blocks, 7 checks and 2 clock observations; all 30 previously insufficient cases were blocked. Tests passed 12 late PMU injections, two GPIO6 changes before write or slot selection, 24 second-cycle anomalies, ten cycles, 49 simulated jobs and three virtual LAB USB reconnections from 0.7.756.
- The first long test after OFF stopped on a simulated clock issue, corrected in the test bench with the kernel threshold unchanged. Tests interrupted by parallel host memory exhaustion passed sequentially. No Nano access occurred; real power, WPR, firmware, computation and release remain untested.
- Subsequent PC-only build `1a93fc2e7fb4`. The extended R32.7.1 comparison found 21 insufficiently checked transitions in 30 new GPU tests on the previous build. Now 27 expected blocks, 3 positive paths and 7 transient tests passed. Checks extend to BAR1, GR, CE2, PBDMA and PMU idle, queue and controller ownership, watchdog isolation, PWM and clocks. Uncertain DMA remains blocking.
- USB 2/3 and xHCI, SDMMC1, PCIe/RTL8168, I²C5, sensors and GIC/timer checks before PSCI were extended. The panel uses 16 KiB less aligned space and eight screenshots match. USB port-reset and differing A/B kernel-size simulations were corrected.
- 55 standard and 15 targeted runs, cross-checks and two builds with four identical files passed. Ten GPU cycles returned 320 pages each; a separate 3,628 MiB simulation completed 49 jobs and three shutdowns. Simulated updates from 0.7.755 and 0.7.756 covered three LAB USB resumes and eight reset blocks per path. FullRam was not rerun in full.
- In build `1a93fc2e7fb4`, conservative BAR1 checks could stop a harmless inherited configuration. Initial BAR1, clocks, GPIO6, PZ1, microSD, buses and interrupts remained to be checked on the Nano. Physical CUDA cores were not measured.
- New PC build `42ac88e016b4` distinguishes destination bits from an existing BAR1 instance, requires stability across reset and checks BAR1, USERD and the command path separately. Loss of translation control retains DMA constraints. Isolated BAR2 events do not stop BAR1. The previous build produced two false blocks and wrote before the BAR1 control check in 30 cases.
- 167 BAR1 cases passed, with 21 allowed and 146 expected rejections, plus checks on all 511 selectable channels and ten cycles returning 320 pages at each shutdown. The 16 idle BAR1 cases are included in the 167 and now in the test command. Local images and A/B slots were verified.
- `FullRam` with `ParallelRam` exited 0 in 57 minutes 36 seconds. Six full writes and verifications for each simulated 2,272 and 3,644 MiB profile passed, including zeroing and reuse, plus a single 2 GiB allocation. The 3,644 MiB figure is simulated; the prior Nano measurement remains 3,628 MiB.
- No Nano update or test occurred. Boot and post-reset registers, bind latency, USERD coherence and the A02 OFF/ON sequence remain to be measured.
- Subsequent PC-only Maxwell cycle audit against nvgpu and Tegra R32.7.1, with kernel and images unchanged. The source check passed 109 findings, as did 53 existing engine, transient and BAR1 tests and artifact checks. `FullRam` belongs to the previous verification and was not repeated.
- Five strict ARM64 runs reproducibly returned code 1. Of 210 observations, 117 concern missing or late checks, sometimes repeated for the same fault; 43 are expected blocks, 18 positive checks and 32 cases requiring characterization.
- Before Nano testing, fix isolation-state loss on the second `GPU ON`, recovery after uncertain reset release without memory-controller confirmation, and private-reference checks before RAM reuse. Two simulations reached a reboot request and four published another job where shutdown would block. Characterize local microcontroller errors, buses and copy engine, PWM shared with the fan, measurement stability and a possible false block from a short memory-controller wait. No driver fix or Nano access occurred in this audit.
- Corrected build `1c4dd1959c8f` replaces `42ac88e016b4` and resolves the seven Maxwell-cycle issues. It covers isolation on power-on, uncertain reset, private references, local PMU/FECS/GPCCS and context checks, PBUS/PRI/CE2, PWM shared with the fan, GPU clock and thermal calibration stability. `MC WAIT` waits asynchronously for Tegra client 34 during ON/OFF, with a 1 s deadline and 100,000-check limit. LAB can read status while waiting. Updates and reboot stay blocked, as does DMA release with uncertain isolation.
- On the PC, after simulator corrections for PMU reset, clock validity and BAR1 clock loss, all 83 FullRam commands passed in separate groups. Six strict groups: 269 expected blocks, 66 positive checks, zero GAP. The 12 LTC and CBC notes do not validate hardware.
- Ten cycles returned 320 private pages each. Six full passes, zeroing and reuse on simulated 2,272 and 3,644 MiB profiles. A separate 3,628 MiB profile completed 49 simulated jobs. Simulated updates from 0.7.755 and 0.7.756 each had three LAB USB reconnections. No Nano installation or test occurred. Electrical transitions, real latency, firmware recovery and Maxwell computations remain to be verified.

- PC-only L2/CBC follow-up on the same image as the seven fixes, with kernel and artifacts unchanged. Four additional benches and GM20B R32.7.1 comparison. Of 12 initial notes, six persistent CBC cases require bounded waiting and blocking if unresolved; six isolated LTC summaries remain diagnostic. The clean simulation completed four jobs and all 370 examined valid page entries were linear and untagged.
- 246 additional cases repeated identically: 50 checks, 34 expected blocks, 71 notes and 91 advances relative to the proposed conservative policy. All four strict benches exited 1. The 91 cases include different windows of the same fault.
- Five interventions remained open in the previous build. Priorities were private translation integrity before `GP_PUT` and final FB/L2 checks at release or reuse, followed by persistent CBC, LTC interrupt detail and controller count consistency. GPC configuration and memory apertures also needed checking. No physical or corruption test occurred in the audit.
- The new build fixes the five issues. Before each `GP_PUT` it rechecks private translations, large mappings when active and channel ownership. FB, L2 and global CBC use bounded waits and a recheck after transients. LTC events are handled without blind acknowledgement and cache profile is checked per power-on. Automatic blocks, page pinning on error and disabled compression remain.
- Four benches covered 330 scenarios: 193 expected stops, 91 positive checks, 46 observations, zero GAP. All 91 previously incorrectly allowed cases are blocked.
- PC only, with ARM64 and simulated peripherals. All 87 FullRam commands and 10 additional commands passed in groups, along with NVIDIA R32.7.1 comparison and two identical builds. Two groups interrupted by host memory exhaustion passed when rerun in full with reduced concurrency. Six patterns and zeroing passed on simulated 2,272 and 3,644 MiB pools, a separate 3,628 MiB profile and a 2 GiB test. Ten simulated GPU cycles and updates from 0.7.755 and 0.7.756 with three USB resumes per path passed.
- Follow-up on the 46 observations verified fingerprints of 62 NVIDIA and DT files. The four benches repeated 330 cases without differences. Another 99 simulated combinations yielded 68 transitions continuing and 31 blocked; eight TLB tests and inspection of 58,048 linear, untagged SWEEP PTEs passed. Kernel and images remain unchanged; `FullRam` was not repeated.
- CBC remains disabled for current buffers. Local per-section CTRL1 checks and LTC cause checks when a summary is present but the bitmap is incomplete still need implementation and validation. These combinations have not been shown on silicon. Future CBC use would require a suitable format, metadata management and linear conversion for the CPU. No RAM increase was demonstrated.
- No Nano access or update. Real A02 configuration, cache timings, data return, consecutive computations, OFF/ON and any bandwidth benefit remain to be tested.
- A subsequent isolated PC prototype is not integrated into the distributable kernel. CBC stays disabled. After internal bus enablement, it checks CTRL1 per section, LTC causes when the summary is present even with an incomplete bitmap, and deadlines on idle samples. The original kernel accepted late return to idle; the prototype accepts 3,999 µs and rejects 4,000 and 4,001 µs.
- Four benches repeated 330 cases without mandatory-check deviations. The prototype blocks 15 of the previous 46 observations. Across 99 combinations, blocks rise from 31 to 63; constraints held on retry. Ten cycles returned 320 pages each, and boot, power, eight TLB cases, 58,048 PTEs, virtual peripherals and original fingerprints passed.
- The bench's build-cache write and zero-controller diagnostic were corrected. Reads of each of the three geometry registers rise from 66 to 186 in the stable scenario. Optimization, cold accessibility and real timing validation remain open. No new full FullRam run, installation or compression authorization occurred.
- Build `0958066628c3` integrates and optimizes the three protections. After PRIV_RING it checks local activity per section, LTC causes omitted from the bitmap, and deadlines on idle samples with final confirmation. Anomalies retain the block and pinned buffers. CBC compression remains disabled.
- Of 330 cases, 208 expected blocks, 91 checks and 31 observations had zero deviations. Of 99 combinations, 63 stopped, including the previous 31. All 42 targeted cases passed.
- At first `GP_PUT`, each geometry field took 53 reads versus 174 in the prototype and 62 before fixes. Until call return, 56 versus 186 and 66. The measured MMIO window used 471 fewer reads than the prototype and 61 or 117 more than the old version with one or two simulated controllers. The counter now distinguishes USERD zeroing from BAR1 submission.
- On the PC, 89/89 FullRam and 12/12 additional commands passed in groups, plus three separate MMIO measurements. Six cycles and zeroing on 2,272 and 3,644 MiB profiles, a 2 GiB allocation, a shared 3,628 MiB test and ten simulated GPU cycles returning 320 pages each. Two identical builds, images and simulated version transitions verified. No Nano access; actual A02 register accessibility and timings remain unverified.

- New PC audit of the 31 remaining L2/CBC observations. Diagnostic tools and documentation only, with kernel and images unchanged and CBC disabled. Four benches reproduced 330 cases: 208 stops, 91 checks and 31 observations. NVIDIA comparisons covered 63 nvgpu files plus thermal source and the A02 DT. FullRam was not repeated.
- The earlier AArch64 bench reproduced 123 scenarios: 39 checks, 49 observations and 35 cases outside the proposed criteria. Strict mode exited 1. The three issues covered 15 late PBUS/PRIV_RING error cases, 10 transient MMU modes and 10 deadline-or-later responses during MMU, L2 and FB waits. These are not confirmed Nano faults.
- Before CBC, cold access, FB/GPC coherence, base and bypass, per-resource tag ownership and zeroing, format and linear return to the CPU still need qualification. No Nano access occurred.

- Build `d30ef4b5bb9b` integrates the three fixes. It rechecks PBUS/PRIV_RING before submission, release, firmware startup and shutdown, and after `GP_PUT` without repeating an uncertain write. Both MMU mode bits are checked throughout invalidation. GPU command waits reject completion at or after 4,000 µs for MMU, L2 and FB. Automatic blocks, retained buffers and disabled CBC remain.
- PC only, with simulated peripherals and GPU. All 35 original cases now block. The strict bench in FullRam gives 61 mandatory stops, 47 checks, 43 observations and zero missed protections across 151 cases. Four post-submission errors retained pages without a second command. Two identical builds.
- 90/90 FullRam and 15/15 additional commands passed in groups, along with a 2 GiB test and six passes with zeroing and reuse at 2,272 and 3,644 MiB. Simulated 3,628 MiB mappings and ten 16,384-pixel cycles returning 320 pages each were verified. Images and simulated updates from 0.7.755 and 0.7.756 were verified. Optional 7-Zip check was not run. Physical testing and compression requirements remain.

- New PC comparison of 43 residual observations, with kernel and images unchanged and CBC disabled. Twelve targeted commands passed. Four benches reproduced 330 cases, 151 previous results with 61 expected stops, firmware, topology, access counts and release. Comparison covered 68 nvgpu R32.7.1 files, thermal source, A02 DT and actual NETB tables. FullRam remains the previous run.
- 150 synthetic scenarios produced 282 executions across two cycles. Bus recheck before PRIV_RING writes, inherited MMU debug state on FB/GPC, and the window for late local events during buffer handoff still need correction or qualification.
- Persistent cold tests gave 72 stops before ACR, including 36 after two writes. In 14 rearms the stop came after one submission; in 14 releases shared RAM was returned despite a late stimulus. These are model injections, with no confirmed Nano fault or corruption. No driver fix in this activity. Register readability by phase and event propagation remain to be verified on silicon.

- New build `c07ab868e6fa` integrates the three GM20B checks. It rechecks the bus before PRIV_RING, reads FB/GPC MMU debug bits in the intended phases, and rechecks L2 sections and pending events after global reads before firmware startup, submission or memory return. Errors remain blocking, with no ambiguous resubmission. CBC stays disabled.
- On the PC, 93 FullRam commands in groups and 17 additional checks passed. Two independent builds matched for Image, ELF, APP and boot image. Six passes at 2,272 and 3,644 MiB verified guards, zeroing and reuse. Ten simulated GPU cycles returned 320 private pages each.
- In 156 shared handoff cases, 54 decisions became more restrictive, including 14 stops before GP_PUT. The 43 regression observations fell to 31, six existing stops became mandatory and six late signals were blocked. Bench issues with Zig cache, source paths and the expected LTC COUNT message were resolved.
- No Nano update or test occurred. First-boot register visibility, latency and GPU cycles need qualification. Compressed metadata and some GPC reads remain to be verified.

- Follow-up PC comparison with kernel, images and firmware unchanged. The `serve_lab.py` checker now requires verified and released channel, completion, final image verification and version-consistent reuse for COMBINED, DIRECT, SWEEP and FP32 estimates. Altered channel, comparison, image or progress fields could pass; HOLD was already rejected. No false success was demonstrated on the Nano.
- Verified 82 nvgpu R32.7.1 files, thermal source and A02 DT. The PMU instance selects SYS; two sequences of five writes were confirmed. Four addressing differences involving USERD, channel list and two debug pages need qualification. Of 54 completion, rearm and shutdown cases, 31 retained blocks, 8 were checks and 15 observations concerned DMA selector changes not read back by the CPU.
- ARM64 emulation of NVIDIA CBC line management confirmed 29,024 lines for one object with 11 views, five crossing job boundaries, and 29,029 for 11 separate objects. Failed cleaning, fragmentation and allocation without lines were reproduced. CBC remains disabled.
- 17 targeted programs passed after correcting the unmap invocation. FullRam was not repeated. No Nano test or installation occurred. Selectors, metadata handling, L2 coherence and CPU reads of compressed data remain to be qualified on hardware.

- Follow-up PC DMA addressing comparison with kernel, images and firmware unchanged. At the same physical address, the four USERD, runlist and MMU debug WR/RD differences lie in destination bits. Checks covered 511 channels, 160 encoder cases and 51 address or destination changes, with 43 persistent blocks and 8 empty-list checks.
- In the previous build, NVIDIA forces 128 KiB for the PMU VM while Home Hub uses 64 KiB. Changing the bit alone would lose 13 translations in the model; a relocated table preserves them. Five initial FBIF values match. The prior 15 artificial variations are among 105 low-bit alternatives allowed by the CPU with regular simulated responses. An explicit PMU error kept the block in all 15 checks.
- Build `f1ff92311065` applies 128 KiB geometry only to GM20B PMU. It uses 2,048 directory entries, 32,768 translations, 13 4 KiB pages, two guard spaces and 82 PMU pages instead of 54 (+112 KiB). Physical destinations and compute and BAR1 geometries remain unchanged. CBC stays disabled.
- Authenticated HS and LS paths passed. The driver reads back all five FBIF selectors and blocks progress and page release on error. All 105 variations now block, including the previous 15. Another 35 late errors and 35 access exceptions passed in simulation.
- All 119 distinct PC commands passed, including 98 FullRam and 21 additional checks. A 2 GiB test and synthetic 2,272 and 3,644 MiB profiles passed six rounds, 16 simulated jobs each, zeroing and reuse. Ten GPU power cycles were simulated. Two builds matched for Image, ELF, APP and MBR. Seven attempts passed after correcting counts, APP fingerprint, a test wait after PUT and emulation concurrency.
- No Nano test or installation occurred. Register readability, authentication and real computation and power-on cycles remain to be verified.
- All 19 programs passed, including the previous 17 with identical results. The emulator was restored after an initial import issue. `FullRam` was not repeated and CBC stays disabled. No Nano test occurred. Selector readability and stability, internal PMU behavior and actual translations remain to be verified on silicon before driver changes.

- Further PC study of PMU consumers, with ARM64 image and ELF unchanged. Fourteen targeted programs completed, including four new ones, with diagnostic anomalies recorded. The NVIDIA R32.7.1 probe confirms 128 KiB PMU geometry, five FBIF values and the GPCCS DMA header and command. On the same page, 28 of 30 writes match; NEW_CTX and ARB_CTX_PTR differ only in destination bits.
- In the earlier analysis, four priorities remained open. In 22 of 51 cases, rejection of a changed private map follows other Falcon commands, although all block the first job. After a closure wait, GPU OFF skips map readback and accepts 7 of 10 simulated changes. In 30 FBIF variations during two waits, GPCCS and FECS receive startup before the block, without PUT. Two points accept ready at a simulated 10.3 ms against a 4 ms limit.
- Build `35b0a6acae8a` fixes the four issues. It checks the private map, instance and FB registers before LS, INIT, GPCCS, FECS and at release. It rechecks all five FBIF selectors after waits and rejects ready samples at or after 4,000 µs. Only GPU waits changed, with persistent blocking on anomalies. PMU remains at 128 KiB and CBC disabled.
- ARM64 Unicorn rejected 51 initial alterations, 68 at final data access, 60 bit changes in four waits and 100 alterations between cache and final check. After the GPU OFF wait, anomalous releases fell from 7 of 10 to zero. Ten simulated cycles returned 348 private pages each.
- Grouped PC suite: 101 FullRam commands and 22 additional checks passed. The 2,272 and 3,644 MiB profiles completed six passes, 16 simulated GPU jobs each, zeroing and reuse. The 2 GiB block passed. Two builds matched. Zig cache and Unicorn bench memory issues were resolved. Seven variations remain accepted in the CBC-off test. Active compression was not qualified and the Nano was not accessed. Physical timing, DMA and power cycles remain to be tested.
- The 40 observations with an artificial change after the final read remain separate, with no evidence of real concurrency. Seven prior CBC observations were confirmed with compression off. The bench was corrected after two partial runs; the dedicated GPU OFF check matches the full repeat. No new FullRam, kernel change or Nano test. CTXEN and selector readability and stability, timing and internal PMU behavior remain to be verified on hardware.

- New PC-only L2 comparison. Across 250 ARM64 experiments, seven variations at ten points were characterized, with 60 expected blocks. Isolated injections of persistent local TSTG cleaning or invalidation signals can let the model advance and return shared and private pages. Whether these states are independent on hardware remains unknown. The other five variations concern bypass, a local interrupt without summary and three CBC metadata fields.
- The prior audit compared 11 NVIDIA R32.7.1 functions in 46 simulated cases. An isolated read-only prototype passed 90 paired comparisons, 36 allowed and 54 expected blocks. The 127 fingerprints and four artifacts matched the prior FullRam run, not repeated in that audit.
- Build `615006887df6` integrates the two L2 checks. After PRIV_RING it reads TSTG cleaning and invalidation for each active controller, waits for two idle samples and rechecks ownership. A 4 ms deadline, invalid read or activity at final check blocks the operation and retains DMA constraints. CBC stays disabled.
- Of 250 simulated cases, 50 newly block as expected and 200 decisions are unchanged. Five observations remain on bypass, local interrupt without summary and CBC metadata.
- 126 PC commands passed, 102 FullRam and 24 additional. Six passes on each 2,272 and 3,644 MiB profile, 16 simulated GPU jobs each, zeroing and reuse. Ten simulated GPU cycles passed. After Zig cache and LAB APP fingerprint issues, two builds matched and the 27-command group passed on repeat. No Nano access occurred. Real timings, DMA and cycles remain to be verified.

- Build `54061ccf97c9` fixes the two high-priority L2 issues. After PRIV_RING it samples interrupts for each active section even without a summary, allows only enable bits and checks bypass bit 28 is zero. Read errors or anomalies retain the block without retrying the command or returning pages early. No corrective register writes. CBC remains disabled; tag count, size and base still need qualification.
- Across 250 cases, 60 new expected blocks, 110 retained blocks and 80 unchanged advances. 288 interrupt samples, 120 combined cases, eight inherited anomalous states and ten simulated cycles passed.
- All 128 PC commands passed, 103 FullRam and 25 additional. Six passes on each simulated 2,272 and 3,644 MiB profile, 16 simulated GPU computations per profile, zeroing and reuse. Zig cache access and APP fingerprint indentation in LAB and update tests were corrected, preserving the exact check. Two builds matched. No Nano access; initial values, timing and physical GPU cycles remain to be verified.

- PC follow-up on the three CBC observations, with kernel and automatic blocks unchanged. The ARM64 probe covered 20 NVIDIA R32.7.1 functions and the tag-mapping branch: 189 distinct scenarios and 7 inputs rejected by precheck. 21 targeted checks passed. The 132 fingerprints and four artifacts match the previous FullRam run, which was not repeated.
- In the model, different geometries can have the same capacity and the saved base does not confirm the actual destination. Nine invalidation timeouts are not propagated by the initial function; 18 zeroing timeouts stop mapping. With the second block limits unchanged, 12,640 tags remain uncovered. These were injected faults, not observed on the Nano. The emulated linear path blocked 38 table/instance alterations and 12 pending-CBC-transfer cases.
- CBC remains disabled and no real compressed data was generated. The first proposed hardware test measures only parameters already read with CBC off. Activation requires a qualified private area, confirmed invalidation, zeroing and final flushing, and independent verification of linear output data. No Nano access occurred.

- Build `fe596d38d1ad` adds keyboard commands `GPU L2` and `GPU CBC` and L2/CBC parameters to authenticated LAB USB `GPU IRQ`. Post-PRIV_RING readings are stored in RAM and available after `GPU OFF`. No new GPU reads or HTTP extension. CBC remains disabled and memory linear.
- The deadline includes slow reads, requires two idle samples and rechecks both global bits after private tables. Late anomalies block submission, rearm and page return. No forced cleaning or writes to tags of uncertain ownership.
- In simulation, all 20 previously allowed late-activity cases now block; five normal controls passed on both images. Three diagnostic cycles, 58 targeted timing tests and ten-power-on regression passed.
- All 134 distinct PC commands passed, 104 FullRam and 30 additional. Six passes on each simulated 2,272 and 3,644 MiB profile, 16 simulated GPU jobs per profile, zeroing and reuse. Two independent builds matched for kernel, ELF, APP and MBR image. Preliminary cache, APP fingerprint, timing, emulator resource and PC checker expectation issues were resolved and affected tests passed on repeat.
- No Nano access or installation. Geometry, stability and timings with CBC off remain to be measured. Compressed surfaces still require tag-area ownership, base and range and operation confirmations, and independent verification of linear data returned to the CPU.

- Physical test on December 21. On the Nano A02, 0.7.757 was installed and booted in A through LAB USB, preserving 0.7.755 in B. Automatic resume succeeded, VPR was verified, and 3,628 MiB were free with zero RAM errors.
- GM20B left reset, but precheck blocked startup before ACR because the monitor supplied no valid frequency. No computation or L2/CBC samples. Controlled shutdown reported BUS FAULT and requested physical power-off, confirmed by the operator. None of the three planned cycles completed. CBC remains disabled.
- Four ARM64 PC tests passed. Three synthetic clock and bus fault combinations reproduce the block; an unstable counter alone on a regular bus permits shutdown and requires reboot. The responsible Nano register is unidentified. The first clock and bus anomaly, actual L2/CBC geometry, drain and stability across cycles remain to be verified.

## 0.7.756 · Terminal GPU shutdown

- After a verified Maxwell session, `GPU REARM` permits further computations and `GPU OFF` starts terminal shutdown. The kernel checks the channel, PMU, engines, memory controller, isolation, reset and GPIO6. Private buffers are inventoried, zeroed and read back before release. The static DMA area remains reserved.
- After `GPU OFF` with `DMA RELEASED`, LAB USB may request an update or software reboot. Restarting Maxwell requires a reboot. An uncertain outcome retains the blocks and may require physical power-off. Version 0.7.755 retains its previous restrictions.
- PC only, with simulated peripherals and GPU completions. 53 programs and 920 PASS lines passed, including 33 shutdown checks with 25 injected faults. Tests covered 320, 428 and 542 private pages. Consecutive SWEEP and DIRECT on the 3,628 MiB map completed 32 simulated jobs while preserving CPU pages. Two builds were identical. Virtual reboot and reconnection to the same slot succeeded, as did a separate virtual update to the inactive slot with full readback and intercepted PSCI request.
- A linker space limit was resolved without enlarging the pool, and USB event isolation in the simulator was corrected. Version 0.7.756 is not installed on the Nano, which was powered off for this phase. Electrical shutdown, reboot, reconnection and an update after computation remain to be tested on hardware.
- Fixed unnecessary USB resume credential storage when GPU reset was lost during TLS closure. The kernel rechecks reboot blocks at closure, isolation before USB writes and GPU state after peripheral shutdown before PSCI. A detected loss remains blocking.
- The separate PC cycle test passed 40 outcomes. ARM64 emulation updated 0.7.755 in B to 0.7.756 in A, read back 2,048 sectors and preserved B. Three LAB USB resumes used distinct credentials. After 32 simulated jobs, 542 private DMA pages were returned and an in-RAM transfer of the same version was verified. After simulated reboot, a 16,384-pixel comparison and release of 320 pages succeeded.
- Eight late faults prevented PSCI without changing the virtual microSD. Six had no USB write. In two, the write had already occurred and the next simulated cold boot cleared and rejected the ticket, even within 12 seconds. This activity did not access the Nano or physical media.

- Separate PC study using 12 nvgpu R32.7.1 sources and the A02 Device Tree. A standalone ARM64 prototype that cannot boot on the board completed ten simulated cycles in one boot and LAB USB session, distinguishing ACR descriptor recovery from PMU and FECS reinitialization. Checks covered private-page zeroing, CPU integrity, DMA mapping and readable SMMU registers against the first boot. The clock requires two valid samples.
- 49 synthetic completions in three cycles and two shutdowns without submission succeeded. Twenty faults were blocked in the second cycle. The record contains 151 PASS results, including subordinate checks and regressions. The test bench isolated faults to stay within Unicorn memory and LAB command limits.
- The original build is unchanged. The `GPU OFF` → software reboot → new `GPU ON` restriction remains. Power, clocks, sensors, WPR persistence, authentication and real computations remain to be verified on the Nano.

## 0.7.755 · Shared RAM release and reuse

- After result verification, channel detachment, table checks, L2 cleaning and invalidation, and compute VM TLB invalidation, the kernel returns pages to the allocator. Missing confirmations block reuse. `GPU REARM` rebuilds mappings and `GPU ACR` checks the already active GPU for a new authorized connection. Private DMA memory stays pinned. `GPU OFF`, software reboot and updates remain blocked after computation starts.
- The PC passed 52 programs and 887 PASS lines, including a repeated group after fixing SYN simulation with an ARP cache. The nvgpu R32.7.1 comparison, simulated release errors and LAB reopening with the GPU active passed. Read-only data was reordered within the boot limit.
- On the Nano A02, 0.7.755 was verified in B, preserving 0.7.754 in A. LAB USB resumed after installation. Four sessions in one boot completed three rearms and 64 Maxwell jobs. Two `GPU SWEEP` runs took 193.699 and 193.184 s, verifying 951,058,432 words per cycle with zero differences.
- Two `RAM DIRECT` runs used 432 KiB GPU, 16 CPU allocations and releases and 96 KiB verified per series, with simultaneous activity observed on four jobs per series. After each test, all 3,628 MiB were free, with no shared pages pinned or errors. VPR verified, `ACR LIVE OK` on the same connection and LAB closed with GPU READY. Observations do not directly measure 128 simultaneous FP32 units.
- On the Nano A02, a second LAB USB connection manually authorized with a new code confirmed the GPU authenticated and ready in the same boot. Boot and probe data, 64 previous jobs and the USB write counter were unchanged. `GPU ACR`, `GPU REARM` and `RAM DIRECT` enabled the fifth session, with 16 new jobs, 80 total. The test verified 16 CPU allocations and releases, 96 KiB and GPU overlap on four jobs. All 432 KiB were returned, all 3,628 MiB free, VPR verified and GPU READY without errors.
- The PC verified both connections and independently compared `DIRECT INFO` and `GPU INFO` with `PC DIRECT MATCH`. No new build or kernel changes. No reboot was exercised; private DMA buffers remain reserved and restrictions on GPU OFF, reboot and updates after computation remain unchanged.

## 0.7.754 · GPU verification of the full pool

- Fixed the `GPU SWEEP` timeout: 4 s for test intervals of at least 128 MiB, 1 s for the rest of the queue. Added minimum and maximum times and a count of blocks taking at least 1 s.
- On the Nano A02, 0.7.753 in B stopped at job 15 on timeout, with memory in HOLD and no CPU readback. After physical power-off, 0.7.754 in A passed in 199.787 s. All 3,628 MiB were confirmed, with 58,048 GPU pages and 951,058,432 words verified without differences. VPR, WPR and reserved areas remain excluded.
- All 16 jobs completed, with a 16,384-pixel comparison, 11 blocks and four FP32 probes. One interval exceeded the old deadline by 169 µs. The PC confirmed twice, 51 s apart. The channel was released and LAB closed. The pool remains DMA-pinned until physical power-off.
- Under the whole-warp issue model, FP32 probes give a minimum of 937,462 of 1,085,614 cycles (86.35%) at four 32-thread warps. This inference applies to the probes, with no direct measurement of the 128 units per cycle or simultaneity during RAM accesses.

## 0.7.753 · Exclusive shared-pool sweep

- LAB `GPU SWEEP` and `SWEEP INFO` reserve the pool in 64 KiB pages. The CPU initializes every word, Maxwell inverts it in place, and the CPU compares all words after channel release. VPR, WPR and reserved areas are excluded. This exclusive test is separate from the concurrent CPU allocations in 0.7.752.
- The PC passed 862 checks in 0.7.753 and 871 in 0.7.754 across 52 groups without failures. Reproducible images, words, NVIDIA descriptors and translations, protections, timeouts and negative cases were checked. PC console command selection and offline FECS permission analysis were corrected.

## 0.7.752 · Direct shared RAM use

- LAB `RAM DIRECT` and `DIRECT INFO`, with `PC DIRECT MATCH` verification, test distinct pages of the same pool for CPU and Maxwell.
- The PC passed 851 Python checks and one PowerShell self-test, 852 total. Two builds were identical. Six direct cases cover absent or initial-only GR activity, CPU/GPU corruption and altered mappings. Map, VPR exclusion and USB resume checks also passed.
- On the Nano A02, 0.7.752 was verified in A with automatic LAB USB resume from 0.7.751 in B. VPR verified, 3,628 MiB available. One authenticated 16-job series succeeded. The first result used the kernel buffer, while results and completions 2–16 used shared pages. The GPU pinned 52 low and 56 high pages, 432 KiB total.
- The CPU made 16 allocations and 16 releases, checking 96 KiB cumulatively with an 8 KiB peak. GR was active and completion pending before and after CPU allocation and initial data checks on FP32 jobs 4, 8, 12 and 16, across low and high RAM. All 196,608 pixels and four FP32 jobs verified. `PC DIRECT MATCH` was confirmed twice.
- The channel was released, with zero RAM errors and no faults in five IRQ samples. Four checks over 75 seconds found no remaining CPU pages and 432 KiB DMA still pinned. Software reboot after DMA remains blocked. Measurements do not establish instantaneous occupancy of individual CUDA cores or GPU access to all 3,628 MiB.

## 0.7.751 · VPR reservation through the NVIDIA monitor

- On the eligible A02 profile, the kernel requests a 400 MiB VPR reservation from the NVIDIA monitor once at boot, with VPR empty, CTRL 3 and the GPU isolated in reset. It checks the controller and other reservations twice. Only free blocks outside VPR are recovered, and WPR remains excluded. A stable rejection retains base capacity; an ambiguous outcome blocks additional allocations. Firmware remains unchanged, with no live resizing.
- `RAM FW`, LAB `RAM INFO` and the temporary web map expose reservation diagnostics.
- The PC passed 846 standard checks, including the LAB group repeated after recording the initially missing APP fingerprint. Four files were identical in the second build. TF-A and simulated-register tests reproduced 29 intervals, checked 347,136 translations and exclusion of 102,400 protected pages. The 16 GPU completions were simulated.
- On the Nano A02, 0.7.751 was verified in B, preserving 0.7.750 in A. Reboot and automatic LAB USB resume succeeded. Monitor verified, CTRL 3, result 0. Shared RAM grew from 2,272 to 3,628 MiB (+1,356), comprising 1,594 MiB low and 2,034 MiB high. Exclusions remain 400 MiB VPR, 36 MiB other allocations and alignment, and 32 MiB outside declared banks including 256 KiB WPR. The 16 MiB difference from the 480p model comes from kernel placement and aligned video footprint, 8 MiB each.
- Four idle checks between 22 and 228 seconds found all shared RAM free and zero errors. The WEB RAM map was verified during LAB and returned HTTP 404 on expiry. GPU off.
- In the same boot, LAB USB completed `RAM GPU` with `COMBINED PASS` in 18 minutes 40 seconds. Six passes covered 928,768 pages: 21,768 MiB written and the same amount read back, with zero errors and VPR/WPR excluded. Firmware authentication succeeded and 16 Maxwell jobs completed: twelve 16,384-pixel comparisons and four 1,024-thread FP32 tests.
- During the third pass the CPU verified another 57.75 MiB. The test recorded 755 valid 256-byte samples with GR busy on jobs 1, 4, 8, 12 and 16. The channel was released, GPU was READY and all 3,628 MiB were free again. LAB USB remained active without reboot. The PC confirmed `PC COMBINED MATCH`, recalculated A0DD38B9 and rejected seven inconsistent variants. No kernel changes.
- Sampling confirms overlap with GPU activity without measuring individual CUDA cores. In this test the GPU used separate DMA buffers while stress testing reserved the pool. Direct-use testing is reported under 0.7.752.

## 0.7.750 · Concurrent web and LAB

- On the PC, the local read-only web dashboard can remain active during LAB and LAB USB. `WEB OFF` clears history and web permissions without ending LAB. Esc or `LAB OFF` ends LAB while leaving the dashboard active. `WEB RAM` and `WEB GPU` still require temporary local consent. After reboot, LAB USB may resume with web off.
- The PC passed 817 standard checks including seven coexistence cases, six simulated boots and 17 Edge checks. The second build was identical.
- On the Nano A02, 0.7.750 was transferred through LAB USB, written, read back and booted in A, preserving 0.7.749 in B. LAB USB reconnected automatically and web remained off until enabled locally. Six HTTP reads succeeded, including HTML and metrics. RAM INFO responded between web reads, with both services reporting 2,272 MiB free and zero RAM errors.
- After 60 seconds, `WEB RAM` returned HTTP 404 for the map alone. The dashboard retained 60 samples and LAB still responded at second 239. No coexistence errors were observed at idle with GPU off. Nano tests under GPU load or RAM stress and independent shutdown in both orders remain pending. The PC verified the shutdown sequences.

## 0.7.749 · Shared-memory monitoring

- On the Nano A02, 0.7.749 was installed in B through LAB USB, preserving A. Authenticated reconnection confirmed B after reboot. At idle, RAM INFO and web agreed on 2,272 MiB free, zero errors and a 4 KiB peak. The internal allocator used 252 of 4,096 KiB. `VPR NO LOCK` prevented additional recovery from the window. 3,644 MiB remains a simulated result.
- The real HTML page and 60 valid `/status.json` samples were verified. After expiry `/ram.json` returned HTTP 404 while the dashboard continued responding. Version 0.7.749 requires leaving LAB to use web. Physical load and HDMI rendering were not tested.

- HDMI shows shared-memory usage as a percentage. `RAM USAGE` updates usage, peak and GPU share in KiB. The internal 4 MiB allocator has separate counters. Shared capacity depends on the boot map.
- The bilingual web dashboard and `/status.json` show state, capacity, free space, usage, peak and the split between CPU, GPU-pinned pages and exclusive stress testing. GPU pages are already included in usage. A volatile history holds 60 samples at one per second, with explicit gaps. Averages use valid samples only and `WEB OFF` clears the history. The physical map stays in temporary `WEB RAM` diagnostics.
- LAB `RAM INFO` includes counters when space permits. The PowerShell checker supports `-Ram`. VPR/WPR reservations, allocation and kernel memory footprint remain unchanged. Metrics are never saved to the card.
- On the PC, 810 standard checks passed, including eight monitoring checks, plus six simulated boots, 17 Edge checks at eight widths in two languages, and an identical rebuild. In the model, 432 KiB GPU plus 4 KiB CPU gives 436 KiB used. HTML and JSON agree with a full history and 16 completed simulated jobs. `-FullRam` was not repeated. No Nano installation occurred. HDMI, web, LAB and counts during real calculations remain unverified.

## 0.7.748 · VPR reservation selected at boot

- A separate PC study used an experimental ARM64 ELF. With empty, locked hardware VPR (`CTRL=1`), the prototype reversibly lends up to 368 of the reserved 400 MiB, keeping an experimental 32 MiB minimum. The model reaches 4,012 MiB at 480p and 4,004 MiB at 1080p, then returns to 3,644 and 3,636 MiB. With the 16 MiB tail occupied it retains 48 MiB.
- Tests verified 41,402 plans, allocation and zeroing of 94,208 pages, and two sessions of 16 simulated Maxwell jobs with adjacent CPU writes. Return is refused with 432 KiB still pinned; protection changes isolate the pool. The comparison covered 101 R32.7.1 and 11 TF-A v2.4 files, compiled NVIDIA routines, and simulated 8,192 Linux masks and 8,372 TF-A configurations and transitions. Public firmware requires `CTRL=3` and GPU reset for resizing. The result requires independent verification beyond the notification.
- After host memory exhaustion, tests passed sequentially in seven groups including six boot simulations. The general suite was not rerun. All four installable artifacts retain the full reservation unchanged. No Nano update or test occurred. Real firmware, registers, DMA, GPU page return and suspension timings remain unverified.

- The kernel selects one contiguous 400 MiB reservation in the 1,792 MiB VPR window after Device Tree and controller exclusions. It retains it for the session. Hardware VPR must be inactive and locked against secure writes too, with no live reprogramming or resizing. Failed checks prevent new grants. If protection changes during use, requests stop and pinned DMA buffers are retained. `RAM VPR` and `WEB RAM` diagnostics were independently checked. Static comparison covers 92 NVIDIA T210 R32.7.1 files.
- On the PC, with identical maps, the model grows from 2,560 MiB to 3,644 MiB at 480p and 3,636 MiB at 1080p. With VPR control 3, both versions retain 2,272 MiB. Gain depends on the map. Across 183,172 geometries and 366 representative ARM64 runs, it ranges from 620 to 1,112 MiB and exceeds 1 GiB in 146,308 cases. The 400 MiB remains excluded.
- The general suite passed 800 checks and two builds were identical. Tests verified 344 placements, 351,232 recovered pages at 480p and 102,400 excluded reservation pages. Six passes over 3,644 and 2,272 MiB confirmed zeroing and reuse. Sixteen simulated GPU jobs use separate buffers during scans; two further sessions of 16 use new and high pages with CPU activity. The moved-reservation boundary test passed. The 720p framebuffer simulator was corrected and tests repeated.
- No Nano or physical media were accessed. The VPR control value, actual capacity and DMA with a real GM20B remain to be verified.

## 0.7.747 · Automatic shared-memory recovery

- At each boot the kernel validates the Device Tree, WPR, reservations and stable VPR lock. It excludes every possible placement of the 400 MiB video reservation and recovers only fully free 4 MiB blocks. Uncertain protection prevents recovery. If the map changes, it stops and quarantines published DMA pages. `RAM VPR` and the `vprPolicy` and `recoveredKiB` fields of `WEB RAM` provide diagnostics.
- In the A02 PC model, the pool grows from 2,272 to 2,560 MiB, recovering 288 MiB depending on the boot map. The suite passed 800 checks. Six passes wrote and verified 15 GiB per direction, followed by zero readback and reuse. Saturation of 655,360 pages, two sessions of 16 simulated GPU jobs with CPU activity, NVIDIA PTE encoding checks, six boots and ten maps passed. Two builds were identical.
- The suite's APP ordering and hash, test reservation setup and final-pass check were corrected, then tests passed on repetition. No Nano update or test was performed. VPR lock, actual gain and CPU/GPU operation remain to be verified on hardware. Active CUDA cores were not measured.
- A separate PC study examined the excluded 1,536 MiB against 85 NVIDIA and Linux R32.7.1 files. Isolated prototypes recover another 6 MiB with 2 MiB blocks and no new metadata, or 8,692 KiB at 480p and 9,972 KiB at 1080p with guarded 4 KiB pages, using 20 or 24 KiB more internal memory. A one-byte reservation shifted the simulated base by 4 MiB.
- Six passes over the additional pages, 128 simulated GPU jobs, and translation, overlap and block checks passed. The test bench corrected overlapping exclusions counted twice and an address on a guard page. Current inventory rejects both experimental layouts. More than 1 GiB further remains hypothetical and requires a maximum VPR reservation binding all clients. Integration needs updated validation, page precision in the console, the full suite and Nano testing. The build remains at 2,560 MiB in the model.

## 0.7.746 · Shared CPU and GM20B memory

- In the A02 model, the kernel verifies 238 MiB of low and 2,034 MiB of high memory at each boot, totaling 2,272 MiB beyond the internal 4 MiB pool. It preserves MC, WPR, video and firmware reservations and the VPR window. Comparison with 55 NVIDIA R32.7.1 files guided Maxwell address and permission encoding.
- The driver pins 432 KiB from the pool for the simulated series and maps only assigned buffers. `RAM SHARE` and `WEB RAM` show pinned capacity. The exclusive `RAM GPU` test uses separate private buffers and requires a free pool. The internal frame copy was reduced to keep the resident image within 6 MiB.
- On the PC, 789 base checks, targeted tests and comparison of two identical builds passed. Six full passes verified zeroing and pool reuse. Two series of 16 jobs used shared pages with CPU activity. Two further series concentrated buffers in one bank each. AArch64 encoding was checked for every page with simulated allocations.
- A lost CPU translation during a job and two simulator limitations were corrected. Negative tests block submissions and page reuse after anomalies. GPU, DMA and engine occupancy are simulated. No Nano update or test was performed. Actual capacity, transfer coherence, results and concurrency remain unverified. The 128 physical cores were not measured.

## 0.7.745 · High memory for the CPU

- The kernel automatically enables verified 4 KiB pages in high memory, including beyond 1 GiB and in separate ranges. The 4 MiB base pool, boot and firmware reservations, and GPU and DMA areas remain distinct. MMU and T210 controller reservation checks block the pool on inconsistencies. Variable capacity is shown in the console, web, LAB and stress tests. Web page size handling was also corrected.
- On the PC, 751 general and 21 additional checks passed with a reproducible build. The A02 model with 4,064 MiB declared enabled 2,034 MiB of additional memory using 136 KiB of base-pool metadata. Six passes over 520,704 pages transferred 12,496,896 KiB per direction, with final zero verification and reuse. Sixteen simulated GPU jobs completed.
- The 2 GiB allocation limit on an artificial bank and fragmentation, alias, table exhaustion and boot checks passed. The NVIDIA R32.7.1 comparison covers 21 registers in addition to WPR across 30 files. Nano testing is deferred. Actual availability, MC reads, boot times, synchronous zeroing cost and stress with the real GPU still need measurement.
- A later PC study with the kernel unchanged verified six passes over 60,928 candidate low-memory pages, totaling 238 MiB outside the VPR window. Together with 2,034 MiB of high memory, this could provide 2,272 MiB of additional memory. A separate 1080p test alternated CPU access and 16 simulated GPU jobs. Low memory remains disabled in production.
- All 23 comparison and model checks across 46 NVIDIA files and 16 AArch64 checks passed. The 1,792 MiB VPR window can accommodate the 400 MiB request, but remains excluded until page ownership and firmware coordination are demonstrated. A separate pool, DMA and four-core invalidation still need work. The actual map and Nano operation remain unverified.
- The PC build fixes inventory and LAB `RAM INFO` above 2 GiB by checking zones separately. `extraLowKiB` is part of `extraKiB`; `WEB RAM` also checks boundaries and reservations. Older reports without the new field remain limited to high memory. Six-pass coverage uses 64-bit arithmetic, fixing overflow reproduced at 2,796,204 KiB.
- The final suite passed 779 checks and two builds were identical. The initial LAB check rejected the old APP image; the regenerated package passed. Nine synthetic capacities up to 4 GiB and the 2,272 MiB report were verified. Six full passes covered the 2,034 MiB high zone. The 238 MiB low zone was tested separately in emulation and remains disabled.
- Two simulated series of 16 GPU jobs reused 1,712 KiB of the base pool alongside 352 KiB static allocation, preserving the high CPU page. CPU and GPU share LPDDR4. Values depend on context and are simulated. No Nano update or test was performed.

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
