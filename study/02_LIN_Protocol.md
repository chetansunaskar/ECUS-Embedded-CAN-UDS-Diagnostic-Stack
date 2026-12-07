# Local Interconnect Network (LIN) Protocol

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
