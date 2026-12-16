# WHOOP BLE

NOOP implements two WHOOP wire profiles. Identify the device family and firmware before using a packet layout, command, or capture. [Protocol scope](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL.md#scope-and-compatibility)

| Profile | NOOP support and evidence | Reference |
| --- | --- | --- |
| WHOOP 4.0 | The tested primary path for live HR, history offload, and local scoring. The protocol reference centers on firmware 41.17.6.0 and labels observations from other versions separately. History can include version-25 records depending on device configuration. | [WHOOP 4 profile](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_WHOOP4.md) |
| WHOOP 5.0 / MG | Live HR has been observed on physical hardware. The proprietary link uses its own connection flow and framing. History and overnight inputs have more limited coverage. The reference baseline is 50.42.1.0, with separate earlier observations. MG ECG depends on device capability. | [WHOOP 5/MG profile](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_WHOOP5.md) · [User-visible limitations](https://github.com/Mainkill1/noop-oura/blob/main/README.md#strap-support) |

A live BPM reading can arrive via the standard Heart Rate Service even while the proprietary session is unavailable. If deeper functions are missing on 5/MG, check for the proprietary link acknowledgement in the app’s strap log. [Pairing and availability](https://github.com/Mainkill1/noop-oura/blob/main/README.md#strap-support)

## Connect by service UUID

Discover the selected strap’s services and characteristics at runtime. Use the **complete UUID** to select the family. Subscribe to the listed notification channels and wait for subscription callbacks before relying on replies.

| Role | WHOOP 4 | WHOOP 5/MG |
| --- | --- | --- |
| Service | `61080001-8d6d-82b8-614a-1c8cb0f8dcc6` | `fd4b0001-cce1-4033-93ce-002d5875f58a` |
| Command write | `61080002-8d6d-82b8-614a-1c8cb0f8dcc6` | `fd4b0002-cce1-4033-93ce-002d5875f58a` |
| Notify | `61080003-8d6d-82b8-614a-1c8cb0f8dcc6` (reply) | `fd4b0003-cce1-4033-93ce-002d5875f58a` |
| Notify | `61080004-8d6d-82b8-614a-1c8cb0f8dcc6` (event) | `fd4b0004-cce1-4033-93ce-002d5875f58a` |
| Notify | `61080005-8d6d-82b8-614a-1c8cb0f8dcc6` (fragmented data) | `fd4b0005-cce1-4033-93ce-002d5875f58a` |
| Additional notify | — | `fd4b0007-cce1-4033-93ce-002d5875f58a` |

- **WHOOP 4** uses a battery request written with response during connection. After a successful confirmed write, NOOP requests Harvard hello (35), advertising name (76), and version (7). Follow the family-specific lifecycle before starting history. [WHOOP 4 connection sequence](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_WHOOP4.md#bond-handshake--connect-lifecycle-whoop-40)
- **WHOOP 5/MG** starts with the fixed client hello `AA 01 08 00 00 01 E6 71 23 01 91 01 36 3E 5C 8D` written with response. Match the protocol reply to command 145, origin sequence 1. Wait for a final success before dependent operations. [WHOOP 5/MG connection sequence](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_WHOOP5.md#connection-and-frame-format)

## Implement a battery read

Both examples use command 26 (`1A`), request sequence 2, and an explicit zero argument. These are constructed encoder test vectors. Use a fresh sequence for each outstanding request.

```text
WHOOP 4     AA 08 00 A8 23 02 1A 00 79 F1 6A 20
WHOOP 5/MG  AA 01 08 00 00 01 E6 71 23 02 1A 00 79 F1 6A 20
```

Reassemble notifications before decoding. All offsets below are zero-based from `AA`. Multibyte fields are little-endian. Bound the declared size and verify both checksums before dispatch.

| Check | WHOOP 4 | WHOOP 5/MG Format 1 |
| --- | --- | --- |
| Complete size | `u16le(1) + 4` | `u16le(2) + 8` |
| Header check | CRC8 polynomial `07` on bytes 1–2, stored at 3 | Modbus CRC16 on bytes 0–5, stored at 6 |
| Inner data | Starts at 4 | Starts at 8, zero-padded to a multiple of four bytes |
| Trailer | CRC32 of inner data, final four bytes | CRC32 of padded inner data, final four bytes |
| Response type `24` (hex) | Offset 4 | Offset 8 |
| Command / origin sequence / result / first body byte | 6 / 7 / 8 / 9 | 10 / 11 / 12 / 13 |
| Battery success body | `u16le / 10`, e.g. `D6 01` → 47% | `u32le` whole percent, e.g. `2F 00 00 00` → 47% |

Match the connection, command `1A` and **origin** `02`. The response has an independent sequence at offset 5 or 9. Result 2 keeps the request pending until a final reply or deadline. Decode the body only for result 1 and sufficient logical bytes. Treat 0 as failure, 3 as unsupported, and preserve unknown results. Clear partial frames and pending requests on disconnect. [Transport contract](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_TRANSPORT.md) · [Framing tests](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Tests/WhoopProtocolTests/FramingTests.swift)

## Other read probes

Command numbers below are decimal. Use the same family envelope and response matching rules. The issue numbers in older probe names are tracking references.

| Purpose | Command and argument | Handling |
| --- | --- | --- |
| Stored range | 34 (`22`), `00` | Read the oldest and newest records using the family-specific range layout. Multiple replies may arrive. [Range handling](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/DataRange.swift) |
| Body location | 84 (`54`), `00` | The older WHOOP 4 probe reads revision, location, confidence and status. Preserve unresolved values on other layouts. [Body location decoder](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/BodyLocationProbe.swift) |
| Feature names | 117 (`75`) starts the name exchange, 118 (`76`) requests the next entry. Both take revision `01` | Respect the reported count, client bound, and terminal responses. The name list alone gives no feature values. [Name exchange](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_CONFIGURATION.md#named-configuration-interface) |
| Named configuration reads | 121 (`79`) for device configuration and 128 (`80`) for feature flags | Select the namespace before encoding the name. NOOP caps this diagnostic at 64 round trips. See the request layout and firmware limits before interpreting readback. [Configuration reference](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_CONFIGURATION.md) · [Read probe](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/DeviceConfigReadProbe.swift) |

## Wire references

| Topic | What to look up | Source |
| --- | --- | --- |
| Concepts | Frame integrity, request lifecycle, and durability of history | [Shared concepts](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_CONCEPTS.md) |
| Transport | Family-specific framing, response correlation, identity, battery, clocks, and history sequencing | [Transport](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_TRANSPORT.md) |
| Commands | IDs, request and response layouts, support status, and documented effects | [Command matrix](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_COMMANDS.md#canonical-command-matrix) |
| Configuration | Device keys, feature descriptors, and write constraints | [Configuration](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_CONFIGURATION.md) |
| Sensor data | Live and historical records, including optical, R-R, and movement layouts where supported | [Sensors](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_SENSORS.md) · [WHOOP 5 deep data](https://github.com/Mainkill1/noop-oura/blob/main/docs/WHOOP5_DEEP_DATA.md) |
| ECG | Capability-gated MG control and record formats | [ECG](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_ECG.md) |
| Haptics and alarms | Family-specific scheduling, status and hardware caveats | [Alarms](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_ALARMS.md) |
| Firmware and authorization | Documented image-transfer and authorization contracts | [Updates and authorization](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_UPDATES.md) |
| Client implementation | Swift and Kotlin source symbols, historical observations, and diagnostic probes | [Implementation map](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_IMPLEMENTATION.md#protocol-contract-to-implementation-map) |

For an offline capture, start with the family-specific transport page, then check the command or record layout against the firmware documented there. The protocol package contains the decoder and command registry. The repository also ships a `whoop-decode` command-line target and constructed examples. [Swift package](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Package.swift) · [Command registry](https://github.com/Mainkill1/noop-oura/blob/main/Packages/WhoopProtocol/Sources/WhoopProtocol/Resources/whoop_protocol.json) · [Constructed examples](https://github.com/Mainkill1/noop-oura/blob/main/docs/protocol-examples/validate_examples.py)

For the documented 5/MG configuration reads, encode revision `01` followed by a 32-byte key field (up to 31 key bytes with NUL padding). The 65-byte reply contains revision at 0, the echoed key at 1–32, and a terminated text value at 33–64. Check the result and echoed key before parsing the value. A successful zero can be a storage fallback. [Read layouts](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_CONFIGURATION.md#configuration-reads--commands-121-and-128)
