<h1 align="center">Radio Resource Arbitration for Spectrum Sharing</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2a7d55" alt="License: MIT"></a>
  <a href="#background"><img src="https://img.shields.io/badge/Radio_access-LTE_%7C_5G_NR-1f5fa8" alt="Radio access: LTE and 5G NR"></a>
  <a href="#fdd-frame"><img src="https://img.shields.io/badge/Duplex-FDD_%7C_TDD-8a2f8f" alt="Duplex: FDD and TDD"></a>
  <a href="#slot-structure"><img src="https://img.shields.io/badge/Subcarrier_spacing-15_%7C_30_kHz-b8741a" alt="Subcarrier spacing: 15 and 30 kHz"></a>
  <a href="#figures"><img src="https://img.shields.io/badge/Patent_figures-13-5b6875" alt="Patent figures: 13"></a>
</p>

<p align="center">
  <img src="figures/overview.svg" alt="Overview in four panels. 1: LTE and NR share one spectrum, split again in every 1 ms subframe. 2: The preferred NR to LTE split sets the priority pattern: 1:1 uses 1:1, 1:3 uses 1:1:1:5 and 3:1 uses 3:1. 3: Timing for a PUSCH in subframe n+6. With K2 = 4, DL and UL arbitration are in n-1, the scheduler in n and the PDCCH in n+2. With K2 = 2, UL arbitration is in n-1, DL arbitration in n+1, the scheduler in n+2 and the PDCCH in n+4. 4: Slots in a 10 ms frame for FDD at 15 kHz, TDD 02 (DDDSU) and TDD 04 (DDDSUUDDDD) at 30 kHz, with their K0, K1 and K2 values" width="100%">
  <br>
  <b>Overview.</b> Details: <a href="#background">1. Spectrum sharing</a> · <a href="#subframe-priority-patterns">2. Priority patterns</a> · <a href="#timing-and-uldl-coordination">3. Timing</a> · <a href="#slot-offsets-k0-k1-and-k2">4. Slot offsets</a>
</p>

This repository documents a method for sharing one radio spectrum between LTE and 5G NR. It contains the full text of the patent with its 13 figures redrawn, and added explanations of the resource arbitrator and of the slot offsets K<sub>0</sub>, K<sub>1</sub> and K<sub>2</sub> for FDD and TDD. It holds documentation only and has no program code.

## Project structure

```text
PRB-Arbitration-for-Spectrum-sharing/
├── README.md                  This document
├── LICENSE                    MIT License
├── .gitignore
└── figures/
    ├── overview.svg               Overview image at the top
    ├── fig-01.svg … fig-13.svg    Patent figures, redrawn
    ├── fig-01.png … fig-13.png    Patent figures, original scans
    ├── arbitrator.svg             Where the resource arbitrator sits
    ├── arbitrator-decision.svg    How it divides the RBs
    ├── slot-offsets.svg           K0, K1 and K2 on a timeline
    ├── slot-structure.svg         Symbols inside D, S and U slots
    ├── fdd-frame.svg              FDD frame, 15 kHz
    ├── tdd-frame-02.svg           TDD 02 frame (DDDSU), 30 kHz
    ├── tdd-frame-04.svg           TDD 04 frame (DDDSUUDDDD), 30 kHz
    ├── k2-gnb-cells.svg           Cells in the example gNB
    ├── k2-cells-fdd.svg           Normal and large K2, FDD cells
    ├── k2-cells-tdd-02.svg        Large K2, TDD 02 cells
    └── k2-cells-tdd-04.svg        Large K2, TDD 04 cells
```

| Part of this document | Source |
|---|---|
| [Abstract](#abstract), and [Technical field](#technical-field) to [Claims](#claims) | Patent text, with added notes marked as such |
| [Resource arbitrator](#resource-arbitrator) | Added explanation, not part of the patent |
| [Slot offsets K0, K1 and K2](#slot-offsets-k0-k1-and-k2) | Added explanation, not part of the patent |
| [Transcription notes](#transcription-notes) | Added list of likely errors in the original |

## Contents

- [Project structure](#project-structure)
- [Abstract](#abstract)
- [Figures](#figures) (FIGS. 1–13)
- [Resource arbitrator](#resource-arbitrator)
  - [Where the arbitrator is](#where-the-arbitrator-is)
  - [How it works between LTE and NR](#how-it-works-between-lte-and-nr)
- [Slot offsets K0, K1 and K2](#slot-offsets-k0-k1-and-k2)
  - [Slot structure](#slot-structure)
  - [FDD frame](#fdd-frame)
  - [TDD frame](#tdd-frame)
  - [Normal and large K2 in all cells of a gNB](#normal-and-large-k2-in-all-cells-of-a-gnb)
  - [Why K2 matters for resource arbitration](#why-k2-matters-for-resource-arbitration)
- [Technical field](#technical-field)
- [Background](#background)
- [Summary](#summary)
- [Brief description of the drawings](#brief-description-of-the-drawings)
- [Detailed description](#detailed-description)
  - [Terminology](#terminology)
  - [System architecture](#system-architecture)
  - [Network node and wireless device](#network-node-and-wireless-device)
  - [Arbitration process](#arbitration-process)
  - [Timing and UL/DL coordination](#timing-and-uldl-coordination)
  - [Subframe priority patterns](#subframe-priority-patterns)
  - [Priority groups and dynamic biasing](#priority-groups-and-dynamic-biasing)
  - [Method and network node aspects](#method-and-network-node-aspects)
  - [Implementation and scope](#implementation-and-scope)
- [Claims](#claims)
- [Transcription notes](#transcription-notes)
- [Disclaimer](#disclaimer)

---

## Abstract

A method and network node for radio resource arbitration for spectrum sharing are disclosed. According to one aspect, the method includes determining a demand for resources for a first RAT and for a second RAT and performing one of assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1. The method also includes assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n: 1.

*Representative drawing on the front page: the flowchart of [FIG. 5](#fig-5).*

---

## Figures

Each figure appears next to the paragraph that describes it. Select a figure number to jump to it.

| Figure | Shows | Follows |
|---|---|---|
| [FIG. 1](#fig-1) | Known spectrum sharing between LTE and NR | [0010] |
| [FIG. 2](#fig-2) | Uplink scheduling and transmission timing for LTE and NR | [0015] |
| [FIG. 3](#fig-3) | Example network architecture | [0051] |
| [FIG. 4](#fig-4) | Network node in communication with a wireless device | [0054] |
| [FIG. 5](#fig-5) | Example process for radio resource arbitration | [0065] |
| [FIG. 6](#fig-6) | Arbitration timing for K<sub>2</sub>=4 and K<sub>2</sub>=2 | [0075] |
| [FIG. 7](#fig-7) | First example of LTE/NR scheduling: pattern 1:1 ("fair" policy) | [0085] |
| [FIG. 8](#fig-8) | Second example: pattern 1:3 | [0086] |
| [FIG. 9](#fig-9) | Third example: pattern 1:1:1:5 | [0087] |
| [FIG. 10](#fig-10) | Fourth example: pattern 1:2 | [0088] |
| [FIG. 11](#fig-11) | Fifth example: pattern 1:1:1:3 | [0089] |
| [FIG. 12](#fig-12) | Sixth example: pattern 2:1 | [0091] |
| [FIG. 13](#fig-13) | Seventh example: pattern 3:1 | [0091] |

> **Note:** The figures are clean redraws of the patent drawings, with NR in blue and LTE in orange. Open "Original scanned drawing" under a figure to compare it with the original. Notes like this one, the table and Mermaid versions, and the subheadings in the Detailed Description were added during transcription.

---

## Resource Arbitrator

> **Note:** This section was added as an explanation and is not part of the patent. The patent never uses the word "arbitrator". It describes a function called resource arbitration, and "resource arbitrator" is the name used here for the part of the network node that performs it.

### Where the arbitrator is

In the patent's example network ([FIG. 3](#fig-3)), the arbitrator is in the **network node**, meaning the base station (eNB or gNB), and not in the wireless device or the core network. It sits **before the LTE and NR schedulers**: it decides how many resource blocks (RBs) each RAT gets, and each scheduler then uses only its own share.

<p align="center">
  <img src="figures/arbitrator.svg" alt="Block diagram of network node 16. LTE demand, operator policy and NR demand feed the resource arbitrator in subframe n-1. It sets the pattern, checks which RAT has priority and divides the RBs. RBs for LTE go to the LTE scheduler and RBs for NR go to the NR scheduler, which work independently in subframe n. Both use radio interface 30 and one shared spectrum. PDCCH and PDSCH are sent in n+2 and the PUSCH in n+6" width="760">
  <br>
  <b>Position of the arbitrator between LTE and NR</b>
</p>

| What the patent says | Where |
|---|---|
| The network node (eNB or gNB) includes the subframe determiner unit that sets the pattern | [0053], [FIG. 3](#fig-3) |
| That unit is number 24, inside processor 38 of processing circuitry 36 | [FIG. 4](#fig-4), [0057] |
| The network node determines the demand of both RATs and then the pattern | [0065], [FIG. 5](#fig-5) |
| Arbitration runs one subframe before scheduling, and the two schedulers then work independently | [0013] |
| "Network node" is defined broadly, and its functions may be spread over several physical devices | [0045], [0049] |

The patent has no single drawing of this. [FIG. 4](#fig-4) shows unit 24 but not the schedulers, and [FIG. 6](#fig-6) shows only the timing. The diagram above combines them. The patent also does not name a protocol layer for the arbitrator.

### How it works between LTE and NR

1. **Collect the demand.** The arbitrator estimates how many DL and UL resources LTE and NR each need ([0011], [0065]).
2. **Set the pattern.** The operator's preferred NR:LTE split gives the subframe pattern, such as 1:1, 1:1:1:5 or 3:1 ([0085]–[0091]).
3. **Check the priority.** The pattern says which RAT has higher priority in this subframe.
4. **Divide the RBs.** The priority RAT gets what it needs, up to the whole subframe. The other RAT gets what is left ([0085]).
5. **Coordinate UL and DL.** If NR gets UL RBs, the arbitrator also tries to give NR some DL RBs to carry the uplink grant. For K<sub>2</sub>=4 this is in the same subframe, and for K<sub>2</sub>=2 it is 2 subframes later ([0081], [0083]).
6. **Hand over.** The LTE and NR schedulers receive their RBs and schedule their own devices ([0013]).

<p align="center">
  <img src="figures/arbitrator-decision.svg" alt="The priority RAT gets the RBs it needs first and the other RAT gets the rest. Examples with 100 RBs: NR priority with NR 120 and LTE 80 gives NR 100. NR priority with NR 30 and LTE 100 gives NR 30 and LTE 70. LTE priority with NR 100 and LTE 60 gives NR 40 and LTE 60. LTE priority with NR 50 and LTE 100 gives LTE 100" width="760">
  <br>
  <b>How the RBs of one subframe are divided.</b> The numbers are examples
</p>

Priority therefore does not mean the whole subframe is always taken. LTE can use NR's unused RBs, and NR can use LTE's. The examples leave out two special cases: the DL RBs kept for NR uplink grants in step 5, and the UL RBs that LTE needs for random access message 3 ([0075]).

---

## Slot Offsets K0, K1 and K2

> **Note:** This section was added as an explanation and is not part of the patent. The patent defines K<sub>0</sub> and K<sub>2</sub> in [0012]. It never mentions K<sub>1</sub>, so K<sub>1</sub> is described here from the 3GPP NR specifications.

In NR, the base station uses the PDCCH to tell a device when to receive or send data. A slot offset is the number of slots between two linked transmissions. K<sub>0</sub> and K<sub>2</sub> are counted from the PDCCH, and K<sub>1</sub> is counted from the PDSCH.

<p align="center">
  <img src="figures/slot-offsets.svg" alt="Slot timeline. Downlink: PDCCH and PDSCH in slot n (K0 = 0), HARQ-ACK on PUCCH in slot n+4 (K1 = 4, example). Uplink: PDCCH grant in slot n, PUSCH in slot n+2 (K2 = 2) or slot n+4 (K2 = 4)" width="760">
  <br>
  <b>Slot offsets on a timeline.</b> K<sub>0</sub> and K<sub>2</sub> use the patent's values; K<sub>1</sub>=4 is only an example
</p>

| Offset | Counted from | Counted to | Used for | Value in the patent | Range in 3GPP NR |
|---|---|---|---|---|---|
| **K<sub>0</sub>** | PDCCH (DL assignment) | PDSCH (DL data) | Receiving downlink data | 0 | 0 to 32 |
| **K<sub>1</sub>** | PDSCH (DL data) | HARQ-ACK, usually on the PUCCH | Confirming downlink data | Not mentioned | 0 to 15 |
| **K<sub>2</sub>** | PDCCH (UL grant) | PUSCH (UL data) | Sending uplink data | 2 or 4 | 0 to 32 |

*The ranges are the basic RRC parameters `k0`, `dl-DataToUL-ACK` and `k2` in 3GPP TS 38.331. Later releases add extended ranges.*

**K<sub>0</sub>: from downlink assignment to downlink data**

- If the PDCCH is in slot n, the PDSCH is in slot n + K<sub>0</sub>.
- The patent assumes K<sub>0</sub>=0, so the assignment and the data are in the same slot ([0014], [0072]).

**K<sub>1</sub>: from downlink data to its acknowledgement**

- If the PDSCH is in slot m, the device reports in slot m + K<sub>1</sub> whether it decoded the data. The report is called HARQ-ACK.
- Measured from the PDCCH in slot n, the report is therefore in slot n + K<sub>0</sub> + K<sub>1</sub>.
- The report uses uplink resources, but the patent does not discuss K<sub>1</sub> or include it in its arbitration timing.

**K<sub>2</sub>: from uplink grant to uplink data**

- If the PDCCH is in slot n, the PUSCH is in slot n + K<sub>2</sub>.
- The patent uses K<sub>2</sub>=2 for regular user traffic and K<sub>2</sub>=4 for aperiodic CSI reports ([0015]).
- The patent also sends the NR random access message 3 PUSCH 4 subframes after its grant. That grant is carried on the PDSCH, not the PDCCH ([0015]).

**LTE uplink timing**

- LTE has no parameter called K<sub>2</sub>. The patent sends the LTE uplink grant 4 subframes before the PUSCH, so it treats K<sub>2</sub>=4 as common to NR and LTE ([0015], [0074]).
- LTE random access message 3 is the exception: its grant is carried on the PDSCH, 6 subframes before the PUSCH ([0015]).
- The 4-subframe delay is the regular LTE FDD timing. In LTE TDD, the delay depends on the uplink/downlink configuration.

### Slot structure

One NR slot has 14 OFDM symbols with the normal cyclic prefix. It lasts 1 ms at 15 kHz spacing and 0.5 ms at 30 kHz. The offsets count whole slots, and the symbols inside a slot decide where each channel sits.

In this document, "slot" always means an NR slot. LTE uses the word differently: a 1 ms LTE subframe is made of two 0.5 ms slots.

<p align="center">
  <img src="figures/slot-structure.svg" alt="Example symbol layout. Downlink slot shared with LTE at 15 kHz: LTE PDCCH in symbols 0 and 1, NR PDCCH in symbol 2, NR PDSCH in symbols 3 to 13. NR-only downlink slot: NR PDCCH in symbols 0 and 1, NR PDSCH in symbols 2 to 13. NR-only special slot: NR PDCCH in symbols 0 and 1, NR PDSCH in symbols 2 to 9, guard period in symbols 10 and 11, uplink in symbols 12 and 13. Uplink slot: PUSCH in symbols 0 to 11 and PUCCH in symbols 12 and 13" width="760">
  <br>
  <b>Example layouts inside a slot.</b> The first row follows [0013], with symbol 2 given to NR. Reference signals are not shown
</p>

- **Downlink slot (D):** carries the PDCCH and the PDSCH. With K<sub>0</sub>=0, both are in this one slot.
- **Shared with LTE:** symbols 0 and 1 are always reserved for the LTE PDCCH, and symbol 2 goes to either LTE or NR ([0013]). This layout needs 15 kHz spacing, the regular LTE spacing, so that LTE and NR symbols line up. The 30 kHz TDD examples below show NR only.
- **Uplink slot (U):** carries the PUSCH and the PUCCH, so K<sub>1</sub> and K<sub>2</sub> must point to a slot with uplink.
- **Special slot (S), TDD only:** switches from downlink to uplink, with a guard period in between. The 10 downlink, 2 guard and 2 uplink symbols shown are an example.

### FDD frame

FDD uses two carriers, one for downlink and one for uplink. **Every slot has uplink**, so one fixed value of K<sub>1</sub> or K<sub>2</sub> works from any slot.

This example uses 15 kHz spacing, where one slot lasts 1 ms and a 10 ms frame has 10 slots. One slot is then the same as one subframe in the patent.

<p align="center">
  <img src="figures/fdd-frame.svg" alt="FDD frame at 15 kHz, 10 slots. K0 = 0 in slot 0 and K0 = 1 from slot 4 to 5. K1 = 4 from every slot n to slot n+4. K2 = 2 from every slot n to slot n+2 and K2 = 4 from every slot n to slot n+4" width="760">
  <br>
  <b>K<sub>0</sub>, K<sub>1</sub> and K<sub>2</sub> in an FDD frame</b>
</p>

| Slot | PDSCH with K<sub>0</sub>=0 | HARQ-ACK with K<sub>1</sub>=4 | PUSCH with K<sub>2</sub>=2 | PUSCH with K<sub>2</sub>=4 |
|---|---|---|---|---|
| **0** | Slot 0 | Slot 4 | Slot 2 | Slot 4 |
| **1** | Slot 1 | Slot 5 | Slot 3 | Slot 5 |
| **2** | Slot 2 | Slot 6 | Slot 4 | Slot 6 |
| **3** | Slot 3 | Slot 7 | Slot 5 | Slot 7 |
| **4** | Slot 4 | Slot 8 | Slot 6 | Slot 8 |
| **5** | Slot 5 | Slot 9 | Slot 7 | Slot 9 |
| **6** | Slot 6 | Slot 0\* | Slot 8 | Slot 0\* |
| **7** | Slot 7 | Slot 1\* | Slot 9 | Slot 1\* |
| **8** | Slot 8 | Slot 2\* | Slot 0\* | Slot 2\* |
| **9** | Slot 9 | Slot 3\* | Slot 1\* | Slot 3\* |
| **Delay** | 0 ms | 4 ms | 2 ms | 4 ms |

An asterisk (*) marks a slot in the next frame. K<sub>0</sub>=0, K<sub>2</sub>=2 and K<sub>2</sub>=4 are the patent's values. K<sub>1</sub>=4 and the K<sub>0</sub>=1 case in the diagram are examples.

- **K<sub>0</sub>=0** puts the PDCCH and the PDSCH in the same slot. K<sub>0</sub>=1 would move the PDSCH to the next slot.
- **K<sub>1</sub>=4** sends each HARQ-ACK 4 ms after its PDSCH, so every uplink slot answers exactly one downlink slot.
- **K<sub>2</sub>=2 and K<sub>2</sub>=4** can be used at the same time. Each uplink slot can then carry a PUSCH granted 2 slots earlier and a PUSCH granted 4 slots earlier.

### TDD frame

TDD uses one carrier that switches between downlink and uplink. **Only some slots have uplink**, so K<sub>1</sub> and K<sub>2</sub> depend on the slot they start from.

These examples use 30 kHz spacing, where one slot lasts 0.5 ms and a 10 ms frame has 20 slots. They show two patterns: TDD 02 (DDDSU) and TDD 04 (DDDSUUDDDD). Only the U slots are counted as uplink.

**TDD 02: DDDSU, repeats every 5 slots (2.5 ms)**

<p align="center">
  <img src="figures/tdd-frame-02.svg" alt="TDD 02 frame, DDDSU at 30 kHz, 20 slots. K0 = 0 in slot 0 and K0 = 1 from slot 5 to 6. K1 = 4, 3, 2 and 1 to the next uplink slot (4, 9, 14 or 19). K2 = 2 works from slots 2, 7, 12 and 17. K2 = 4 works from slots 0, 5, 10 and 15" width="760">
  <br>
  <b>K<sub>0</sub>, K<sub>1</sub> and K<sub>2</sub> in a TDD 02 frame</b>
</p>

| Slots | Type | HARQ-ACK in slot | K<sub>1</sub> | K<sub>2</sub>=2 (1 ms) | K<sub>2</sub>=4 (2 ms) |
|---|---|---|---|---|---|
| 0, 5, 10, 15 | D | 4, 9, 14, 19 | 4 | No | PUSCH in 4, 9, 14, 19 |
| 1, 6, 11, 16 | D | 4, 9, 14, 19 | 3 | No | No |
| 2, 7, 12, 17 | D | 4, 9, 14, 19 | 2 | PUSCH in 4, 9, 14, 19 | No |
| 3, 8, 13, 18 | S | 4, 9, 14, 19 | 1 | No | No |

**TDD 04: DDDSUUDDDD, repeats every 10 slots (5 ms)**

<p align="center">
  <img src="figures/tdd-frame-04.svg" alt="TDD 04 frame, DDDSUUDDDD at 30 kHz, 20 slots. K0 = 0 in slot 0 and K0 = 1 from slot 6 to 7. K1 is 4 to 1 from slots 0 to 3, 8 to 1 from slots 6 to 13, and 8 to 5 from slots 16 to 19. K2 = 2 works from slots 2, 3, 12 and 13. K2 = 4 works from slots 0, 1, 10 and 11" width="760">
  <br>
  <b>K<sub>0</sub>, K<sub>1</sub> and K<sub>2</sub> in a TDD 04 frame</b>
</p>

| Slots | Type | HARQ-ACK in slot | K<sub>1</sub> | K<sub>2</sub>=2 (1 ms) | K<sub>2</sub>=4 (2 ms) |
|---|---|---|---|---|---|
| 0, 10 | D | 4, 14 | 4 | No | PUSCH in 4, 14 |
| 1, 11 | D | 4, 14 | 3 | No | PUSCH in 5, 15 |
| 2, 12 | D | 4, 14 | 2 | PUSCH in 4, 14 | No |
| 3, 13 | S | 4, 14 | 1 | PUSCH in 5, 15 | No |
| 6, 16 | D | 14, 4\* | 8 | No | No |
| 7, 17 | D | 14, 4\* | 7 | No | No |
| 8, 18 | D | 14, 4\* | 6 | No | No |
| 9, 19 | D | 14, 4\* | 5 | No | No |

An asterisk (*) marks a slot in the next frame. In TDD 04, the HARQ-ACK can also use the second uplink slot of the pair, with K<sub>1</sub> one higher.

- **K<sub>1</sub>** gets smaller as the uplink slot gets closer, so several PDSCHs can be acknowledged in the same uplink slot.
- **K<sub>2</sub>=2 and K<sub>2</sub>=4** work only from the slots shown. All other downlink slots need a different K<sub>2</sub> to reach an uplink slot.
- Small values such as K<sub>1</sub>=1 or K<sub>2</sub>=1 also need a device that can process the data in time. If it can't, the network points to a later uplink slot.
- [Normal and large K2 in all cells of a gNB](#normal-and-large-k2-in-all-cells-of-a-gnb) shows the same two patterns with larger K<sub>2</sub> values.

**FDD and TDD compared**

| | FDD, 15 kHz | TDD 02, 30 kHz | TDD 04, 30 kHz |
|---|---|---|---|
| Carriers | One DL and one UL | One, shared in time | One, shared in time |
| Slot length | 1 ms | 0.5 ms | 0.5 ms |
| Uplink slots per frame | 10 of 10 | 4 of 20 (4, 9, 14, 19) | 4 of 20 (4, 5, 14, 15) |
| K<sub>0</sub> | 0 or more, any slot | PDSCH must be in a D or S slot | PDSCH must be in a D or S slot |
| K<sub>1</sub> to the nearest uplink | One value fits all slots, such as 4 | 1 to 4, changes by slot | 1 to 8, changes by slot |
| K<sub>2</sub>=2 | Any slot, 2 ms | Slots 2, 7, 12, 17, 1 ms | Slots 2, 3, 12, 13, 1 ms |
| K<sub>2</sub>=4 | Any slot, 4 ms | Slots 0, 5, 10, 15, 2 ms | Slots 0, 1, 10, 11, 2 ms |

> **Note:** The patent does not say whether it uses FDD or TDD. FIGS. 7–13 show uplink and downlink in back-to-back subframes, which matches the FDD timeline. The TDD patterns and the 30 kHz spacing are examples and are not from the patent.

### Normal and large K2 in all cells of a gNB

This part shows every uplink grant in one frame, for every cell of an example gNB. The patent does not use the names "normal" and "large". In the FDD cells they stand for its two K<sub>2</sub> values, as in the table below. In the TDD cells, which run at 30 kHz, "large" means that the grant skips the nearest uplink slots.

| FDD cells, 15 kHz | Normal K<sub>2</sub> | Large K<sub>2</sub> |
|---|---|---|
| Value | 2 slots | 4 slots |
| Traffic in the patent ([0015]) | Regular user traffic | Aperiodic CSI reports; random access message 3 has the same 4-subframe delay, but its grant is on the PDSCH |
| Grant-to-PUSCH delay | 2 ms | 4 ms |
| Effect | Lower uplink latency | Higher latency, which is why [0019] rejects it for regular traffic |
| PUSCH slot for a grant in slot n | n+2 | n+4 |

**Example gNB**

The example has three sectors, each with one FDD cell and one TDD cell. The FDD cells use 15 kHz spacing and cover normal K<sub>2</sub> only, large K<sub>2</sub> only, and both at once. The TDD cells use 30 kHz spacing and large K<sub>2</sub>.

<p align="center">
  <img src="figures/k2-gnb-cells.svg" alt="Example gNB with six cells in three sectors. Cells 1 to 3 are FDD at 15 kHz: cell 1 uses normal K2 = 2, cell 2 uses large K2 = 4, cell 3 uses both. Cells 4 to 6 are TDD at 30 kHz with pattern TDD 02 or TDD 04 and large K2" width="760">
  <br>
  <b>Cells in the example gNB</b>
</p>

| Cell | Sector | Duplex | K<sub>2</sub> | Slots with UL grants | Slots with PUSCH |
|---|---|---|---|---|---|
| **Cell 1** | 1 | FDD, 15 kHz | Normal (2) | 0 to 9 | 0 to 9 |
| **Cell 2** | 2 | FDD, 15 kHz | Large (4) | 0 to 9 | 0 to 9 |
| **Cell 3** | 3 | FDD, 15 kHz | Normal and large (2 and 4) | 0 to 9 | 0 to 9 |
| **Cell 4** | 1 | TDD, 30 kHz | Large (TDD 02: 6 to 9; TDD 04: 11 to 19) | All D and S slots | TDD 02: 4, 9, 14, 19; TDD 04: 4, 5, 14, 15 |
| **Cell 5** | 2 | TDD, 30 kHz | Large (TDD 02: 6 to 9; TDD 04: 11 to 19) | All D and S slots | TDD 02: 4, 9, 14, 19; TDD 04: 4, 5, 14, 15 |
| **Cell 6** | 3 | TDD, 30 kHz | Large (TDD 02: 6 to 9; TDD 04: 11 to 19) | All D and S slots | TDD 02: 4, 9, 14, 19; TDD 04: 4, 5, 14, 15 |

- In this example, each cell sends its own grants on its own PDCCH, and K<sub>2</sub> is chosen separately in every cell and for every grant. NR also allows cross-carrier scheduling, where one cell sends the grants for another. It is not used here.
- All cells share the same 10 ms frame. The TDD cells also use the same pattern as each other, so that one cell's downlink does not interfere with another cell's uplink.

**FDD cells**

Every slot can carry a grant and every slot can carry a PUSCH. In Cell 3, each PUSCH slot is shared by traffic granted 2 slots earlier and traffic granted 4 slots earlier.

<p align="center">
  <img src="figures/k2-cells-fdd.svg" alt="FDD cells 1 to 3 over slots 0 to 9. With normal K2 a grant in slot n leads to a PUSCH in slot n+2. With large K2 it leads to a PUSCH in slot n+4. Cell 3 shows both in every slot" width="760">
  <br>
  <b>Normal and large K<sub>2</sub> in the FDD cells.</b> N = normal, L = large
</p>

**TDD cells at 30 kHz with large K<sub>2</sub>**

At 30 kHz, one slot lasts 0.5 ms and a 10 ms frame has 20 slots. Each grant skips the nearest group of uplink slots and uses the group after it. K<sub>2</sub> therefore changes from slot to slot.

| Pattern | Slots | Repeats every | Uplink slots in a frame | Large K<sub>2</sub> |
|---|---|---|---|---|
| **TDD 02** | DDDSU | 5 slots (2.5 ms) | 4, 9, 14, 19 | 6 to 9 |
| **TDD 04** | DDDSUUDDDD | 10 slots (5 ms) | 4, 5, 14, 15 | 11 to 19 |

All TDD cells use the same pattern at the same time, either TDD 02 or TDD 04, so cells 4, 5 and 6 have the same schedule.

<p align="center">
  <img src="figures/k2-cells-tdd-02.svg" alt="TDD 02, pattern DDDSU at 30 kHz, 20 slots. Slots 0 to 3 grant the PUSCH in slot 9 with K2 = 9, 8, 7 and 6. Slots 5 to 8 grant slot 14, slots 10 to 13 grant slot 19, and slots 15 to 18 grant slot 4 of the next frame with the same K2 values" width="760">
  <br>
  <b>TDD 02 with large K<sub>2</sub>.</b> Solid and dashed lines only separate neighboring groups
</p>

| Grant in slot | Type | PUSCH in slot | K<sub>2</sub> to the nearest U | Large K<sub>2</sub> | Large K<sub>2</sub> delay |
|---|---|---|---|---|---|
| 0, 5, 10, 15 | D | 9, 14, 19, 4\* | 4 | **9** | 4.5 ms |
| 1, 6, 11, 16 | D | 9, 14, 19, 4\* | 3 | **8** | 4 ms |
| 2, 7, 12, 17 | D | 9, 14, 19, 4\* | 2 | **7** | 3.5 ms |
| 3, 8, 13, 18 | S | 9, 14, 19, 4\* | 1 | **6** | 3 ms |

<p align="center">
  <img src="figures/k2-cells-tdd-04.svg" alt="TDD 04, pattern DDDSUUDDDD at 30 kHz, 20 slots. Slots 0 to 3 grant slots 14 and 15. Slots 6 to 13 grant slots 4 and 5 of the next frame. Slots 16 to 19 grant slots 14 and 15 of the next frame. K2 is between 11 and 19" width="760">
  <br>
  <b>TDD 04 with large K<sub>2</sub>.</b> Each grant can use the first or the second uplink slot of the group
</p>

| Grant in slot | Type | PUSCH in slot | K<sub>2</sub> to the nearest U | Large K<sub>2</sub> | Large K<sub>2</sub> delay |
|---|---|---|---|---|---|
| 0, 10 | D | 14 or 15; 4\* or 5\* | 4 or 5 | **14 or 15** | 7 or 7.5 ms |
| 1, 11 | D | 14 or 15; 4\* or 5\* | 3 or 4 | **13 or 14** | 6.5 or 7 ms |
| 2, 12 | D | 14 or 15; 4\* or 5\* | 2 or 3 | **12 or 13** | 6 or 6.5 ms |
| 3, 13 | S | 14 or 15; 4\* or 5\* | 1 or 2 | **11 or 12** | 5.5 or 6 ms |
| 6, 16 | D | 4\* or 5\*; 14\* or 15\* | 8 or 9 | **18 or 19** | 9 or 9.5 ms |
| 7, 17 | D | 4\* or 5\*; 14\* or 15\* | 7 or 8 | **17 or 18** | 8.5 or 9 ms |
| 8, 18 | D | 4\* or 5\*; 14\* or 15\* | 6 or 7 | **16 or 17** | 8 or 8.5 ms |
| 9, 19 | D | 4\* or 5\*; 14\* or 15\* | 5 or 6 | **15 or 16** | 7.5 or 8 ms |

The first PUSCH entry in each row belongs to the first grant slot and the second entry to the second grant slot. An asterisk (*) marks a slot in the next frame.

- **TDD 02:** four downlink or special slots share one uplink slot, and the delay is 3 to 4.5 ms.
- **TDD 04:** eight downlink or special slots share two uplink slots, and the delay is 5.5 to 9.5 ms.
- All values are within the 3GPP range for K<sub>2</sub> (0 to 32).

**Scheduling slots for each PUSCH in the FDD cells**

This table uses the patent's timing from [0013]–[0015] and [FIG. 6](#fig-6): the scheduler runs 2 slots before the PDCCH, and downlink arbitration runs 1 slot before the scheduler. The uplink resources are arbitrated once for both K<sub>2</sub> values, 7 slots before the PUSCH. An asterisk (*) marks a slot in the previous frame.

| PUSCH slot | UL arbitration | Normal: DL arbitration | Normal: scheduler | Normal: PDCCH | Large: DL arbitration | Large: scheduler | Large: PDCCH |
|---|---|---|---|---|---|---|---|
| **0** | 3\* | 5\* | 6\* | 8\* | 3\* | 4\* | 6\* |
| **1** | 4\* | 6\* | 7\* | 9\* | 4\* | 5\* | 7\* |
| **2** | 5\* | 7\* | 8\* | 0 | 5\* | 6\* | 8\* |
| **3** | 6\* | 8\* | 9\* | 1 | 6\* | 7\* | 9\* |
| **4** | 7\* | 9\* | 0 | 2 | 7\* | 8\* | 0 |
| **5** | 8\* | 0 | 1 | 3 | 8\* | 9\* | 1 |
| **6** | 9\* | 1 | 2 | 4 | 9\* | 0 | 2 |
| **7** | 0 | 2 | 3 | 5 | 0 | 1 | 3 |
| **8** | 1 | 3 | 4 | 6 | 1 | 2 | 4 |
| **9** | 2 | 4 | 5 | 7 | 2 | 3 | 5 |

- For the same PUSCH slot, the normal K<sub>2</sub> steps always happen 2 slots later than the large K<sub>2</sub> steps.
- For large K<sub>2</sub>, downlink and uplink arbitration fall in the same slot. For normal K<sub>2</sub>, downlink arbitration comes 2 slots after uplink arbitration.
- Cells that use only one K<sub>2</sub> value use only that value's columns.

> **Note:** The six-cell layout, the choice of K<sub>2</sub> for each cell, and the TDD patterns are examples and are not from the patent, which does not describe TDD. "TDD 02" and "TDD 04" are pattern numbers used in this document, not 3GPP names. The scheduling table covers FDD only, because the patent gives its timing in 1 ms subframes and for K<sub>2</sub> values of 2 and 4.

### Why K2 matters for resource arbitration

The PUSCH in subframe n+6 can be reached in two ways, as shown in [FIG. 6](#fig-6):

| Step | K<sub>2</sub>=4 | K<sub>2</sub>=2 |
|---|---|---|
| UL resource arbitration for the PUSCH | n−1 | n−1 (shared with K<sub>2</sub>=4) |
| DL resource arbitration for the PDCCH | n−1 | n+1 |
| Scheduling | n | n+2 |
| PDCCH with the UL grant | n+2 | n+4 |
| PUSCH | n+6 | n+6 |

- With K<sub>2</sub>=4, NR needs DL and UL resources in the **same** arbitration subframe ([0081]).
- With K<sub>2</sub>=2, NR needs DL resources **2 subframes after** the UL arbitration ([0083]). That gap is the difference between the two K<sub>2</sub> values, 4 − 2 = 2.
- This is why the DL pattern follows the UL pattern with a delay of 2 subframes in [FIGS. 7](#fig-7) to [13](#fig-13).

The patent defines K<sub>0</sub> and K<sub>2</sub> in slots ([0012]) but counts its timing examples in subframes. The two match when the NR subcarrier spacing is 15 kHz, where one slot lasts 1 ms, the same as one subframe.

---

## Technical Field

**[0001]** Wireless communication and in particular, to radio resource arbitration for spectrum sharing.

## Background

**[0002]** The Third Generation Partnership Project (3GPP) has developed and is developing standards for Fourth Generation (4G) (also referred to as Long Term Evolution (LTE)) and Fifth Generation (5G) (also referred to as New Radio (NR)) wireless communication systems. Such systems provide, among other features, broadband communication between network nodes, such as base stations, and mobile wireless devices (WD), as well as communication between network nodes and between WDs. Sixth Generation (6G) wireless communication systems are also under development.

**[0003]** Wireless communication systems according to the 3GPP may include the following channels:

- **[0004]** A physical downlink control channel, PDCCH;
- **[0005]** A physical uplink control channel, PUCCH;
- **[0006]** A physical downlink shared channel, PDSCH;
- **[0007]** A physical uplink shared channel, PUSCH;
- **[0008]** A physical broadcast channel, PBCH; and
- **[0009]** A physical random access channel, PRACH.

**[0010]** Wireless operators around the world have already begun to deploy NR. When NR penetration is low at the beginning of the deployment, allocating a dedicated spectrum to NR can be a waste of radio resources when the spectrum cannot be fully utilized by NR. Spectrum sharing provides the capability to allow NR and LTE to share the same spectrum. It enables operators to introduce NR while serving LTE users in the same spectrum. [FIG. 1](#fig-1) illustrates one option of spectrum sharing. In this case, radio resources are dynamically allocated to NR and LTE in each subframe (with duration of 1 msec).

<a id="fig-1"></a>

<p align="center">
  <img src="figures/fig-01.svg" alt="FIG. 1: Dynamic spectrum sharing. Frequency versus time in 1 ms subframes, with resources divided between LTE (orange) and NR (blue)" width="760">
  <br>
  <b>FIG. 1.</b> Known spectrum sharing between LTE and NR
</p>

> **Note:** The chart is titled "Dynamic Spectrum Sharing". The vertical axis is frequency and the horizontal axis is time, divided into 1 ms subframes. Orange areas are LTE and blue areas are NR (hatched and white in the original), with bar positions measured from the scan. Some subframes go entirely to one RAT, and others are split in frequency between LTE and NR.

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-01.png" alt="FIG. 1 as printed in the patent" width="600">
</p>

</details>

**[0011]** For spectrum sharing, the resource blocks (RBs) in the same spectrum are shared between LTE and NR. The RBs can be divided based at least in part on estimated demand from LTE and NR, and this is referred to as resource arbitration. The resource arbitration needs to be done for both downlink (DL) and uplink (UL).

**[0012]** For NR PDSCH transmission, NR introduces a slot offset, K<sub>0</sub>, which is the offset in terms of slot between the DL assignment that schedule the PDSCH and the actual PDSCH transmission. Similarly, there is a slot offset for PUSCH transmission, K<sub>2</sub>, which is the offset in terms of slot between the UL grant that schedule the PUSCH and the actual PUSCH transmission.

> **Note:** [Slot offsets K0, K1 and K2](#slot-offsets-k0-k1-and-k2) explains these offsets with a timeline.

**[0013]** For spectrum sharing, one solution is to perform resource arbitration one subframe before the scheduling. Then ,NR and LTE schedulers can perform scheduling independently with the resource blocks (RBs) assigned by resource arbitration. The first two orthogonal frequency division multiplexed (OFDM) symbols are always reserved for the LTE PDCCH. The third OFDM symbol can be given to the LTE PDCCH or the NR PDCCH depending on the DL resource arbitration. When the third symbol is also given to LTE, then LTE can use up to 3 symbols for the PDCCH. If the third symbol is not given to LTE, the NR PDCCH can use the symbol for all RBs or only certain RBs. The DL RBs assigned to NR include RBs intended for both the NR PDSCH and the NR PDCCH. The DL RBs assigned to LTE include only RBs intended for the LTE PDSCH.

**[0014]** For LTE DL, the DL assignment on the PDCCH and the actual PDSCH are transmitted in the same subframe. For NR DL, when K<sub>0</sub>=0, the DL assignment on the PDCCH and the actual PDSCH are also transmitted in the same subframe. Note the actual scheduling at the NR base station (gNB) and the LTE base station (eNB) happens before the PDCCH/PDSCH transmission. Assume NR and LTE DL scheduling is 2 subframes before the PDCCH/PDSCH transmission, then DL resource arbitration should be performed 3 subframes before the PDCCH/PDSCH transmission.

**[0015]** The situation for UL is much more complicated. For LTE UL, the UL grant on the PDCCH is transmitted 4 subframes before the PUSCH transmission. For LTE random access message 3, the UL grant is carried on the PDSCH and is transmitted 6 subframes before the PUSCH transmission. For NR UL, K<sub>2</sub> can take different values for different type of traffic. For example, K<sub>2</sub> can be 2 for regular user traffic and be 4 for aperiodic channel state information (CSI, A-CSI) reports. Also, the UL grant for random access message 3 is carried on the PDSCH and is transmitted 4 subframes before the PUSCH transmission. Assuming NR and LTE UL scheduling is 2 subframes before the PDCCH transmission (for the UL grant), the actual PUSCH transmission can be in different subframes, depending on the delay between the UL grant and the PUSCH transmission. See [FIG. 2](#fig-2). This makes the UL resource arbitration quite difficult.

<a id="fig-2"></a>

<p align="center">
  <img src="figures/fig-02.svg" alt="FIG. 2: Timing of LTE and NR UL scheduling, PDCCH/PDSCH and PUSCH over subframes n to n+8" width="760">
  <br>
  <b>FIG. 2.</b> Uplink scheduling and transmission timing for LTE and NR
</p>

> **Note:** The drawing labels the NR entry at n+6 "NR PDCCH". Paragraph [0015] describes a PUSCH four subframes after the grant (K<sub>2</sub>=4), so "NR PUSCH" appears to have been intended.

<details>
<summary>Table version</summary>

| RAT | n | n+1 | n+2 | n+3 | n+4 | n+5 | n+6 | n+7 | n+8 |
|---|---|---|---|---|---|---|---|---|---|
| **LTE** (upper) | LTE UL scheduler | | LTE PDSCH | | | | | | LTE PUSCH |
| **LTE** (lower) | | | LTE PDCCH | | | | LTE PUSCH | | |
| **NR** (upper) | NR UL scheduler | | NR PDCCH | | NR PUSCH | | | | |
| **NR** (lower) | | | NR PDCCH | | | | NR PDCCH | | |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-02.png" alt="FIG. 2 as printed in the patent" width="600">
</p>

</details>

**[0016]** Another problem is the coordination between UL resource arbitration and DL resource arbitration. The NR PUSCH, needs UL RBs and also needs DL RBs to carry the UL grant (PDCCH) for the PUSCH. Even when UL RBs are assigned to NR, when there is no NR PDCCH resource for the UL grant, no NR UL data can be transmitted. Thus, the lack of coordination would lead to poor NR UL throughput and radio resource waste.

**[0017]** In addition, wireless service providers want to have the capability to favor either NR or LTE when DL/UL RBs are divided. Basically, wireless service provider would like to give either NR or LTE higher priority in more subframes when dividing RBs. This is referred to as policy-based biasing. This biasing can further complicate the coordination issue.

**[0018]** One simple solution to the problem is to divide the RBs in a subframe based at least in part on the ratio of the NR and LTE demand. For example, when NR demands 50 DL RBs while LTE demands 100 DL RBs, The DL RBs are divided based at least in part on a ratio of 1:2. This will ensure NR gets some DL RBs as long as it has demand. There are some problems with this solution. First, it requires more PDCCH capacity. When the whole subframe is assigned to LTE, it may be possible to empty a buffer of one wireless device (WD). When the RBs in the subframe are split, the WD's buffer cannot be completely emptied. The WD needs to be scheduled later, which means more PDCCH resources for the WD. Secondly, DL RBs are not utilized efficiently when DL RB allocation is at RBG (RB group) level. Since NR and LTE RBG boundaries are not aligned, some DL RBs are wasted.

**[0019]** Another simple solution is to use K<sub>2</sub>=4 for NR regular user traffic. Of course, this would cause increased NR UL latency and it is not a good solution.

## Summary

**[0020]** Some embodiments advantageously provide a method and system for radio resource arbitration for spectrum sharing.

**[0021]** According to one aspect, a method in a network node for arbitration of radio resources to share the radio resources between different radio access technologies, RATs. The method includes determining a demand for resources for a first RAT and for a second RAT; and performing one of: assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority than the first RAT to obtain radio resources; assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n:1, a subframe pattern of n: 1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources; and assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources.

**[0022]** According to this aspect, in some embodiments, the first RAT is New Radio, NR, and the second RAT is Long Term Evolution, LTE. In some embodiments, resource blocks of a subframe are assigned to communications of the higher priority RAT before remaining resource blocks of the subframe are assigned to communications of the lower priority RAT. In some embodiments, a subframe pattern repeats with some exceptions. In some embodiments, a subframe patterns can change dynamically. In some embodiments, the demand for resources for the first RAT is estimated for each of a plurality of first traffic priority groups and the demand for resources for the second RAT is estimated for each of a plurality of second traffic priority groups. In some embodiments, a subframe pattern is performed separately for downlink transmissions and uplink transmissions. In some embodiments, a first number of time slots between a time of a downlink assignment for a downlink transmission and a time of the downlink transmission is zero and a second number of time slots between a time of an uplink assignment for an uplink transmission and a time of the uplink transmission is one of 2 and 4. In some embodiments, the method also includes determining a subframe pattern for uplink transmissions followed by determining a subframe pattern for downlink transmissions. In some embodiments, a time between a subframe pattern for uplink transmissions and a subframe pattern for downlink transmissions is based at least in part on at least one of: a delay between resource arbitration and downlink or uplink transmission scheduling; a delay between scheduling and transmission of a downlink assignment or uplink grant on a physical downlink control channel, PDCCH; a delay between transmission of a downlink assignment and a corresponding physical downlink shared channel, PDSCH transmission; a delay between transmission of an uplink grant and a corresponding physical uplink shared channel, PUSCH, transmission; and a time when uplink radio resources are arbitrated when multiple k2 values are supported.

**[0023]** According to another aspect, a network node configured for arbitration of radio resources to share the radio resources between different radio access technologies, RATs. The network node includes: processing circuitry configured to: determine a demand for resources for a first RAT and for a second RAT; and perform one of: assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority than the first RAT to obtain radio resources; assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n: 1, a subframe pattern of n:1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources; and assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources.

**[0024]** According to this aspect, in some embodiments, the first RAT is New Radio, NR, and the second RAT is Long Term Evolution, LTE. In some embodiments, resource blocks of a subframe are assigned to communications of the higher priority RAT before remaining resource blocks of the subframe are assigned to communications of the lower priority RAT. In some embodiments, a subframe pattern repeats with some exceptions. In some embodiments, a subframe patterns can change dynamically. In some embodiments, the demand for resources for the first RAT is estimated for each of a plurality of first traffic priority groups and the demand for resources for the second RAT is estimated for each of a plurality of second traffic priority groups. In some embodiments, of a subframe pattern is performed separately for downlink transmissions and uplink transmissions. In some embodiments, a first number of time slots between a time of a downlink assignment for a downlink transmission and a time of the downlink transmission is zero and a second number of time slots between a time of an uplink assignment for an uplink transmission and a time of the uplink transmission is one of 2 and 4. In some embodiments, the processing circuitry is further configured to determine a subframe pattern for uplink transmissions followed by determining a subframe pattern for downlink transmissions. In some embodiments, a time between a subframe pattern for uplink transmissions and a subframe pattern for downlink transmissions is based at least on at least one of: a delay between resource arbitration and downlink or uplink transmission scheduling; a delay between scheduling and transmission of a downlink assignment or uplink grant on a physical downlink control channel, PDCCH; a delay between transmission of a downlink assignment and a corresponding physical downlink shared channel, PDSCH transmission; a delay between transmission of an uplink grant and a corresponding physical uplink shared channel, PUSCH, transmission; and a time when uplink radio resources are arbitrated when multiple k2 values are supported.

## Brief Description of the Drawings

**[0025]** A more complete understanding of the present embodiments, and the attendant advantages and features thereof, will be more readily understood by reference to the following detailed description when considered in conjunction with the accompanying drawings wherein:

- **[0026]** [FIG. 1](#fig-1) is an illustration of known spectrum sharing between LTE and NR;
- **[0027]** [FIG. 2](#fig-2) is an illustration of spectrum sharing between LTE and NR according to principles set forth herein;
- **[0028]** [FIG. 3](#fig-3) is a schematic diagram of an example network architecture illustrating a communication system according to principles disclosed herein;
- **[0029]** [FIG. 4](#fig-4) is a block diagram of a network node in communication with a wireless device over a wireless connection according to some embodiments of the present disclosure;
- **[0030]** [FIG. 5](#fig-5) is a flowchart of an example process in a network node for radio resource arbitration for spectrum sharing;
- **[0031]** [FIG. 6](#fig-6) is an illustration of spectrum sharing between LTE and NR according to principles set forth herein;
- **[0032]** [FIG. 7](#fig-7) is an illustration of a first example of LTE/NR scheduling;
- **[0033]** [FIG. 8](#fig-8) is an illustration of a second example of LTE/NR scheduling;
- **[0034]** [FIG. 9](#fig-9) is an illustration of a third example of LTE/NR scheduling;
- **[0035]** [FIG. 10](#fig-10) is an illustration of a fourth example of LTE/NR scheduling;
- **[0036]** [FIG. 11](#fig-11) is an illustration of a fifth example of LTE/NR scheduling;
- **[0037]** [FIG. 12](#fig-12) is an illustration of a sixth example of LTE/NR scheduling; and
- **[0038]** [FIG. 13](#fig-13) is an illustration of a seventh example of LTE/NR scheduling.

## Detailed Description

### Terminology

**[0039]** Before describing in detail example embodiments, it is noted that the embodiments reside primarily in combinations of apparatus components and processing steps related to radio resource arbitration for spectrum sharing. Accordingly, components have been represented where appropriate by conventional symbols in the drawings, showing only those specific details that are pertinent to understanding the embodiments so as not to obscure the disclosure with details that will be readily apparent to those of ordinary skill in the art having the benefit of the description herein.

**[0040]** As used herein, relational terms, such as "first" and "second," "top" and "bottom," and the like, may be used solely to distinguish one entity or element from another entity or element without necessarily requiring or implying any physical or logical relationship or order between such entities or elements.

**[0041]** As used herein, relational terms, such as "first" and "second," "top" and "bottom," and the like, may be used solely to distinguish one entity or element from another entity or element without necessarily requiring or implying any physical or logical relationship or order between such entities or elements. The terminology used herein is for the purpose of describing particular embodiments only and is not intended to be limiting of the concepts described herein. As used herein, the singular forms "a", "an" and "the" are intended to include the plural forms as well, unless the context clearly indicates otherwise. It will be further understood that the terms "comprises," "comprising," "includes" and/or "including" when used herein, specify the presence of stated features, integers, steps, operations, elements, and/or components, but do not preclude the presence or addition of one or more other features, integers, steps, operations, elements, components, and/or groups thereof.

**[0042]** In embodiments described herein, the joining term, "in communication with" and the like, may be used to indicate electrical or data communication, which may be accomplished by physical contact, induction, electromagnetic radiation, radio signaling, infrared signaling or optical signaling, for example. One having ordinary skill in the art will appreciate that multiple components may interoperate and modifications and variations are possible of achieving the electrical and data communication.

**[0043]** In some embodiments described herein, the term "coupled," "connected," and the like, may be used herein to indicate a connection, although not necessarily directly, and may include wired and/or wireless connections.

**[0044]** The terminology used herein is for the purpose of describing particular embodiments only and is not intended to be limiting of the concepts described herein. As used herein, the singular forms "a", "an" and "the" are intended to include the plural forms as well, unless the context clearly indicates otherwise. It will be further understood that the terms "comprises," "comprising." "includes" and/or "including" when used herein, specify the presence of stated features, integers, steps, operations, elements, and/or components, but do not preclude the presence or addition of one or more other features, integers, steps, operations, elements, components, and/or groups thereof.

**[0045]** The term "network node" used herein can be any kind of network node comprised in a radio network which may further comprise any of base station (BS), radio base station, base transceiver station (BTS), base station controller (BSC), radio network controller (RNC), g Node B (gNB), evolved Node B (eNB or eNodeB), Node B, multi-standard radio (MSR) radio node such as MSR BS, multi-cell/multicast coordination entity (MCE), relay node, donor node controlling relay, radio access point (AP), transmission points, transmission nodes, Remote Radio Unit (RRU) Remote Radio Head (RRH), a core network node (e.g., mobile management entity (MME), self-organizing network (SON) node, a coordinating node, positioning node, MDT node, etc.), an external node (e.g., 3rd party node, a node external to the current network), nodes in distributed antenna system (DAS), a spectrum access system (SAS) node, an element management system (EMS), etc. The network node may also comprise test equipment. The term "radio node" used herein may be used to also denote a wireless device (WD) such as a wireless device (WD) or a radio network node.

**[0046]** In some embodiments, the non-limiting terms wireless device (WD) or a user equipment (UE) are used interchangeably. The WD herein can be any type of wireless device capable of communicating with a network node or another WD over radio signals, such as wireless device (WD). The WD may also be a radio communication device, target device, device to device (D2D) WD, machine type WD or WD capable of machine to machine communication (M2M), low-cost and/or low-complexity WD, a sensor equipped with WD, Tablet, mobile terminals, smart phone, laptop embedded equipped (LEE), laptop mounted equipment (LME), USB dongles, Customer Premises Equipment (CPE), an Internet of Things (IoT) device, or a Narrowband IoT (NB-IoT) device etc.

**[0047]** Also, in some embodiments the generic term "radio network node" is used. It can be any kind of a radio network node which may comprise any of base station, radio base station, base transceiver station, base station controller, network controller, RNC, evolved Node B (eNB), Node B, gNB, Multi-cell/multicast Coordination Entity (MCE), relay node, access point, radio access point, Remote Radio Unit (RRU) Remote Radio Head (RRH).

**[0048]** Note that although terminology from one particular wireless system, such as, for example, 3GPP LTE and/or New Radio (NR), may be used in this disclosure, this should not be seen as limiting the scope of the disclosure to only the aforementioned system. Other wireless systems, including without limitation Wide Band Code Division Multiple Access (WCDMA), Worldwide Interoperability for Microwave Access (WiMax), Ultra Mobile Broadband (UMB) and Global System for Mobile Communications (GSM), may also benefit from exploiting the ideas covered within this disclosure.

**[0049]** Note further, that functions described herein as being performed by a wireless device or a network node may be distributed over a plurality of wireless devices and/or network nodes. In other words, it is contemplated that the functions of the network node and wireless device described herein are not limited to performance by a single physical device and, in fact, can be distributed among several physical devices.

**[0050]** Unless otherwise defined, all terms (including technical and scientific terms) used herein have the same meaning as commonly understood by one of ordinary skill in the art to which this disclosure belongs. It will be further understood that terms used herein should be interpreted as having a meaning that is consistent with their meaning in the context of this specification and the relevant art and will not be interpreted in an idealized or overly formal sense unless expressly so defined herein.

### System architecture

**[0051]** Referring again to the drawing figures, in which like elements are referred to by like reference numerals, there is shown in [FIG. 3](#fig-3) a schematic diagram of a communication system **10**, according to an embodiment, such as a 3GPP-type cellular network that may support standards such as LTE and/or NR (5G), which comprises an access network **12**, such as a radio access network, and a core network **14**. The access network **12** comprises a plurality of network nodes **16***a*, **16***b*, **16***c* (referred to collectively as network nodes **16**), such as NBs, eNBs, gNBs or other types of wireless access points, each defining a corresponding coverage area **18***a*, **18***b*, **18***c* (referred to collectively as coverage areas **18**). Each network node **16***a*, **16***b*, **16***c* is connectable to the core network **14** over a wired or wireless connection **20**. A first wireless device (WD) **22***a* located in coverage area **18***a* is configured to wirelessly connect to, or be paged by, the corresponding network node **16***a*. A second WD **22***b* in coverage area **18***b* is wirelessly connectable to the corresponding network node **16***b*. While a plurality of WDs **22***a*, **22***b* (collectively referred to as wireless devices **22**) are illustrated in this example, the disclosed embodiments are equally applicable to a situation where a sole WD is in the coverage area or where a sole WD is connecting to the corresponding network node **16**. Note that although only two WDs **22** and three network nodes **16** are shown for convenience, the communication system may include many more WDs **22** and network nodes **16**.

<a id="fig-3"></a>

<p align="center">
  <img src="figures/fig-03.svg" alt="FIG. 3: Communication system 10 with access network 12, core network 14, network nodes 16a to 16c, coverage areas 18a to 18c, connection 20, wireless devices 22a and 22b, and subframe determiner unit 24" width="760">
  <br>
  <b>FIG. 3.</b> Example network architecture
</p>

> **Note:** The original draws the core network 14 inside the outline of the access network 12. The redraw places them side by side, because [0051] describes them as separate parts of the communication system 10.

<details>
<summary>Reference numerals</summary>

| Numeral | Element |
|---|---|
| 10 | Communication system |
| 12 | Access network |
| 14 | Core network |
| 16a, 16b, 16c | Network nodes |
| 18a, 18b, 18c | Coverage areas |
| 20 | Wired or wireless connection between network node and core network |
| 22a, 22b | Wireless devices (WDs) |
| 24 | Subframe determiner unit |

</details>

<details>
<summary>Mermaid version (editable)</summary>

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 40, "subGraphTitleMargin": {"top": 4, "bottom": 10}}}}%%
flowchart TB
    subgraph SYS["Communication system 10"]
        direction TB
        subgraph AN["Access network 12"]
            subgraph CC["Coverage area 18c"]
                direction TB
                NC["Network node 16c"]
                SDU["Subframe determiner<br/>unit 24"]
            end
            subgraph CB["Coverage area 18b"]
                direction TB
                NB["Network node 16b"]
                WB["Wireless device 22b"]
            end
            subgraph CA["Coverage area 18a"]
                direction TB
                NA["Network node 16a"]
                WA["Wireless device 22a"]
            end
        end
        CN(["Core network 14"])
    end
    NA -. wireless .- WA
    NB -. wireless .- WB
    SDU --- NC
    NC -- "Connection 20" --- CN
    classDef node16 fill:#1f5fa8,stroke:#1f5fa8,color:#ffffff
    classDef device fill:#dbe8f6,stroke:#1f5fa8,color:#1b2733
    classDef unit fill:#f8cf95,stroke:#b8741a,color:#1b2733
    classDef core fill:#e9edf2,stroke:#5b6875,color:#1b2733
    class NA,NB,NC node16
    class WA,WB device
    class SDU unit
    class CN core
    classDef outer fill:#ffffff,stroke:#5b6875,color:#1b2733
    classDef access fill:#f4f8fc,stroke:#1f5fa8,color:#1b2733
    classDef area fill:#ffffff,stroke:#8fb2d8,color:#1b2733
    class SYS outer
    class AN access
    class CA,CB,CC area
```

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-03.png" alt="FIG. 3 as printed in the patent" width="600">
</p>

</details>

**[0052]** Also, it is contemplated that a WD **22** can be in simultaneous communication and/or configured to separately communicate with more than one network node **16** and more than one type of network node **16**. For example, a WD **22** can have dual connectivity with a network node **16** that supports LTE and the same or a different network node **16** that supports NR. As an example, WD **22** can be in communication with an eNB for LTE/E-UTRAN and a gNB for NR/NG-RAN.

**[0053]** A network node **16** (eNB or gNB) is configured to include a subframe determiner unit determining a subframe pattern of 1:1:1:2n−1 or a subframe pattern of n:1.

### Network node and wireless device

**[0054]** Example implementations, in accordance with an embodiment, of the WD **22** and network node **16** discussed in the preceding paragraphs will now be described with reference to [FIG. 4](#fig-4).

<a id="fig-4"></a>

<p align="center">
  <img src="figures/fig-04.svg" alt="FIG. 4: Block diagram of wireless device 22 and network node 16 connected by wireless connection 32" width="760">
  <br>
  <b>FIG. 4.</b> Network node in communication with a wireless device
</p>

<details>
<summary>Mermaid version (editable)</summary>

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 15, "rankSpacing": 28, "padding": 8, "subGraphTitleMargin": {"top": 2, "bottom": 6}}}}%%
flowchart LR
    subgraph WD["Wireless device 22"]
        direction TB
        subgraph WSW["SW 56"]
            APP["Client application 58"]
        end
        subgraph WHW["HW 44"]
            direction TB
            subgraph WRI["Radio interface 46"]
                WANT["Antennas 48"]
            end
            subgraph WPC["Processing circuitry 50"]
                direction TB
                WMEM["Memory 54"] ~~~ WPROC["Processor 52"]
            end
            WRI ~~~ WPC
        end
        WSW ~~~ WHW
    end
    subgraph NN["Network node 16"]
        direction TB
        NSW["SW 42"]
        subgraph NHW["HW 28"]
            direction TB
            subgraph NRI["Radio interface 30"]
                NANT["Antennas 34"]
            end
            subgraph NPC["Processing circuitry 36"]
                direction TB
                NMEM["Memory 40"]
                subgraph NPROC["Processor 38"]
                    SDU["Subframe determiner<br/>unit 24"]
                end
                NMEM ~~~ NPROC
            end
            NRI ~~~ NPC
        end
        NSW ~~~ NHW
    end
    WD <-. "Wireless<br/>connection 32" .-> NN
    classDef part fill:#dbe8f6,stroke:#1f5fa8,color:#1b2733
    classDef unit fill:#f8cf95,stroke:#b8741a,color:#1b2733
    class APP,WANT,WMEM,WPROC,NSW,NANT,NMEM part
    class SDU unit
    classDef outer fill:#ffffff,stroke:#1b2733,color:#1b2733
    classDef group fill:#f4f6f8,stroke:#5b6875,color:#1b2733
    classDef inner fill:#ffffff,stroke:#8fb2d8,color:#1b2733
    class WD,NN outer
    class WSW,WHW,NHW group
    class WRI,WPC,NRI,NPC,NPROC inner
```

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-04.png" alt="FIG. 4 as printed in the patent" width="600">
</p>

</details>

**[0055]** The communication system **10** includes a network node **16** provided in a communication system **10** and including hardware **28** enabling it to communicate with the WD **22**. The hardware **28** may include a radio interface **30** for setting up and maintaining at least a wireless connection **32** with a WD **22** located in a coverage area **18** served by the network node **16**. The radio interface **30** may be formed as or may include, for example, one or more RF transmitters, one or more RF receivers, and/or one or more RF transceivers. The radio interface **30** includes an array of antennas **34** to radiate and receive signal(s) carrying electromagnetic waves.

**[0056]** In the embodiment shown, the hardware **28** of the network node **16** further includes processing circuitry **36**. The processing circuitry **36** may include a processor **38** and a memory **40**. In particular, in addition to or instead of a processor, such as a central processing unit, and memory, the processing circuitry **36** may comprise integrated circuitry for processing and/or control, e.g., one or more processors and/or processor cores and/or FPGAs (Field Programmable Gate Array) and/or ASICs (Application Specific Integrated Circuitry) adapted to execute instructions. The processor **38** may be configured to access (e.g., write to and/or read from) the memory **40**, which may comprise any kind of volatile and/or nonvolatile memory, e.g., cache and/or buffer memory and/or RAM (Random Access Memory) and/or ROM (Read-Only Memory) and/or optical memory and/or EPROM (Erasable Programmable Read-Only Memory).

**[0057]** Thus, the network node **16** further has software **42** stored internally in, for example, memory **40**, or stored in external memory (e.g., database, storage array, network storage device, etc.) accessible by the network node **16** via an external connection. The software **42** may be executable by the processing circuitry **36**. The processing circuitry **36** may be configured to control any of the methods and/or processes described herein and/or to cause such methods, and/or processes to be performed, e.g., by network node **16**. Processor **38** corresponds to one or more processors **38** for performing network node **16** functions described herein. The memory **40** is configured to store data, programmatic software code and/or other information described herein. In some embodiments, the software **42** may include instructions that, when executed by the processor **38** and/or processing circuitry **36**, causes the processor **38** and/or processing circuitry **36** to perform the processes described herein with respect to network node **16**. For example, processing circuitry **36** of the network node **16** may include a subframe determiner unit determining a subframe pattern of 1:1:1:2n−1 or a subframe pattern of n:1.

**[0058]** The communication system **10** further includes the WD **22** already referred to. The WD **22** may have hardware **44** that may include a radio interface **46** configured to set up and maintain a wireless connection **32** with a network node **16** serving a coverage area **18** in which the WD **22** is currently located. The radio interface **46** may be formed as or may include, for example, one or more RF transmitters, one or more RF receivers, and/or one or more RF transceivers. The radio interface **46** includes an array of antennas **48** to radiate and receive signal(s) carrying electromagnetic waves.

**[0059]** The hardware **44** of the WD **22** further includes processing circuitry **50**. The processing circuitry **50** may include a processor **52** and memory **54**. In particular, in addition to or instead of a processor, such as a central processing unit, and memory, the processing circuitry **50** may comprise integrated circuitry for processing and/or control, e.g., one or more processors and/or processor cores and/or FPGAs (Field Programmable Gate Array) and/or ASICs (Application Specific Integrated Circuitry) adapted to execute instructions. The processor **52** may be configured to access (e.g., write to and/or read from) memory **54**, which may comprise any kind of volatile and/or nonvolatile memory, e.g., cache and/or buffer memory and/or RAM (Random Access Memory) and/or ROM (Read-Only Memory) and/or optical memory and/or EPROM (Erasable Programmable Read-Only Memory).

**[0060]** Thus, the WD **22** may further comprise software **56**, which is stored in, for example, memory **54** at the WD **22**, or stored in external memory (e.g., database, storage array, network storage device, etc.) accessible by the WD **22**. The software **56** may be executable by the processing circuitry **50**. The software **56** may include a client application **58**. The client application **58** may be operable to provide a service to a human or non-human user via the WD **22**.

**[0061]** The processing circuitry **50** may be configured to control any of the methods and/or processes described herein and/or to cause such methods, and/or processes to be performed, e.g., by WD **22**. The processor **52** corresponds to one or more processors **52** for performing WD **22** functions described herein. The WD **22** includes memory **54** that is configured to store data, programmatic software code and/or other information described herein. In some embodiments, the software **56** and/or the client application **58** may include instructions that, when executed by the processor **52** and/or processing circuitry **50**, causes the processor **52** and/or processing circuitry **50** to perform the processes described herein with respect to WD **22**.

**[0062]** In some embodiments, the inner workings of the network node **16** and WD **22** may be as shown in [FIG. 4](#fig-4) and independently, the surrounding network topology may be that of [FIG. 3](#fig-3).

**[0063]** The wireless connection **32** between the WD **22** and the network node **16** is in accordance with the teachings of the embodiments described throughout this disclosure. More precisely, the teachings of some of these embodiments may improve the data rate, latency, and/or power consumption and thereby provide benefits such as reduced user waiting time, relaxed restriction on file size, better responsiveness, extended battery lifetime, etc. In some embodiments, a measurement procedure may be provided for the purpose of monitoring data rate, latency and other factors on which the one or more embodiments improve.

**[0064]** Although [FIGS. 3](#fig-3) and [4](#fig-4) show various "units" such as subframe determiner unit **24** as being within a respective processor, it is contemplated that these units may be implemented such that a portion of the unit is stored in a corresponding memory within the processing circuitry. In other words, the units may be implemented in hardware or in a combination of hardware and software within the processing circuitry.

### Arbitration process

**[0065]** [FIG. 5](#fig-5) is a flowchart of an example process in a network node **16** for radio resource arbitration for spectrum sharing. One or more blocks described herein may be performed by one or more elements of network node **16** such as by one or more of processing circuitry **36** (including the subframe determining unit **24**), processor **38**, and/or radio interface **30**. Network node **16** such as via processing circuitry **36** and/or processor **38** and/or radio interface **30** is configured to determine a demand for resources for a first RAT and for a second RAT, (Block **S100**) and performing one of: assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority than the first RAT to obtain radio resources (Block **S102**). The process also includes assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n:1, a subframe pattern of n:1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources (Block **S104**). The process further includes, assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources (Block **S106**).

<a id="fig-5"></a>

<p align="center">
  <img src="figures/fig-05.svg" alt="FIG. 5: Flowchart with blocks S100, S102, S104 and S106" width="760">
  <br>
  <b>FIG. 5.</b> Example process for radio resource arbitration
</p>

> **Note:** The blocks are drawn in sequence, but S100 reads "perform one of", so S102, S104 and S106 are alternatives.

<details>
<summary>Mermaid version (editable)</summary>

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 620}}}%%
flowchart TD
    B(["BEGIN"]) --> S100
    S100["<b>S100</b><br/>Determine a demand for resources for a first RAT and for a second RAT; and perform one of:"]
    S100 --> S102
    S102["<b>S102</b><br/>Assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, then determine a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority that the first RAT to obtain radio resources"]
    S102 --> S104
    S104["<b>S104</b><br/>Assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determine a subframe pattern of n:1, a subframe pattern of n:1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources"]
    S104 --> S106
    S106["<b>S106</b><br/>Assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determine a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources"]
    S106 --> E(["END"])
    classDef step fill:#dbe8f6,stroke:#1f5fa8,color:#1b2733
    classDef term fill:#e9edf2,stroke:#5b6875,color:#1b2733
    class S100,S102,S104,S106 step
    class B,E term
```

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-05.png" alt="FIG. 5 as printed in the patent" width="600">
</p>

</details>

**[0066]** Having described the general process flow of arrangements of the disclosure and having provided examples of hardware and software arrangements for implementing the processes and functions of the disclosure, the sections below provide details and examples of arrangements for radio resource arbitration for spectrum sharing.

**[0067]** Some embodiments have at least one of the following advantages:

- **[0068]** Improve throughput and user experience;
- **[0069]** Minimize resource waste; and/or
- **[0070]** Minimize starvation of any types of traffic.

### Timing and UL/DL coordination

**[0071]** In this disclosure, a spectrum sharing (SS) cell refers to a cell that provide both LTE and NR services. Both LTE and NR signals and channels can be transmitted by the SS cell.

**[0072]** To simplify the description, assume that for the NR DL, K<sub>0</sub>=0. For NR UL, K<sub>2</sub> can be 4 or 2. The solution described below can be used with straight-forward modifications when K<sub>0</sub> and K<sub>2</sub> can take different values.

**[0073]** For UL resource arbitration, assuming the resource arbitration is done one subframe before scheduling, the question arises as to what resources are for which subframe given that the PUSCH can be transmitted in different subframes.

**[0074]** According to some embodiments, the resource arbitration is performed for the PUSCH with K<sub>2</sub>=4. This K<sub>2</sub> is common for NR and LTE although K<sub>2</sub> is not explicitly defined in LTE. There is also PUSCH transmissions in other subframes.

**[0075]** For the LTE PUSCH for LTE message 3, there is a largest delay between UL scheduling and the corresponding PUSCH transmission. In this case, LTE is assigned the resources needed to carry LTE message 3. For the NR PUSCH with K<sub>2</sub>=2, demand is taken into account when performing resource arbitration for the PUSCH with K<sub>2</sub>=4. Basically, for UL resource arbitration, the demand can be from multiple K<sub>2</sub> values. This ensures that the NR UL traffic with K<sub>2</sub>=2 is not starved. This also means that not all UL RBs assigned to NR will be used immediately for the PUSCH with K<sub>2</sub>=4. Most of the RBs are likely used later for the PUSCH with K<sub>2</sub>=2. See [FIG. 6](#fig-6). Please note the figure is for the specific K<sub>2</sub> values mentioned here. The principles described here apply to other K<sub>2</sub> values.

<a id="fig-6"></a>

<p align="center">
  <img src="figures/fig-06.svg" alt="FIG. 6: Timing of DL and UL resource arbitration, scheduling and transmission over subframes n-1 to n+6" width="760">
  <br>
  <b>FIG. 6.</b> Arbitration timing for K<sub>2</sub>=4 and K<sub>2</sub>=2
</p>

<details>
<summary>Table version</summary>

| | n−1 | n | n+1 | n+2 | n+3 | n+4 | n+5 | n+6 |
|---|---|---|---|---|---|---|---|---|
| *(unlabeled row)* | DL resource arbitration | DL NR/LTE scheduler | | NR/LTE PDCCH PDSCH | | | | |
| **K2=4** | UL resource arbitration | UL NR/LTE scheduler | | | | | | NR/LTE PUSCH |
| **K2=2** | | | | NR DL/UL scheduler | | NR PDCCH | | NR PUSCH |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-06.png" alt="FIG. 6 as printed in the patent" width="600">
</p>

</details>

**[0076]** There are other potential issues to consider:

- **[0077]** In subframe n−1, when some UL RBs are assigned to NR but no DL RBs are assigned to NR, no NR UL traffic with K<sub>2</sub>=4 can be scheduled in subframe n since there are no DL RBs to carry the UL grant for K<sub>2</sub>=4; and
- **[0078]** Assume that both UL and DL RBs are assigned to NR when doing resource arbitration in subframe n−1. Since the traffic demand for K<sub>2</sub>=2 is also considered when doing UL resource division for K<sub>2</sub>=4, some of the UL RBs in subframe n+6 are intended for traffic with K<sub>2</sub>=2. When no DL RBs are assigned to NR in subframe n+1, the NR UL scheduler can't schedule any UL transmissions with K<sub>2</sub>=2 in subframe n+2 since there is no DL RBs to carry UL grants for K<sub>2</sub>=2.

**[0079]** The following are proposed to address the problem described above:

- **[0080]** Coordination within the same subframe;

  **[0081]** In any subframe, when UL RBs are assigned to NR intended for traffic with K<sub>2</sub>=4, DL resource arbitration should try to assign some DL RBs to NR so that UL grant for K<sub>2</sub>=4 can be transmitted.

- **[0082]** Coordination between different subframes.

  **[0083]** In a subframe, when UL resource division determines to assign some UL RBs to NR and it is known that some of the RBs are intended for traffic with K<sub>2</sub>=2, the DL resource division 2 subframes later may try to assign NR some DL RBs to carry the UL grant.

**[0084]** If DL RBs and UL RBs can be assigned to the NR in any subframe, then the coordination principles set forth herein can be followed. However, there are additional restrictions.

### Subframe priority patterns

**[0085]** For spectrum sharing, wireless operators want to control the resources assigned to NR relative to LTE when both NR and LTE have large demand. For example, one option is to assign roughly equal amounts of resources to NR and LTE. This may be referred to as a "fair" policy. This can be achieved by assign about equal amount of subframes to NR and LTE. Let's start from one subframe. In this subframe, NR traffic has higher priority. This subframe will be assigned to NR when NR has enough traffic to fill the whole subframe. When NR traffic can't fill the whole subframe, the remaining RBs can be assigned to LTE. Then LTE traffic has higher priority in the next subframe. This subframe will be assigned to LTE when LTE has enough traffic to fill the whole subframe. Similarly, when LTE traffic can't fill the whole subframe, the remaining RBs can be assigned to NR. This process goes on for the following subframes. With this option, it is easy to follow the coordination rules above. Specifically, the UL always alternate between NR and LTE. The DL can follow the UL pattern but with a delay of 2 subframes. [FIG. 7](#fig-7) shows NR traffic has higher priority in NR subframes. But this doesn't mean those subframes are assigned entirely to NR. They are assigned to NR when NR has enough traffic. When NR doesn't have enough traffic, a certain number of RBs are assigned to NR based at least in part on NR demand. Also, [FIG. 7](#fig-7) shows resource arbitration, which happens a few subframe earlier than the actual PDSCH or PUSCH transmissions over the air. The pattern in [FIG. 7](#fig-7) allows UL/DL coordination within the same subframe as well as between different subframes. The DL pattern may be slightly different from the UL pattern due to multimedia broadcast multicast service over single frequency network (MBSFN) subframes. In MBSFN subframes, it is possible that only NR DL traffic can be transmitted. In this case, LTE subframes and NR subframes would not alternate all the time. One may see 3 NR subframes in a row since the pattern is punctured by MBSFN subframes, for example.

<a id="fig-7"></a>

<p align="center">
  <img src="figures/fig-07.svg" alt="FIG. 7: Alternating NR and LTE priority in UL, with DL following 2 subframes later" width="760">
  <br>
  <b>FIG. 7.</b> First example of LTE/NR scheduling: pattern 1:1 ("fair" policy)
</p>

> **Note (FIGS. 7–13):** Each cell names the RAT that has **higher priority** in that subframe. The subframe numbers 1–10 were added for reference, because the drawings do not number the columns. The unlabeled arrow above the grid in the original FIG. 7 is left out of the redraw. In every drawing the DL pattern follows the UL pattern with a delay of 2 subframes.

<details>
<summary>Table version</summary>

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **UL** | **NR** | LTE | **NR** | LTE | **NR** | LTE | **NR** | LTE | **NR** | LTE |
| **DL** | | | **NR** | LTE | **NR** | LTE | **NR** | LTE | **NR** | |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-07.png" alt="FIG. 7 as printed in the patent" width="600">
</p>

</details>

**[0086]** Sometimes operators want to give LTE more resources. For example, the operators may want to split resources between NR and LTE in a ratio of about 1:3. In this case, a pattern of 1 NR subframe followed by 3 consecutive LTE subframes is not good. See [FIG. 8](#fig-8). One can see that this pattern allows coordination between different subframes, but it fails to coordinate within the same subframe. One can shift the DL pattern to enable coordination within the same subframe, but then the coordination between different subframes is lost.

<a id="fig-8"></a>

<p align="center">
  <img src="figures/fig-08.svg" alt="FIG. 8: One NR subframe followed by three LTE subframes" width="760">
  <br>
  <b>FIG. 8.</b> Second example: pattern 1:3
</p>

<details>
<summary>Table version</summary>

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **UL** | **NR** | LTE | LTE | LTE | **NR** | LTE | LTE | LTE | **NR** | LTE |
| **DL** | | | **NR** | LTE | LTE | LTE | **NR** | LTE | LTE | LTE |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-08.png" alt="FIG. 8 as printed in the patent" width="600">
</p>

</details>

**[0087]** An example of a pattern to solve the coordination issue in this case is shown in [FIG. 9](#fig-9). The pattern is 1:1:1:5 (1 NR subframe, followed by 1 LTE subframe, followed by 1 NR subframe and then followed by 5 LTE subframes). This pattern satisfies the NR to LTE resource ratio of 1:3 and it allows coordination within the same subframe as well as coordination between different subframes. Unlike the "fair" case where in-subframe coordination is achieved in every other subframe, the in-subframe coordination is achieved every 8 subframes. This means that NR UL traffic with K<sub>2</sub>=4 may be delayed by up to 8 ms. The impact due to this is not significant in most cases. Similarly, when there are some MBSFN subframes and they can only be used for NR DL, the DL subframe pattern may be different from 1:1:1:5 at times.

<a id="fig-9"></a>

<p align="center">
  <img src="figures/fig-09.svg" alt="FIG. 9: Pattern of 1 NR, 1 LTE, 1 NR and 5 LTE subframes" width="760">
  <br>
  <b>FIG. 9.</b> Third example: pattern 1:1:1:5
</p>

<details>
<summary>Table version</summary>

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **UL** | **NR** | LTE | **NR** | LTE | LTE | LTE | LTE | LTE | **NR** | LTE |
| **DL** | | | **NR** | LTE | **NR** | LTE | LTE | LTE | LTE | LTE |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-09.png" alt="FIG. 9 as printed in the patent" width="600">
</p>

</details>

**[0088]** A similar issue may arise when operators want to split resources between NR and LTE in a ratio of about 1:2. In this case, a pattern of 1 NR subframe followed by 2 consecutive LTE subframes does not work, as shown in [FIG. 10](#fig-10). This pattern does not allow coordination both within a subframe and across different subframes.

<a id="fig-10"></a>

<p align="center">
  <img src="figures/fig-10.svg" alt="FIG. 10: One NR subframe followed by two LTE subframes" width="760">
  <br>
  <b>FIG. 10.</b> Fourth example: pattern 1:2
</p>

<details>
<summary>Table version</summary>

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **UL** | **NR** | LTE | LTE | **NR** | LTE | LTE | **NR** | LTE | LTE | **NR** |
| **DL** | | | **NR** | LTE | LTE | **NR** | LTE | LTE | **NR** | LTE |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-10.png" alt="FIG. 10 as printed in the patent" width="600">
</p>

</details>

**[0089]** In this case, the pattern in [FIG. 11](#fig-11) may be employed. The pattern is 1:1:1:3 (1 NR subframe, followed by 1 LTE subframe, followed by 1 NR subframe and then followed by 3 LTE subframes).

<a id="fig-11"></a>

<p align="center">
  <img src="figures/fig-11.svg" alt="FIG. 11: Pattern of 1 NR, 1 LTE, 1 NR and 3 LTE subframes" width="760">
  <br>
  <b>FIG. 11.</b> Fifth example: pattern 1:1:1:3
</p>

<details>
<summary>Table version</summary>

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **UL** | **NR** | LTE | **NR** | LTE | LTE | LTE | **NR** | LTE | **NR** | LTE |
| **DL** | | | **NR** | LTE | **NR** | LTE | LTE | LTE | **NR** | LTE |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-11.png" alt="FIG. 11 as printed in the patent" width="600">
</p>

</details>

**[0090]** In summary, when operators want to split resources between NR and LTE in a ratio of about 1:n (n>1), the pattern that allows UL and DL coordination is 1:1:1:2n−1 (1 NR subframe, followed by 1 LTE subframe, followed by 1 NR subframe and then followed by (2n−1) LTE subframes). Please note, although the proposed pattern allows coordination both within a subframe and across different subframes, the distance between two subframes in which NR has higher priority in both UL and DL increases with n. This means the UL traffic with K<sub>2</sub>=4 may be delayed and the delay may increase with n. It is also noted that the DL pattern may be different from 1:1:1:2n−1 when MBSFN subframes are encountered.

**[0091]** On the other hand, when operators want to split resources between NR and LTE in a ratio of about n:1 (n>1), the pattern of n:1 (n NR subframe, followed by 1 LTE subframe) can be employed. The patterns for 2:1 and 3:1 are shown in [FIGS. 12](#fig-12) and [13](#fig-13).

<a id="fig-12"></a>

<p align="center">
  <img src="figures/fig-12.svg" alt="FIG. 12: Two NR subframes followed by one LTE subframe" width="760">
  <br>
  <b>FIG. 12.</b> Sixth example: pattern 2:1
</p>

<details>
<summary>Table version</summary>

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **UL** | **NR** | **NR** | LTE | **NR** | **NR** | LTE | **NR** | **NR** | LTE | **NR** |
| **DL** | | | **NR** | **NR** | LTE | **NR** | **NR** | LTE | **NR** | **NR** |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-12.png" alt="FIG. 12 as printed in the patent" width="600">
</p>

</details>

<a id="fig-13"></a>

<p align="center">
  <img src="figures/fig-13.svg" alt="FIG. 13: Three NR subframes followed by one LTE subframe" width="760">
  <br>
  <b>FIG. 13.</b> Seventh example: pattern 3:1
</p>

<details>
<summary>Table version</summary>

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| **UL** | **NR** | **NR** | **NR** | LTE | **NR** | **NR** | **NR** | LTE | **NR** | **NR** |
| **DL** | | | **NR** | **NR** | **NR** | LTE | **NR** | **NR** | **NR** | LTE |

</details>

<details>
<summary>Original scanned drawing</summary>

<p align="center">
  <img src="figures/fig-13.png" alt="FIG. 13 as printed in the patent" width="600">
</p>

</details>

**Comparison of the patterns in FIGS. 7–13** *(added in transcription)*

| Figure | NR:LTE ratio | Pattern | Coordination within the same subframe and between different subframes |
|---|---|---|---|
| [FIG. 7](#fig-7) | 1:1 | 1:1 | Both |
| [FIG. 8](#fig-8) | 1:3 | 1:3 | Between different subframes only |
| [FIG. 9](#fig-9) | 1:3 | 1:1:1:5 | Both |
| [FIG. 10](#fig-10) | 1:2 | 1:2 | Between different subframes only |
| [FIG. 11](#fig-11) | 1:2 | 1:1:1:3 | Both |
| [FIG. 12](#fig-12) | 2:1 | 2:1 | Both |
| [FIG. 13](#fig-13) | 3:1 | 3:1 | Both |

The text states the result for FIGS. 7 to 9 and 11. For FIG. 10 it says only that the pattern does not allow both ([0088]), and for FIGS. 12 and 13 only that the pattern can be employed ([0091]). Those three results were read from the drawings.

### Priority groups and dynamic biasing

**[0092]** Both LTE and NR traffic can be divided into multiple priority groups. The demand can be estimated for each priority group. The biasing policy can be applied to one or more priority groups.

**[0093]** The biasing can be dynamically changed. For example, the quality of service (QoS) for each priority group can be monitored in real time. Based on the achieved QoS for one or more priority groups, a given biasing may be selected.

### Method and network node aspects

**[0094]** According to one aspect, a method in a network node **16** for arbitration of radio resources to share the radio resources between different radio access technologies, RATs. The method includes determining, via the processing circuitry **68**, a demand for resources for a first RAT and for a second RAT; and performing one of: assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority than the first RAT to obtain radio resources; assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n:1, a subframe pattern of n:1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources; and assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources

**[0095]** According to this aspect, in some embodiments, the first RAT is New Radio, NR, and the second RAT is Long Term Evolution, LTE. In some embodiments, resource blocks of a subframe are assigned to communications of the higher priority RAT before remaining resource blocks of the subframe are assigned to communications of the lower priority RAT. In some embodiments, a subframe pattern repeats with some exceptions. In some embodiments, a subframe patterns can change dynamically. In some embodiments, the demand for resources for the first RAT is estimated for each of a plurality of first traffic priority groups and the demand for resources for the second RAT is estimated for each of a plurality of second traffic priority groups. In some embodiments, a subframe pattern is performed separately for downlink transmissions and uplink transmissions. In some embodiments, a first number of time slots between a time of a downlink assignment for a downlink transmission and a time of the downlink transmission is zero and a second number of time slots between a time of an uplink assignment for an uplink transmission and a time of the uplink transmission is one of 2 and 4. In some embodiments, the method also includes determining a subframe pattern for uplink transmissions followed by determining a subframe pattern for downlink transmissions. In some embodiments, a time between a subframe pattern for uplink transmissions and a subframe pattern for downlink transmissions is based at least in part on at least one of: a delay between resource arbitration and downlink or uplink transmission scheduling; a delay between scheduling and transmission of a downlink assignment or uplink grant on a physical downlink control channel, PDCCH; a delay between transmission of a downlink assignment and a corresponding physical downlink shared channel, PDSCH transmission; a delay between transmission of an uplink grant and a corresponding physical uplink shared channel, PUSCH, transmission; and a time when uplink radio resources are arbitrated when multiple k2 values are supported.

**[0096]** According to another aspect, a network node **16** configured for arbitration of radio resources to share the radio resources between different radio access technologies, RATs. The network node **16** includes: processing circuitry **68** configured to: determine a demand for resources for a first RAT and for a second RAT; and perform one of: assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority than the first RAT to obtain radio resources; assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n:1, a subframe pattern of n:1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources; and assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources.

**[0097]** According to this aspect, in some embodiments, the first RAT is New Radio, NR, and the second RAT is Long Term Evolution, LTE. In some embodiments, resource blocks of a subframe are assigned to communications of the higher priority RAT before remaining resource blocks of the subframe are assigned to communications of the lower priority RAT. In some embodiments, a subframe pattern repeats with some exceptions. In some embodiments, a subframe patterns can change dynamically. In some embodiments, the demand for resources for the first RAT is estimated for each of a plurality of first traffic priority groups and the demand for resources for the second RAT is estimated for each of a plurality of second traffic priority groups. In some embodiments, of a subframe pattern is performed separately for downlink transmissions and uplink transmissions. In some embodiments, a first number of time slots between a time of a downlink assignment for a downlink transmission and a time of the downlink transmission is zero and a second number of time slots between a time of an uplink assignment for an uplink transmission and a time of the uplink transmission is one of 2 and 4. In some embodiments, the processing circuitry **68** is further configured to determine a subframe pattern for uplink transmissions followed by determining a subframe pattern for downlink transmissions. In some embodiments, a time between a subframe pattern for uplink transmissions and a subframe pattern for downlink transmissions is based at least in part on at least one of: a delay between resource arbitration and downlink or uplink transmission scheduling; a delay between scheduling and transmission of a downlink assignment or uplink grant on a physical downlink control channel, PDCCH; a delay between transmission of a downlink assignment and a corresponding physical downlink shared channel, PDSCH transmission; a delay between transmission of an uplink grant and a corresponding physical uplink shared channel, PUSCH, transmission; and a time when uplink radio resources are arbitrated when multiple k2 values are supported.

### Implementation and scope

**[0098]** As will be appreciated by one of skill in the art, the concepts described herein may be embodied as a method, data processing system, and/or computer program product. Accordingly, the concepts described herein may take the form of an entirely hardware embodiment, an entirely software embodiment or an embodiment combining software and hardware aspects all generally referred to herein as a "circuit" or "module." Furthermore, the disclosure may take the form of a computer program product on a tangible computer usable storage medium having computer program code embodied in the medium that can be executed by a computer. Any suitable tangible computer readable medium may be utilized including hard disks, CD-ROMs, electronic storage devices, optical storage devices, or magnetic storage devices.

**[0099]** Some embodiments are described herein with reference to flowchart illustrations and/or block diagrams of methods, systems and computer program products. It will be understood that each block of the flowchart illustrations and/or block diagrams, and combinations of blocks in the flowchart illustrations and/or block diagrams, can be implemented by computer program instructions. These computer program instructions may be provided to a processor of a general purpose computer, special purpose computer, or other programmable data processing apparatus to produce a machine, such that the instructions, which execute via the processor of the computer or other programmable data processing apparatus, create means for implementing the functions/acts specified in the flowchart and/or block diagram block or blocks.

**[0100]** These computer program instructions may also be stored in a computer readable memory or storage medium that can direct a computer or other programmable data processing apparatus to function in a particular manner, such that the instructions stored in the computer readable memory produce an article of manufacture including instruction means which implement the function/act specified in the flowchart and/or block diagram block or blocks.

**[0101]** The computer program instructions may also be loaded onto a computer or other programmable data processing apparatus to cause a series of operational steps to be performed on the computer or other programmable apparatus to produce a computer implemented process such that the instructions which execute on the computer or other programmable apparatus provide steps for implementing the functions/acts specified in the flowchart and/or block diagram block or blocks. It is to be understood that the functions/acts noted in the blocks may occur out of the order noted in the operational illustrations. For example, two blocks shown in succession may in fact be executed substantially concurrently or the blocks may sometimes be executed in the reverse order, depending upon the functionality/acts involved. Although some of the diagrams include arrows on communication paths to show a primary direction of communication, it is to be understood that communication may occur in the opposite direction to the depicted arrows.

**[0102]** Computer program code for carrying out operations of the concepts described herein may be written in an object oriented programming language such as Java® or C++. However, the computer program code for carrying out operations of the disclosure may also be written in conventional procedural programming languages, such as the "C" programming language. The program code may execute entirely on the user's computer, partly on the user's computer, as a stand-alone software package, partly on the user's computer and partly on a remote computer or entirely on the remote computer. In the latter scenario, the remote computer may be connected to the user's computer through a local area network (LAN) or a wide area network (WAN), or the connection may be made to an external computer (for example, through the Internet using an Internet Service Provider).

**[0103]** Many different embodiments have been disclosed herein, in connection with the above description and the drawings. It will be understood that it would be unduly repetitious and obfuscating to literally describe and illustrate every combination and subcombination of these embodiments. Accordingly, all embodiments can be combined in any way and/or combination, and the present specification, including the drawings, shall be construed to constitute a complete written description of all combinations and subcombinations of the embodiments described herein, and of the manner and process of making and using them, and shall support claims to any such combination or subcombination.

**[0104]** It will be appreciated by persons skilled in the art that the embodiments described herein are not limited to what has been particularly shown and described herein above. In addition, unless mention was made above to the contrary, it should be noted that all of the accompanying drawings are not to scale. A variety of modifications and variations are possible in light of the above teachings without departing from the scope of the following claims.

---

## Claims

**1.** A method in a network node for arbitration of radio resources to share the radio resources between different radio access technologies, RATs, the method comprising:

- determining a demand for resources for a first RAT and for a second RAT; and
- performing one of:
  - assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority than the first RAT to obtain radio resources;
  - assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n:1, a subframe pattern of n:1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources; and
  - assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources.

**2.** The method of claim **1**, wherein the first RAT is New Radio, NR, and the second RAT is Long Term Evolution, LTE.

**3.** The method of claim **1**, wherein resource blocks of a subframe are assigned to communications of the higher priority RAT before remaining resource blocks of the subframe are assigned to communications of the lower priority RAT.

**4.** The method of claim **1**, wherein a subframe pattern repeats.

**5.** The method of claim **1**, wherein a subframe patterns can change dynamically.

**6.** The method of claim **1**, wherein the demand for resources for the first RAT is estimated for each of a plurality of first traffic priority groups and the demand for resources for the second RAT is estimated for each of a plurality of second traffic priority groups.

**7.** The method of claim **1**, wherein of a subframe pattern is performed separately for downlink transmissions and uplink transmissions.

**8.** The method of claim **1**, wherein a first number of time slots between a time of a downlink assignment for a downlink transmission and a time of the downlink transmission is zero and a second number of time slots between a time of an uplink assignment for an uplink transmission and a time of the uplink transmission is one of 2 and 4.

**9.** The method of claim **1**, further comprising determining a subframe pattern for uplink transmissions followed by determining a subframe pattern for downlink transmissions.

**10.** The method of claim **9**, wherein a time between a subframe pattern for uplink transmissions and a subframe pattern for downlink transmissions is based at least in part on at least one of:

- a delay between resource arbitration and downlink or uplink transmission scheduling;
- a delay between scheduling and transmission of a downlink assignment or uplink grant on a physical downlink control channel, PDCCH;
- a delay between transmission of a downlink assignment and a corresponding physical downlink shared channel, PDSCH transmission;
- a delay between transmission of an uplink grant and a corresponding physical uplink shared channel, PUSCH, transmission; and
- a time when uplink radio resources are arbitrated when multiple k2 values are supported.

**11.** A network node configured for arbitration of radio resources to share the radio resources between different radio access technologies, RATs, the network node comprising processing circuitry configured to:

- determine a demand for resources for a first RAT and for a second RAT; and
- perform one of:
  - assuming a preferred resource split ratio of 1 to n between the first RAT and the second RAT when both RATs have enough demand, n being an integer greater than 1, and determining a subframe pattern of 1:1:1:2n−1, a subframe pattern of 1:1:1:2n−1 meaning that the first RAT has higher priority than the second RAT to obtain radio resources in one subframe, followed by a subframe for which the second RAT has higher priority than the first RAT to obtain radio resources, followed by a subframe for which the first RAT has higher priority than the second RAT to obtain radio resources, followed by 2n−1 consecutive subframes for which the second RAT has higher priority than the first RAT to obtain radio resources;
  - assuming a preferred resource split ratio of n to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of n:1, a subframe pattern of n:1 meaning that the first RAT has higher priority to obtain radio resources in n consecutive subframes, followed by a subframe for which the second RAT has higher priority to obtain radio resources; and
  - assuming a preferred resource split ratio of 1 to 1 between the first RAT and the second RAT when both RATs have enough demand, then determining a subframe pattern of 1:1, a subframe pattern of 1:1 meaning that the first RAT has higher priority to obtain radio resources in a subframe, followed by a subframe for which the second RAT has higher priority to obtain radio resources.

**12.** The network node of claim **11**, wherein the first RAT is New Radio, NR, and the second RAT is Long Term Evolution, LTE.

**13.** The network node of claim **11**, wherein resource blocks of a subframe are assigned to communications of the higher priority RAT before remaining resource blocks of the subframe are assigned to communications of the lower priority RAT.

**14.** The network node of claim **11**, wherein a subframe pattern repeats.

**15.** The network node of claim **11**, wherein a subframe patterns can change dynamically.

**16.** The network node of claim **11**, wherein the demand for resources for the first RAT is estimated for each of a plurality of first traffic priority groups and the demand for resources for the second RAT is estimated for each of a plurality of second traffic priority groups.

**17.** The network node of claim **11**, wherein of a subframe pattern is performed separately for downlink transmissions and uplink transmissions.

**18.** The network node of claim **11**, wherein a first number of time slots between a time of a downlink assignment for a downlink transmission and a time of the downlink transmission is zero and a second number of time slots between a time of an uplink assignment for an uplink transmission and a time of the uplink transmission is one of 2 and 4.

**19.** The network node of claim **11**, wherein the processing circuitry is further configured to determine a subframe pattern for uplink transmissions followed by determining a subframe pattern for downlink transmissions.

**20.** The network node of claim **19**, wherein a time between a subframe pattern for uplink transmissions and a subframe pattern for downlink transmissions is based at least in part on at least one of:

- a delay between resource arbitration and downlink or uplink transmission scheduling;
- a delay between scheduling and transmission of a downlink assignment or uplink grant on a physical downlink control channel, PDCCH;
- a delay between transmission of a downlink assignment and a corresponding physical downlink shared channel, PDSCH transmission;
- a delay between transmission of an uplink grant and a corresponding physical uplink shared channel, PUSCH, transmission; and
- a time when uplink radio resources are arbitrated when multiple k2 values are supported.

---

## Transcription notes

These points in the original look like errors or inconsistencies. The transcription above keeps the original wording.

| Location | As printed | Comment |
|---|---|---|
| FIG. 2, subframe n+6 | "NR PDCCH" | Likely "NR PUSCH", from the K<sub>2</sub>=4 timing in [0015] |
| FIG. 2, subframe n+2 | "NR PDCCH" twice | One may have been meant as "NR PDSCH", because [0015] says the grant for NR message 3 is carried on the PDSCH |
| FIG. 4 | "PROCESOR 38" | Processor 38; spelled correctly in the redrawn versions |
| FIG. 5, block S102 | "higher priority that the first RAT" | Likely "than" |
| [0094], [0096], [0097] | "processing circuitry 68" | FIG. 4 and [0056] number the network node's processing circuitry 36; 68 appears in no drawing |
| [0065] | "subframe determining unit 24" | Called "subframe determiner unit 24" elsewhere |
| [0040], [0041] | Same sentence in both | Duplicated in the original |
| [0024], [0097], claims 7 and 17 | "of a subframe pattern is performed separately" | Words appear to be missing before "of" |

---

## Disclaimer

- **Purpose:** This document is for education and research only. It is not legal advice and not an official copy of the patent. For any legal or official use, rely on the version published by the United States Patent and Trademark Office (USPTO).
- **Patent rights:** All rights in the patent belong to their respective owners. Nothing in this repository, including the MIT License, grants a license to use the patented method.
- **Added content:** The redrawn figures, notes, resource arbitrator section, slot offset section and TDD examples were added for explanation. They are not part of the patent and do not limit or interpret its claims.
- **Technical accuracy:** The LTE and NR values are simplified examples. Check them against the current 3GPP specifications before using them in a network or product.
- **No warranty:** The content is provided "as is", without warranty of any kind. It may contain errors.
