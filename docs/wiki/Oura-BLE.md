# Oura BLE

NOOP’s direct ring integration is experimental. The main-branch README documents Gen 3 measurements and a narrower Ring 5 report covering pairing, live HR and intervals, temperature, and battery. Ring 4 appears in the specification’s generation matrix and still lacks NOOP hardware validation in the main-branch support notes. Check the platform and generation notes before interpreting a capture. [Oura support](https://github.com/Mainkill1/noop-oura/blob/main/README.md#oura-ring-support) · [BLE specification](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md)

## Connect and route notifications

Discover the service on the selected ring each time the link opens. These are GATT UUIDs. The OS assigns handles for the current connection. A command ID selects an operation inside the characteristic payload.

| Role | UUID | Client action |
| --- | --- | --- |
| Ring service | `98ED0001-A541-11E4-B6A0-0002A5D5C51B` | Discover the two characteristics below within this service. |
| Command | `98ED0002-A541-11E4-B6A0-0002A5D5C51B` | Serialize writes without response. |
| Replies and events | `98ED0003-A541-11E4-B6A0-0002A5D5C51B` | Register the callback and enable notifications. Wait for subscription completion. |

1. Use the platform’s negotiated write limit. NOOP requests MTU 203 for Gen 3 and 247 for Gen 4/5 where supported. Allow three bytes of ATT overhead. Gen 5 also exposes `98ED0004` through `98ED0006` on this base UUID. Their roles remain unresolved. [GATT registry](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/OuraGatt.swift)
2. Let the existing driver complete application authentication on each connection. Wait for its ready state before scheduling session-dependent requests. Clear pending operations and partial frame buffers on disconnect. [Swift driver](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/OuraDriver.swift) · [Kotlin driver](https://github.com/Mainkill1/noop-oura/blob/main/android/app/src/main/java/com/noop/oura/OuraDriver.kt)
3. Consume `opcode | length | body` from the receive buffer. Length counts body bytes, including the sub-operation for `2F`. Wait for `2 + length` bytes, dispatch one complete frame, then continue with any remaining bytes. Route event records by tag and decode their four-byte little-endian ring time. Keep unsolicited samples flowing while awaiting a command reply. [Framing and reassembly](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/Framing.swift)

## Read a known field

All bytes below are hexadecimal. Send the complete request on `98ED0002` and match the reply on `98ED0003`. A write completion only tells the client about local submission. Use a bounded wait for the matching reply and report a timeout as missing data.

| Read | Request | Expected reply and interpretation |
| --- | --- | --- |
| Firmware | `08 03 00 00 00` | `09` carries version data. Record the version alongside captured behavior. |
| Battery | `0C 00` | `0D` carries percent at body byte 0 and charging progress at byte 1. The decoder requires at least three bytes and rejects percent above 100. |
| Daytime HR status | `2F 02 20 02` | Match `2F`, sub-op `21`, feature `02`. |
| Oxygen status | `2F 02 20 04` | Same response shape, feature `04`. |
| Step feature status | `2F 02 20 0B` | Same response shape, feature `0B`. |

**Worked reply.** For `2F 06 21 02 01 11 02 00`, the six-byte body starts with `21`. Pass the remaining five bytes to `decodeFeatureStatus` in order — feature `02`, mode `01`, status `11`, state `02`, subscription `00`. Match the feature ID before resolving the request. A shorter sub-body fails decoding. Live HR samples arrive separately under `2F/28`. [Command builders](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/Commands.swift) · [Decoders](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/Decoders.swift) · [Status fixtures](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Tests/OuraProtocolTests/OuraFeatureStatusTests.swift)

## Resume a history download

The `GetEvents` request is `10 09 <cursor:u32le> <maxEvents:u8> FF FF FF FF`. For example, cursor 1000 ticks and a limit of 255 encode as `10 09 E8 03 00 00 FF FF FF FF FF`. Cursor zero starts at the beginning of available history.

- Collect the event records and `11` summary. The summary can precede trailing records. The dashboard Android implementation waits for 1.5 seconds of record silence before continuing from the highest seen ring timestamp plus one.
- Map ring time to UTC with a valid time anchor. Commit the resume point from the newest stored sample’s ring time. Keep the remaining-byte count for progress only.
- Finish when the remaining count reaches zero and the batch has settled. The Swift drain bounds a stalled transfer at three non-decreasing summaries or 300 seconds. Retain stored progress for a later retry.

[Drain logic](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/OuraHistoryDrain.swift) · [Resume tests](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Tests/OuraProtocolTests/OuraHistoryDrainTests.swift) · [Android dashboard history sequence](https://github.com/Mainkill1/noop-oura/blob/00004b4e1a3f49ee9aecb2d8b4832cba828d8045/docs/oura-wiki/Historical-data-extraction.md)

## Ring 5 SpO₂ walkthrough

### Enable automatic sensing

Use the [Oura GATT connection](#connect-and-route-notifications). Wait for notification subscription and application authentication to complete. Send the hex requests as bytes on characteristic `98ED0002` and read the replies on `98ED0003`. Keep one feature request outstanding. Match the reply by sub-opcode and feature ID, with a bounded timeout.

| Step | Request bytes | Reply bytes |
| --- | --- | --- |
| Read oxygen state | `2F 02 20 04` | `2F 06 21 04 <mode> <status> <state> <subscription>` |
| Set automatic mode | `2F 03 22 04 01` | `2F 03 23 04 <result>` |
| Verify the mode | `2F 02 20 04` | Match feature `04` and check that `mode = 01`. |

Skip the mode write if readback already reports `01`. A write reply with `result = 00` acknowledges the request. Readback confirms the mode, and an overnight `6F` record confirms collection. A feature can report automatic mode while idle, so check `mode` independently of `status` and `subscription`. NOOP verified the mode write on an already-entitled Gen 3. The effect on a gated-off Ring 5 remains unverified. Calibrated continuous live SpO₂ also remains unverified. [Commands](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/Commands.swift) · [Mode-write evidence](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#75-local-setfeaturemode-enable--bypasses-the-account-gate-for-some-features-noop-sends-it-from-test-centre-the-bypass-itself-is-unvalidated-on-noops-own-hardware-open_oura-feat) · [Raw instruments](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_RAW_INSTRUMENTS.md)

### Fetch and decode overnight samples

After an overnight recording, reconnect and anchor ring time to UTC through the driver. The `SyncTime` request is `12 09 <unix_seconds:u64le> <tz:i8>`, where `tz` is the UTC offset in half-hours. The `13 05 <ring_time:u32le> <status>` reply supplies ring-time evidence. The driver also handles `42` time anchors. Then run the [history drain](#resume-a-history-download). A `11` summary may arrive before all the batch records. Let the batch settle before requesting the next page. [Clock mapping](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#54-synctime-0x12-and-its-response-0x13) · [History extraction](https://github.com/Mainkill1/noop-oura/blob/main/docs/oura-wiki/Historical-data-extraction.md)

For an event with tag `6F`, the length covers the four-byte little-endian ring timestamp and the payload. The payload starts at byte 6 of the complete record. Skip the first payload byte, then read an unsigned sample per byte until `FF` or the record boundary. Keep the sample bytes as reported. For a batch of `n` samples with anchored record time `T` in UTC seconds, assign zero-based sample `i` the timestamp `T - (n - 1 - i)`. Keep `77` records in a separate perfusion channel. [SpO₂ decoder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/OuraProtocol/Sources/OuraProtocol/Decoders.swift) · [Timestamp mapping](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopStore/Sources/WhoopStore/OuraStreamMapping.swift)

```text
6F 09 E8 03 00 00 00 61 62 63 FF
│  │  └ ring tick 1000 ┘ │  │  │  └ terminator
│  │                 │  └──┴──┴── samples 97, 98, 99 at T−2, T−1, T
│  │                 └ header byte
│  └ 9-byte body
└ SpO₂ event tag
```

This constructed record illustrates NOOP’s decoder. The one-second sample spacing comes from Gen 3 captures. Validate the cadence against a Ring 5 capture before treating it as a firmware contract. [Record layout and capture notes](https://github.com/Mainkill1/noop-oura/blob/main/docs/OURA_PROTOCOL.md#6-event--record-byte-layouts)

### Export a CSV

A custom client can write each decoded `6F` sample as `unix_seconds,ring_reported_spo2`. For samples already saved by NOOP, extract the SQLite file from a `.noopbak` snapshot and query `spo2Sample`. Replace `noop.sqlite` with the extracted filename and `YOUR_OURA_DEVICE_ID` with the stored device ID for the Ring 5. NOOP puts the single ring value in the legacy `red` column. The query preserves values as stored, including values above 100, and can include other persisted oxygen event types from the same ring. Use the wire decoder when the CSV needs `6F` provenance. [Backup format](https://github.com/Mainkill1/noop-oura/blob/main/Strand/Data/DataBackup.swift) · [Android storage mapping](https://github.com/Mainkill1/noop-oura/blob/main/android/app/src/main/java/com/noop/data/OuraStreamMapping.kt)

```bash
sqlite3 -readonly -header -csv noop.sqlite "
  SELECT ts AS unix_seconds, red AS ring_reported_spo2
  FROM spo2Sample
  WHERE deviceId = 'YOUR_OURA_DEVICE_ID'
  ORDER BY ts;
" > oura-spo2.csv
```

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
