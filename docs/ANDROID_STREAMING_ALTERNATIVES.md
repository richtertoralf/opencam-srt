# Android streaming alternatives and SRTLA bonding

**Research date:** 2026-12-22  
**Scope:** Android smartphone cameras for remote live sports production.  
**Status:** Documentation-based market and technology review; not a comparative hardware or endurance test.

## 1. Decision context

The project owner previously used Larix Broadcaster and switched to IRL Pro after Larix introduced recurring fees. IRL Pro is the existing field reference. OpenCam SRT should provide an independently operated alternative, not reproduce the entire functionality of any IRL streaming application.

The relevant production scenario is unattended or minimally attended smartphone cameras feeding a central production system, e.g. MediaMTX and an automated live production engine. The venue may provide Wi-Fi with an independent uplink (such as Starlink), while each smartphone has its own mobile data connection.

Primary objectives:

- No recurring application or per-device licensing fee; self-hosted media and control services.
- Reliable video contribution over ordinary SRT and, where useful, multiple simultaneous network paths.
- Secure centralized configuration, status, remote start/stop and recovery from interruptions.
- Predictable camera behavior, stable video timing and hardware encoding.
- Simple installation and operation; no unnecessary chat, graphics or social-platform dependencies.

## 2. Candidates at a glance

A check mark indicates documented support, not independently verified reliability. “Not documented” means the reviewed sources do not establish support. Roadmap items are not treated as delivered functionality.

| Application | Native SRTLA | SRT output | Source availability | Remote camera control / API | Cost and maturity |
| --- | --- | --- | --- | --- | --- |
| [IRL Pro](https://irlpro.app/) | Yes | Yes | Public source not established | Comprehensive device control not documented | Free app; existing production reference; Google Play listed last update September 2024 |
| [Larix Broadcaster](https://softvelum.com/larix/android/) | Not documented on Android | Yes | Proprietary product | Tuner web interface and REST API | Premium or Tuner needed for unrestricted long streams; excluded as primary solution due to ongoing fees |
| [LifeStreamer](https://github.com/dimadesu/LifeStreamer) | Yes | Yes | GPL-3.0 | Central phone control API not established | Open source; existing Android implementation |
| [Brix](https://github.com/0rb1ta/Brix) | Yes | Yes | GPL-3.0 | Central phone control API not established | Open-source beta; author reports field tests on one Galaxy S21 |
| [LOLS IRL](https://irl.lols.gg/moblin-for-android) | Yes | Yes | Public source not established | Central phone control API not established | Free, no paid tier or watermark according to provider; relatively new app |
| [pocketSRT](https://github.com/romestylez/pocketSRT) | Yes | Yes | Public repository does not establish full app source availability | Local REST API documented; scope to verify | Newer candidate; pricing/licensing to verify |
| [Vivid](https://github.com/thoser666/Vivid) | Planned | Yes | MIT | Local HTTP status/start/stop; app must be open for documented control server | Free/open source; beta |
| [Opticast](https://github.com/teop23/opticast) | Not documented | Yes | GPL-3.0 | Remote API not documented | Open-source minimal camera broadcaster |
| [Moblin](https://github.com/eerimoq/moblin) (iOS reference) | Yes | Yes | MIT | Extensive remote control | Free/open source; not an Android application |

Supporting sources: [IRL Pro Google Play](https://play.google.com/store/apps/details?id=app.irlpro.android), [LifeStreamer Google Play](https://play.google.com/store/apps/details?id=com.dimadesu.lifestreamer), [Brix F-Droid](https://f-droid.org/packages/app.brix/), [LOLS IRL Google Play](https://play.google.com/store/apps/details?id=gg.lols.irl), [pocketSRT Google Play](https://play.google.com/store/apps/details?id=dev.romestylez.pocketsrt), [Vivid user guide](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.md).

### Bonding-specific comparison

| Application | Wi-Fi + cellular | Additional phones as uplinks | Per-path diagnostics / control | Important limitations |
| --- | --- | --- | --- | --- |
| IRL Pro | Documented | Not established | Detailed capabilities to verify | Centralized unattended management not established |
| LifeStreamer | Documented | Moblink | Adaptive bitrate; exact statistics to review | Device compatibility, background performance and API to verify |
| Brix | Documented in field | Moblink implemented | Per-link priority/weight, CSV transport/thermal data | Moblink with a real second phone not yet tested by author; early beta |
| LOLS IRL | Documented | Not established | Failover and recovery documented | Provider emphasizes resilience, not guaranteed summed bandwidth |
| pocketSRT | Documented; also Ethernet | pocketBond | Local API and live link/bitrate status | RIST multipath also documented; pricing, reliability and API scope to verify |
| Moblin (iOS) | Documented | Moblink | Per-connection upload statistics and priorities | iOS only; reference architecture, not Android deployment |

Additional sources: [LOLS IRL FAQ](https://irl.lols.gg/faq), [pocketSRT documentation](https://github.com/romestylez/pocketSRT), [Moblin documentation](https://github.com/eerimoq/moblin).

All five Android applications with native SRTLA above can target self-hosted SRTLA-compatible infrastructure according to their documentation. A commercial relay or cloud service is not inherently required. Do not equate protocol support with verified operating reliability or zero infrastructure costs.

## 3. What OpenCam can learn from the candidates

### IRL Pro — field baseline

- Compare existing setup workflow, live picture, reconnect behavior and actual network contribution against IRL Pro on identical devices.
- Its native SRTLA and adaptive bitrate are relevant benchmarks.
- Publicly documented comprehensive remote management is missing. Do not infer a supported control API from one that operates OBS rather than the phone.

### Larix Broadcaster / Larix Tuner — functional benchmark, not a deployment choice

- Tuner documents centralized device status, remote stream and encoder configuration, camera operation, previews and an automation REST API.
- SEI time metadata derived from NTP is a promising reference for aligning cameras on the production server.
- Premium is listed as USD 9.99/month; Tuner starts at USD 10/month/device and includes Premium. These are published US list prices, not binding local quotes. Unrestricted unattended production therefore conflicts with the no-subscription goal.
- Media transport and remote-control infrastructure can remain independent. Study the capabilities, not proprietary implementation; do not make OpenCam depend on Tuner.

Sources: [Premium](https://softvelum.com/larix/premium/), [Tuner pricing](https://softvelum.com/larix-tuner/price/), [remote control](https://softvelum.com/larix-tuner/remote-control/), [REST API](https://softvelum.com/2025/03/larix-tuner-api/), [NTP/SEI synchronization](https://softvelum.com/timesync/).

### LifeStreamer — priority open-source SRTLA candidate

- Uses [StreamPack](https://github.com/ThibaultBee/StreamPack), with hardware-accelerated Android capture/encoding and a modular transport architecture.
- Documents native SRTLA, Moblink, adaptive bitrate, Android-device and USB camera sources, foreground service, and continued reconnect attempts.
- Examine how transport and adaptive bitrate communicate, how network interfaces are acquired, how the encoder behaves under resource limits, and which dependencies are necessary for the core camera workflow.
- Distinguish the stable app from experimental LifeStreamerV2 features; do not assume V2 functions are production-ready.

### Vivid — permissively licensed reference for control

- Independent Android implementation inspired by Moblin; Kotlin/Compose and RootEncoder.
- A documented local HTTP control server provides status and authenticated start/stop; this is not equivalent to a NAT-traversing always-available control channel.
- SRTLA and adaptive SRT bitrate are planned, not confirmed as released.
- MIT licensing may be useful for reuse if appropriate; verify dependency licenses and actual implementation before adopting any code.

### Brix — transport implementation and observability

- SRT/SRTLA client implemented in Kotlin, documented per-link prioritization, reconnect and adaptive bitrate.
- CSV session logs include power, temperature and transport data: a useful reference for unattended operation and field diagnostics.
- Early beta; field-tested by the author on one device. The native SRT implementation needs interoperability and reliability review, not just a feature comparison.

### Opticast — minimal camera pipeline

- Focuses on hardware encoding, SRT/RTMP, configurable presets, adaptive bitrate, reconnect, foreground service, optional preview and focus lock.
- Demonstrates the scope of a lightweight camera encoder without IRL-specific extras.
- No native SRTLA documented. A separate transport component could supply bonding.

### LOLS IRL and pocketSRT — additional implementable workflows

- LOLS IRL is a direct free alternative to IRL Pro, documents link recovery and supports a self-hosted compatible receiver. Its vendor also documents migration from existing IRL Pro settings links.
- pocketSRT supports Android camera input in the current Play listing, as well as action-camera RTMP input, SRTLA, RIST multipath, additional phones and a local API. Verify current app version and source/licensing limitations.

## 4. Separate bonding from the camera encoder

[Bond Bunny](https://github.com/dimadesu/bond-bunny) is a standalone Android SRT-to-SRTLA transport proxy. It accepts a local SRT stream and forwards packets using multiple network paths; it also documents Moblink relay support.

Possible evaluation configurations:

- IRL Pro or LifeStreamer with their native SRTLA.
- Vivid or Opticast feeding Bond Bunny locally.
- An OpenCam camera pipeline with an integrated or separate SRTLA component.

The last two are evaluation hypotheses, not certified integrations. Validate local transport behavior, end-to-end adaptive bitrate feedback, reconnect, foreground services, additional battery/thermal load and Android network routing. Do not assume the separate component is the eventual architecture.

### Role of the two ends of the media connection

```mermaid
flowchart LR
    CAM["Android camera / hardware encoder"] --> SRT["SRT media transport"]
    SRT -->|Plain SRT| MTX["MediaMTX / compatible receiver"]
    SRT --> BOND["SRTLA sender"]
    BOND --> WLAN["Venue Wi-Fi / independent uplink"]
    BOND --> CELL["LTE / 5G"]
    WLAN --> REC["Self-hosted SRTLA receiver"]
    CELL --> REC
    REC -->|SRT| MTX
    MTX --> PROD["Production system"]
    CAM <-->|Outbound authenticated HTTPS / WSS| CTRL["OpenCam Control"]
```

MediaMTX natively documents SRT publishing, not a native SRTLA endpoint. A separate receiver is needed for bonded contributions. Candidate receiver projects:

- [go-srtla](https://github.com/e04/go-srtla): Go transport proxy forwarding to an SRT receiver; AGPL-3.0.
- [OpenIRL/srtla-receiver](https://github.com/OpenIRL/srtla-receiver): receiver stack with multiple streams, authentication and statistics integration.
- [BELABOX/srtla](https://github.com/BELABOX/srtla): protocol and reference implementation. The upstream README explicitly states that its public receiver component is unsupported and not suitable for production deployment. Use it as a reference, not an automatic production choice.

See [MediaMTX SRT publishing](https://mediamtx.org/docs/publish/srt-clients) and [supported protocols](https://mediamtx.org/docs/features/publish-and-read).

Plain SRT must continue to be an independent, supported mode. Losing the control service must not stop a functioning media stream. SRTLA must not require a proprietary relay. Separate transport paths improve resilience only if they provide genuinely independent usable connectivity; no guaranteed bandwidth aggregation or uninterrupted delivery is implied.

## 5. Engineering priorities for OpenCam

| Priority | Goal | Validation |
| --- | --- | --- |
| Essential | Stable plain SRT camera on Android; no vendor subscription | Direct ingest into MediaMTX; hardware capture and encode; multi-hour session; recover after network loss |
| Essential | Self-hosted remote configuration and control | Outbound authenticated connection behind NAT; remote start/stop and state feedback; media continues if control is interrupted |
| Essential | Native or modular SRTLA bonding (Wi-Fi + cellular) | Verify both interfaces contribute, independently interrupt and restore each, measure recovery and lost frames; use own receiver |
| Essential | Resilience and observability | Adaptive bitrate, automatic reconnect, clear telemetry for state, bitrate, battery, thermal status and link health |
| Important | Camera and timing consistency | Repeatable lens/focus/exposure settings; evaluate timestamp metadata and measure inter-camera timing error in matched multi-camera recordings |
| Optional | Additional relay phones, Ethernet, RIST, advanced multi-camera processing | Adopt only if use cases justify complexity; do not make initial plain SRT development depend on them |

Keep the mobile app a camera contribution endpoint. Production switching, composition, graphics and cross-camera tracking stay in the production system. Camera time metadata is a basis for synchronization, not proof of frame-accurate capture alignment. Clock offsets, encoder delays and timestamps must be measured.

## 6. Review and test plan

Before choosing libraries or a fork, review source architecture and licenses (including transitive dependencies) for LifeStreamer/StreamPack, Brix, Bond Bunny, Vivid/RootEncoder and Opticast. A GPL or AGPL component may affect distribution obligations; do not assume the repository's future license or adopt incompatible modules without a license review.

Use IRL Pro as the existing baseline and measure comparable conditions, ideally on identical Android devices:

1. Same resolution, frame rate, codec, bitrate and receiver settings; compare picture quality and actual bitrate.
2. Run continuously for representative multi-hour sports events; record dropped/duplicated frames, interruption duration, reconnect time, CPU/thermal behavior, battery consumption and external-power behavior.
3. Exercise stable Wi-Fi, stable cellular, concurrent Wi-Fi + cellular, Wi-Fi failure, cellular failure, both links failing, return of one or both links, constrained bandwidth and varying loss/latency.
4. Verify SRTLA traffic on both paths at sender and receiver; distinguish actual bonding from simple failover. Observe adaptive bitrate behavior when only one link can carry video.
5. Verify remote provisioning, state reconciliation, restart behavior, authenticated control and recovery after control-channel outage.
6. Measure time alignment across several cameras against a visible common reference; verify timestamp preservation through ingest and downstream processing.
7. Record phone model, OS version, app version/commit, receiver version, network scenario, exact settings and measurable outcomes. Define acceptance thresholds from production requirements before tests.

## 7. Conclusion

IRL Pro is the existing reference; Larix is a useful professional benchmark but not the chosen subscription-free solution. LifeStreamer is the first open-source candidate to examine for SRTLA and reliable media transport. Vivid and Opticast are relevant for the control interface and minimal camera pipeline; Brix and Bond Bunny for bonding and instrumentation. LOLS IRL and pocketSRT provide additional current comparison candidates.

These are priorities for investigation, not a conclusion that one candidate must be forked or that OpenCam should replicate an IRL app. The simplest maintainable design that meets production requirements should win.

No comparative endurance, thermals, picture-quality or synchronized-camera measurements were performed for this review. A feature list is not a tested production guarantee.
