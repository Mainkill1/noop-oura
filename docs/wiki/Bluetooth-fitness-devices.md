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
