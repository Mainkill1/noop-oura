# NOOP documentation

NOOP reads wearable data over Bluetooth, stores it locally, and computes its own sleep, strain, and recovery metrics. The protocol pages show what each source can provide and where to find the wire references.

| Page | What it covers |
| --- | --- |
| [WHOOP BLE](https://github.com/Mainkill1/noop-oura/wiki/WHOOP-BLE) | WHOOP 4 and 5/MG connection sequences, UUIDs, battery test vectors, and read probes |
| [Oura BLE](https://github.com/Mainkill1/noop-oura/wiki/Oura-BLE) | GATT UUIDs, read requests, a decoded feature-status reply, history cursors, and dashboard research |
| [Bluetooth fitness devices](https://github.com/Mainkill1/noop-oura/wiki/Bluetooth-fitness-devices) | Subscription setup, standard HR decoding, fitness machines, Polar PMD, and Huami UUIDs |
| [Data interfaces](https://github.com/Mainkill1/noop-oura/wiki/Data-interfaces) | HTTP export, local MCP, watch snapshots, platform health data, and file formats |
| [Breathing protocols](https://github.com/Mainkill1/noop-oura/wiki/Breathing-protocols) | The bundled Breathe catalog and watch subset |

## Get started

- Check the device support table and installation options for macOS, iOS, and Android. [Project README](https://github.com/Mainkill1/noop-oura/blob/main/README.md)
- Find pairing, sync, and data troubleshooting. [FAQ](https://github.com/Mainkill1/noop-oura/blob/main/docs/FAQ.md)
- Read the architecture and build instructions before changing a client. [Architecture](https://github.com/Mainkill1/noop-oura/blob/main/docs/ARCHITECTURE.md) · [Build guide](https://github.com/Mainkill1/noop-oura/blob/main/docs/BUILD.md)
- See what data stays on-device and which optional features connect to other services. [Privacy and security](https://github.com/Mainkill1/noop-oura/blob/main/docs/PRIVACY_SECURITY.md)

## Contribute protocol findings

Record the device model, firmware, app build, and the conditions of the capture. Identify whether an operation is documented, decoded, observed on physical hardware, or enabled in the app. When reporting a command result, record the response and the observed effect. Use the capture guide for what to collect and share. [BLE reverse engineering](https://github.com/Mainkill1/noop-oura/blob/main/docs/BLE_REVERSE_ENGINEERING.md) · [Raw data capture](https://github.com/Mainkill1/noop-oura/blob/main/docs/RAW_DATA_CAPTURE.md) · [Contributing](https://github.com/Mainkill1/noop-oura/blob/main/docs/CONTRIBUTING.md)

For scoring changes, record the prediction and evaluation cohort before measuring agreement. [Validation protocol](https://github.com/Mainkill1/noop-oura/blob/main/docs/VALIDATION_PROTOCOL.md)
