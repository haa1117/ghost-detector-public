<div align="center">

<img src="assets/branding/app-icon.webp" alt="Ghost Detector icon" width="110" />

# Ghost Detector

**A horror entertainment app with simulated ghost hunts, a spirit box, night vision and scary stories.**

**Mobile · Coming soon**<br/>
Flutter · Dart · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/screenshots/ghost-detector-radar.webp" width="230" alt="Store graphic of the simulated ghost radar" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/ghost-detector-camera.webp" width="230" alt="Store graphic of a ghost overlay on the camera" />
<br/><sub>Store graphics. All ghosts and readings are simulated, for entertainment only.</sub>

</div>

---

## Coming Soon

Ghost Detector is coming soon.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Ghost Detector](https://futurewatch.co/contact?type=product&ref=ghost-detector) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | Simulated ghost hunting for entertainment |
| **Availability** | Coming soon |
| **Real sensor use** | Only the magnetic-field value comes from the phone |
| **Tests** | 13 Dart test files |

## Product Showcase

The images are store graphics. All ghosts and readings are simulated, for entertainment only.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/ghost-detector-radar.webp" width="200" alt="Store graphic of the simulated ghost radar"/><br/><sub><b>Radar scan</b><br/>Simulated</sub></td>
    <td align="center"><img src="assets/screenshots/ghost-detector-camera.webp" width="200" alt="Store graphic of a ghost overlay on the camera"/><br/><sub><b>Camera hunt</b><br/>Animated overlay</sub></td>
    <td align="center"><img src="assets/screenshots/ghost-detector-night-vision.webp" width="200" alt="Store graphic of the night vision effect"/><br/><sub><b>Night vision</b><br/>Camera effect</sub></td>
    <td align="center"><img src="assets/screenshots/ghost-detector-spirit-box.webp" width="200" alt="Store graphic of the simulated spirit box"/><br/><sub><b>Spirit box</b><br/>Static and words</sub></td>
  </tr>
</table>

## Key Features

- **Simulated hunts.** Radar scans and animated ghosts over the camera.
- **Spirit box and night vision.** Audio static, words and a camera effect.
- **Ghost camera.** Take photos with overlays.
- **Stories.** Scary stories and fictional legends, readable offline.
- **Wallpapers and ringtones.** Themed extras.

## Engineering Highlights

### Atmosphere without false claims
- **Problem:** the fun depends on immersion, but the app must not pretend to detect anything.
- **Approach:** ghosts and events are scripted effects and presented as entertainment; only the magnetic-field number is read from the device.
- **Outcome:** an immersive experience with an honest description.

### Content that works offline
- **Problem:** stories should not depend on a connection.
- **Approach:** stories, rituals, sounds and words are bundled as static catalogues.
- **Outcome:** reading works anywhere.

### Layering effects over the camera
- **Problem:** overlays must feel part of the scene without stalling the preview.
- **Approach:** camera preview, motion sensors and animated assets are combined in the hunt screens.
- **Outcome:** a responsive hunt view.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Ghost Detector system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Hunt"]
        N0_1["Spirit box"]
        N0_2["Stories"]
        N0_3["Camera"]
    end
    subgraph L1["View models"]
        N1_0["Session state"]
    end
    subgraph L2["Data"]
        N2_0["Static catalogues"]
    end
    subgraph L3["Device"]
        N3_0["Camera"]
        N3_1["Sensors"]
        N3_2["Audio"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | provider |
| Device | camera, sensors_plus, just_audio, video_player, record |
| Services | Firebase, ad mediation |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for an application that is coming soon. Its source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
