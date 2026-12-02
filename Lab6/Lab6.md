---
title: 'Lab 6: NTN Initial Access and RRC Connection Setup'

---

## Goal

In Lab 5, the UE accessed a terrestrial band 78 cell. In this lab, the cell is reached through a **transparent LEO satellite** simulated by the OAI RFsimulator channel model, so every downlink and uplink signal experiences a long, time-varying propagation delay and a large Doppler shift.

I ran the OAI gNB (`gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf`), the T-tracer recorder, and the NR UE in band 254, and collected three files from the same run: `Lab6-NTN-ue.log`, `Lab6-NTN-gnb.log`, and `Lab6-NTN-macnr.pcap`. I then used them to follow the UE from initial synchronization through MIB/SIB1/SIB19, the 4-step Random Access procedure, and RRC Setup, until `RRC_CONNECTED`.

The gNB command was the one given in the lab guide, except that the PLMN, TAC, and AMF address were changed to match my local OAI CN5G (`mcc 001`, `mnc 01`, `tracking_area_code 1`, AMF `192.168.70.132`). The gNB completed NG Setup with this core (`Received NGSetupResponse from AMF`). The UE command was used exactly as given.

All values, line numbers, and frame numbers below come from my own run.


## Task 1 — LEO Channel and Initial Synchronization

![image](images/task1-leo-sync.png)

| Item | Observed Value |
| --- | --- |
| Satellite orbit height | 600 km |
| Configured propagation delay | 20 ms (153,600 samples at 7.68 Msps) |
| Observed downlink delay | 18.851437 ms |
| Observed DL Doppler shift | 57.341441 kHz |
| PCI | 0 |

**Questions:**

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?

   **Ans：** `propagation delay 20.000000 ms, 153600 samples` is the **fixed delay configured in RFsimulator** (`--rfsimulator.prop_delay 20`). RFsimulator converts it into a constant sample offset (20 ms × 7.68 Msps = 153,600 samples). It is only a static setting. The first `Downlink delay 18.851437 ms` is the **instantaneous delay calculated by the `SAT_LEO_TRANS` channel model** from the satellite's current position on its 600 km orbit. Because the satellite is **transparent**, this is the whole downlink path: gNB → satellite (feeder link) plus satellite → UE (service link). In the simulation, the gNB and the UE are at the same ground point, so the delay equals twice the slant range. The satellite position in my UE log, `Position = (0, -2825758, 6380139)`, gives a slant range of about 2,825.8 km, and 2 × 2,825.8 km / c ≈ 18.851 ms, which matches the logged value. The two values differ because the configured value is a static setting, while the real slant range changes all the time as the LEO satellite moves. The delay keeps changing in my log: 18.851 ms → 18.805 ms → 18.759 ms → 18.713 ms (lines 71, 133, 135, 137). It decreases by about 46 µs per second, which is the same drift that SIB19 later reports (`ta-CommonDrift`, −46.09 µs/s).

2. Which line proves that the UE successfully found and synchronized with the cell?

   **Ans：** Line 82, `[PHY] Initial sync successful, PCI: 0`. Just before it, the UE log shows `Initial sync: pbch decoded sucessfully, ssb index 0` and `Measured Carrier Frequency offset 57340 Hz`, which matches the `--initial-fo 57340` value that the UE pre-compensates and the 57.34 kHz Doppler shift of the channel model. So the UE detected the PSS/SSS, decoded the PBCH even with an 18.85 ms delay and a 57.34 kHz Doppler shift, and identified the cell as PCI 0.


## Task 2 — NR and NTN System Information

### Step 1: MIB and SIB1

![image](images/task2-mib.png)

![image](images/task2-sib1.png)

| Field | Value |
| --- | --- |
| MIB frame number | 1 |
| MIB transport channel | BCH |
| SIB1 frame number | 2 |
| SIB1 transport channel | DL-SCH (BCCH on DL-SCH, SI-RNTI) |
| SIB1 trackingAreaCode | `000001` (TAC = 1) |

The MIB in frame 1 contains `subCarrierSpacingCommon: scs15or60`, `ssb-SubcarrierOffset: 0`, `controlResourceSetZero: 2`, `searchSpaceZero: 2`, and `cellBarred: notBarred`. The SIB1 in frame 2 contains PLMN `001/01`, `trackingAreaCode: 000001`, and `cellIdentity` 12345678. These are the same values configured on the gNB command line.

**Questions:**

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?

   **Ans：** MIB and SIB1 are **broadcast** system information, not messages addressed to one UE. The gNB does not know when a UE will power on or arrive in the cell, so it sends them periodically. The MIB is sent on the PBCH with every SSB (80 ms TTI with repetitions). SIB1 is sent on the PDSCH with a 160 ms period plus repetitions. Any UE can therefore synchronize and read them at any time, and a UE that misses one copy can use the next. In my capture, the filter matched 73,963 MIB packets and 73,963 SIB1 packets.

2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?

   **Ans：** NTN uses the same NR access procedure, so the UE needs the same basic configuration. The MIB gives the SFN and the location of CORESET#0/SearchSpace#0, and without them the UE cannot even find the PDCCH that schedules SIB1. SIB1 gives the PLMN and TAC, the cell selection parameters, the scheduling of other SIBs (including SIB19), and `servingCellConfigCommon`, which contains the RACH configuration, the initial BWP, and the uplink frequency. Without SIB1, the UE would not know where to find SIB19 or how and where to send PRACH. In my UE log, `SIB1 decoded` (line 89) comes before `Found SIB19` (line 97) and before the first PRACH (line 107).

### Step 2: SIB19

![image](images/task2-sib19-wireshark.png)

| Field | Value |
| --- | --- |
| SIB19 frame number | 18 |
| Transport channel | DL-SCH (`systemInformation` on BCCH, SI-RNTI) |
| ntn-UlSyncValidityDuration-r17 | s5 (5 s) |
| cellSpecificKoffset-r17 | 40 |
| ta-Common-r17 | 4627000 |
| ta-CommonDrift-r17 | −230000 |
| ephemerisInfo-r17 type | positionVelocity-r17 |

The ephemeris in frame 18 was `positionX/Y/Z = 0 / −2166908 / 4910784` and `velocityVX/VY/VZ = 0 / 115246 / 50853` (encoded values).

![image](images/task2-sib19-uelog.png)

**Questions:**

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?

   **Ans：** MIB and SIB1 describe the **cell** (timing, PDCCH location, PLMN/TAC, RACH configuration, BWP). SIB19 describes the **satellite and the NTN link**. It provides the satellite ephemeris (position and velocity), the common timing advance (`ta-Common`) and its drift and drift variation, the scheduling offset `cellSpecificKoffset`, and the uplink sync validity duration (`ntn-UlSyncValidityDuration`, which starts timer T430). A terrestrial cell does not need any of these because its delay is small and its Doppler shift is negligible.

2. Why does an NTN UE need timing/drift and satellite position/velocity information?

   **Ans：** The round-trip delay to a LEO satellite is tens of milliseconds, which is far beyond what a normal NR timing advance can correct. The satellite also moves at about 7.5 km/s, so the delay and the Doppler shift change continuously. Before sending PRACH, the UE must pre-compensate its uplink timing and frequency itself:
   - **Timing:** The UE's total timing advance has two parts. The **common TA** from SIB19 (`N_Common_Ta` 18.83 ms) covers the round trip of the feeder link (gNB ↔ satellite). The **UE-specific TA** covers the round trip of the service link (satellite ↔ UE), and the UE calculates it itself from the satellite ephemeris and its own position. In my log, the sum is `timing_advance_ntn: 289130 samples` = 289130 / 7.68 Msps ≈ 37.65 ms. This is about 2 × 18.85 ms, the full round trip of the downlink delay from Task 1. Because the feeder link and the service link have about the same length in this simulation, each part is about 18.8 ms. The drift (−46.09 µs/s) and drift variation let the UE keep this value up to date without decoding SIB19 again.
   - **Frequency:** The satellite velocity gives the Doppler shift. The UE log shows `DL Doppler shift: 57.341145kHz` and `UL Doppler shift: 37.211896kHz`, which the UE uses to correct its receive frequency and to pre-shift its transmit frequency. The ratio 37.21 / 57.34 ≈ 0.649 equals the ratio of the UL and DL carrier frequencies (1614.9 MHz / 2488.4 MHz), because the Doppler shift is proportional to the carrier frequency.

   Without this pre-compensation, the PRACH would arrive at the gNB far outside the expected window, and the gNB could not detect it.

3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?

   **Ans：** Yes. Wireshark shows `cellSpecificKoffset-r17: 40` in frame 18, and the UE log shows `k_offset: 40ms` (line 103). With 15 kHz SCS, one slot is 1 ms, so 40 slots = 40 ms. The other SIB19 fields also agree with the values the UE calculated, after converting them with the units defined in TS 38.331:

   | SIB19 field (frame 18) | Unit (TS 38.331) | Converted value | UE log |
   | --- | --- | --- | --- |
   | `cellSpecificKoffset-r17: 40` | 1 slot | 40 slots = 40 ms (15 kHz SCS) | `k_offset: 40ms` (line 103) |
   | `ta-Common-r17: 4627000` | 4.072×10⁻³ µs | 4627000 × 4.072×10⁻³ µs ≈ 18.841 ms | `N_Common_Ta: 18.825626ms` (line 103) |
   | `ta-CommonDrift-r17: -230000` | 0.2×10⁻³ µs/s | −230000 × 0.2×10⁻³ µs/s ≈ −46.0 µs/s | `drift: -46.086200µs/s` (line 103) |
   | `ntn-UlSyncValidityDuration-r17: s5` | — | 5 s | `val430:5 s, T430:5000 ms` |
   | `positionX/Y/Z-r17: 0 / -2166908 / 4910784` | 1.3 m | (0, −2,816,980, 6,384,019) m → orbital radius ≈ 6,977.9 km | `Satellite orbital radius 6977899 m` |
   | `velocityVX/VY/VZ-r17: 0 / 115246 / 50853` | 0.06 m/s | (0, 6,914.8, 3,051.2) m/s → speed ≈ 7,558.0 m/s | `Satellite velocity 7557.95 m/s` |

   The converted values match the UE log almost exactly. The differences are very small: about 15 µs for the common TA (consistent with the −46 µs/s drift accumulating for about 0.3 s) and about 0.09 µs/s for the drift. This proves that the UE actually decoded the SIB19 that the gNB broadcast and applied its NTN parameters to its own timing and frequency. The UE uses `k_offset` to delay uplink transmissions such as Msg3, as shown in Task 5.


## Task 3 — Random Access

### Step 1: Msg1 PRACH

![image](images/task3-prach-uelog.png)

| Field | Value |
| --- | --- |
| Number of PRACH transmissions in UE log | 2 (113.4 with preamble 34, and 127.4 with preamble 13) |
| Successful-chain PRACH frame.slot | 127.4 |
| Successful-chain preambleIndex | 13 |

![image](images/task3-prach-wireshark.png)

| Field | Value |
| --- | --- |
| PRACH tracer frame number | 7037 |
| RAPID | 13 |
| RACH Attempt Number | 0 |

**Questions:**

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?

   **Ans：** The second PRACH, `preambleIndex = 13` at frame.slot 127.4 (line 111), matches `RAPID: 13` in tracer frame 7037. The gNB log also detected preamble 13 in the same slot, 127.4. This shows that the second transmission is the one the gNB actually received. It starts the successful chain: the RAR in frame 7038 answers RAPID 13, and the UE log says `Found RAR with the intended RAPID 13` (line 115). It also shows that the UE's NTN timing pre-compensation was good enough: the gNB measured a delay of only `1` (an estimated distance of 78.1 m) even though the real round trip is about 37.6 ms.

2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?

   **Ans：** No. The UE log line `PRACH [UE 0] in frame.slot 113.4 ... preambleIndex = 34` shows that the UE did generate and transmit the first preamble. The gNB tracer only records preambles that the gNB **detected**. An undetected preamble leaves no trace on the gNB side. In my run, the first attempt was followed by `Response window timer expired, RAR reception failed` (line 108). So the gNB either did not detect preamble 34 or did not respond in time, for example because the UE's uplink timing/frequency compensation was not yet accurate enough or because the preamble arrived outside the gNB's detection window. The UE then retried with a new random preamble (13) and succeeded. The missing RAPID therefore means "not detected or not answered", not "never sent".

### Step 2: Msg2 RAR

![image](images/task3-rar.png)

| Field | Value |
| --- | --- |
| RAR frame number | 7038 |
| RA-RNTI | 65 (0x0041) |
| RAPID | 13 |
| Timing Advance | 1 |
| Temporary C-RNTI | 0xf782 (63362) |

The RAR was sent at SFN.slot 128.1. It also contains a Backoff Indicator subPDU (`BI=0`, 5 ms) and the Msg3 UL grant (`Msg3 PUSCH frequency resource allocation: 175`, `MCS: 1`, `TPC: 0 dB`).

**Questions:**

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?

   **Ans：** Yes. The RAR RAPID is 13, which is the same as the successful `preambleIndex = 13` (UE log line 111) and the tracer RAPID 13 (frame 7037). The RA-RNTI 0x41 is derived from the PRACH occasion that the UE used. The UE log shows `[RA-RNTI 0041] Got RAPID RAR subPDU` and `Found RAR with the intended RAPID 13` (lines 113–115). This shows that this RAR answers the UE's own preamble. The UE therefore accepts its Timing Advance, Temporary C-RNTI, and UL grant, and moves on to Msg3. If the RAPID had not matched, the UE would ignore the RAR and keep waiting or retry.

2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?

   **Ans：** At this point, the gNB knows only that some UE sent preamble 13. The Temporary C-RNTI (0xf782) is a temporary MAC identity that the gNB gives this UE, so that it can address the UE on the PDCCH. The gNB scrambles the Msg3 grant and the Msg4 DCI with it. After contention resolution succeeds, the same value becomes the UE's C-RNTI. The same RNTI should appear again in the **Msg3 RRCSetupRequest** (frame 7045, Context RNTI 0xf782), in **Msg4 RRCSetup** (frame 7046), and in **RRCSetupComplete** (frame 7060). The UE log uses it as well: `RNTI 0xf782 ... Received NR_RRCSetup`.


## Task 4 — RRC Connection Setup

### Step 1: Msg3 RRCSetupRequest

![image](images/task4-rrcsetuprequest.png)

| Field | Value |
| --- | --- |
| RRCSetupRequest frame number | 7045 |
| Context RNTI | 0xf782 (63362) |
| ue-Identity type | randomValue (`ebc19564ae`) |
| establishmentCause | mo-Signalling |

The message was carried on UL-SCH in LCID 52 (CCCH, 48 bits) at SFN.slot 132.9.

**Questions:**

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?

   **Ans：** Yes. Both are 0xf782 (63362). This shows that Msg3 was sent on the uplink grant from the RAR in frame 7038, which was addressed to the Temporary C-RNTI. The RRCSetupRequest therefore belongs to the same Random Access chain (preamble 13 → RAR → Msg3). The gNB log confirms the same chain: `UE f782: Msg3 scheduled at 132.9` and `Received SDU for CCCH length 6 for UE f782`.

2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?

   **Ans：** No. `RRCSetupRequest` is only the UE's **request**. At that point, contention is not resolved yet: another UE could have picked the same preamble and sent its own Msg3 on the same grant. The gNB has also not yet created the UE context, SRB1, or the cell group configuration. The connection is set up only after the gNB sends **RRCSetup** with Contention Resolution (Msg4), the UE applies it and enters RRC_CONNECTED, and the UE confirms with **RRCSetupComplete** on SRB1.

### Step 2: Msg4 RRCSetup

![image](images/task4-rrcsetup.png)

| Field | Value |
| --- | --- |
| RRCSetup frame number | 7046 |
| Context RNTI | 0xf782 (63362) |
| rrc-TransactionIdentifier | 1 |
| Contention Resolution present | Yes (`UE Contention Resolution Identity: 1ebc19564ae6`) |
| SRB identity | 1 |

**Questions:**

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?

   **Ans：** It is sent **from the gNB to the UE** (`Direction: Downlink`, DL-SCH, DL-CCCH on SRB0). It is **Msg4**, the last step of 4-step contention-based Random Access. It does two jobs at once: it resolves contention, and it delivers the RRC Setup that answers the UE's Msg3. The UE log line 117, `4-Step RA procedure succeeded. CBRA: Contention Resolution is successful.`, is followed directly by line 118, `Received NR_RRCSetup`.

2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?

   **Ans：**
   - **Contention Resolution (MAC CE):** `UE Contention Resolution Identity: 1ebc19564ae6` echoes the first 48 bits of the UE's Msg3 (the CCCH SDU, which contains the random value `ebc19564ae`). The UE compares it with what it sent. Because it matches, this UE wins the contention, and the Temporary C-RNTI 0xf782 becomes its C-RNTI. The **Random Access procedure is completed** here.
   - **RRCSetup:** `radioBearerConfig` → `srb-ToAddModList` adds **SRB1** (`srb-Identity: 1`), the dedicated signaling bearer that later carries RRCSetupComplete and NAS messages. `masterCellGroup` gives the UE its dedicated RLC/MAC/PHY configuration (the logical channel for SRB1, scheduling request, PUCCH/PUSCH/PDSCH settings, and so on). The gNB is **configuring the UE's dedicated RRC connection**.

### Step 3: RRCSetupComplete

![image](images/task4-rrcsetupcomplete.png)

| Field | Value |
| --- | --- |
| RRCSetupComplete frame number | 7060 |
| Context RNTI | 0xf782 (63362) |
| rrc-TransactionIdentifier | 1 |
| selectedPLMN-Identity | 1 |

`selectedPLMN-Identity` is not the PLMN value itself. It is an index, starting from 1, into `plmn-IdentityInfoList` in SIB1. The value `1` therefore means that the UE selected the first PLMN broadcast in SIB1 (frame 2), which is 001/01.

The packet is `MAC-NR UL-SCH (LCID:1 ...)` → `RLC-NR [UL] [AM] SRB:1` → `PDCP-NR (Configuration: SRB-1, direction=Uplink, plane=Signalling)` → `UL-DCCH-Message` → `rrcSetupComplete`. It also carries a `dedicatedNAS-Message` containing a 5GMM **Registration request**.

**Questions:**

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?

   **Ans：** Yes. The RNTI is 0xf782, the same as the RAR Temporary C-RNTI (frame 7038), Msg3 (frame 7045), and RRCSetup (frame 7046). The `rrc-TransactionIdentifier` is 1, the same as in RRCSetup. This proves that the message is this UE's response to that exact RRCSetup. It also shows that the UE applied the configuration, because the message travels on the newly created **SRB1** (UL-DCCH, RLC AM, PDCP) instead of SRB0/CCCH.

2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

   **Ans：** It completes the **RRC Connection Setup** procedure. The gNB log shows `Received RRCSetupComplete (RRC_CONNECTED reached)`. It does **not** mean that 5GC Registration is complete. The `dedicatedNAS-Message` only carries the first NAS message, the **Registration Request**, which the gNB forwards to the AMF in an NGAP Initial UE Message. Registration still needs authentication, NAS Security Mode, the initial context setup, and finally Registration Accept/Complete. In my run, it actually failed: the Registration Request in frame 7060 uses SUCI MCC 208 / MNC 99, but my core is PLMN 001/01, so the AMF answered `Registration reject (PLMN not allowed)` in frame 7070. The UE still reached RRC_CONNECTED, which shows that RRCSetupComplete and Registration are separate procedures. In Lab 5, Registration went on to authentication and security instead (frames 586–676).

### Step 4: Confirm the RRC state

![image](images/task4-rrc-state.png)

| Log line | Line number |
| --- | --- |
| `4-Step RA procedure succeeded` | 117 |
| `Received NR_RRCSetup` | 118 |
| `State = NR_RRC_CONNECTED` | 121 |
| `Generating RRCSetupComplete` | 123 |

**Questions:**

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?

   **Ans：** This line is a **MAC-layer** event. It only means that contention resolution in Msg4 matched, so the UE has a valid C-RNTI and uplink timing. The **RRC layer** still has to decode and apply the RRCSetup carried with it (SRB1 and masterCellGroup), change state, and send RRCSetupComplete. Any of these steps could still fail, for example if the RRCSetup cannot be decoded or the configuration is rejected. Lines 118, 121, and 123 are therefore needed as extra evidence.

2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?

   **Ans：** It proves that the UE's RRC layer applied the RRCSetup and moved from RRC_IDLE to **RRC_CONNECTED**. The UE now has a dedicated RRC connection with the gNB, an assigned C-RNTI (0xf782), and SRB1 for signaling. The gNB agrees: `Received RRCSetupComplete (RRC_CONNECTED reached)`. It does **not** prove that 5GC Registration or PDU Session establishment is complete. Those are NAS procedures with the AMF/SMF that run on top of the RRC connection after this point. My run shows this directly: the UE was `NR_RRC_CONNECTED`, but the AMF rejected its registration with `PLMN not allowed` (frame 7070).


## Task 5 — The Complete NTN Procedure, Compared With Terrestrial NR

### Step 1: NTN initial access MSC

![image](images/task5-msc.png)

The UE enters `NR_RRC_CONNECTED` when it applies RRCSetup (line 121) and then sends RRCSetupComplete (line 123), as specified in TS 38.331. The gNB treats the UE as connected when RRCSetupComplete arrives.

Mermaid source for the same diagram:

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE,gNB: LEO channel SAT_LEO_TRANS, orbit 600 km (UE log 44)<br/>prop_delay 20 ms (UE log 51)<br/>DL delay 18.85 ms, Doppler 57.34 kHz (UE log 71)
    Note over UE: Cell Search / Initial Synchronization<br/>Initial sync successful, PCI 0 (UE log 82)
    gNB-->>UE: MIB on BCH (frame 1)
    gNB-->>UE: SIB1 on DL-SCH (frame 2, UE log 89)
    gNB-->>UE: SIB19 ntn-Config-r17 (frame 18, UE log 97)
    Note over UE: NTN pre-compensation: k_offset 40 ms,<br/>timing_advance_ntn 289130 samples (UE log 103)
    UE-xgNB: Msg1 PRACH preamble 34 @113.4 (UE log 107), no RAR (UE log 108)
    UE->>gNB: Msg1 PRACH preamble 13 @127.4 (UE log 111, frame 7037)
    gNB-->>UE: Msg2 RAR RAPID 13, TA 1, TC-RNTI 0xf782 @128.1 (frame 7038, UE log 112-115)
    Note over UE,gNB: Msg3 delayed by K2 + Δ + K_offset (40 slots)
    UE->>gNB: Msg3 RRCSetupRequest @132.9 (frame 7045, UE log 116)
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution (frame 7046, UE log 117-118)
    Note over UE: State = NR_RRC_CONNECTED (UE log 121)
    UE->>gNB: RRCSetupComplete on SRB1 (frame 7060, UE log 123)
    Note over gNB: RRC_CONNECTED reached (gNB log 320)
```

### Step 2: Comparison with the terrestrial procedure (Lab 5)

The Lab 5 chart (my Lab 5 MSC, band 78 rfsim) and the Lab 6 chart, side by side:

<table>
<tr><th>Lab 5 (terrestrial, band 78)</th><th>Lab 6 (NTN LEO, band 254)</th></tr>
<tr><td><img src="images/task5-lab5-msc.png" width="480"></td><td><img src="images/task5-msc.png" width="480"></td></tr>
</table>

The Lab 5 column uses the evidence from my Lab 5 report (`Lab5-ue.log`, `Lab5-gnb.log`, `Lab5.pcap`).

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | My Lab 6 evidence |
| --- | --- | --- | --- | --- |
| Cell and numerology | Band n78, SSB at 3619.20 MHz, 30 kHz SCS (0.5 ms slot), 106 PRB, TDD | Band 254, 15 kHz SCS (1 ms slot), 25 PRB | **Different** (parameters only) | gNB config `gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf`. MIB `scs15or60` (frame 1) vs. Lab 5 MIB `scs30or120` (frame 2) |
| Message sequence and message names | MIB/SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup + Contention Resolution → RRCSetupComplete. Frames 489 → 490 → 491 → 492 → 498, UE log lines 81, 85, 86, 87/88, 93 | Same messages in the same order, with SIB19 added to the system information | **Same** | Frames 7037 → 7038 → 7045 → 7046 → 7060. UE log lines 111, 115, 116, 117/118, 123 |
| System information the UE must read | MIB (frame 2) + SIB1 (frame 1) only | MIB + SIB1 + **SIB19** (`ntn-Config-r17`: ephemeris, ta-Common, drift, Koffset, validity) | **Different** | MIB frame 1, SIB1 frame 2, SIB19 frame 18. UE log `Found SIB19` (line 97) |
| Timing relationship between Msg2 and Msg3 | Msg3 at slot n + K2 + Δ. RAR at 554.10, Msg3 at 554.19 = **9 slots (4.5 ms)** (`Msg3 scheduled at 554.19`, Lab 5 gNB log 189) | Msg3 at slot n + K2 + Δ + **K_offset**. RAR at 128.1, Msg3 at 132.9 = **48 slots (48 ms)**, of which 40 slots come from K_offset | **Different** | `cellSpecificKoffset-r17: 40` (frame 18), `k_offset: 40ms` (UE log 103), RAR @128.1 (frame 7038), `Msg3 scheduled at 132.9` (gNB log 304), `RA-Msg3 transmitted` [132.9] (UE log 116) |
| Number of Msg1 transmissions | **1**: preamble 16 at 553.19 was answered directly (Lab 5 UE log 81, RAPID 16 in frame 489) | **2**: preamble 34 at 113.4 got no RAR, preamble 13 at 127.4 succeeded | **Different** (in this run) | UE log lines 107, 108, 111. Only RAPID 13 in the tracer (frame 7037) |
| Source of the timing advance | Only the RAR Timing Advance Command, measured by the gNB from the preamble. RFsimulator has no delay, so RAR `TA = 0` (frame 490) and `estimated distance 0.0 [m]` (Lab 5 gNB log 190) | Mostly **UE pre-compensation** from SIB19 and the ephemeris: `timing_advance_ntn: 289130 samples` ≈ 37.65 ms. The RAR only corrects the small residual error (TA = 1) | **Different** | UE log line 103. RAR `Timing Advance: 1` (frame 7038). gNB log `delay 1`, `estimated distance 78.1 [m]` |
| Final RRC state | RRC_CONNECTED (Lab 5 UE log 90, gNB log 205) | RRC_CONNECTED | **Same** | `State = NR_RRC_CONNECTED` (UE log 121). gNB log `RRC_CONNECTED reached` (line 320) |
| What happens after RRCSetupComplete (NAS, outside this lab) | Registration continues with authentication and security (Lab 5 PCAP frames 586–676) | AMF answers `Registration reject`, 5GMM cause **PLMN not allowed (11)** (frame 7070). The UE's SUCI uses MCC 208 / MNC 99, but my core is PLMN 001/01 | **Different** (core configuration, not NTN) | Frame 7060 SUCI `MCC 208, MNC 99`. Frame 7070 `DL Information Transfer, Registration reject (PLMN not allowed)` |

### Step 3: Protocol differences vs. parameter differences

1. Which rows are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel?

   **Ans：**
   - **Cell and numerology — a parameter difference.** Band 254 with 15 kHz SCS instead of n78 with 30 kHz SCS only changes slot length and resource sizes, not the procedure.
   - **Message sequence — no difference.** The same Msg1–Msg4 and RRCSetupComplete messages, with the same names and directions, appear in both labs.
   - **System information — a procedure difference.** An NTN UE has to acquire and apply an extra SIB (SIB19), and it cannot transmit PRACH until it has done so. Terrestrial access has no such step.
   - **Msg2→Msg3 timing — a parameter/timing difference.** The scheduling rule is the same. NTN only adds the broadcast constant `K_offset` (40 slots) to absorb the long round trip.
   - **Number of Msg1 transmissions — a channel/run-time difference, not a protocol difference.** Preamble retransmission with a new preamble is the normal RA procedure in both cases. My first preamble was simply not answered under the satellite channel conditions of this run.
   - **Source of the timing advance — a procedure difference.** In NTN, the UE has to calculate and apply its own timing advance (and Doppler pre-compensation) from SIB19 and the ephemeris before Msg1. The RAR TA only corrects the residual error. Terrestrial access relies entirely on the RAR TA.
   - **Final RRC state — no difference.** Both labs end in the same RRC_CONNECTED state.
   - **After RRCSetupComplete — a core-configuration difference, not an NTN difference.** The Registration reject in Lab 6 comes from the PLMN mismatch between the UE SUCI (208/99) and my core (001/01). It happens at the NAS layer, after the RRC procedure that this lab compares.

2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

   **Ans：** Yes, the RRC state has the same meaning in both labs. In each case, it proves that the 4-step RA succeeded, the UE got a C-RNTI, the gNB's RRCSetup was applied (SRB1 and masterCellGroup), and the UE has a dedicated RRC connection with the gNB. In neither case does it prove that 5GC Registration, NAS security, or a PDU session is complete. Those NAS procedures only start with the Registration Request inside RRCSetupComplete. The only extra point for NTN is that the UE's uplink synchronization depends on the SIB19 information, which stays valid only for `ntn-UlSyncValidityDuration` (5 s, timer T430). A connected NTN UE must keep re-reading SIB19 and updating its TA and Doppler compensation to stay synchronized, which a terrestrial UE does not need to do.


## Summary

In this lab, I ran an OAI NTN setup in band 254 with RFsimulator and the `SAT_LEO_TRANS` channel model (600 km orbit, 20 ms configured delay). The UE saw a downlink delay of 18.85 ms and a Doppler shift of 57.34 kHz, and it still synchronized to PCI 0 by using its initial frequency offset compensation of 57,340 Hz.

From the UE log and a T-tracer MAC-NR PCAP of the same run, I followed the full initial access:
- **System information:** MIB (frame 1, BCH), SIB1 (frame 2, DL-SCH, TAC 1), and **SIB19** (frame 18) with `cellSpecificKoffset-r17 = 40`, `ta-Common-r17 = 4627000`, `ta-CommonDrift-r17 = −230000`, and a `positionVelocity-r17` ephemeris. The UE applied it as `k_offset: 40ms`, `N_Common_Ta: 18.825626ms`, `drift: −46.0862µs/s`, and `timing_advance_ntn: 289130 samples`.
- **Random Access:** The first preamble (34) got no RAR. The second preamble (13) was detected (frame 7037) and answered by the RAR in frame 7038 (RA-RNTI 0x41, TA 1, Temporary C-RNTI 0xf782). Msg3 was sent 48 slots later, including the 40-slot K_offset.
- **RRC Setup:** RRCSetupRequest (frame 7045, randomValue, mo-Signalling) → RRCSetup with Contention Resolution and SRB1 (frame 7046) → RRCSetupComplete on SRB1 (frame 7060). The UE reached `State = NR_RRC_CONNECTED` (UE log line 121).

The comparison with Lab 5 shows that NTN does not change the RRC/MAC message flow. What changes is the information the UE needs before it can transmit (SIB19) and who supplies most of the timing advance: in NTN, the UE pre-compensates the round-trip delay and Doppler shift itself, and the gNB only corrects the residual error. NTN also adds K_offset to the uplink scheduling timing.
