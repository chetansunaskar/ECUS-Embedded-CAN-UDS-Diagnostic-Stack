# Automotive Diagnostics & Networking Study Guide (`study/`)

This directory is a structured, **Wikipedia-style + embedded-interview-focused** reference built around the **ECUS (Embedded CAN-UDS Diagnostic Stack)** repository.

Every protocol is explained from **Origin & History → Theory & Mechanics → Why It Is Necessary → Real-Time Automotive Use Cases → Interview Q&A**, complete with **Mermaid architecture, sequence, and state diagrams**.

> A single consolidated version of all study modules (protocols + project deep dive) is maintained in [`ECUS_Study_Guide.md`](ECUS_Study_Guide.md).

---

## How the Protocols Fit Together (OSI Model View)

```mermaid
flowchart TB
    subgraph L7["Application Layer (OSI Layer 7)"]
        UDS["UDS — ISO 14229-1<br/>Services: 0x10, 0x11, 0x14, 0x19, 0x22, 0x27, 0x2E, 0x3E"]
        OBD["OBD-II — SAE J1979 / ISO 15031<br/>(Emissions diagnostics subset)"]
    end

    subgraph L34["Network & Transport Layers (OSI Layers 3–4)"]
        TP["ISO-TP — ISO 15765-2<br/>Segmentation (FF/CF) & Flow Control (FC)<br/>Breaks >7B PDUs into ≤8B CAN frames (up to 4095B)"]
    end

    subgraph L12["Data Link & Physical Layers (OSI Layers 1–2)"]
        CAN["CAN 2.0A/B & CAN-FD — ISO 11898<br/>Multi-master, bitwise arbitration, differential pair<br/>500 kbps – 5 Mbps | 8B (CAN) / 64B (CAN-FD)"]
        LIN["LIN 2.x / ISO 17987<br/>Single-master UART, 1-wire 12V, schedule table<br/>Up to 20 kbps | Low-cost body electronics"]
    end

    UDS --> TP
    OBD --> TP
    TP --> CAN
    UDS -. "Diagnostic over LIN (ISO 17987 / SAE J2602)" .-> LIN
```

---

## Study Modules

| # | Document | Topic | Best For |
|---|---|---|---|
| 01 | [`01_CAN_Protocol.md`](01_CAN_Protocol.md) | **CAN (ISO 11898)** — History, differential signaling, arbitration, frame anatomy, error confinement, CAN-FD | Physical/Data-Link fundamentals, bus arbitration & error states |
| 02 | [`02_LIN_Protocol.md`](02_LIN_Protocol.md) | **LIN (ISO 17987)** — History, Commander/Responder scheduling, Break/Sync/PID, checksums, CAN vs LIN | Body-domain networking & cost/determinism trade-offs |
| 03 | [`03_ISO_TP_Transport_Protocol.md`](03_ISO_TP_Transport_Protocol.md) | **ISO-TP (ISO 15765-2)** — SF/FF/CF/FC PCI encoding, BS & STmin pacing, `As`/`Cr` timers, state machines | Explaining how 17-byte VINs or MB-sized firmware travel over 8-byte CAN |
| 04 | [`04_UDS_Protocol.md`](04_UDS_Protocol.md) | **UDS (ISO 14229-1)** — SIDs, `+0x40` / `0x7F` NRCs, Sessions & `S3`/`P2`, Security `0x27`, DIDs, DTC Status Mask, Flashing | Core diagnostic stack & bootloader knowledge |
| 05 | [`05_Automotive_Embedded_Interview_Guide.md`](05_Automotive_Embedded_Interview_Guide.md) | **Industry Context** — AUTOSAR Classic (`CanDrv`→`CanIf`→`CanTp`→`PduR`→`Dcm`/`Dem`), OBD-II vs UDS, `.dbc`/`.ldf`/`.cdd`, MISRA-C, ISO 26262 | Connecting low-level C skills to real OEM/Tier-1 production stacks |
| 06 | [`06_ECUS_Project_Deep_Dive.md`](06_ECUS_Project_Deep_Dive.md) | **ECUS Repo Review** — Layer-by-layer code walkthrough, memory/thread model, verified strengths & nuances, interview pitch | Defending your own repository line-by-line in technical interviews |

---

## 60-Second Interview Cheat Sheet

- **Why CAN?** Differential signaling (`CAN_H` / `CAN_L`) resists engine noise; **non-destructive CSMA/CR arbitration** ensures the highest-priority message (lowest 11-bit/29-bit ID) wins the bus with zero delay.
- **Why LIN?** CAN transceivers and crystals cost too much for a window motor or seat heater. LIN uses a single 12V wire, UART, one **Commander** with a deterministic **Schedule Table**, and cheap RC-oscillator **Responders** (synchronized via the `0x55` Sync byte).
- **Why ISO-TP (TP)?** Classic CAN frames hold at most **8 bytes**, but UDS payloads (like a 17-byte VIN, a multi-DTC fault report, or a 4 KB flash block) need up to **4095 bytes**. ISO-TP adds a **PCI** header (`0x0N` SF, `0x1N` FF, `0x2N` CF, `0x3N` FC) to segment, reassemble, and pace frames with **BS** and **STmin**.
- **Why UDS?** Before ISO 14229, every automaker had incompatible diagnostic commands (KWP2000 variants). UDS standardizes a **client–server** diagnostic protocol across vehicles and buses (CAN, Ethernet/DoIP, FlexRay, LIN) for reading/writing **DIDs**, managing **DTCs**, unlocking **SecurityAccess**, and **flashing ECU firmware**.
- **How does ECUS demonstrate this?** ECUS implements ISO 14229 + ISO 15765-2 in **pure C11** with **zero heap allocation in the hot path**, a **lock-free SPSC `RingBuffer`**, an **O(1) `MemPool`**, a **table-driven `CrcEngine`**, a **declarative UDS dispatch table**, and an asynchronous **POSIX-thread virtual CAN HAL** — all verified by **43 unit & integration tests**.
