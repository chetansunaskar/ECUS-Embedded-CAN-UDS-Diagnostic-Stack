# Unified Diagnostic Services — UDS (ISO 14229)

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
