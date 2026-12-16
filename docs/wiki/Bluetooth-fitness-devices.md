# Bluetooth fitness devices

## Standard Bluetooth profiles

| Profile | Service and characteristic | NOOP behavior |
| --- | --- | --- |
| Heart Rate | `0x180D` / `0x2A37` | Reads BPM, optional R-R intervals and contact flags where available. Compatible Polar, Wahoo, and Garmin broadcast sources use this path. NOOP can also advertise fresh BPM through its opt-in BLE broadcaster. [Reader](https://github.com/Mainkill1/noop-oura/blob/main/Strand/BLE/StandardHeartRate.swift) · [Broadcaster](https://github.com/Mainkill1/noop-oura/blob/main/Strand/BLE/HrBroadcaster.swift) · [Garmin](https://github.com/Mainkill1/noop-oura/blob/main/Strand/BLE/GarminBroadcast.swift) |
| Fitness Machine Service (FTMS) | `0x1826` / `0x2ACD` treadmill, `0x2ACE` cross trainer, `0x2AD1` rower, `0x2AD2` indoor bike | Receives supported live machine fields such as speed, cadence, power, elapsed time, and HR when present. [Swift source](https://github.com/Mainkill1/noop-oura/blob/main/Strand/BLE/FTMSSource.swift) · [Android source](https://github.com/Mainkill1/noop-oura/blob/main/android/app/src/main/java/com/noop/ble/FtmsSource.kt) · [Decoder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/FTMSDecode.swift) |
| Running Speed and Cadence (RSC) | `0x1814` / `0x2A53` | Reads instantaneous speed and cadence from a compatible footpod. [Decoder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/FitnessSensorDecode.swift) |
| Cycling Speed and Cadence (CSC) | `0x1816` / `0x2A5B` | Uses changes in cumulative revolution counters and event time to derive speed and cadence. [Decoder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/FitnessSensorDecode.swift) |
| Cycling Power (CPS) | `0x1818` / `0x2A63` | Reads instantaneous power and derives pedal cadence when consecutive packets supply crank counters and timing. [Decoder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/FitnessSensorDecode.swift) |

## Vendor profiles and research

| Protocol | Status |
| --- | --- |
| Polar Measurement Data (PMD) | Swift and Kotlin include control-point helpers and PPI decoding. The roadmap lists model capabilities and hardware checks for the proposed live PMD driver. Standard BLE Heart Rate is the app path for live Polar HR/R-R. [PMD notes](https://github.com/Mainkill1/noop-oura/blob/main/docs/DEVICE_SUPPORT_ROADMAP.md#polar-measurement-data-pmd--verified-protocol) · [Swift decoder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/PolarProtocol/Sources/PolarProtocol/PmdDecoder.swift) · [Android decoder](https://github.com/Mainkill1/noop-oura/blob/main/android/app/src/main/java/com/noop/polar/PmdDecoder.kt) |
| Huami / Zepp custom HR | Experimental live-HR fallback for compatible Amazfit and Mi Band devices with the Huami measurement characteristic. NOOP prefers standard HR when available. The custom parser handles one- or two-byte BPM payloads. [Swift parser](https://github.com/Mainkill1/noop-oura/blob/main/Strand/BLE/HuamiHeartRate.swift) · [Android parser](https://github.com/Mainkill1/noop-oura/blob/main/android/app/src/main/java/com/noop/ble/HuamiHeartRate.kt) |
| Xiaomi Smart Band history over BLE | The roadmap records research into Mi protobuf-v2. The implemented Xiaomi history path reads an existing Mi Fitness export. [Device roadmap](https://github.com/Mainkill1/noop-oura/blob/main/docs/DEVICE_SUPPORT_ROADMAP.md) |

## Subscribe to a measurement

Expand a standard 16-bit UUID such as `180D` to `0000180D-0000-1000-8000-00805F9B34FB` when the platform requires a full UUID. Discover the service first, then locate the measurement within that service. Check notification support and install the callback. On Android enable local notification delivery and write the client characteristic configuration descriptor (`2902`) with `01 00` for notifications or `02 00` for indications. Serialize descriptor writes and wait for completion. CoreBluetooth handles the descriptor through `setNotifyValue`. Repeat subscription setup when reconnecting.

**Standard HR example.** Read flags first. Bit 0 selects an 8-bit (clear) or 16-bit little-endian (set) BPM field. Skip the two energy bytes if bit 3 is set. With bit 4 set, consume complete little-endian R-R pairs. For `10 4B 33 03`, the rate is 75 BPM and the interval is 819 ticks, about 800 ms at 1024 ticks per second. Preserve the raw value for devices with known unit differences, including WHOOP 5 firmware 50.41.1.0. [HR parser](https://github.com/Mainkill1/noop-oura/blob/main/Strand/BLE/StandardHeartRate.swift)

**Huami fallback.** If standard HR is unavailable, look for service `0000FEE0-0000-1000-8000-00805F9B34FB` and measurement `00002A37-0000-3512-2118-0009AF100700`. Match the full vendor UUID because the short form overlaps standard HR. Subscribe and accept the known `[bpm]` or `[status, bpm]` formats. Treat 0 and 255 as missing. [Huami source](https://github.com/Mainkill1/noop-oura/blob/main/Strand/BLE/HuamiHRSource.swift)

**Fitness equipment.** Subscribe to the machine-specific characteristic from the table. Route by UUID, then walk optional fields in flag order. For CSC and CPS, retain the previous counters and event times per sensor. The first packet establishes the baseline. Reset that baseline on reconnect. [Sensor fixtures](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Tests/WhoopProtocolTests/FitnessSensorDecodeTests.swift) · [FTMS fixtures](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Tests/WhoopProtocolTests/FTMSDecodeTests.swift)

## Polar PMD implementation notes

The package implements the following control and decoding logic. The live driver still needs hardware validation.

| Role | UUID | Operation |
| --- | --- | --- |
| Service | `FB005C80-02E7-F387-1CAD-8ACD2D8DF0C8` | Discover on a PMD-capable model |
| Control point | `FB005C81-02E7-F387-1CAD-8ACD2D8DF0C8` | Enable indications before writing requests |
| Data | `FB005C82-02E7-F387-1CAD-8ACD2D8DF0C8` | Subscribe to notifications before starting a measurement |

1. Select a measurement from the model catalog. H10 lists ECG and acceleration. OH1 and Verity Sense list optical peak-to-peak intervals (PPI). H9 uses standard HR.
2. The control builder encodes settings queries as `01 <type>`, online start as `02 <type> <settings…>`, and stop as `03 <type>`. For PPI, type `03`, a start with empty settings encodes as `02 03` and stop as `03 03`. Match the indication’s `F0` prefix, echoed operation and type. Confirm status and continuation handling against hardware.
3. For uncompressed type-0 PPI data, inspect measurement at byte 0, a little-endian nanosecond timestamp at 1–8, and frame format at 9. Each complete six-byte sample from offset 10 contains BPM, interval (u16le ms), error estimate (u16le ms), and flags. Confirm contact flag polarity on hardware before using it to filter samples.

[Model catalog](https://github.com/Mainkill1/noop-oura/blob/main/Packages/PolarProtocol/Sources/PolarProtocol/PolarModel.swift) · [Control builder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/PolarProtocol/Sources/PolarProtocol/PmdControl.swift) · [PPI fixtures](https://github.com/Mainkill1/noop-oura/blob/main/Packages/PolarProtocol/Tests/PolarProtocolTests/PmdDecoderTests.swift)
