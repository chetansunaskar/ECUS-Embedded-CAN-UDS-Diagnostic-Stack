# Complete Repository Deep-Dive: ECUS (`ECUS-Embedded-CAN-UDS-Diagnostic-Stack`)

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
