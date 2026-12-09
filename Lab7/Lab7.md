---
title: 'Lab 7: O-RAN Near-RT RIC and xApp'

---

## Goal

In the earlier labs, I connected a UE, a gNB, and the 5G Core. In this lab, I added the O-RAN control plane: the OAI gNB runs an **E2 Agent** that connects to the FlexRIC **Near-RT RIC** over E2, and xApps connect to the RIC over **E42**. I then used a KPM xApp to subscribe to E2SM-KPM measurements and observed how the reported values follow the traffic direction (Idle → DL → UL).

I built OAI with `--build-e2`, built and installed FlexRIC (gcc 13.3, Ubuntu 24.04), and added the `e2_agent` block to `gnb.sa.band78.106prb.rfsim.conf`. All components ran on the same host, and the logs below come from the same session (copies in [`Material/`](Material)). In the rest of this report, I refer to them by the names used in the lab guide (`ric.log`, `gnb.log`, …):

| File | Content |
| --- | --- |
| [`Lab7-ric.log`](Material/Lab7-ric.log) (`ric.log`) | Near-RT RIC: E2 Setup reception, accepted RAN Functions, E42 and subscription events |
| [`Lab7-gnb.log`](Material/Lab7-gnb.log) (`gnb.log`) | gNB: E2 Agent initialization, E2 Setup tx/rx, subscription rx |
| [`Lab7-xapp-hw.log`](Material/Lab7-xapp-hw.log) (`xapp-hw.log`) | Hello World xApp: E42 Setup and E2 node discovery |
| [`Lab7-xapp-kpm.log`](Material/Lab7-xapp-kpm.log) (`xapp-kpm.log`) | KPM xApp: subscription and 200 KPM indications over 100 s |

The gNB command was the one in the lab guide, except that the PLMN, TAC, and AMF address were overridden to match my local OAI CN5G (`--gNBs.[0].plmn_list.[0].mcc 001`, `mnc 01`, `tracking_area_code 1`, AMF `192.168.70.132`, gNB `192.168.70.129`). In this OAI version, list elements need the `[0]` index on the command line. The UE used `-C 3319680000` from the gNB log (line 45) and `--uicc0.imsi 001010000000001`, a subscriber in my Core database. The gNB completed NG Setup (`Received NGSetupResponse from AMF`, gnb.log line 96), and the UE received a PDU session with `oaitun_ue1` = **10.0.0.2**. The iperf3 server ran in `oai-ext-dn` at **192.168.70.135**.

All values, line numbers, and report numbers below come from my own run.


## Task 1 — E2 Setup and gNB Identity

### Step 1: Read the configured identity

![image](images/task1-config.png)

| Item | Value |
| --- | --- |
| gNB_ID (hexadecimal) | `0xe00` (conf line 11) |
| MCC / MNC in the file | 208 / 99 (conf line 20); **overridden to 001 / 01** on the command line |
| Near-RT RIC IP | `127.0.0.1` (conf line 247) |
| SM library path | `/usr/local/lib/flexric/` (conf line 248) |
| gNB_ID in decimal | **3584** (`printf '%d\n' 0xe00` → `3584`) |

**Question:** How do a hexadecimal gNB ID and a decimal RIC Node ID identify the same gNB?

**Ans：** They are the same integer written in two bases. The configuration file writes `gNB_ID = 0xe00` in hexadecimal, and 0xe00 = 14 × 16² = 3584. The E2 Agent copies this value into the Global gNB ID of the E2 Setup Request, and the RIC and xApp simply print it in decimal. The gNB log already shows the conversion: `[E2 NODE]: mcc = 1 mnc = 1 mnc_digit = 2 nb_id = 3584` (gnb.log line 102). Together with the PLMN (001/01), this number is the identity that the RIC uses to tell E2 nodes apart. A different representation does not make it a different ID.

### Step 2: gNB-side evidence

![image](images/task1-gnb-e2setup.png)

| Item | Value |
| --- | --- |
| E2 Agent initialization: RIC address and port | `127.0.0.1`, port **36421** (gnb.log line 104, `RAN type = ngran_gNB, nb_id = 3584`) |
| Line showing `E2 SETUP-REQUEST tx` | gnb.log line **171** |
| Line showing `E2 SETUP RESPONSE rx` | gnb.log line **172** |

Lines 106–114 show the E2 Agent loading the nine Service Model plugins from `/usr/local/lib/flexric/` (KPM, GTP, MAC, PDCP, SLICE, RLC, RC, TC, CCC). These plugins define which RAN Functions it can advertise. Line 173 shows the matching transaction: `Transaction ID E2 SETUP-REQUEST 0 E2 SETUP-RESPONSE 0`.

**Question:** From the gNB's point of view, what do `tx` and `rx` mean here?

**Ans：** They are written from the E2 Agent's own point of view. `tx` (transmit) means the gNB **sent** the message: in line 171, the gNB sent the E2 Setup Request to the RIC at 127.0.0.1:36421. `rx` (receive) means the gNB **received** the message: in line 172, the RIC's E2 Setup Response arrived back at the gNB. The E2 Setup procedure is initiated by the E2 node, so the gNB transmits the request and receives the response.

### Step 3: RIC-side evidence and why both sides are needed

![image](images/task1-ric-e2setup.png)

| Item | Value |
| --- | --- |
| RIC `E2 SETUP-REQUEST rx` | ric.log line **17** |
| PLMN reported by the RIC | **00101** (MCC 001, MNC 01) |
| Node ID reported by the RIC | **3584** |
| RAN type reported by the RIC | **ngran_gNB** |
| One accepted RAN Function | **ID 2, `ORAN-E2SM-KPM`** (ric.log line 18) |

The RIC accepted nine RAN Functions in lines 18–26: 2 (KPM), 3 (RC), 4 (CCC), 142 (MAC_STATS), 143 (RLC_STATS), 144 (PDCP_STATS), 145 (SLICE_STATS), 146 (TC_STATS), and 148 (GTP_STATS).

| E2 Setup event | Which log proves it | What it establishes |
| --- | --- | --- |
| gNB transmits E2 Setup Request | `gnb.log` line 171, `E2 SETUP-REQUEST tx` | The E2 Agent started, opened the E2 connection to 127.0.0.1:36421, and sent its identity and RAN Function list. This does not yet show that anyone received it. |
| RIC receives E2 Setup Request | `ric.log` line 17, `E2 SETUP-REQUEST rx from PLMN 00101 Node ID 3584 RAN type ngran_gNB` | The request reached the RIC intact and was decoded. The RIC now knows this node's PLMN, ID, and type. |
| RIC accepts advertised RAN Function(s) | `ric.log` lines 18–26, `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM` … | The RIC matched the advertised functions against its own SM plugins and accepted them. They can now be subscribed to. |
| gNB receives E2 Setup Response | `gnb.log` line 172, `E2 SETUP RESPONSE rx` (and line 173, Transaction ID 0/0) | The RIC's answer came back to the gNB, so both ends agree that the E2 connection is established. |

**Questions:**

1. Does the Node ID in the RIC log match the decimal value you computed in Step 1? What does that match prove?

   **Ans：** Yes. The RIC reports `Node ID 3584` (ric.log line 17), which is exactly `0xe00` from the configuration file converted to decimal. The PLMN also matches: `00101` is the 001/01 I set on the gNB command line, and not the 208/99 in the file. The match proves that the E2 node registered at the RIC is **my** gNB, configured from this file and started with this command line, and not another node. It also shows that the identity is carried unchanged from the gNB configuration through E2AP to the RIC.

2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup completed?

   **Ans：** `tx` only shows that the gNB tried to send the request. It does not show that the message reached the RIC, that the RIC could decode it, or that the RIC accepted it. The RIC could be down, listening on another port, or could reject the node or its RAN Functions (E2 Setup Failure). E2 Setup is a request/response procedure, so completion needs evidence from both sides: the RIC log shows reception and acceptance (lines 17–26), and the gNB log shows that the response came back (line 172).


## Task 2 — E42 Setup and E2 Node Discovery

![image](images/task2-xapp-hw.png)

| Item | Value |
| --- | --- |
| E42 Setup | `[xApp]: E42 SETUP-REQUEST tx` → `[xApp]: E42 SETUP-RESPONSE rx` (xApp ID = 7) |
| Connected E2 nodes | **1** |
| nb_id reported by the xApp | **3584** (`E2 node 0 info: nb_id 3584, mcc 1, mnc 1, mnc_digit_len 2, ran_type ngran_gNB`) |
| Supported RAN Function IDs | **2, 3, 4, 142, 143, 144, 145, 146, 148** |

On the RIC side, the same exchange appears as `[iApp]: E42 SETUP-REQUEST rx`, `[iApp]: E42 SETUP-RESPONSE tx`, and `Registered E2 nodes = 1` (ric.log lines 27–29).

**Questions:**

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places does this one configured value now appear in?

   **Ans：** Yes. The xApp reports `nb_id 3584`, which is the same as the RIC's `Node ID 3584` and equal to `0xe00`. The PLMN (mcc 1, mnc 1) and RAN type (ngran_gNB) also match. The single configured value `gNB_ID = 0xe00` now appears in three places:
   - **gNB:** `gnb.log` line 102/104, `nb_id = 3584`, where the E2 Agent reads it from the configuration file.
   - **Near-RT RIC:** `ric.log` line 17, `Node ID 3584`, from the E2 Setup Request.
   - **xApp:** `xapp-hw.log`, `E2 node 0 info: nb_id 3584`, from the E42 Setup Response.

   The xApp's list of RAN Function IDs is also the same as the nine functions the RIC accepted in ric.log lines 18–26. The xApp is seeing exactly what the gNB advertised during E2 Setup.

2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at each end.

   **Ans：** In the O-RAN architecture, the Near-RT RIC is the single E2 termination point. The gNB keeps one E2 connection to the RIC, and the RIC exposes all registered E2 nodes to any number of xApps. xApps do not talk to the gNB directly, so the RAN does not need a separate connection for every xApp. The RIC also handles node discovery, subscription management, and routing of indications back to the right xApp.
   - **xApp ↔ Near-RT RIC: E42** (FlexRIC's xApp interface, port 36422; `[xApp]: nearRT-RIC IP Address = 127.0.0.1, PORT = 36422`)
   - **Near-RT RIC ↔ gNB: E2** (E2AP over SCTP, port 36421; gnb.log line 104)


## Task 3 — KPM Subscription and Indication

### Step 1: Subscription evidence

![image](images/task3-subscription.png)

| Item | Value |
| --- | --- |
| RAN_FUNC_ID used | **2** |
| Service Model | **ORAN-E2SM-KPM** (KPI Monitoring; ric.log line 18, `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM`) |

Two request/response pairs appear: `E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 RIC_REQ_ID 1` / `SUBSCRIPTION RESPONSE rx` (xapp-kpm.log lines 29/30), and the same for `RIC_REQ_ID 2` (lines 32/33). The example xApp creates one subscription for each KPM REPORT style that the gNB advertises: one for UE-level measurements and one for the cell-level `CARR.*` MCS distribution. The RIC forwards them to the gNB over E2 (`[iApp]: SUBSCRIPTION-REQUEST RAN_FUNC_ID 2 RIC_REQ_ID 1/2 tx`, ric.log lines 44–45), and the gNB receives them as `RIC_SUBSCRIPTION_REQUEST rx RAN_FUNC_ID 2 RIC_REQ_ID 1023 / 1024` (gnb.log lines 28859, 28861). The RIC renumbers the request IDs on the E2 side.

**Question:** In Task 1 the RIC accepted this RAN Function during E2 Setup. What does the subscription here add that E2 Setup did not already prove?

**Ans：** E2 Setup only proved a **capability**: the gNB *can* provide E2SM-KPM, and the RIC knows about it. No measurement was requested and nothing was configured. The subscription is a concrete **request for data**. It defines which measurements to collect (`DRB.UEThpDl`, `RRU.PrbTotUl`, …), for which scope (per UE, filtered by NSSAI in this example; gnb.log shows `[E2SM-KPM] Condition NSSAI (1, ffffff)`), and how often to report (event trigger, `period_ms = 1000`). The Subscription Response proves that the gNB accepted this specific action definition and set up the periodic reporting. In other words, the gNB went from "supports KPM" to "will now send KPM reports for this subscription to this xApp".

### Step 2: KPM Indication evidence

![image](images/task3-indication.png)

This is report **#15** (xapp-kpm.log lines 225–234), one of the UE-level reports during the Idle phase:

```text
     15 KPM ind_msg latency = 696115 [μs]
UE ID type = gNB, amf_ue_ngap_id = 2
ran_ue_id = 1
DRB.PdcpSduVolumeDL = 0 [Mb]
DRB.PdcpSduVolumeUL = 0 [Mb]
DRB.RlcSduDelayDl = 0.00 [μs]
DRB.UEThpDl = 0.00 [kbps]
DRB.UEThpUl = 0.00 [kbps]
RRU.PrbTotDl = 0 [%]
RRU.PrbTotUl = 4 [%]
```

The UE is identified by `amf_ue_ngap_id = 2` and `ran_ue_id = 1`, which is the UE attached through this gNB. The first indication arrived at xapp-kpm.log line 36, right after the second Subscription Response (line 33), and the run delivered 200 indications in 100 s: two subscriptions × one report per 1000 ms. UE-level reports have odd numbers and cell-level `CARR.*MCSDist` reports have even numbers. As the lab guide says, I did not use the cell-level reports.

**Questions:**

1. What does the arrival of a KPM Indication prove that a Subscription Response alone does not?

   **Ans：** A Subscription Response only proves that the gNB **accepted** the request. It is a promise to report, and it carries no measurement. A RIC Indication proves that the promise was **actually carried out**: the gNB collected the measurements from its own MAC/RLC/PDCP layers, encoded them with E2SM-KPM, sent them over E2, and the RIC routed them over E42 to the right xApp, which decoded them. Only the indication shows that the data path RAN → RIC → xApp works end to end. Because the indications keep arriving (one per second, 200 in total), it also shows that the reporting is periodic and not a single event.

2. Which two KPI values did you pick, and what does each measure?

   **Ans：**
   - **`DRB.UEThpDl`** (0.00 kbps here): the **downlink UE throughput** on the DRBs, meaning the user-plane data rate the gNB delivered to this UE during the 1 s granularity period (3GPP TS 28.552). It is 0 because no downlink traffic was running.
   - **`RRU.PrbTotUl`** (4 % here): the **percentage of uplink PRBs** used by this UE out of the available uplink PRBs in the period. It is not 0 even when idle because the UE still uses some PUSCH/PUCCH resources for control traffic, such as periodic buffer status reports, CSI, and HARQ feedback, and the gNB keeps giving it small uplink grants.


## Task 4 — Idle, DL and UL Comparison

### Step 1: The three-condition table

All three rows come from the **same** xApp run (`xapp-kpm.log`), with the same subscription and the same 1000 ms reporting period.

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
| --- | ---: | ---: | ---: | ---: | ---: |
| Idle | 0.00 kbps | 0.00 kbps | 0 % | 4 % | **#15** (line 225) |
| DL (`-R`) | 79354.46 kbps | 326.82 kbps | 13 % | 7 % | **#43** (line 1113) |
| UL (no `-R`) | 463.18 kbps | 45297.34 kbps | 0 % | 82 % | **#155** (line 8337) |

The three phases are easy to see in the log. Every UE-level report from #1 to #31 is identical (0 / 0 / 0 % / 4 %). During **#33–#91** (the 30 s DL run), `DRB.UEThpDl` is between about 52,700 and 111,600 kbps. During **#127–#185** (the 30 s UL run), `DRB.UEThpUl` is between about 19,100 and 75,200 kbps with `RRU.PrbTotUl` at 70–89 %. Between the runs, and from #189 to the end, the values return to the Idle pattern. For each condition, I picked a report close to the average of its phase.

### Step 2: Downlink evidence

![image](images/task4-dl-kpm.png)

![image](images/task4-dl-iperf.png)

iperf3 summary (`iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 30`):

```text
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-30.01  sec   278 MBytes  77.7 Mbits/sec  351             sender
[  5]   0.00-30.00  sec   277 MBytes  77.4 Mbits/sec                  receiver
```

**Ans：** iperf3 prints `Reverse mode, remote host 192.168.70.135 is sending`, so the external DN sends data and the UE (10.0.0.2) receives it. Report #43 shows the same direction from the RAN side:
- `DRB.UEThpDl = 79354.46 kbps` (≈ 79.4 Mbps). It jumped from 0 to tens of Mbps and is close to iperf3's 77.4 Mbit/s.
- `DRB.PdcpSduVolumeDL = 79 Mb` in this 1 s period, while `DRB.PdcpSduVolumeUL = 0 Mb`.
- `RRU.PrbTotDl = 13 %`, up from 0 % when idle.
- The uplink stays small: `DRB.UEThpUl = 326.82 kbps` and `RRU.PrbTotUl = 7 %`. This is only the TCP ACK stream plus HARQ/CSI feedback.

### Step 3: Uplink evidence

![image](images/task4-ul-kpm.png)

![image](images/task4-ul-iperf.png)

iperf3 summary (`iperf3 -B 10.0.0.2 -c 192.168.70.135 -t 30`):

```text
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-30.02  sec   144 MBytes  40.2 Mbits/sec   92             sender
[  5]   0.00-30.68  sec   143 MBytes  39.2 Mbits/sec                  receiver
```

**Ans：** Without `-R`, the UE is the iperf3 client that sends data (the `Retr` and `Cwnd` columns are on the UE side), so the traffic is uplink. Report #155 shows the same:
- `DRB.UEThpUl = 45297.34 kbps` (≈ 45.3 Mbps). It is now the large value, in the same range as iperf3's 40.2 Mbit/s.
- `DRB.PdcpSduVolumeUL = 44 Mb` while `DRB.PdcpSduVolumeDL = 0 Mb`.
- `RRU.PrbTotUl = 82 %`: the UE is using most of the available uplink PRBs.
- The downlink drops to `DRB.UEThpDl = 463.18 kbps` (the TCP ACKs going back to the UE) and `RRU.PrbTotDl = 0 %`. The ACKs need so few PRBs that the integer percentage rounds down to 0.

### Step 4: Comparison

**Ans：**
- **Downlink run:** `DRB.UEThpDl` changed most clearly, from 0 to about 79 Mbps (× ~250 compared with the opposite direction in the same report). `RRU.PrbTotDl` also went from 0 % to 13 %.
- **Uplink run:** `DRB.UEThpUl` changed most clearly, from 0 to about 45 Mbps, together with `RRU.PrbTotUl`, which went from 4 % to 82 %. This is the largest PRB change in the whole run.
- **Idle:** Both throughputs are 0, and only the 4 % uplink PRB baseline for control signalling remains.

The two expected results also appear in my data:
- **The opposite direction is not zero.** In the DL run, the UL carries about 327 kbps (TCP ACKs, HARQ-ACK, CSI). In the UL run, the DL carries about 463 kbps (TCP ACKs).
- **UL is slower than DL** (45 vs. 79 Mbps in KPM, 40.2 vs. 77.4 Mbit/s in iperf3). The TDD pattern in the configuration (`dl_UL_TransmissionPeriodicity = 6` = 5 ms, `nrofDownlinkSlots = 7`, `nrofUplinkSlots = 2`, plus one mixed slot with 6 DL / 4 UL symbols) gives the downlink about 3.5 times as many slots as the uplink. That is also why the uplink needed 82 % of its PRBs for 45 Mbps, while the downlink needed only 13 % for 79 Mbps: there are far fewer uplink PRBs per second to share.

KPM and iperf3 do not match exactly because they measure different things. KPM counts PDCP-level DRB throughput at the gNB over one 1 s granularity period, while iperf3 counts TCP payload at the application layer, averaged over 30 s.


## Task 5 — Assemble the Procedure and Find Its Boundary

### Step 1: The full MSC

![image](images/task5-msc.png)

(SVG source: [`images/task5-msc.svg`](images/task5-msc.svg))

| # | Message | Direction | Evidence |
| --- | --- | --- | --- |
| 1 | E2 Setup Request | gNB → RIC | gnb.log 171 (tx), ric.log 17 (rx) |
| 2 | E2 Setup Response | RIC → gNB | gnb.log 172 (rx), after accepting RAN Functions in ric.log 18–26 |
| 3 | E42 Setup Request | KPM xApp → RIC | xapp-kpm.log 25 (tx), ric.log 41 (rx) |
| 4 | E42 Setup Response | RIC → KPM xApp | ric.log 42 (tx), xapp-kpm.log 26 (rx) |
| 5 | RIC Subscription Request (RAN_FUNC_ID 2) | xApp → RIC → gNB | xapp-kpm.log 29, 32 (tx); ric.log 44, 45; gnb.log 28859, 28861 (rx) |
| 6 | RIC Subscription Response | gNB → RIC → xApp | xapp-kpm.log 30, 33 (rx), `Successfully subscribed to RAN_FUNC_ID 2` |
| 7 | RIC Indication (KPM report), **repeats every 1000 ms** | gNB → RIC → xApp | xapp-kpm.log 36 (#1) … 11187 (#200) |

E2 Setup (1–2) happens once when the gNB starts, before any xApp exists. E42 Setup (3–4) happens each time an xApp starts. The KPM xApp got its own E42 session, separate from the earlier Hello World xApp (ric.log 27–28). At the end of the run, the xApp deleted both subscriptions (xapp-kpm.log 11185 and 11258 tx, gnb.log 31387–31388 rx), and the indications stopped.

Mermaid source for the same diagram:

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB (E2 Agent)
    G->>R: E2 Setup Request (gnb.log 171 tx, ric.log 17 rx: PLMN 00101, Node ID 3584)
    Note over R: Accept RAN Functions 2 (KPM), 3, 4, 142–146, 148 (ric.log 18–26)
    R->>G: E2 Setup Response (gnb.log 172 rx)
    X->>R: E42 Setup Request (xapp-kpm.log 25 tx, ric.log 41 rx)
    R->>X: E42 Setup Response (ric.log 42 tx, xapp-kpm.log 26 rx)
    X->>R: RIC Subscription Request RAN_FUNC_ID 2, REQ_ID 1 & 2 (xapp-kpm.log 29, 32)
    R->>G: RIC Subscription Request REQ_ID 1023/1024 (ric.log 44–45, gnb.log 28859, 28861)
    G->>R: RIC Subscription Response
    R->>X: RIC Subscription Response (xapp-kpm.log 30, 33)
    loop every 1000 ms, 200 indications in 100 s
        G->>R: RIC Indication (E2SM-KPM)
        R->>X: RIC Indication (xapp-kpm.log 36 #1 … 11187 #200)
    end
    X-->>G: RIC Control Request — NOT observed (0 "CONTROL" lines in any log)
    X->>R: RIC Subscription Delete Request (xapp-kpm.log 11185, 11258)
    R->>G: RIC Subscription Delete Request (gnb.log 31387, 31388)
    R->>X: Subscription Delete Response (xapp-kpm.log 11234, 11306)
```

### Step 2: Separate capability, data and control

| Claim | True in this lab? | Your evidence |
| --- | --- | --- |
| The gNB supports the KPM Service Model | **Yes** (capability) | gnb.log 106 `Opening plugin from path = /usr/local/lib/flexric/libkpm_sm.so`; ric.log 18 `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM` |
| The RIC knows this gNB exists | **Yes** | ric.log 17 `E2 SETUP-REQUEST rx from PLMN 00101 Node ID 3584 RAN type ngran_gNB`; ric.log 29 `Registered E2 nodes = 1` |
| An xApp receives KPM measurements from this gNB | **Yes** (data) | xapp-kpm.log 1113 `43 KPM ind_msg …` with `DRB.UEThpDl = 79354.46 [kbps]` (line 1119); 200 indications in total |
| An xApp changed the gNB scheduler | **No** (no control) | No `RIC CONTROL` request, ack, or failure in any log: `grep -i control` returns 0 matches in ric.log, gnb.log, xapp-hw.log, and xapp-kpm.log. The only E2 procedures in the gNB log are E2 Setup (171–173), Subscription (28859–28862), and Subscription Delete (31387–31388) |

### Step 3: The message that never appeared

On the MSC, the red dashed arrow marked **"✕ RIC Control Request — NOT observed in this run"** sits after the KPM indication loop. This is where an xApp would send a RIC Control Request (for example, through RAN Function 3, E2SM-RC) via the RIC to the gNB, and where the gNB would answer with a RIC Control Acknowledge.

**Question:** Which log line proves that KPM data reached the xApp, and which **absent** event proves that no RAN control took place? Explain why the absence of that event is legitimate evidence in this lab.

**Ans：**
- **KPM data reached the xApp:** xapp-kpm.log line 1113, `43 KPM ind_msg latency = 684472 [μs]`, followed by `DRB.UEThpDl = 79354.46 [kbps]` (line 1119). This is a decoded measurement from the gNB that arrived at the xApp. The first such report is at line 36 (#1).
- **No RAN control:** the **RIC Control Request** (and its Control Acknowledge/Failure) never appears. There is no control message in the xApp log, the RIC log, or the gNB log.
- **Why the absence is legitimate evidence:** In this setup, every E2/E42 procedure that did happen is logged at **both** ends. E2 Setup (gnb.log 171/172, ric.log 17), E42 Setup (xapp-kpm.log 25/26, ric.log 41/42), Subscription (xapp-kpm.log 29/30, ric.log 44, gnb.log 28859), and Subscription Delete (xapp-kpm.log 11185, ric.log 46, gnb.log 31387) all left `tx`/`rx` lines. The same logging layers would record a RIC Control message, so if one had been sent, it would appear somewhere along the xApp → RIC → gNB path. The logs also cover the whole session, and the only xApps I ran were `xapp_hw` (which only reads node info) and `xapp_kpm_moni` (which only subscribes to REPORT services). Neither contains any control code path. The gNB advertised the capability for control (RAN Function 3, E2SM-RC, ric.log 19), but having a capability is not the same as using it. With complete logs at all three components, the absence of the message proves that the scheduler was only observed, never changed. In addition, the measured values in Task 4 come back to the idle pattern after each iperf3 run, which matches a gNB that was only measured and not reconfigured.


## Summary

In this lab, I added the O-RAN control plane to my OAI 5G SA setup. I built OAI with the E2 Agent (`E2_AGENT=ON`), built and installed FlexRIC, and connected the gNB, the Near-RT RIC, and two xApps on one host.

- **E2 Setup:** The gNB (`gNB_ID = 0xe00`) sent an E2 Setup Request (gnb.log 171) to the RIC at 127.0.0.1:36421. The RIC received it as `PLMN 00101 Node ID 3584 RAN type ngran_gNB` (ric.log 17), accepted nine RAN Functions including **ID 2 = ORAN-E2SM-KPM** (ric.log 18–26), and the gNB received the response (gnb.log 172).
- **Identity:** The same value appears in three places: `0xe00` in the configuration file, `Node ID 3584` at the RIC, and `nb_id 3584` at the xApp.
- **E42 Setup:** The Hello World xApp connected to the RIC over E42 (port 36422), discovered **1** E2 node, and listed RAN Functions 2, 3, 4, 142–146, 148.
- **KPM:** The KPM xApp subscribed to RAN_FUNC_ID 2 twice, once for UE-level and once for cell-level REPORT styles, and received **200 indications in 100 s** (one per 1000 ms per subscription).
- **Traffic:** The UE-level KPIs followed the traffic direction. Idle: 0 / 0 kbps, PRB 0 % / 4 %. DL: `DRB.UEThpDl` ≈ 79.4 Mbps, `RRU.PrbTotDl` 13 % (iperf3 77.4 Mbit/s). UL: `DRB.UEThpUl` ≈ 45.3 Mbps, `RRU.PrbTotUl` 82 % (iperf3 40.2 Mbit/s). UL is lower because of the DL-heavy TDD pattern (7 DL / 2 UL slots).
- **Boundary:** The lab shows **capability** (E2 Setup), **data** (subscription and indications), and **no control**. No RIC Control Request appears in any of the four logs, so the xApps only observed the gNB and never changed its scheduler.
