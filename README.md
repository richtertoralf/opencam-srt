# OpenCam SRT

**Open-source smartphone camera streaming with remote control.**

Turn ordinary smartphones into remotely controlled SRT cameras for live video production — without subscription fees, proprietary cloud services or per-device licensing.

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
- **Standard protocols:** SRT for media transport and standard web technologies for control.
- **Hardware acceleration:** Use the smartphone's built-in video and audio encoders.
- **Independent architecture:** Compatible with existing video production tools.
- **Reliability first:** Prioritize stable streaming over unnecessary features.

## Architecture

The system consists of three independent elements.

### 1. OpenCam Mobile

A native smartphone application providing:

- Camera and microphone capture
- H.264 hardware video encoding
- AAC audio encoding
- SRT Caller output
- Configurable resolution, frame rate and bitrate
- Configurable SRT latency and stream ID
- Start and stop controls
- Connection status and basic statistics
- Automatic reconnection after network interruptions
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
- Basic device information, including battery level
- Management of SRT destination settings
- Secure communication with registered devices

The remote-control connection will use HTTPS and WebSocket technology.

The mobile application initiates an outbound connection, allowing operation behind typical mobile network NAT configurations.

### 3. Media Server

OpenCam SRT does not require a proprietary media server.

Smartphones transmit SRT streams directly to compatible receivers.

Recommended option: **MediaMTX**

Other possible receivers include OBS Studio, vMix, FFmpeg and hardware systems with compatible SRT input.

The media stream remains independent of the remote-control connection.

If the control server becomes unavailable, an already running stream should continue wherever the network connection permits.

## Example Workflow

1. The production operator prepares three SRT camera inputs.
2. Three individual device configurations are generated.
3. Camera operators install OpenCam Mobile on their smartphones.
4. Each operator scans a QR code to import the configuration.
5. The smartphones connect to the central control server.
6. The production operator verifies the devices and starts streaming remotely.
7. SRT video streams are transmitted directly to the selected media receiver.
8. During the event, the operator can monitor the devices and adjust essential streaming parameters.

No proprietary cloud account is required.

## Planned Technology Stack

| Component | Technology |
|---|---|
| Android camera | Camera2 / CameraX |
| Video encoding | Android MediaCodec |
| Audio capture | Android AudioRecord |
| Audio encoding | Android MediaCodec |
| SRT transport | Haivision libsrt |
| Media container | MPEG-TS |
| Remote control | HTTPS / WebSocket |
| Media server | MediaMTX or compatible receiver |
| Web interface | Lightweight browser-based UI |

The project will prioritize existing open-source libraries and operating-system capabilities.

The proposed technology stack may change following prototype evaluation.

## Development Roadmap

### Phase 1 — Basic SRT Camera

- [ ] Native Android application
- [ ] Camera and microphone capture
- [ ] H.264 / AAC encoding
- [ ] SRT Caller transmission
- [ ] Manual configuration
- [ ] Start and stop controls
- [ ] Streaming status display

### Phase 2 — Remote Control

- [ ] Self-hosted control server
- [ ] Browser-based device overview
- [ ] Secure device registration
- [ ] QR-code configuration
- [ ] Remote stream start and stop
- [ ] Remote bitrate adjustment
- [ ] Basic connection and device statistics

### Phase 3 — Reliability

- [ ] Automatic SRT reconnection
- [ ] Recovery from control-channel interruptions
- [ ] Extended streaming tests
- [ ] Testing across different Android devices
- [ ] Improved error reporting
- [ ] Production-oriented stability improvements

### Phase 4 — Optional Enhancements

- [ ] Remote zoom and camera selection
- [ ] Remote exposure settings
- [ ] Local recording
- [ ] H.265 / HEVC support
- [ ] iOS application
- [ ] Integration with external production systems

## Non-Goals

OpenCam SRT is not intended to become a complete live-production suite.

The initial project will not include:

- Video switching or mixing
- Video overlays or graphics engines
- A proprietary media transport protocol
- A commercial cloud platform
- Subscription management
- Built-in video distribution or CDN services
- Advanced multi-network bonding
- A separate video-preview infrastructure

Existing tools such as MediaMTX, OBS Studio, vMix and FFmpeg already provide many of these capabilities.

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
- Mobile network performance
- Secure remote device control
- Simple user experience for non-technical operators

Contribution guidelines will be added as development progresses.

## Project Philosophy

**A smartphone, a QR code and an SRT receiver should be enough to contribute a camera feed to a professional live production.**

OpenCam SRT aims to make that possible using open standards, existing hardware and independently operated infrastructure.
