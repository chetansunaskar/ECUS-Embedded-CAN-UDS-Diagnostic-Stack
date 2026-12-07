# ISO-TP — Transport Protocol over CAN (ISO 15765-2)

> **Standard:** ISO 15765-2 (Part 2: Transport protocol and network layer services) | **OSI Layers:** Network (3) & Transport (4) | **Implemented in ECUS:** [`src/transport/IsoTp.c`](../src/transport/IsoTp.c), [`include/transport/IsoTp.h`](../include/transport/IsoTp.h)

---

## 1. History and Origin

In the 1990s, when automakers moved diagnostics and ECU flashing onto CAN, they hit an immediate hardware wall:
- **Classic CAN 2.0** frames carry at most **8 bytes of payload**.
- Diagnostic messages frequently exceed 8 bytes: a **17-byte VIN**, a **DTC snapshot** with freeze-frame sensor data (30+ bytes), or a **firmware flash chunk** (256–4096 bytes).

Initially, different OEMs invented incompatible proprietary segmentation schemes (VW TP 2.0, GM Class 2/GMLAN, PSA, etc.). To unify OBD-II emissions diagnostics (CARB/EPA regulations) and OEM service tooling, ISO published **ISO 15765-2** in **2004** (with major updates in **2016** to support **CAN FD** 64-byte frames and 32-bit payload lengths up to 4 GB). Today, **ISO-TP** is the universal transport layer beneath **UDS (ISO 14229)** and **OBD-II (ISO 15031 / SAE J1979)** on CAN.

---

## 2. Why ISO-TP Is Necessary

Without a Transport Protocol:
1. **8-Byte Ceiling:** You could never read a 17-byte VIN (`0x22 0xF1 0x90`) in one response (`0x62 0xF1 0x90` + 17 bytes = **20 bytes**).
2. **No Sequencing or Reassembly:** CAN frames have no built-in "packet 2 of 5" sequence counter; dropped or out-of-order frames would silently corrupt data.
3. **No Receiver Flow Control:** A fast PC tester over USB-CAN could blast 500 frames per second and overflow a small 8-bit/32-bit ECU's tiny Rx ring buffer unless the receiver can say **"Pause!"** (`WAIT`) or **"Send 4 frames, wait 10 ms between each"** (`BS=4, STmin=10`).

ISO-TP solves all three by sacrificing **1 to 3 bytes** of each 8-byte CAN frame for **PCI (Protocol Control Information)**, enabling reliable transport of payloads from **1 to 4095 bytes** (Classic CAN) or up to **4 GiB** (CAN FD).

---

## 3. Protocol Theory: The Four Frame Types (PCI Encoding)

ISO-TP uses the **upper nibble (bits `[7:4]`) of Byte 0** as the frame-type tag:

| Upper Nibble | Frame Type | Direction | Max Payload (Classic CAN) | Purpose |
|---|---|---|---|---|
| **`0x0N`** | **Single Frame (SF)** | Sender → Receiver | **1–7 bytes** | Entire PDU fits in 1 CAN frame (`N` = length `1..7`) |
| **`0x1N`** | **First Frame (FF)** | Sender → Receiver | **6 bytes** (+ 2B header) | Starts multi-frame transfer; `12-bit` length = `8..4095` |
| **`0x2N`** | **Consecutive Frame (CF)** | Sender → Receiver | **1–7 bytes** | Carries next chunk; `N` = Sequence Number `1..F`, wraps `F → 0` (Note: ECUS wraps `F → 1` — see §6) |
| **`0x3N`** | **Flow Control (FC)** | Receiver → Sender | **0 data bytes** (3B PCI) | Pacing & buffer protection (`FS`, `BS`, `STmin`) |

### Frame Byte Layouts (Classic 8-Byte CAN, Normal Addressing)

```mermaid
packet-beta
0-3: "PCI=0x0"
4-7: "SF_DL (1..7)"
8-63: "Payload Bytes 1..7 (max 7 bytes)"
```

```mermaid
packet-beta
0-3: "PCI=0x1"
4-15: "FF_DL (12-bit total length: 8..4095)"
16-63: "First 6 Payload Bytes (bytes 0..5)"
```

```mermaid
packet-beta
0-3: "PCI=0x2"
4-7: "SN (Sequence Number)"
8-63: "Next 1..7 Payload Bytes"
```

```mermaid
packet-beta
0-3: "PCI=0x3"
4-7: "FS (0=CTS, 1=WAIT, 2=OVFL)"
8-15: "BS (Block Size)"
16-23: "STmin (Separation Time)"
24-63: "Padding (0x00 or 0xCC/0xAA)"
```

### Flow Control Parameters (`0x3N`)

- **FS (Flow Status):**
  - `0x0` (**CTS — Clear To Send**): Sender may transmit the next block of Consecutive Frames.
  - `0x1` (**WAIT**): Receiver is temporarily busy; sender must reset `N_Bs` timer and keep waiting for another FC (up to `N_WFTmax` times).
  - `0x2` (**OVFL — Overflow**): Message length (`FF_DL`) exceeds receiver's buffer (`ISOTP_MAX_PAYLOAD_BUF`); abort transfer immediately.
- **BS (Block Size):** Number of Consecutive Frames the sender may send before pausing and waiting for a fresh Flow Control (`0` = send *all* remaining CFs without pausing).
- **STmin (Separation Time Minimum):** Minimum gap between consecutive CFs:
  - `0x00`–`0x7F`: **0 ms to 127 ms** (1 ms resolution).
  - `0xF1`–`0xF9`: **100 µs to 900 µs** (sub-millisecond resolution for fast flashing).

---

## 4. ISO-TP Multi-Frame Sequence & State Machines

### 4.1 Real-Time Example: Reading a 17-Byte VIN (`0x22 0xF1 0x90`)

Suppose the tester requests the Vehicle Identification Number (`VIN = "ECUS00SIMULATOR1"`, 17 bytes, wait: `"ECUS00SIMULATOR1"` is 16 chars + NUL or 17 bytes). The ECU's UDS response is:
- `0x62` (Positive Response to `0x22`) + `0xF1 0x90` (DID) + `17 bytes` of VIN = **20 bytes total** (`> 7 bytes`, so ISO-TP multi-frame is required!).

```mermaid
sequenceDiagram
    participant T as Tester (CAN ID 0x7E0)
    participant E as ECU (CAN ID 0x7E8)

    Note over T,E: Step 1: Tester sends 3-byte ReadDID request (fits in Single Frame!)
    T->>E: SF [03 22 F1 90 00 00 00 00]  (PCI=0x03, len=3)

    Note over E: UDS builds 20-byte response -> ISO-TP segments it
    E->>T: FF [10 14 62 F1 90 45 43 55]  (PCI=0x1, totalLen=0x014=20, first 6B)
    T->>E: FC [30 02 05 00 00 00 00 00]  (FS=0 CTS, BS=2 CFs/block, STmin=5ms)

    Note over E: Wait ≥0ms, send CF1 (SN=1, 7 bytes)
    E->>T: CF1 [21 53 30 30 53 49 4D 55] (PCI=0x21, bytes 6..12)
    Note over E: Wait ≥5ms (STmin), send CF2 (SN=2, 7 bytes)
    E->>T: CF2 [22 4C 41 54 4F 52 31 00] (PCI=0x22, bytes 13..19 — Done!)
    Note over T: Reassembled 20 bytes: 62 F1 90 + VIN!
```

*(Note: Because `BS=2` above and all 20 bytes finished in 2 CFs (`6 + 7 + 7 = 20`), no second FC was needed. If the payload were 40 bytes, after CF2 the ECU would pause in `WAIT_FC` until the tester sent another `FC CTS`!)*

### 4.2 ISO-TP Timing Parameters (Critical for Interviews!)

| Timer | Owner | Meaning | Typical ISO 15765-2 Limit |
|---|---|---|---|
| **`N_As` / `N_Ar`** | Sender / Receiver | Max time for physical CAN frame transmission on the bus | 1000 ms (ECUS `As` = 150 ms) |
| **`N_Bs`** | Sender | Max time sender waits for Flow Control after FF or last CF of block | 1000 ms |
| **`N_Br`** | Receiver | Max delay before receiver transmits Flow Control (internal processing) | < 900 ms (ECUS = 25 ms) |
| **`N_Cs`** | Sender | Max time between receiving FC (or sending CF) and sending next CF | < 900 ms (ECUS = 25 ms) |
| **`N_Cr`** | Receiver | Max time receiver waits for the next Consecutive Frame | 1000 ms (ECUS `Cr` = 150 ms) |

---

## 5. Addressing Modes in ISO-TP

1. **Normal Addressing (most common, used in ECUS):**
   - Each ECU has a dedicated CAN ID pair (e.g., Tester → ECU = `0x7E0`, ECU → Tester = `0x7E8`), plus a shared **Functional (Broadcast) ID** (`0x7DF`) that all ECUs listen to simultaneously (e.g., for `TesterPresent 0x3E` or OBD-II queries).
   - **Rule:** Functional addressing (`0x7DF`) **only allows Single Frames** (you cannot run multi-frame Flow Control handshakes with 10 ECUs responding at once!).
2. **Extended / Mixed Addressing:**
   - Uses Byte 0 of the CAN payload as a **Target Address (`N_TA`)** or Address Extension (`N_AE`), shifting the ISO-TP PCI to Byte 1 (leaving 6 bytes for SF and 5 bytes for FF). Used in gateways and commercial vehicles (J1939/ISO 15765-2).

---

## 6. Real-Time Automotive Use Case & Implementation Note

- **ECU Firmware Reprogramming (Flashing):** When flashing a 2 MB engine calibration over CAN (`0x36 TransferData`), the tester transfers blocks of up to **4095 bytes** (`0x36 <blockSeqCounter> <4093 bytes>`). That single UDS request requires **1 First Frame + 585 Consecutive Frames** paced by the ECU's `FC (BS, STmin)` so the ECU's flash-write buffer never overflows while erasing/programming internal flash!
- **Sequence Number Wraparound Nuance (Great Interview Detail!):**
  - Per **ISO 15765-2**, the first CF has `SN = 1`, increments up to `0xF` (15), and **wraps to `0x0`** on the 16th CF (`1..F, 0, 1..F`).
  - In **ECUS (`src/transport/IsoTp.c` lines 117 & 261)**, the implementation wraps `0xF → 0x1` (`(sn == 0x0FU) ? 0x01U : sn + 1U`), which matches the project's documented design (`StateMachines.md`). Being aware of both the ISO standard (`0xF → 0x0`) and what your codebase does (`0xF → 0x1`) is a great sign of real protocol mastery during a code review!

---

## 7. Embedded Automotive Interview Q&A (ISO-TP)

1. **Q: Why does a First Frame carry 6 payload bytes while a Consecutive Frame carries 7?**
   **A:** A Classic CAN frame is 8 bytes. In a First Frame, **2 bytes** are consumed by the PCI (`0x1` + 12-bit total length), leaving `8 - 2 = 6` bytes. In a Consecutive Frame, **1 byte** is consumed by the PCI (`0x2` + 4-bit SN), leaving `8 - 1 = 7` bytes.
2. **Q: Why is `FF_DL` max 4095 bytes in Classic ISO-TP, and how did CAN-FD change it?**
   **A:** Because 12 bits hold $2^{12} - 1 = 4095$. In **ISO 15765-2:2016 (CAN-FD)**, if the 12-bit field is `0x000` (bytes `0..1 = 0x10 0x00`), bytes `2..5` carry a **32-bit length**, allowing payloads up to $2^{32} - 1$ (~4 GB), and SF can use Byte 1 for lengths 8–62 bytes.
3. **Q: Why is CAN padding (`0x00` or `0xAA`/`0xCC`) used on diagnostic frames?**
   **A:** Many OEMs require Classic CAN diagnostic frames to always transmit **DLC = 8** (padding unused bytes with `0xAA`, `0x55`, or `0xCC` rather than `0x00` to avoid long runs of dominant `0`s triggering bit-stuffing). ECUS uses dynamic DLC (`len + 1`) for clarity and zero-initializes unused bytes.
4. **Q: What happens if a Flow Control frame gets lost on the bus?**
   **A:** The sender stays in `ISOTP_TX_WAIT_FC` until the **`N_Bs` (or `As` in ECUS) timeout** expires, aborts the segmented transfer, notifies the upper layer (UDS), and returns to `IDLE`.
