# OpenCam SRT

**Open-source smartphone camera streaming with remote control and multi-network resilience.**

Turn ordinary smartphones into remotely controlled SRT cameras for live video production, with an independent SRTLA bonding option for unreliable networks — without subscription fees, proprietary cloud services or per-device licensing.

> **Project status: Concept / Planning**
>
> OpenCam SRT is currently in the planning stage. The features described below represent development goals, not an existing release.

## Overview

OpenCam SRT aims to provide a simple, reliable and independent alternative to commercial smartphone streaming and remote-control solutions.

The project focuses on two components:

1. **OpenCam Mobile** — A lightweight smartphone application that captures camera and microphone signals, encodes them using hardware acceleration and transmits them via SRT.
2. **OpenCam Control** — A self-hosted web application for configuring, monitoring and remotely controlling multiple smartphones.

The project is designed for live sports, small event productions, remote camera contributions and other multi-camera workflows.

It is intended to work with existing streaming infrastructure rather than replace it.

## Key Principles

- **Open source:** Transparent development and publicly available source code.
- **No subscriptions:** No recurring licensing fees or per-device charges.
- **Self-hosted:** No dependency on a proprietary cloud control service.
- **Simple operation:** Suitable for volunteers and non-technical camera operators.
- **Standard protocols:** SRT for media transport, SRTLA for optional multi-network bonding, and standard web technologies for control.
- **Hardware acceleration:** Use the smartphone's built-in video and audio encoders.
- **Independent architecture:** Compatible with existing video production tools.
- **Reliability first:** Prioritize stable streaming, automatic recovery and observable health over unnecessary features.
- **Modular architecture:** Basic SRT contribution, remote control and bonded transport can be developed and operated independently. Do not block a working SRT camera on SRTLA development.

## Architecture

The system consists of three independent elements.

### 1. OpenCam Mobile

A native smartphone application providing:

- Camera and microphone capture
- H.264 hardware video encoding; evaluate H.265/HEVC on supporting devices
- AAC audio encoding
- SRT Caller output
- Selectable SRTLA mode for simultaneous Wi-Fi and cellular contribution via a compatible receiver
- Configurable resolution, frame rate and bitrate
- Configurable SRT latency and stream ID
- Start and stop controls
- Connection status and streaming statistics (including per-link health in bonded mode), battery and thermal status
- Automatic reconnection after network interruptions and adaptive bitrate under congestion
- Consistent camera settings and a low-power/background operating mode, subject to Android limitations
- Configuration import using QR codes
- Secure connection to the remote-control server

**Initial platform:** Android

iOS support is planned as a possible later development phase.

### 2. OpenCam Control

A lightweight, self-hosted web application providing:

- Central overview of connected smartphones
- Device registration using QR codes
- Remote start and stop
- Remote bitrate configuration
- Camera connection status
- Basic device information, including battery level and thermal status
- Network and transport health, including active path status and bitrate where available
- Management of SRT destination settings
- Secure communication with registered devices

The remote-control connection will use HTTPS and WebSocket technology.

The mobile application initiates an outbound connection, allowing operation behind typical mobile network NAT configurations.

### 3. Media Server

OpenCam SRT does not require a proprietary media server.

Smartphones transmit plain SRT streams directly to compatible receivers, or optionally use SRTLA over multiple network interfaces with an independently operated SRTLA receiver. The SRTLA receiver forwards ordinary SRT to MediaMTX or another compatible media receiver. It must not be a proprietary relay dependency.

Recommended option: **MediaMTX**

Other possible receivers include OBS Studio, vMix, FFmpeg and hardware systems with compatible SRT input.

The media stream remains independent of the remote-control connection. Venue Wi-Fi (including an independent uplink such as Starlink) and smartphone LTE/5G should be usable simultaneously in bonded mode. Plain SRT remains available without the bonding component.

If the control server becomes unavailable, an already running stream should continue wherever the network connection permits.

## Example Workflow

1. The production operator prepares three SRT camera inputs.
2. Three individual device configurations are generated.
3. Camera operators install OpenCam Mobile on their smartphones.
4. Each operator scans a QR code to import the configuration.
5. The smartphones connect to the central control server.
6. The production operator verifies the devices and starts streaming remotely.
7. Video streams are transmitted via plain SRT directly to the selected media receiver, or optionally through the SRTLA receiver for bonded transport.
8. During the event, the operator can monitor the devices and adjust essential streaming parameters.

No proprietary cloud account is required.

## Planned Technology Stack

| Component | Technology |
|---|---|
| Android camera | Camera2 / CameraX |
| Video encoding | Android MediaCodec |
| Audio capture | Android AudioRecord |
| Audio encoding | Android MediaCodec |
| SRT transport | Haivision libsrt or a suitable verified open-source Android library |
| Bonded transport | SRTLA; evaluate existing sender and receiver implementations |
| Camera/encoder libraries to evaluate | StreamPack, RootEncoder and existing open-source implementations |
| Media container | MPEG-TS |
| Remote control | HTTPS / WebSocket |
| Media server | MediaMTX or compatible receiver |
| Web interface | Lightweight browser-based UI |

The project will prioritize existing open-source libraries and operating-system capabilities.

The proposed technology stack may change following prototype evaluation. Review existing implementations and dependency licenses before choosing a library, fork or independent implementation. See [Android streaming alternatives and SRTLA bonding](docs/ANDROID_STREAMING_ALTERNATIVES.md) for the comparison, candidate projects and field-test plan.

## Development Roadmap

The following phases describe goals, not fixed implementation choices or release promises. IRL Pro is the existing field baseline; use Larix as a professional feature benchmark, not a required paid service. The goal is a simple, maintainable and subscription-free camera contribution system. Work on bonded transport can proceed independently of the plain-SRT camera and control work.

### Phase 1 — Basic SRT Camera

- [ ] Evaluate existing Android capture/encoder and SRT libraries, including license and dependency compatibility
- [ ] Native Android application with camera and microphone capture
- [ ] Hardware H.264 / AAC encoding; assess H.265 / HEVC support on target devices
- [ ] SRT Caller transmission directly to self-hosted MediaMTX or compatible receiver
- [ ] Configurable resolution, frame rate, bitrate, SRT latency and stream ID
- [ ] Manual configuration, start/stop controls and visible streaming state
- [ ] Automatic reconnection after network interruptions and reliable foreground/background operation within Android constraints
- [ ] Document interoperability and test basic streaming on representative Android devices

### Phase 2 — Remote Control and Device Health

- [ ] Self-hosted control server and browser-based device overview
- [ ] Secure device registration and QR-code configuration
- [ ] Device-initiated control connection (HTTPS / WebSocket) suitable for typical mobile NAT
- [ ] Remote stream start/stop, configuration and observed state feedback
- [ ] Telemetry for transport state, bitrate, battery, thermal status and useful connection diagnostics
- [ ] Recovery and state reconciliation after control-channel interruption; running media must not depend on control availability
- [ ] Repeatable camera configuration for unattended fixed cameras

### Phase 3 — Network Resilience and SRTLA Bonding

- [ ] Evaluate IRL Pro and open-source candidates (particularly LifeStreamer, Brix and Bond Bunny) including their actual transport behavior
- [ ] Evaluate integrated versus modular SRTLA sender architecture and self-hosted SRTLA receiver alternatives
- [ ] Support simultaneous Wi-Fi and cellular network paths for one video stream, without a commercial relay or per-device subscription
- [ ] Detect degraded or missing paths and automatically recover when they return
- [ ] Adaptive bitrate appropriate for end-to-end available capacity; verify interaction with bonding
- [ ] Per-path network health, upload statistics and useful diagnostics
- [ ] Keep direct plain SRT as an independent selectable mode; do not make phases 1–2 depend on SRTLA availability
- [ ] Verify interoperability with the selected receiver and existing media infrastructure

### Phase 4 — Production Readiness

- [ ] Extended streaming tests on representative Android devices, including background/locked-display behavior, battery and thermal constraints
- [ ] Repeatable comparisons against IRL Pro using identical camera and network settings
- [ ] Network failure and recovery tests (Wi-Fi, cellular, both paths, constrained bandwidth)
- [ ] End-to-end remote operation with minimal field assistance, control-channel outage handling and clear fault reporting
- [ ] Repeatable lens/focus/exposure settings; assess H.265/HEVC, local timing metadata and inter-camera synchronization needs for multi-camera sports production
- [ ] Measure actual video interruptions, reconnect times, bitrate, thermals and timing error; define acceptance thresholds from production requirements
- [ ] Document deployment, configuration and operational recovery for multiple smartphones

### Phase 5 — Optional Enhancements

- [ ] Remote zoom and expanded camera/lens/exposure control
- [ ] Local recording
- [ ] Additional network paths (Ethernet, additional relay phones via an appropriate mechanism), where justified by production requirements
- [ ] Additional transport protocols (e.g. RIST), if justified
- [ ] More advanced synchronization metadata and downstream integration, based on measured needs
- [ ] iOS application
- [ ] Integration with external production systems

See the [technical research and evaluation plan](docs/ANDROID_STREAMING_ALTERNATIVES.md) for source references and proposed validation scenarios.

## Non-Goals

OpenCam SRT is not intended to become a complete live-production suite.

The initial project will not include:

- Video switching or mixing
- Video overlays or graphics engines
- A proprietary media transport protocol
- A commercial cloud platform
- Subscription management
- Built-in video distribution or CDN services
- Arbitrary multi-device relay meshes or advanced bonding modes beyond the initial Wi-Fi + cellular use case (unless justified later)
- A separate video-preview infrastructure

Existing tools such as MediaMTX, OBS Studio, vMix and FFmpeg already provide many production capabilities. SRTLA bonding for reliable camera contribution is an explicit development goal, not a non-goal; the simplest useful Wi-Fi + cellular mode takes priority.

## Security

The project will aim to provide:

- Encrypted control connections
- Authenticated device registration
- Revocable device credentials
- Limited access to registered devices
- Protection of streaming credentials

Device registration must not expose administrative access to the entire streaming infrastructure.

SRT encryption should be supported where required.

## Intended Use Cases

**Remote sports production**

Several smartphone cameras at different locations transmit video to a central production system.

**Community and club events**

Volunteers use their own smartphones as cameras with minimal technical configuration.

**Remote contribution**

External camera operators send live video to a production studio without requiring a professional camera encoder.

**Temporary event infrastructure**

Smartphones connect to event-specific MediaMTX instances or other SRT receivers, including servers created only for a particular production.

## Licensing

The project is intended to be released under an established open-source license.

The final license will be selected after reviewing third-party library dependencies and distribution requirements.

No proprietary Softvelum components are required or intended.

OpenCam SRT is an independent project and is not affiliated with Larix Broadcaster, Larix Tuner or Softvelum.

## Contributing

Contributions, technical feedback, testing and suggestions are welcome.

Particular areas of interest include:

- Android camera and encoder compatibility
- SRT streaming reliability
- Mobile network performance, SRTLA interoperability and link recovery
- Secure remote device control and device health monitoring
- Simple user experience for non-technical operators

Contribution guidelines will be added as development progresses.

## Project Philosophy

**A smartphone, a QR code and an SRT receiver should be enough to contribute a camera feed to a professional live production.**

OpenCam SRT aims to make that possible using open standards, existing hardware and independently operated infrastructure.
