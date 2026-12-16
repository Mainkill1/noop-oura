# WHOOP BLE

NOOP implements two WHOOP wire profiles. Identify the device family and firmware before using a packet layout, command, or capture. [Protocol scope](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL.md#scope-and-compatibility)

| Profile | NOOP support and evidence | Reference |
| --- | --- | --- |
| WHOOP 4.0 | The tested primary path for live HR, history offload, and local scoring. The protocol reference centers on firmware 41.17.6.0 and labels observations from other versions separately. History can include version-25 records depending on device configuration. | [WHOOP 4 profile](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_WHOOP4.md) |
| WHOOP 5.0 / MG | Live HR has been observed on physical hardware. The proprietary link uses its own connection flow and framing. History and overnight inputs have more limited coverage. The reference baseline is 50.42.1.0, with separate earlier observations. MG ECG depends on device capability. | [WHOOP 5/MG profile](https://github.com/Mainkill1/noop-oura/blob/main/docs/PROTOCOL_WHOOP5.md) · [User-visible limitations](https://github.com/Mainkill1/noop-oura/blob/main/README.md#strap-support) |

A live BPM reading can arrive via the standard Heart Rate Service even while the proprietary session is unavailable. If deeper functions are missing on 5/MG, check for the proprietary link acknowledgement in the app’s strap log. [Pairing and availability](https://github.com/Mainkill1/noop-oura/blob/main/README.md#strap-support)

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
