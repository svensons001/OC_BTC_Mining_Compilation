# OpenClaw BTC Mining Compilation

## Related projects

These components are maintained and versioned in separate repositories.

### Libre Relay

- [Libre Relay container](https://github.com/svensons001/libre-relay-container) â Docker build and Compose deployment for the Libre Relay node.
- [Libre Relay dashboard](https://github.com/svensons001/libre-relay-dashboard) â read-only dashboard and host-side metrics collector.

### Lightning

- [Alby Hub container](https://github.com/svensons001/albyhub-lnd-container) â standalone Alby Hub deployment wrapper that connects to an existing LND node; it is not the LND implementation.
- [Fir3trap LND dashboard](https://github.com/svensons001/fir3traps-dashboard) â separate dashboard for LND node status and wallet control.
- [ThunderHub container base](https://github.com/svensons001/thunderhub-container) â minimal Compose starter for upstream ThunderHub, without production credentials or node data.
- [Ride The Lightning (RTL) container](https://github.com/svensons001/rtl-container) â Compose base for the upstream RTL web interface, without node credentials or channel data.

### Mempool

- [Mempool container](https://github.com/svensons001/mempool-container) â neutral Docker Compose deployment template for the upstream Mempool visualizer, with a separate wrapper licensed under the PolyForm Noncommercial License 1.0.0 and no production credentials or node data.

### Stratum

- [Stratum V1/V2 BTC Tools](https://github.com/svensons001/StratumV1-2-BTC-Tools) â four-service Stratum V2 deployment snapshot with separate Pool and JDC-Solo mining paths.

### ElectrumX

- [ElectrumX server container](https://github.com/svensons001/electrumx-server-container) â standalone deployment wrapper with upstream provenance and PolyForm Noncommercial License 1.0.0 for its original wrapper.
- [ElectrumX dashboard fork](https://github.com/svensons001/electrumx-dashboard) â Sven's fork of [Mirobit/electrumx-dashboard](https://github.com/Mirobit/electrumx-dashboard).

### Android TV

- [Firetraps SHIELD TV App](https://github.com/svensons001/Firetraps-Shield-TV-App) â Android TV app for operating the ARM64 Alpine Linux VM; includes a permanent debug APK prerelease.
- [SHIELD BTC miner container](https://github.com/svensons001/Shield-BTC-Miner-Container) â ARM64 Docker packaging for the BTC miner used by the SHIELD Firetraps Alpine VM; access is restricted.

### Raspberry Pi

- [BTCMiner Raspberry Container](https://github.com/svensons001/BTCMiner-Raspberry-Container) â sanitized ARM64 Docker project reconstructed from a Raspberry Pi image; repository access is restricted.

### BTC Miner x86_64 Container

- [BTC Miner x86_64 Container](https://github.com/svensons001/BTCMiner-x86_64-Container) â single-service amd64 Docker deployment for the BTC Miner SV2 CPU miner; repository access is restricted.

### Android Mining App

- [BTC Tool Miner](https://github.com/svensons001/BTC_Tool_Miner) â experimental Android BTC miner app with ARMv7 and ARM64/x86_64 build targets; repository access is restricted.

## Bitcoin CPU Mining â Demo video

Short video clip showing the CPU-mining demo in operation (recorded on Dec 7, 2026).

[![Bitcoin-CPU-Mining-Demo â Videovorschau](./media/BTC_CPU_Mining_Reel_2026-12-07-preview.jpg)](https://svensons001.github.io/OC_BTC_Mining_Compilation/)

*Click the preview image to play the video.*

[View or download the MP4 from the repository](./media/BTC_CPU_Mining_Reel_2026-12-07.mp4)


### Proxmox BTC Miner LXC Helper

- [Proxmox BTC Miner Helper](https://github.com/svensons001/proxmox-btcminer-helper) â Creates a clean Ubuntu LXC for the native miner and loopback-only dashboard; repository access is restricted.


---

*Under construction*