# Oura BLE

NOOP’s direct ring integration is experimental. The main-branch README documents Gen 3 measurements and a narrower Ring 5 report covering pairing, live HR and intervals, temperature, and battery. Ring 4 appears in the specification’s generation matrix and still lacks NOOP hardware validation in the main-branch support notes. Check the platform and generation notes before interpreting a capture. [Oura support](https://github.com/Mainkill1/noop-oura/blob/main/README.md#oura-ring-support) · [BLE specification](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md)

## Protocol and data flow

| Layer | Implemented behavior | Reference |
| --- | --- | --- |
| Discovery and session | Oura’s GATT service carries commands and notifications. The application authentication handshake follows link setup. Generation-specific MTU requests and discovered characteristics affect transport. | [GATT and framing](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#1-gatt-layout) · [Authentication](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#3-authentication-handshake) |
| Identity and device state | Firmware, product information, battery, time mapping, wear, and supported feature status have separate operations or records. | [Opcode tables](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#4-opcode-table) · [Swift protocol package](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Package.swift) |
| Banked history | `GetEvents` retrieves records alongside a summary with remaining bytes. Ring timestamps need a UTC anchor. The saved resume point comes from stored sample time. | [Fetch and clock reference](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#5-event-fetch-cursor-protocol--live-hr) · [History drain implementation](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/OuraHistoryDrain.swift) |
| Foreground heart rate | A feature mode and notification subscription govern live delivery. Contact and signal quality affect which samples arrive. | [Live HR reference](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#56-live-hr-realtime-enable-gen-3-verified-same-path-gen-45) |
| Decoded records | Historical record families include intervals, the ring’s sleep phases, motion, temperature, and several oxygen-related formats. The record tables show which fields have been observed or decoded. | [Record layouts](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#6-event--record-byte-layouts) |
| Capability probes | Status, feature modes, and sensing availability vary by generation and configuration. Use observed samples to confirm that a mode change produced data. | [Capability matrix](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#7-per-generation-capability--difference-matrix) |

NOOP can use ring sleep stages and heart-rate data for its own sleep and strain scores. The current banked interval data does not support the beat-timing calculations needed for ring-only recovery or respiratory rate. The user-facing support table also explains the limits on live HR, step estimates, and oxygen display. [Oura support and metrics](https://github.com/Mainkill1/noop-oura/blob/main/README.md#oura-ring-support)

## Dashboard branch research

The `feat/oura-dashboard` snapshot below includes Gen 5 measurements and changes to foreground ownership, history delivery, raw instrumentation, and timing inspection. The pages identify the app build and test conditions. The official-app candidate page also records hypotheses from static inspection, including history bundling and an extended history route.

| Page | What you’ll find |
| --- | --- |
| [Oura research index](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Home.md) | Evidence labels and the original page map |
| [Connections and commands](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Connections-and-commands.md) | Link and session setup, command families, reply types, and acquisition contexts |
| [Historical data extraction](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Historical-data-extraction.md) | Paging, ring-time mapping, persistence, and missing history |
| [BLE transfer speed](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/BLE-transfer-speed.md) | MTU, PHY, packing, and measured transfer behavior |
| [Timings and limits](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Timings-and-limits.md) | Client budgets and measured cadences |
| [Live HR timing and delivery bursts](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Live-HR-timing-and-bursts.md) | Callback timing, host receipt, and an unvalidated age field |
| [Official-app protocol candidates](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Official-app-protocol-candidates.md) | Unvalidated bundling, extended history, and connection-policy findings |
| [Evidence and open questions](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Evidence-and-open-questions.md) | Source provenance and unresolved behavior |

The branch’s foreground accelerometer path uses a finite sensing lease. It preserves raw XYZ counts and host receipt time, with separate storage for summaries and banked movement. The wire contract documents start, renewal, stop, and HR mode restoration. [Live-session contract](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/OURA_LIVE_PROTOCOL.md) · [Raw instruments](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/OURA_RAW_INSTRUMENTS.md) · [Dashboard](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/OURA_DASHBOARD.md)
