# Controller Area Network (CAN) Protocol

> **Standard:** ISO 11898 (Parts 1–3) | **Invented by:** Robert Bosch GmbH (1983–1986) | **OSI Layers:** Physical (Layer 1) & Data Link (Layer 2)

---

## 1. History and Origin

Before the 1980s, automotive electronics were wired **point-to-point**: every sensor, switch, and actuator had its own dedicated copper wire. As features like electronic fuel injection, ABS, and power windows multiplied, wiring harnesses grew into thick, heavy, failure-prone bundles weighing tens of kilograms and containing kilometers of copper.

- **1983:** **Robert Bosch GmbH** began designing an in-vehicle serial bus capable of connecting multiple microcontrollers reliably in harsh electromagnetic environments.
- **1986:** Bosch publicly introduced **CAN (Controller Area Network)** at the **SAE Congress in Detroit**.
- **1987:** **Intel** (`82526`) and **Philips** (`82C200`) released the first standalone CAN controller silicon chips.
- **1991:** Bosch published **CAN 2.0** (2.0A with 11-bit IDs, 2.0B with 29-bit IDs). The **Mercedes-Benz W140 S-Class** became the first production car to deploy CAN (at 500 kbps).
- **1993:** Standardized internationally as **ISO 11898**.
- **2012 / 2015:** Bosch introduced **CAN FD (Flexible Data-Rate)** (ISO 11898-1:2015), lifting the 8-byte payload limit to **64 bytes** and boosting data-phase bit rates up to **5–8 Mbps**.
- **2020s:** **CAN XL** (ISO 11898-1:2024) extends payloads up to **2048 bytes** and speeds up to **10–20 Mbps** for zonal E/E architectures.

---

## 2. Why CAN Is Necessary (The Problem It Solves)

1. **Wiring Harness Reduction:** Replaces hundreds of point-to-point wires with a single **twisted-pair two-wire bus** (`CAN_H` and `CAN_L`).
2. **Real-Time Determinism:** Safety-critical systems (airbags, ABS, powertrain) cannot tolerate random Ethernet-style collision backoffs. CAN guarantees the highest-priority message wins bus access **without losing a single bit time**.
3. **Electromagnetic Immunity:** Differential signaling rejects common-mode noise from ignition coils, starter motors, and alternators.
4. **Broadcast + Content-Based Addressing:** Nodes do not have MAC/IP addresses. Instead, every frame carries a **Message ID** describing *what the data is* (e.g., `0x100` = Engine RPM). Any ECU that needs that signal simply listens for that ID.

---

## 3. Physical Layer & Signaling Theory

### 3.1 Differential Bus & Termination

```mermaid
flowchart LR
    T1["120 Ω<br/>Termination"] --- BUS_H["CAN_H"]
    T1 --- BUS_L["CAN_L"]

    subgraph ECM["Node 1: Engine ECU"]
        MCU1["MCU + CAN Controller"] <--> TXRX1["CAN Transceiver"]
    end

    subgraph ABS["Node 2: ABS / ESP ECU"]
        MCU2["MCU + CAN Controller"] <--> TXRX2["CAN Transceiver"]
    end

    subgraph TESTER["Node 3: Diagnostic Tester"]
        MCU3["Tester Tool"] <--> TXRX3["CAN Transceiver"]
    end

    TXRX1 --- BUS_H & BUS_L
    TXRX2 --- BUS_H & BUS_L
    TXRX3 --- BUS_H & BUS_L

    BUS_H --- T2["120 Ω<br/>Termination"]
    BUS_L --- T2
```

- **Two wires:** `CAN_H` (CAN High) and `CAN_L` (CAN Low), twisted pair to cancel magnetic interference.
- **Two 120 Ω termination resistors** at both physical ends of the backbone prevent signal reflections (measured resistance across `CAN_H`–`CAN_L` with power off = **60 Ω**, because two 120 Ω resistors are in parallel).
- **Wired-AND Logic (Dominant `0` vs Recessive `1`):**
  - **Recessive (`1`):** `CAN_H ≈ 2.5 V`, `CAN_L ≈ 2.5 V` → Differential $V_{\text{diff}} = V_{\text{CAN\_H}} - V_{\text{CAN\_L}} \approx 0\text{ V}$.
  - **Dominant (`0`):** `CAN_H ≈ 3.5 V`, `CAN_L ≈ 1.5 V` → Differential $V_{\text{diff}} \approx +2.0\text{ V}$.
  - Because `0` actively drives the bus and `1` leaves it passive, **if any node transmits `0`, the bus reads `0`** ("wired-AND").

### 3.2 Bit Timing & Bit Stuffing

- CAN uses **NRZ (Non-Return-to-Zero)** encoding — no separate clock wire.
- Receivers synchronize on falling edges (recessive `1` → dominant `0`).
- **Bit Stuffing:** To ensure enough edges for clock synchronization, after **5 consecutive identical bits**, the transmitter automatically inserts **1 opposite stuff bit** (and the receiver strips it).
- **Bit Quantum (`Tq`):** Each bit period is divided into Sync Seg (1 Tq), Propagation Seg, Phase Seg 1, and Phase Seg 2. The **Sample Point** is typically configured at **75%–87.5%** of the bit time.

---

## 4. Non-Destructive Bitwise Arbitration (CSMA/CR)

CAN uses **CSMA/CR** (*Carrier Sense Multiple Access with Collision Resolution*). Suppose **Node A (Engine RPM, ID `0x100`)** and **Node B (Diagnostic Response, ID `0x7E8`)** start transmitting at the exact same instant:

```mermaid
sequenceDiagram
    participant A as Node A (ID 0x100 = 001 0000 0000)
    participant BUS as CAN Bus (Wired-AND)
    participant B as Node B (ID 0x7E8 = 111 1110 1000)

    Note over A,B: Both sense idle bus and transmit SOF = 0 (Dominant)
    A->>BUS: Bit 10 (MSB) = 0 (Dominant)
    B->>BUS: Bit 10 (MSB) = 1 (Recessive)
    BUS-->>B: Bus reads 0! B detects mismatch (sent 1, saw 0)
    Note over B: Node B IMMEDIATELY backs off to Rx mode!
    A->>BUS: Continues transmitting 0x100 uninterrupted (Zero wasted bandwidth!)
```

**Interview rule to memorize:**
- **Lower CAN ID = Higher Bus Priority** (because `0` is dominant over `1`).
- **Standard ID (11-bit):** `0x000` (highest) to `0x7FF` (lowest).
- **Extended ID (29-bit):** `0x00000000` to `0x1FFFFFFF`. Note that if an 11-bit standard frame and a 29-bit extended frame share the same first 11 bits, the **standard frame wins** because `IDE = 0` (dominant) beats `IDE = 1` (recessive), and `RTR = 0` (data frame) beats `RTR = 1` (remote frame).

---

## 5. CAN Frame Anatomy

### 5.1 Four CAN Frame Types (All Modeled in `include/transport/CanFrame.h`)

| Frame Type | Purpose |
|---|---|
| **Data Frame** | Carries 0–8 bytes (Classic CAN) or 0–64 bytes (CAN-FD) of payload |
| **Remote Frame (`RTR=1`)** | Requests another node to transmit a Data Frame with the same ID (rarely used in modern systems) |
| **Error Frame** | Broadcast immediately by any node that detects a bit, stuff, CRC, form, or ACK error |
| **Overload Frame** | Inserts an extra delay between frames if a receiver is momentarily busy (legacy hardware) |

### 5.2 Standard CAN 2.0A Data Frame Bit Layout

```mermaid
packet-beta
0-0: "SOF (1b, 0)"
1-11: "11-bit Identifier"
12-12: "RTR (1b)"
13-13: "IDE (1b, 0)"
14-14: "r0 (1b)"
15-18: "DLC (4b)"
19-82: "Data Field (0–64 bits = 0–8 bytes)"
83-97: "CRC (15b)"
98-98: "CRC Delim (1b, 1)"
99-99: "ACK Slot (1b)"
100-100: "ACK Delim (1b, 1)"
101-107: "EOF (7b, 1)"
```

Key fields interviewers love asking about:
- **ACK Slot:** The transmitter sends a recessive `1`. **Any** healthy receiver on the bus that receives a valid CRC drives the ACK slot **dominant `0`**. This confirms at least one node heard the frame physically (it does *not* prove the intended ECU's application processed it).
- **CRC:** 15-bit CRC polynomial (`0x4599`) covers SOF through Data.
- **IDE (Identifier Extension):** `0` for 11-bit (CAN 2.0A), `1` for 29-bit (CAN 2.0B).
- **Interframe Space (IFS):** At least 3 recessive bits separating consecutive frames.

---

## 6. Error Detection & Fault Confinement

CAN detects **5 independent error mechanisms** in hardware:
1. **Bit Error:** Transmitter monitors the bus while sending; sent bit ≠ bus bit (outside arbitration & ACK slot).
2. **Stuff Error:** 6 consecutive identical bits detected between SOF and CRC.
3. **CRC Error:** Computed CRC does not match received 15-bit CRC.
4. **Form Error:** Fixed-form recessive bit (CRC Delimiter, ACK Delimiter, EOF) appears as dominant `0`.
5. **ACK Error:** Transmitter sees recessive `1` in the ACK slot (no other node acknowledged — e.g., unplugged cable or wrong baud rate).

### Fault Confinement State Machine (TEC / REC)

Every CAN controller keeps two hardware counters: **TEC** (*Transmit Error Counter*) and **REC** (*Receive Error Counter*).

```mermaid
stateDiagram-v2
    [*] --> ErrorActive: Reset (TEC=0, REC=0)
    ErrorActive --> ErrorPassive: TEC > 127 or REC > 127
    ErrorPassive --> ErrorActive: TEC <= 127 and REC <= 127
    ErrorPassive --> BusOff: TEC > 255
    BusOff --> ErrorActive: 128 × 11 recessive bits\n(or software re-init)

    note right of ErrorActive
        Normal operation.
        Sends Active Error Flag (6 dominant bits).
    end note
    note right of ErrorPassive
        Sends Passive Error Flag (6 recessive bits)
        so a faulty node does not jam the bus.
    end note
    note right of BusOff
        Disconnected from bus completely.
        Cannot Tx or Rx until recovered.
    end note
```

> **Classic Interview Question:** *"What happens when you try to send a CAN frame with no other node on the bus (or wrong baud rate)?"*
> **Answer:** Nobody drives the ACK slot dominant → **ACK Error** → TEC increments by +8 per retry → controller enters **Error Passive** at TEC > 127, and keeps retransmitting forever (Wait: per ISO 11898-1, an ACK error while already Error Passive does **not** increment TEC past 128, so the node stays in Error Passive rather than going Bus-Off!). Bus-Off (`TEC > 255`) happens on severe errors like a shorted bus (`CAN_H` shorted to `CAN_L` or GND) causing Bit Errors.

---

## 7. Real-Time Automotive Use Cases

1. **Powertrain & Chassis Stability Control (500 kbps HS-CAN):**
   - When wheels slip on ice, the **ABS/ESP ECU** broadcasts a high-priority torque-reduction request (e.g., ID `0x080`). Because of its low ID, it wins arbitration over lower-priority body messages (e.g., HVAC status `0x520`) and reaches the **Engine Control Module (ECM)** within milliseconds to cut throttle.
2. **Diagnostic Communication (`0x7E0` / `0x7E8`):**
   - Diagnostic testers use dedicated 11-bit CAN IDs (typically `0x7DF` for functional broadcast, `0x7E0`–`0x7E7` for physical requests, and `0x7E8`–`0x7EF` for ECU responses — `0x7E0` / `0x7E8` are the exact IDs configured in `src/app/EcuSession.c`!).
3. **CAN-FD in ADAS / Battery Management (BMS):**
   - Radar/camera fusion and EV cell-voltage telemetry pack 64 bytes at 2–5 Mbps, cutting bus load and accelerating UDS firmware flashing by 4×–8×.

---

## 8. Embedded Automotive Interview Q&A (CAN)

1. **Q: Why is CAN limited to 8 bytes and ~1 Mbps in Classic CAN?**
   **A:** During arbitration and the ACK slot, the signal must propagate from one end of the bus to the farthest node and back within **one bit time**. At 1 Mbps (1 µs bit time), max bus length is ~40 m; at 500 kbps, ~100 m. CAN-FD keeps arbitration at 500 kbps and switches to 2–5 Mbps *only* during the data phase where only one transmitter is active.
2. **Q: What is the difference between CAN 2.0A, CAN 2.0B, and CAN-FD?**
   **A:** CAN 2.0A uses 11-bit IDs; CAN 2.0B adds 29-bit extended IDs (`IDE=1`, `SRR` bit); CAN-FD adds `FDF`/`BRS`/`ESI` bits, supports **0–64 byte payloads** (DLC 9..15 map nonlinearly to 12, 16, 20, 24, 32, 48, 64 bytes), and dual bit-rates (**BRS** = Bit Rate Switch).
3. **Q: What is a `.dbc` file?**
   **A:** Vector's *Database CAN* text format defining CAN IDs, DLCs, signal bit offsets, bit lengths, byte order (Intel/little-endian vs Motorola/big-endian), scaling factor, offset, and min/max values.
4. **Q: Why are `EndianUtils_ReadBE16/32` used in CAN software (`include/services/EndianUtils.h`)?**
   **A:** Network protocols like UDS and many CAN signals pack multi-byte fields in **big-endian (Motorola)** order inside an unaligned `uint8_t data[8]` array, whereas ARM Cortex-M and x86 CPUs are **little-endian**. Directly casting `(uint32_t *)&frame.data[1]` causes unaligned memory faults / Undefined Behavior in C and wrong endian values.
