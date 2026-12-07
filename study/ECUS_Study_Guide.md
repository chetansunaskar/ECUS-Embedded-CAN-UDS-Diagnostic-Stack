# ECUS - Complete Automotive Diagnostics & Networking Study Guide

> Consolidated, interview-ready study guide for the **ECUS (Embedded CAN-UDS Diagnostic Stack)** repository.
> It covers the automotive protocols **CAN**, **LIN**, **ISO-TP** (Transport Protocol) and **UDS** (Unified Diagnostic Services), plus a full review of the ECUS project.
>
> Each protocol is explained in brief in Wikipedia style: **Origin & History → Theory & Mechanics → Why It Is Necessary → Real-Time Automotive Use Cases → Embedded-Interview Q&A**, with Mermaid architecture, sequence and state diagrams.

## Table of Contents

1. How the Protocols Fit Together (OSI Model View)
2. Controller Area Network (CAN) Protocol
3. Local Interconnect Network (LIN) Protocol
4. ISO-TP (Transport Protocol over CAN)
5. Unified Diagnostic Services (UDS)
6. Automotive Embedded Systems — Industry & Interview Guide
7. ECUS Project Deep Dive
8. 60-Second Interview Cheat Sheet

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

## Controller Area Network (CAN) Protocol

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
flowchart LR
    SOF["SOF (1 bit)"] --> ID["11-bit Identifier"]
    ID --> CTRL["RTR / IDE / r0 / DLC (8 bits)"]
    CTRL --> DATA["Data Field (0-64 bits = 0-8 bytes)"]
    DATA --> CRC["CRC (15 bits)"]
    CRC --> END["CRC Delim / ACK Slot / ACK Delim / EOF"]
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

---

## Local Interconnect Network (LIN) Protocol

> **Standard:** ISO 17987 (originally LIN 1.3 / 2.0 / 2.1 / 2.2A) | **Founded:** 1998–1999 (LIN Consortium) | **OSI Layers:** Physical & Data Link

---

## 1. History and Origin

By the late 1990s, CAN had solved powertrain and chassis networking, but using CAN for simple **body electronics** (power windows, side mirrors, rain sensors, seat motors, sun visors) was prohibitively expensive:
- Every CAN node needed a dedicated **CAN controller**, a **differential 2-wire transceiver**, and a **quartz crystal/ceramic resonator** (for strict bit-timing accuracy).

To eliminate this cost, a consortium of five automakers (**BMW, Volkswagen, Audi, Volvo, Mercedes-Benz**) together with **Motorola (now NXP)** and **Volcano Communications Technologies** created the **LIN Consortium** in **1998–1999**:
- **1999:** LIN 1.0 specification released.
- **2003:** LIN 2.0 added standardized diagnostics, configuration, and Enhanced Checksum.
- **2010:** LIN 2.2A finalized by the consortium.
- **2016:** Adopted by ISO as **ISO 17987** (Parts 1–8), replacing the legacy LIN 2.2A specification as the global standard.

---

## 2. Why LIN Is Necessary

1. **Cost Savings (~50–70% cheaper per node than CAN):**
   - Uses a standard **UART/SCI** peripheral already built into nearly every cheap 8-bit/32-bit MCU.
   - Uses a **single wire** (+ ground return) at **12V battery level** instead of a differential pair.
   - Responder (Slave) nodes need **no quartz crystal** — they can run on a cheap internal RC oscillator and synchronize their baud rate using the **Sync field (`0x55`)** at the start of every frame!
2. **Deterministic Scheduling:**
   - Unlike CAN (event-driven arbitration), LIN is **time-triggered**. A single **Commander** (Master) executes a fixed **Schedule Table**, so latency and bus load are 100% predictable by design.
3. **Sub-bus Architecture:**
   - A gateway ECU (like a **Body Control Module / BCM** or **Door Control Unit**) sits on the high-speed CAN bus and acts as the **LIN Commander** for multiple local LIN sub-networks.

---

## 3. Architecture & Operation Theory

### 3.1 Single-Commander / Multi-Responder Topology

```mermaid
flowchart LR
    CAN["Vehicle CAN Bus (500 kbps)"] <--> BCM["Body Control Module (BCM)<br/>CAN-to-LIN Gateway<br/>& LIN COMMANDER (Master)"]

    BCM --- LINBUS["Single-Wire 12V LIN Bus (19.2 kbps, max 40 m)"]
    LINBUS --- R1["Responder 1<br/>Window Motor"]
    LINBUS --- R2["Responder 2<br/>Mirror Actuator"]
    LINBUS --- R3["Responder 3<br/>Door Lock"]
    LINBUS --- R4["Responder 4<br/>Ambient LED"]
```

- **Max Nodes:** 1 Commander + up to **15 Responders** (16 total recommended to keep bus capacitance within limits).
- **Bit Rate:** **1 kbps to 20 kbps** (most common: **19.2 kbps** or **9.6 kbps**; low speed limits EMI radiation on an unshielded single wire).
- **Physical Levels:** Battery-referenced (`VBAT` ≈ 12V recessive `1`, near 0V dominant `0`), slew-rate controlled.
- **Schedule Table:** The Commander initiates **every** transaction by sending a **Header**. The Responder whose ID matches fills in the **Response** bytes (or the Commander itself fills the Response for command frames). No Responder ever speaks uninvited, so **bus collisions are impossible** during normal frames.

---

## 4. LIN Frame Anatomy

Every LIN frame consists of two parts: **Header** (always sent by the Commander) and **Response** (sent by either a Responder or the Commander).

```mermaid
flowchart LR
    subgraph HDR["Header (Sent by Commander)"]
        BRK["Sync Break<br/>≥13 dominant bits<br/>+ 1 recessive delim"]
        SYN["Sync Byte<br/>0x55 (01010101b)<br/>Clock calibration"]
        PID["Protected ID (PID)<br/>6-bit ID (0–63)<br/>+ 2 parity bits (P0, P1)"]
    end

    subgraph RSP["Response (Sent by Responder or Commander)"]
        DATA["Data Bytes<br/>1 to 8 bytes<br/>(LSB first, standard UART 8N1)"]
        CHK["Checksum (1 byte)<br/>Classic (Data only) or<br/>Enhanced (PID + Data)"]
    end

    BRK --> SYN --> PID --> DATA --> CHK
```

### Key Fields Explained

1. **Break Field (≥13 dominant bits + ≥1 recessive delimiter):**
   - A normal UART `0x00` byte is only 9 dominant bits (Start bit + 8 zero bits). Holding the line low for **≥13 bit times** violates UART framing intentionally, signaling to every Responder: *"A brand new LIN frame is starting right now!"*
2. **Sync Field (`0x55`):**
   - Binary `01010101` (with Start `0` and Stop `1`) produces **5 equally spaced falling edges**. Responders measure the time across these edges to calibrate their internal RC clock to the Commander's exact baud rate.
3. **Protected ID (PID, 8 bits):**
   - Bits `[5:0]` = 6-bit Frame ID (`0x00`–`0x3F`, 64 IDs total; `0x3C` and `0x3D` are reserved for diagnostics).
   - Bits `[7:6]` = Parity bits `P0` and `P1` computed via XOR equations to catch corrupted IDs before a wrong Responder answers:
     - $P0 = ID_0 \oplus ID_1 \oplus ID_2 \oplus ID_4$
     - $P1 = \neg(ID_1 \oplus ID_3 \oplus ID_4 \oplus ID_5)$
4. **Checksum (1 byte):**
   - **Inverted modulo-256 sum with carry** (add bytes with carry folded back into bit 0, then bitwise invert `~sum`).
   - **Classic Checksum (LIN 1.x):** Covers **Data bytes only**. Always used for diagnostic frames `0x3C` and `0x3D`.
   - **Enhanced Checksum (LIN 2.x):** Covers **PID + Data bytes** (detects PID corruption too).

---

## 5. Schedule Table, Sleep & Wakeup

```mermaid
sequenceDiagram
    participant C as Commander (BCM)
    participant W as Responder 1 (Window)
    participant S as Responder 2 (Rain Sensor)

    Note over C: Slot 1 (0 ms): Read Window Switch
    C->>W: Header [Break | 0x55 | PID=0x10]
    W-->>C: Response [SwitchState | Checksum]

    Note over C: Slot 2 (10 ms): Command Mirror Heater
    C->>S: Header [Break | 0x55 | PID=0x21] + Response [Heater=ON | Checksum]

    Note over C: Slot 3 (20 ms): Read Rain Sensor
    C->>S: Header [Break | 0x55 | PID=0x15]
    S-->>C: Response [RainIntensity | Checksum]
```

- **Sleep Mode:** Commander sends a `0x3C` (Master Request) frame with first byte `0x00` (Go-To-Sleep command), OR the bus stays idle for **4–10 seconds** (`t_bus_idle`).
- **Wakeup:** Any node can pull the bus **dominant** for **250 µs – 5 ms** to wake all transceivers; the Commander then sends a Header within ~100 ms.
- **Diagnostics over LIN:** Uses `ID 0x3C` (Master Request, 8 bytes) and `ID 0x3D` (Slave Response, 8 bytes) with **LIN Transport Protocol** (structurally almost identical to **ISO-TP** SF/FF/CF frames!) carrying UDS-like NAD (Node Address) + PCI + SID/Data.

---

## 6. CAN vs LIN — Essential Interview Comparison

| Feature | CAN (ISO 11898) | LIN (ISO 17987) |
|---|---|---|
| **Topology** | Multi-master (any node can start Tx) | Single-Commander, Multi-Responder |
| **Wires** | 2 wires (`CAN_H`, `CAN_L`, differential) | 1 wire (`LIN`, 12V single-ended + GND) |
| **Max Speed** | 1 Mbps (Classic), 5–8 Mbps (CAN-FD) | 20 kbps (typical 19.2 kbps) |
| **Arbitration** | Bitwise CSMA/CR (non-destructive) | None (Schedule Table driven) |
| **Clock Requirement** | Crystal / ceramic resonator required | Commander: crystal; Responder: RC oscillator OK |
| **Payload Size** | 0–8 B (CAN), 0–64 B (CAN-FD) | 1–8 B (typically fixed 2, 4, or 8 B) |
| **Error Handling** | 5 hardware checks, Active/Passive/Bus-Off | Parity on PID + Checksum + `Response_Error` status bit |
| **Typical Cost** | Higher (CAN controller + transceiver + crystal) | Very low (UART + cheap LIN transceiver) |
| **Use Cases** | Engine, Transmission, ABS, ADAS, Gateways | Windows, Mirrors, Seats, HVAC flaps, Wipers, Sensors |

---

## 7. Real-Time Automotive Use Cases

1. **Driver Door Module (DDM):**
   - The DDM sits on the vehicle CAN bus (`500 kbps`) and acts as the **LIN Commander** to the window lift motor, side-mirror fold/tilt motors, puddle lamp, and door-lock actuator (`19.2 kbps`). When you press "Auto-Down," the switch signal travels over LIN to the DDM, or if it's the rear passenger window, DDM forwards the request over CAN to the Rear Door Module's LIN bus.
2. **Smart Battery Sensor (IBS / LIN):**
   - Mounted directly on the negative battery terminal, an IBS measures current, voltage, and battery temperature and reports them over LIN to the Engine ECU / Energy Management gateway for **Start-Stop** and alternator control.
3. **HVAC Climate Flaps & Blower Control:**
   - Multiple stepper-motor blend-door actuators daisy-chained on a single LIN wire inside the dashboard save meters of wiring harness.

---

## 8. Embedded Automotive Interview Q&A (LIN)

1. **Q: Why does LIN use `0x55` as the Sync byte?**
   **A:** `0x55` (`0b01010101`) alternates 0 and 1 on every bit, giving the Responder 5 clean falling edges to measure bit duration and auto-baud / compensate for RC oscillator drift.
2. **Q: How does a Responder distinguish a Break field from a data byte of `0x00`?**
   **A:** A UART `0x00` byte has 1 Start bit (`0`) + 8 Data bits (`0`) = **9 dominant bits**, followed by a Stop bit (`1`). A LIN Break holds the line dominant for **≥13 bit times**, causing a **UART Framing Error** (`FE`) on `0x00` receipt — firmware uses that Framing Error interrupt as the Break detector!
3. **Q: What is an `.ldf` file?**
   **A:** *LIN Description File* — the LIN equivalent of CAN's `.dbc`. It defines nodes, bit rate, frame IDs, signals, encoding types, and the exact **Schedule Tables** with slot durations (in ms).
4. **Q: What is the `Response_Error` bit in LIN?**
   **A:** Every LIN 2.x Responder must report a 1-bit `Response_Error` signal inside one of its own transmitted frames whenever it detects a checksum, parity, framing, or bit-monitoring error on the bus, allowing the Commander to log a diagnostic fault (DTC).

---

## ISO-TP (Transport Protocol over CAN)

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
flowchart LR
    P0["PCI byte: 0x0N (N = SF length 1..7)"] --> D0["DLC byte: length + 1"]
    D0 --> D1["SF_DL (1..7)"]
    D1 --> D2["Payload Bytes 1..7 (max 7)"]
```

```mermaid
flowchart LR
    P0["PCI byte: 0x1N"] --> P1["FF_DL (12-bit total length: 8..4095)"]
    P1 --> D0["DLC = 8"]
    D0 --> D1["First 6 Payload Bytes (bytes 0..5)"]
```

```mermaid
flowchart LR
    P0["PCI byte: 0x2N (N = SN)"] --> D0["SN (Sequence Number)"]
    D0 --> D1["Next 1..7 Payload Bytes"]
```

```mermaid
flowchart LR
    P0["PCI byte: 0x3N (N = FS)"] --> P1["FS (0=CTS, 1=WAIT, 2=OVFL)"]
    P1 --> P2["BS (Block Size)"]
    P2 --> P3["STmin (Separation Time)"]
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

---

## Unified Diagnostic Services (UDS)

> **Standard:** ISO 14229-1 (Application Layer), ISO 14229-3 (over CAN), ISO 14229-5 (over IP/DoIP) | **OSI Layer:** Application (Layer 7) | **Implemented in ECUS:** [`src/uds/UdsDispatcher.c`](../src/uds/UdsDispatcher.c), [`src/uds/UdsServer.c`](../src/uds/UdsServer.c), [`include/uds/UdsTypes.h`](../include/uds/UdsTypes.h)

---

## 1. History and Origin

In the 1990s and early 2000s, automotive diagnostics was fragmented:
- **ISO 9141 / KWP2000 (ISO 14230)** ran over slow single-wire K-Line (10.4 kbps).
- **ISO 15765-3** adapted KWP2000 to CAN, while US OEMs used **SAE J1850 / J2190** and proprietary protocols.
- Every automaker needed different tester software, different service IDs, and different flashing sequences.

To create one global diagnostic language independent of the underlying bus, ISO released **ISO 14229-1 (UDS — Unified Diagnostic Services)** in **2006** (updated 2013, 2020). UDS keeps the **exact same Application Layer PDUs** whether running over **CAN / CAN-FD** (ISO 15765-2), **Ethernet / DoIP** (ISO 13400), **FlexRay**, or **LIN**.

---

## 2. Why UDS Is Necessary

Modern vehicles contain 50–150+ ECUs. Without UDS, dealerships, factory end-of-line (EOL) testers, and OTA cloud servers could not:
1. **Read & Clear Faults (DTCs):** Standardize how technicians diagnose check-engine lights or ADAS radar misalignments.
2. **Inspect Live Data & Identifiers (DIDs):** Read VIN, software/hardware part numbers, battery voltage, or sensor telemetry.
3. **Protect Critical Actions (Security Access):** Prevent unauthorized users from overwriting engine maps or disabling immobilizers.
4. **Reprogram Firmware (Flashing / Bootloader):** Download new software over the diagnostic port or OTA gateway.
5. **Run Hardware Routines (`0x31`):** Trigger fuel-pump primes, ABS brake bleeding, or flash memory erasure.

---

## 3. Core UDS Architecture & Message Format

UDS follows a strict **Client (Tester / Diagnostic Tool) → Server (ECU)** request–response model:

```mermaid
flowchart LR
    T["Client / Tester<br/>(OBD Dongle, CANoe, OTA Master)"]
    S["Server / ECU<br/>(Engine, BCM, ABS, BMS)"]

    T -- "Request PDU: [SID] [SubFunc / DID / Data...]" --> S
    S -- "Positive Response: [SID | 0x40] [Echo / Data...]" --> T
    S -- "Negative Response: [0x7F] [Req SID] [NRC]" --> T
```

### Three Rules Every Automotive Engineer Must Know

1. **Positive Response SID = `Request SID + 0x40` (or `SID | 0x40`):**
   - Request `0x10 0x03` (`DiagnosticSessionControl` → Extended) → Positive Response: **`0x50 0x03 ...`**
   - Request `0x22 0xF1 0x90` (`ReadDataByIdentifier` VIN) → Positive Response: **`0x62 0xF1 0x90 <17B VIN>`**
   - Request `0x27 0x01` (`SecurityAccess` Request Seed) → Positive Response: **`0x67 0x01 <4B Seed>`**
2. **Negative Response Format (`0x7F`):**
   - Always exactly **3 bytes**: `[0x7F] [Rejected Request SID] [NRC]`
   - Example: Writing a DID without unlocking security (`0x2E ...`) returns `7F 2E 33` (`0x33 = securityAccessDenied`).
3. **Suppress Positive Response Bit (`SPRMIB = 0x80`):**
   - Setting bit 7 on a sub-function byte (e.g., `0x3E 0x80` for `TesterPresent`) tells the ECU: *"Execute this command, do NOT send a positive response on the bus"* (saves CAN bandwidth when sending periodic `0x7DF` broadcast keep-alives!). Note: if an error occurs, the ECU **still** sends a Negative Response (unless it was a functional request with certain NRCs like `0x11`, `0x12`, `0x31` that are suppressed per ISO 14229-1).

---

## 4. Diagnostic Sessions & Timing (`0x10`, `0x3E`, `S3`, `P2`, `P2*`)

An ECU does **not** allow dangerous operations (like flashing or calibration writes) during normal driving. It enforces a **Diagnostic Session State Machine**:

```mermaid
stateDiagram-v2
    [*] --> Default: Power-On / ECUReset (0x11)
    Default --> Extended: 0x10 0x03 (Workshop diagnostics, DTCs, DID writes)
    Default --> Programming: 0x10 0x02 (Jumps to Bootloader for flashing!)
    Extended --> Programming: 0x10 0x02
    Programming --> Default: 0x10 0x01 / ECUReset (0x11) / S3 Timeout (5000 ms)
    Extended --> Default: 0x10 0x01 / ECUReset (0x11) / S3 Timeout (5000 ms)

    note right of Default
        SecurityAccess automatically
        re-locks on return to Default!
    end note
```

### Critical UDS Timers

| Timer | Typical Value | Meaning |
|---|---|---|
| **`P2_Server_max`** | **25–50 ms** | Max time for ECU to start sending a response after receiving a request |
| **`P2*_Server_max`** | **5000 ms** (5 s) | Extended deadline granted after ECU sends **`NRC 0x78` (`requestCorrectlyReceived-ResponsePending`)** — e.g., while erasing flash memory! |
| **`S3_Server`** | **5000 ms** (5 s) | Inactivity timeout in non-Default sessions. If no UDS frame (or `TesterPresent 0x3E`) arrives within 5 s, ECU falls back to **Default Session** and **locks Security** |

*(In ECUS, `0x10` returns `P2 = 0x0019` = 25 ms and `P2* = 0x01F4` = 500 × 10 ms = 5000 ms, and `UDS_SERVER_S3_TIMEOUT_MS` = 5000 ms!)*

---

## 5. Essential UDS Services Reference (ISO 14229-1)

| SID | Service Name | Purpose | In ECUS? |
|---|---|---|---|
| **`0x10`** | `DiagnosticSessionControl` | Switch between Default (`0x01`), Programming (`0x02`), Extended (`0x03`) | Yes |
| **`0x11`** | `ECUReset` | Trigger Hard (`0x01`), Key-Off-On (`0x02`), or Soft (`0x03`) MCU reset | Yes |
| **`0x14`** | `ClearDiagnosticInformation` | Erase stored DTCs (`0xFF 0xFF 0xFF` = all groups) | Yes |
| **`0x19`** | `ReadDTCInformation` | Read fault count/codes/snapshots (`0x02` = `reportDTCByStatusMask`) | Yes |
| **`0x22`** | `ReadDataByIdentifier` | Read 2-byte DID (e.g., `0xF190` VIN, `0xF1A0` SW Version) | Yes |
| **`0x27`** | `SecurityAccess` | Seed-Key challenge-response (`odd` = RequestSeed, `even` = SendKey) | Yes |
| **`0x2E`** | `WriteDataByIdentifier` | Write calibration/config DID (typically requires Extended + Unlocked) | Yes |
| **`0x3E`** | `TesterPresent` | Heartbeat to reset `S3` timer (supports `0x80` suppress bit) | Yes |
| `0x28` | `CommunicationControl` | Mute normal application CAN frames during ECU flashing | Enum only |
| `0x31` | `RoutineControl` | Start/Stop/ReadResults of built-in routines (e.g., Flash Erase `0xFF00`) | Enum only |
| `0x34/36/37` | `RequestDownload` / `TransferData` / `RequestTransferExit` | Stream firmware binary chunks to ECU bootloader | Enum only |
| `0x85` | `ControlDTCSetting` | Disable DTC logging (`0x02` OFF) while flashing peer ECUs on the bus | Standard |

---

## 6. Security Access (`0x27`) — Challenge-Response Mechanics

Why not use a static password? Because anyone sniffing the CAN bus with a \$20 analyzer could replay a static password forever! Instead, UDS uses **Seed & Key**:

```mermaid
sequenceDiagram
    participant T as Tester
    participant E as ECU (UdsDispatcher)

    T->>E: 27 01  (Request Seed, Level 1)
    E-->>T: 67 01 [S3 S2 S1 S0]  (Random 32-bit Seed)
    Note over T: Computes Key = f(Seed, Secret)
    T->>E: 27 02 [K3 K2 K1 K0]  (Send Key)
    alt Key Matches
        E-->>T: 67 02  (UNLOCKED!)
    else Key Wrong (< 3 attempts)
        E-->>T: 7F 27 35  (NRC 0x35 invalidKey)
    else Key Wrong (3rd attempt)
        Note over E: Enter DELAY_PENDING (10s lockout!)
        E-->>T: 7F 27 35 / 36  (exceededNumberOfAttempts)
    end
```

- **Already Unlocked Rule:** If the ECU is already unlocked and receives `0x27 0x01`, ISO 14229 requires returning a seed of **`0x00000000`** so the tester knows no unlock is needed (implemented in `UdsDispatcher.c:201`!).
- **Lockout Timer:** After `N` failed attempts (3 in ECUS), the ECU enters a **10-second lockout** (`NRC 0x37 requiredTimeDelayNotExpired` / `NRC 0x22` in ECUS) — often persisted in NVM/EEPROM so cycling ignition cannot bypass brute-force protection!

---

## 7. DTCs & the 8-Bit ISO 14229 Status Mask (`0x19`)

A **DTC (Diagnostic Trouble Code)** is 3 bytes (`24 bits`): e.g., `P0A1F` (Powertrain) or `U0100` (Lost Comm). In `include/uds/UdsTypes.h`, `DtcStatusMask` models the exact **ISO 14229-1 StatusOfDTC byte**:

| Bit | Mask | Flag Name | Meaning |
|---|---|---|---|
| **0** | `0x01` | `testFailed` | Fault is **currently active** right now |
| **1** | `0x02` | `testFailedThisOperationCycle` | Failed at least once during this ignition cycle |
| **2** | `0x04` | `pendingDtc` | Failed once; waiting for 2nd trip confirmation |
| **3** | `0x08` | `confirmedDtc` | Confirmed fault stored in **non-volatile memory (NVM)** |
| **4** | `0x10` | `testNotCompletedSinceLastClear` | Monitor hasn't finished running since last `0x14` clear |
| **5** | `0x20` | `testFailedSinceLastClear` | Latched history: failed at any time since last `0x14` clear |
| **6** | `0x40` | `testNotCompletedThisOperationCycle` | Monitor hasn't run yet in this driving cycle |
| **7** | `0x80` | `warningIndicatorRequested` | Turn ON dashboard **MIL / Check Engine Lamp**! |

> **Real-Time Example:** When `ECUS` boots (`EcuSession.c:87`), it pre-loads DTC `0x00A1F` (`BatteryVoltageLow`) with bits `0`, `3`, and `7` set (`0x89` = currently failing, confirmed in memory, and warning light ON). A technician sending `19 02 08` asks for *confirmed* DTCs (`(0x89 & 0x08) != 0` → returns `0x00A1F`). Sending `14 FF FF FF` clears it!

---

## 8. Real-Time Automotive Use Case: Complete ECU Firmware Flashing Flow

Here is the exact industry-standard UDS sequence used by OEMs (Ford, Bosch, VW, Tesla, etc.) to flash new firmware into an ECU bootloader:

```mermaid
flowchart TD
    A["1. 0x10 0x03 — Enter Extended Session"] --> B["2. 0x85 0x02 — ControlDTCSetting OFF<br/>(Prevent peer ECUs logging comm-loss DTCs)"]
    B --> C["3. 0x28 0x03 — CommunicationControl Disable<br/>(Silence normal CAN traffic to free bandwidth)"]
    C --> D["4. 0x10 0x02 — Enter Programming Session<br/>(App jumps to Bootloader!)"]
    D --> E["5. 0x27 0x01 / 0x02 — SecurityAccess Unlock"]
    E --> F["6. 0x31 0x01 0xFF00 — RoutineControl: Erase Flash<br/>(ECU sends NRC 0x78 ResponsePending while erasing)"]
    F --> G["7. 0x34 — RequestDownload (Addr, Size)"]
    G --> H["8. 0x36 — TransferData (Block 1..N + ISO-TP)<br/>(Streaming CRC-32 verified via CrcEngine!)"]
    H --> I["9. 0x37 — RequestTransferExit"]
    I --> J["10. 0x31 0x01 0xFF01 — RoutineControl: Check CRC & Signature"]
    J --> K["11. 0x11 0x01 — ECUReset (Hard Reset into new App!)"]
```

---

## 9. Common Negative Response Codes (NRCs) to Memorize

| NRC | Name | Real-World Trigger |
|---|---|---|
| `0x11` | `serviceNotSupported` | Unknown SID (`0x99`) |
| `0x12` | `subFunctionNotSupported` | Valid SID, invalid sub-function (`0x10 0x99`) |
| `0x13` | `incorrectMessageLengthOrInvalidFormat` | Missing payload bytes |
| `0x22` | `conditionsNotCorrect` | Precondition failed (e.g., trying `ECUReset` or flashing while vehicle speed > 0 km/h, or active SA lockout) |
| `0x24` | `requestSequenceError` | Sending `0x27 0x02` (Key) before `0x27 0x01` (Seed), or `0x36` before `0x34` |
| `0x31` | `requestOutOfRange` | Unknown DID (`0x22 0x99 0x99`) or invalid memory address |
| `0x33` | `securityAccessDenied` | Attempting `0x2E` (WriteDID) or `0x34` before unlocking `0x27` |
| `0x35` | `invalidKey` | Wrong key sent in `0x27 0x02` |
| `0x36` | `exceededNumberOfAttempts` | Too many wrong keys |
| `0x37` | `requiredTimeDelayNotExpired` | Requesting seed again during lockout penalty |
| **`0x78`** | **`requestCorrectlyReceived-ResponsePending`** | **Not an error!** Tells tester: *"I'm busy (e.g., erasing flash); reset your P2 timer to P2* (5s) and wait."* |
| `0x7E` / `0x7F` | `subFunction/serviceNotSupportedInActiveSession` | Calling `0x27` or `0x2E` while still in `Default` session (`0x01`) |

---

## Automotive Embedded Systems — Industry & Interview Guide

Applying for an **Embedded Automotive Software Engineer** role (at OEMs like Ford, GM, Bosch, Continental, ZF, Aptiv, KPIT, Tata Elxsi, Harman, Rivian, etc.) requires knowing not only protocols (CAN, LIN, ISO-TP, UDS), but also **how they sit inside production ECU architectures, safety standards, and toolchains**.

---

## 1. How ECUS Maps to AUTOSAR Classic Architecture

Almost all traditional Tier-1/OEM ECUs follow **AUTOSAR Classic** (*AUTomotive Open System ARchitecture*). Knowing how your bare-metal C modules in **ECUS** map to AUTOSAR BSW (*Basic Software*) modules immediately proves industry fluency:

```mermaid
flowchart TB
    subgraph APP["Application / SW-Cs (Software Components)"]
        SWC["App Logic / Fault Monitors<br/>(ECUS: ShellCli / EcuSession)"]
    end

    subgraph RTE["RTE (Runtime Environment)"]
        R["Generated glue between SW-Cs & BSW"]
    end

    subgraph DIAG["AUTOSAR Diagnostic & Services Stack"]
        DCM["Dcm — Diagnostic Comm Manager<br/>(ECUS: UdsServer + UdsDispatcher)"]
        DEM["Dem — Diagnostic Event Manager<br/>(ECUS: DTC storage & DtcStatusMask)"]
        NVM["NvM — NVRAM Manager<br/>(Persists DTCs & DIDs across power cycles)"]
    end

    subgraph COMM["AUTOSAR Communication Stack"]
        PDUR["PduR — PDU Router<br/>(Routes between CanTp, Com, Dcm, DoIP)"]
        CANTP["CanTp — CAN Transport Protocol<br/>(ECUS: IsoTp.c — ISO 15765-2)"]
        CANIF["CanIf — CAN Interface<br/>(Hardware-independent frame dispatch)"]
    end

    subgraph MCAL["MCAL (Microcontroller Abstraction Layer)"]
        CANDRV["CanDrv — CAN Driver<br/>(ECUS: CanHal.c — FDCAN / FlexCAN registers)"]
    end

    SWC <--> RTE
    RTE <--> DCM & DEM
    DCM --> DEM
    DEM --> NVM
    DCM <--> PDUR
    PDUR <--> CANTP
    CANTP <--> CANIF
    CANIF <--> CANDRV
```

> **Interview Soundbite:** *"In my ECUS project, `CanHal` corresponds to AUTOSAR `CanDrv`/`CanIf`, `IsoTp` corresponds to `CanTp`, `UdsDispatcher`/`UdsServer` correspond to `Dcm`, and the DTC table with its 8-bit `DtcStatusMask` mirrors a simplified `Dem`."*

---

## 2. Related Automotive Concepts You Will Be Asked About

### 2.1 OBD-II vs. UDS (Very Frequent Interview Question!)

| Aspect | OBD-II (SAE J1979 / ISO 15031) | UDS (ISO 14229-1) |
|---|---|---|
| **Purpose** | **Legally mandated** emissions diagnostics (EPA/CARB/Euro) | **OEM-specific** full-vehicle diagnostics, EOL, & flashing |
| **Access** | Standard 16-pin J1962 connector, **no SecurityAccess** for read | Locked behind **Sessions (`0x10`)** and **SecurityAccess (`0x27`)** |
| **Services** | Services `0x01`–`0x0A` (e.g., `0x01` Live PIDs, `0x03` Confirmed DTCs, `0x04` Clear) | Services `0x10`–`0x87` (40+ standardized services) |
| **CAN IDs** | Functional `0x7DF`, Physical `0x7E0`/`0x7E8` | Configurable per ECU + `0x7DF` functional |
| **Transport** | Shares **ISO-TP (ISO 15765-2)** on CAN! | Runs over **ISO-TP (CAN)**, **DoIP (Ethernet)**, **LIN**, **FlexRay** |

### 2.2 Automotive Ethernet & DoIP (ISO 13400)

Modern zonal architectures and ADAS/Infotainment ECUs generate megabytes/gigabytes of data (cameras, OTA updates). Flashing a 500 MB Infotainment image over 500 kbps CAN would take hours; over **100BASE-T1 / 1000BASE-T1 Automotive Ethernet** using **DoIP (Diagnostics over IP, ISO 13400)**, it takes seconds.
- **Key insight:** **DoIP replaces ISO-TP (and CAN)** at Layers 1–4, while **UDS (ISO 14229-1) at Layer 7 stays identical**!

### 2.3 Bootloader, Dual-Bank Flash & FOTA (Over-the-Air Updates)

- **Bootloader vs. Application:** An ECU's internal Flash is split into a **Bootloader** (protected, minimal CAN + ISO-TP + UDS `0x10`/`0x27`/`0x31`/`0x34`/`0x36`/`0x37`/`0x11` + Flash driver) and the **Application**.
- When `0x10 0x02` (`ProgrammingSession`) arrives, the Application writes a flag in shared RAM/NVM and triggers a reset into the Bootloader, which sends the `0x50 0x02` positive response!
- **A/B (Dual-Bank) Swap:** Modern EVs/SDVs write the new firmware into **Bank B** in the background while driving on **Bank A**, verify the **CRC-32 / RSA-ECDSA signature** (notice ECUS has `CrcEngine_StreamInit/Update/Finalise` for exactly this!), and atomically swap boot pointers on the next key cycle.

### 2.4 Automotive File Formats & Tooling

| File Extension | Full Name | What It Defines |
|---|---|---|
| **`.dbc`** | DataBase CAN | CAN IDs, DLC, signals, bit offsets, endianness (Intel/Motorola), scaling |
| **`.ldf`** | LIN Description File | LIN nodes, bit rate, frame IDs, signals, schedule tables |
| **`.cdd` / `.odx`** | CANdelaStudio / Open Diagnostic Data Exchange | ECU UDS services, DIDs, DTCs, NRCs, security levels, flash sequences |
| **`.arxml`** | AUTOSAR XML | Full AUTOSAR software component & BSW configuration |
| **Tools** | Vector **CANoe / CANalyzer**, Peak **PCAN-View**, **SocketCAN (`candump`/`cansend`)** | Bus simulation, trace logging, automated CAPL/Python test benches |

### 2.5 MISRA-C:2012, ISO 26262 & ASPICE

- **MISRA-C:2012:** Mandatory coding standard for automotive C. Key rules interviewers ask about:
  - **Rule 21.3:** No dynamic memory allocation (`malloc`/`calloc`/`realloc`/`free`) → *Solved in ECUS via static buffers & `MemPool`.*
  - **Rule 16.4:** Every `switch` statement must have a `default` branch → *Followed in `ErrorHandler.c`, `UdsDispatcher.c`, `IsoTp.c`.*
  - **Rule 17.7:** Return values of non-void functions must be used (or explicitly cast to `(void)`) → *Notice `(void)memcpy(...)`, `(void)printf(...)` throughout ECUS!*
  - **Rule 8.x / 10.x:** Explicit fixed-width types (`uint8_t`, `uint32_t`), `U` suffix on unsigned literals (`0x0FU`), no implicit signed/unsigned conversions (`-Wconversion -Wsign-conversion`).
- **ISO 26262 (Functional Safety):** Defines **ASIL A–D** (Automotive Safety Integrity Level; e.g., Brake/Steering = ASIL-D, Cabin light = QM). Drives **E2E (End-to-End) protection** (CRC + Alive Counter in safety CAN frames so frozen or corrupted frames are caught).
- **ASPICE (Automotive SPICE):** Process maturity model (SWE.1–SWE.6) requiring full bidirectional traceability from **Requirements → Architecture (HLD/LLD) → Code → Unit/Integration Tests**.

---

## 3. Top 10 Embedded C + Automotive Interview Questions

1. **Why is `malloc()` banned in automotive ECU firmware? What do you use instead?**
   *Unbounded worst-case execution time (WCET), heap fragmentation over months of uptime, and safety-certification difficulty. Use static allocation or an O(1) fixed-block pool (`MemPool` in ECUS).*
2. **Explain `volatile`, `const`, `static`, and `memory_order_acquire/release` in embedded C.**
   *`volatile` prevents compiler caching across hardware register reads or ISR/signal flags (`sig_atomic_t`, `isrRunning`); `volatile` alone does **not** guarantee atomic multi-core ordering — use C11 `<stdatomic.h>` (`RingBuffer.c`) for lock-free SPSC queues.*
3. **Why is a Ring Buffer lock-free only for Single-Producer Single-Consumer (SPSC)?**
   *With 1 writer for `head` and 1 writer for `tail`, there is never a write-write race on the same index, so `acquire`/`release` memory barriers suffice. Multiple producers (MPSC) would race on `head` and require a mutex, critical section (disabling interrupts), or CAS loop.*
4. **How do you handle unaligned multi-byte signals inside an 8-byte CAN frame?**
   *Never cast `uint8_t *` to `uint16_t *`/`uint32_t *` (UB + alignment fault on ARM Cortex-M0 + endianness bug). Shift and OR byte-by-byte (`EndianUtils_ReadBE16/32`).*
5. **What happens if an ECU needs 2 seconds to erase Flash during UDS `0x31`, when `P2` is 50 ms?**
   *The ECU immediately sends **`0x7F 0x31 0x78`** (`responsePending`), extending the tester's timeout from `P2` (50 ms) to `P2*` (5000 ms), and repeats `0x78` periodically if needed until erase completes.*
6. **Why does `UdsDispatcher` use a function-pointer dispatch table instead of a huge `switch`?**
   *Separates access-control policy (`sessionMask`, `requiresSecurity`) from service implementation, prevents duplicated session checks across handlers, and scales cleanly as services grow.*
7. **What is the difference between Functional (`0x7DF`) and Physical (`0x7E0`) UDS addressing?**
   *Physical targets one specific ECU (supports multi-frame ISO-TP). Functional broadcasts to all ECUs simultaneously (Single Frame only; e.g., `0x3E 0x80` TesterPresent to keep all ECUs in Extended Session).*
8. **How is a DTC confirmed and stored across ignition cycles?**
   *A fault monitor increments a debounce counter; once failed, `testFailed` & `pendingDtc` set; after confirmation criteria (e.g., 2 driving cycles for OBD), `confirmedDtc` is set and written to **NVM/EEPROM** (`Dem` + `NvM`).*
9. **What is Bus-Off recovery in CAN?**
   *When `TEC > 255`, the CAN controller disconnects from the bus. Recovery requires waiting for 128 occurrences of 11 consecutive recessive bits (or OEM-defined fast/slow recovery timers in `CanSM`) before re-enabling Tx.*
10. **How do you test an embedded diagnostic stack without target hardware?**
    *Abstract hardware behind a HAL (`CanHal.h`) and replace the register driver with a virtual asynchronous HAL thread (`CanHal.c` loopback mode) + host unit/integration tests compiled with `-Wall -Wextra -Wconversion` and ASan/UBSan.*

---

## ECUS Project Deep Dive

This guide breaks down **every layer, file, data structure, thread, and design trade-off** in the repository so you can explain **ECUS** fluently and honestly in any embedded automotive interview.

---

## 1. Executive Summary (Your 45-Second Interview Pitch)

> *"ECUS is a pure C11, host-runnable automotive ECU diagnostic stack implementing **UDS (ISO 14229-1)** over **ISO-TP (ISO 15765-2)** on a **virtual CAN bus**, built with zero external dependencies beyond POSIX threads. I structured it in four strict layers — Application, UDS, Transport, and HAL — plus cross-cutting services: a **lock-free SPSC `RingBuffer`** using C11 atomics, an **O(1) fixed-block `MemPool`** (MISRA-C Rule 21.3 friendly, zero heap in hot paths), a **table-driven `CrcEngine`**, and a **declarative UDS service dispatch table** with session and security-access gating. It compiles cleanly with strict MISRA-adjacent warnings (`-Wall -Wextra -Wshadow -Wconversion -Wsign-conversion`) and passes **43 unit and integration tests** cleanly under ASan/UBSan."*

---

## 2. Repository Map & Build Verification

### Directory Structure

```text
ECUS-Embedded-CAN-UDS-Diagnostic-Stack/
├── include/                    # Public headers mirroring src/
│   ├── app/                    # EcuSession.h, Main.h, ShellCli.h
│   ├── hal/                    # Platform.h (macros, types), CanHal.h
│   ├── services/               # CrcEngine.h, EndianUtils.h, ErrorHandler.h, Logger.h, MemPool.h, SignalHandler.h
│   ├── transport/              # CanFrame.h, IsoTp.h, RingBuffer.h
│   └── uds/                    # UdsDispatcher.h, UdsServer.h, UdsTypes.h
├── src/                        # Implementations (.c)
│   ├── app/                    # Main.c, EcuSession.c, ShellCli.c
│   ├── hal/                    # CanHal.c (virtual ISR thread + loopback)
│   ├── services/               # CrcEngine.c, ErrorHandler.c, Logger.c, MemPool.c, SignalHandler.c
│   ├── transport/              # IsoTp.c, RingBuffer.c
│   └── uds/                    # UdsDispatcher.c, UdsServer.c
├── tests/
│   ├── framework/              # Custom zero-dependency TestRunner.h / TestRunner.c
│   ├── unit/                   # test_CrcEngine.c, test_MemPool.c, test_RingBuffer.c, test_IsoTp.c, test_UdsDispatcher.c
│   ├── integration/            # test_DtcScenario.c
│   └── RunAllTests.c           # Test suite entry point (43 tests total)
├── docs/                       # HLD.md, LLD.md, API_Reference.md, architecture/, doxygen/
├── study/                      # This interview & protocol study suite
└── Makefile                    # all, debug (ASan+UBSan), test, lint (cppcheck), docs (doxygen)
```

### Key Build Flags (`Makefile`)
- Standard: `-std=c11 -D_POSIX_C_SOURCE=200809L`
- Strictness: `-Wall -Wextra -Wshadow -Wconversion -Wsign-conversion -Wcast-qual -Wstrict-prototypes -Wmissing-prototypes -Wpointer-arith -Wwrite-strings -Wredundant-decls -Wundef -Wformat=2 -Wnull-dereference`
- Debug mode (`make debug`): `-O0 -g3 -DDEBUG -fsanitize=address,undefined -fno-omit-frame-pointer`
- Verified Test Run (`make test`): **43 run, 43 passed, 0 failed**.

---

## 3. End-to-End Architecture & Threading Model

```mermaid
flowchart TB
    subgraph T1["Thread 1: Main Thread (ShellCli / Batch Script)"]
        MAIN["Main.c<br/>Init services, parse args, REPL"]
        CLI["ShellCli.c<br/>Command table -> InjectUdsPdu()"]
    end

    subgraph T2["Thread 2: CAN ISR Simulator (~1 ms nanosleep)"]
        ISR["CanHal.c :: CanIsrThread()"]
        TXRB["txBuf (Lock-Free SPSC RingBuffer, 16 frames)"]
        RXRB["rxBuf (Lock-Free SPSC RingBuffer, 16 frames)"]
    end

    subgraph T3["Thread 3: Periodic Tick (10 ms nanosleep)"]
        TICK["EcuSession.c :: TickThreadFn()"]
    end

    subgraph STACK["Protocol Stack (UdsServer -> IsoTp -> UdsDispatcher)"]
        SRV["UdsServer.c<br/>Session, Security, DTC[16], DID[24], S3 Timer"]
        TP["IsoTp.c<br/>Rx Reassembly + Tx Segmentation FSMs"]
        DISP["UdsDispatcher.c<br/>k_serviceTable[8] + Handlers"]
    end

    MAIN --> CLI
    CLI -- "CanHal_InjectRxFrame()" --> RXRB
    ISR -- "Pop Rx & invoke rxCallback" --> SRV
    SRV --> TP
    TP -- "OnPduReceived()" --> DISP
    DISP -- "IsoTp_Transmit() -> CanHal_Transmit()" --> TXRB
    TXRB -- "Loopback echo in ISR" --> RXRB
    TICK -- "UdsServer_Tick(10 ms)" --> SRV
    SRV -- "IsoTp_TxPump(), S3 & SA timers" --> TP
```

### Why 3 Threads? (Interview Gold!)
1. **Main Thread:** Simulates the diagnostic **Tester** injecting requests via `CanHal_InjectRxFrame()`.
2. **CAN ISR Thread (`CanHal.c`):** Simulates a real hardware **CAN controller interrupt** waking every `1 ms`, draining `txBuf`, echoing in `LOOPBACK` mode to `rxBuf`, and firing `rxCallback` (`OnCanFrameReceived`).
3. **Tick Thread (`EcuSession.c`):** Simulates an **RTOS 10 ms periodic task** (e.g., FreeRTOS `vTaskDelay(10)` or AUTOSAR OS 10 ms alarm) calling `UdsServer_Tick(&s_server, 10U)` to pump multi-frame ISO-TP CFs, decrement the `10 s` security lockout, and track the `5000 ms` `S3` session timeout.

---

## 4. Layer-by-Layer Code Walkthrough

### 4.1 Platform & Cross-Cutting Services (`include/hal/Platform.h`, `src/services/`)

| Module | What It Does | C / Embedded Highlights |
|---|---|---|
| **`Platform.h`** | Compiler portability + MISRA helpers | `STATIC_ASSERT` checks `uint8_t..uint64_t` sizes & `CHAR_BIT == 8` at compile time; portable `__attribute__` wrappers; `ECUS_UDS_MAX_PDU_LEN = 4095U`. |
| **`ErrorHandler.c`** | Unified `EcusStatus` enum partitioned by layer (`-1..-99` generic, `-100..-199` ISO-TP, `-200..-299` UDS, `-300..-399` HAL, `-400..-499` services) | `ECUS_ASSERT`, `ECUS_CHECK`, `ECUS_PROPAGATE`; `atomic_int s_lastError`; registerable `FaultHandlerFn` callback. |
| **`Logger.c`** | Thread-safe 5-level logging (`TRACE`..`ERROR`) | `pthread_mutex_t` prevents interleaved logs across 3 threads; `fflush()` after writes; optional file + ANSI colors. |
| **`CrcEngine.c`** | Table-driven CRC-8 (`0x1D`), CRC-16 (`0x1021`), CRC-32 (`0x04C11DB7`) | 256-entry lookup tables built in `Init()`; recursive `ReflectBits()`; `restrict` pointer hints; **streaming API** (`StreamInit`/`Update`/`Finalise`) for bootloader flash verification. |
| **`EndianUtils.h`** | Host ↔ Big-Endian conversion | `__builtin_bswap*` intrinsics; unaligned safe `ReadBE16/32` & `WriteBE16/32`; runtime union endianness probe (`MISRA_DEVIATE(19.2)`). |
| **`MemPool.c`** | Deterministic fixed-block allocator | Intrusive `FreeNode` overlaid directly on free blocks (0 extra metadata RAM); `O(1)` alloc/free; `0xFE` poison on free; range check `IsBlockInRange()`; optional mutex. |
| **`SignalHandler.c`** | Graceful `Ctrl+C` / `SIGTERM` | `sigaction()` sets `volatile sig_atomic_t` flag only (async-signal-safe per C11 §7.14.1.1); main loop polls `SignalHandler_ShutdownRequested()`. |

### 4.2 Virtual CAN HAL (`src/hal/CanHal.c`, `include/transport/CanFrame.h`)

- **`CanFrame.h`:** Uses `typedef union CanId` overlaying a raw `uint32_t` with bit-fields (`id:29, rsvd:1, rtr:1, ide:1`), mirroring hardware registers like STM32 FDCAN.
- **`CanHal.c`:** Holds static arrays `s_rxStorage[16]` and `s_txStorage[16]` wrapped in `RingBuffer`s. Uses C11 `atomic_uint_fast32_t` for `statTxCount`, `statRxCount`, `statDropped` and a `callbackMutex` around `rxCallback` dispatch.
- **Note on Loopback Mode:** In `LOOPBACK`, responses transmitted by the ECU (`txCanId = 0x7E8`) are echoed into `rxBuf` and passed back to `UdsServer_ProcessCanFrame()`, where `IsoTp_ProcessRxFrame()` checks `if (CanFrame_GetId(frame) != ch->rxCanId) return ECUS_OK;` (`0x7E8 != 0x7E0`) and cleanly ignores its own echoes!

### 4.3 Transport Layer (`src/transport/RingBuffer.c`, `src/transport/IsoTp.c`)

- **`RingBuffer.c`:**
  - Power-of-2 capacity (`IsPowerOfTwo`) enables branchless wrapping via `head & mask` instead of `%`.
  - Uses `memory_order_acquire` / `memory_order_release` on `atomic_size_t head` and `tail` — classic lock-free SPSC synchronization.
- **`IsoTp.c`:**
  - **Rx FSM:** Handles SF (`0x0N`), FF (`0x1N NN`, 12-bit length), CF (`0x2N`), and FC (`0x3N`). Pre-checks `totalLen > ISOTP_MAX_PAYLOAD_BUF` (4096) and `(rxReceivedLen + chunkLen) > ISOTP_MAX_PAYLOAD_BUF` before `memcpy` to prevent buffer overflows. Invokes `ch->pduCallback` (`OnPduReceived`) when complete.
  - **Tx FSM:** Sends SF immediately if `len <= 7`; otherwise sends FF (`6` bytes) and enters `ISOTP_TX_WAIT_FC`, then `IsoTp_TxPump()` transmits CFs respecting `txSTminMs`, `txBlockSize`, and `ISOTP_TIMEOUT_AS_MS` (150 ms).

### 4.4 UDS Layer (`src/uds/UdsServer.c`, `src/uds/UdsDispatcher.c`)

- **`UdsServer.c`:**
  - Owns `IsoTpChannel isotp` by value (`sizeof(UdsServer) ≈ 7.3 KB`), `dtcTable[16]`, `didTable[24]`, session/security states, and `s3TimerMs`.
  - `UdsServer_Tick()` drives `IsoTp_TxPump()`, checks `S3` timeout (5000 ms → revert to Default + lock security), and counts down the 10-second `secDelayMs` lockout.
- **`UdsDispatcher.c`:**
  - Declarative `k_serviceTable[8]` maps each `UdsSid` → `{ handler, sessionMask, requiresSecurity, name }`:
    - `0x10` (`ALL`, no sec) · `0x11` (`ALL`, no sec) · `0x27` (`EXT | PROG`, no sec) · `0x22` (`ALL`, no sec) · `0x2E` (`EXT | PROG`, **sec required**) · `0x14` (`ALL`, no sec) · `0x19` (`ALL`, no sec) · `0x3E` (`ALL`, no sec).
  - Maps internal `EcusStatus` errors cleanly to UDS NRCs (`0x13`, `0x12`, `0x35`, `0x31`, `0x22`, `0x24`, `0x10`) and sends `[0x7F, reqSid, nrc]`.

### 4.5 Application Layer (`src/app/EcuSession.c`, `src/app/ShellCli.c`, `src/app/Main.c`)

- **`EcuSession.c` (Composition Root):** Wires `CanHal` (`0x7E8`/`0x7E0`) → `UdsServer` (`0x10`), registers 4 demo DIDs (`0xF190` VIN, `0xF1A0` SW version, `0xF1A1` 12000 mV supply voltage, `0xF1A2` serial) and 1 DTC (`0x00A1F` `BatteryVoltageLow`, status `0x89`), and spawns the 10 ms tick thread.
- **`ShellCli.c`:** Uses a command dispatch table (`k_commands[11]`), `strtok_r()` reentrant tokenization, and `InjectUdsPdu()` to frame CLI commands into CAN frames and inject them into `CanHal`.

---

## 5. Deep Code-Review Observations (Impressive to Discuss in an Interview!)

Strong senior candidates don't just explain what their code *does* — they also know its **conscious trade-offs and edge cases**. Here are exact findings directly verified in the code:

1. **Thread Serialization & Concurrency Subtlety:**
   - `UdsServer` state (`activeSession`, `secState`, `isotp`) is accessed by **both** `CanIsrThread` (Rx path via `OnCanFrameReceived`) and `TickThreadFn` (calling `UdsServer_Tick()` every 10 ms). In production multi-threaded or preemptive RTOS environments, adding a mutex or critical section around `UdsServer` (or moving `UdsServer_Tick` and Rx dispatch onto the same event-loop task) would prevent a potential data race between `IsoTp_Transmit()` (setting `txState`) and `IsoTp_TxPump()` (reading/mutating `txState`).
2. **ISO-TP `txData` Pointer Lifetime (`IsoTp.c:406`):**
   - `IsoTp_Transmit()` stores `ch->txData = data` without copying into an internal Tx buffer. In `UdsDispatcher_Dispatch()`, `uint8_t respBuf[256U]` is **stack-allocated**! For Single Frames (`≤ 7 B`), `SendSingleFrame()` copies it immediately so it's safe. However, if a UDS handler ever sent a multi-frame response (`> 7 B`), `respBuf` would go out of scope as soon as `UdsDispatcher_Dispatch()` returned, before `IsoTp_TxPump()` ran 10 ms later! In production (or a v1.1 fix), `IsoTpChannel` should copy multi-frame Tx data into a `txBuf[ISOTP_MAX_PAYLOAD_BUF]` (or `MemPool` block).
3. **`ShellCli.c` `Cmd_Raw` 8-Byte Cap (`ShellCli.c:264`):**
   - `InjectUdsPdu()` supports multi-frame segmentation (`FF` + `CF`), but `Cmd_Raw` declares `uint8_t pdu[ECUS_CAN_DLC_MAX];` (8 bytes), capping raw CLI inputs at 8 bytes (which is why the 20-byte `raw 2E F1 90 ...` example in `docs/API_Reference.md` logged `totalLen=8`!). Increasing `pdu` in `Cmd_Raw` to e.g. `256` bytes would unlock full multi-frame CLI testing.
4. **ISO-TP `Cr` Timeout & `rxNextSN` Wrap (`IsoTp.c`):**
   - `ISOTP_TIMEOUT_CR_MS` (150 ms) is defined and `rxTimerMs` is reset in `HandleConsecutiveFrame()`, though `UdsServer_Tick()` currently pumps `IsoTp_TxPump()` (`As` timeout) and doesn't yet expire `rxTimerMs` (`Cr`).
   - Also, `txSN`/`rxNextSN` wrap `0xF → 0x1` instead of ISO 15765-2's `0xF → 0x0` (easy one-line change if interoperating with a real Vector CANoe tester).
5. **Memory & Scalability Trade-offs (`docs/architecture/MemoryLayout.md`):**
   - Zero `malloc()` anywhere in `src/`. Peak RAM is statically bounded (`sizeof(UdsServer) = 7296 B`, dominated by `rxBuf[4096]`).
   - `k_serviceTable[]` (8 entries), `didTable[]` (24 max), and `dtcTable[]` (16 max) use linear search — optimal for small tables, and trivial to upgrade to sorted binary search if scaled to 100+ DIDs.

---

## 6. How to Demo & Port ECUS to Real Hardware (If Asked!)

If an interviewer asks: *"How would you run this on an actual STM32 or NXP S32K144 board?"*
1. **HAL Swap:** Keep `include/hal/CanHal.h` unchanged. Replace `src/hal/CanHal.c` with calls to **STM32 HAL FDCAN** (`HAL_FDCAN_AddMessageToTxFifoQ`, `HAL_FDCAN_RxFifo0Callback`) or **Linux SocketCAN** (`socket(PF_CAN, SOCK_RAW, CAN_RAW)`).
2. **Tick Swap:** Replace the POSIX `TickThreadFn` in `EcuSession.c` with a **1 ms / 10 ms hardware timer ISR** or **FreeRTOS task** calling `UdsServer_Tick()`.
3. **NVM Backing:** Hook `UdsServer_StoreDtc` / `Handle_WriteDataById` to internal **EEPROM / Flash emulation** so DTCs and VIN survive power cycles.
4. **Drop CLI:** Exclude `ShellCli.c` in production builds; keep `UdsServer` + `IsoTp` + `CanHal` (~50 KB flash, ~10 KB RAM).

---

## 60-Second Interview Cheat Sheet

- **Why CAN?** Differential signaling (`CAN_H` / `CAN_L`) resists engine noise; **non-destructive CSMA/CR arbitration** ensures the highest-priority message (lowest 11-bit/29-bit ID) wins the bus with zero delay.
- **Why LIN?** CAN transceivers and crystals cost too much for a window motor or seat heater. LIN uses a single 12V wire, UART, one **Commander** with a deterministic **Schedule Table**, and cheap RC-oscillator **Responders** (synchronized via the `0x55` Sync byte).
- **Why ISO-TP (TP)?** Classic CAN frames hold at most **8 bytes**, but UDS payloads (like a 17-byte VIN, a multi-DTC fault report, or a 4 KB flash block) need up to **4095 bytes**. ISO-TP adds a **PCI** header (`0x0N` SF, `0x1N` FF, `0x2N` CF, `0x3N` FC) to segment, reassemble, and pace frames with **BS** and **STmin**.
- **Why UDS?** Before ISO 14229, every automaker had incompatible diagnostic commands (KWP2000 variants). UDS standardizes a **client–server** diagnostic protocol across vehicles and buses (CAN, Ethernet/DoIP, FlexRay, LIN) for reading/writing **DIDs**, managing **DTCs**, unlocking **SecurityAccess**, and **flashing ECU firmware**.
- **How does ECUS demonstrate this?** ECUS implements ISO 14229 + ISO 15765-2 in **pure C11** with **zero heap allocation in the hot path**, a **lock-free SPSC `RingBuffer`**, an **O(1) `MemPool`**, a **table-driven `CrcEngine`**, a **declarative UDS dispatch table**, and an asynchronous **POSIX-thread virtual CAN HAL** — all verified by **43 unit & integration tests**.
