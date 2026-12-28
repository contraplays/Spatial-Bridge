# Spatial Bridge

*Transform your existing audio hardware into an immersive 3D positional sound environment with integrated real-time head tracking and a fully customizable virtual soundstage.*

[![Spatial Bridge 2.6.0 RC3 with Overview centered between Speakers, Sound, Calibration and Settings. Open the full-resolution image.](assets/spatial-bridge-2.6.0-rc3.webp)](https://raw.githubusercontent.com/contraplays/Spatial-Bridge/main/assets/spatial-bridge-2.6.0-rc3.webp)

Spatial Bridge is a hardware-independent spatial audio engine that combines stereo, 5.1 and 7.1 audio streams with motion data from compatible devices and head-tracking applications to dynamically position sound in three-dimensional space.

Spatial Bridge delivers immersive binaural 3D audio through standard stereo headphones and supports 3D headphones with built-in surround processing. It can also send audio and positional information to compatible third-party spatial renderers or dynamically redistribute audio across surround soundbars and home theater systems.

Spatial Bridge connects existing audio equipment, tracking hardware and software into a unified spatial audio experience for both personal and room-scale listening.

**[Download Spatial Bridge v2.6.0 RC3 (Windows x64 ZIP)](https://github.com/contraplays/Spatial-Bridge/releases/download/v2.6.0-rc3/Spatial-Bridge-v2.6.0-rc3-Portable.zip)** · [All Releases](https://github.com/contraplays/Spatial-Bridge/releases) · [Release Notes](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.6.0-rc3) · [Installation Guide](https://github.com/contraplays/Spatial-Bridge/blob/main/README.txt) · [FAQ](FAQ.md) · [♥ Support on Patreon](https://www.patreon.com/cw/u4449480/shop)

---

## Why Did I Make This?

It started with a new pair of headphones and a simple question. Could I use their built-in motion sensors to create a head-tracked spatial audio experience?

The original plan was to experiment with a few command-line scripts, read the tracking data and see what I could do with it. Somewhere between getting the first sensor readings and figuring out how to rotate a 7.1 surround soundstage in real time, I accidentally ended up vibe-coding an application.

As one does.

The Audeze Maxwell 2 ANC was the pair of headphones I had on hand, so it was the first model I built native tracking for.

As a Meta Quest 3 owner, it wasn’t long before I was using [OpenTrack](https://github.com/opentrack/opentrack) to retrieve tracking telemetry from SteamVR and pass it on to Spatial Bridge, which led me down another rabbit hole to simply integrate SteamVR and then have Spatial Bridge forward the pitch, yaw and roll data to OpenTrack.

Spatial Bridge was designed to be hardware-independent 3D sound stage effect. As time permits, I hope to explore native support for other IMU-equipped headphones and software. For now, I believe this covers most of what an enthusiast needs.

What began as a little holiday coding experiment ended up as Spatial Bridge.

---

## Listening Modes

> [!NOTE]
> **Important Windows Audio Setup**
> Spatial Bridge requires [VB-CABLE Virtual Audio Cable](https://vb-audio.com/Cable/). Install and set your audio output to **CABLE Input** and disable audio effects to allow independent channel processing.
> 
> To condigure, press **Win + R**, type `mmsys.cpl`, and press **Enter**.
>
> 1. Under **Playback**, select **CABLE Input → Configure**. Choose **7.1 Surround** for 7.1 playback, **5.1 Surround** for 5.1 or **Stereo** for two-channel audio. Complete the setup.
> 2. Turn off **Audio Enhancements** and **Spatial Sound** wherever available on both **Playback → CABLE Input** and **Recording → CABLE Output**.
> 3. In **Properties → Advanced**, set both devices to **48,000 Hz (48 kHz)**. Choose **24-bit, 48,000 Hz (Studio Quality)** where supported.

### 🎧 Headphones

#### Standard — Recommended

Experience immersive, head-tracked binaural 3D audio through any stereo headphones. Spatial Bridge handles all spatial rendering, preserving directional cues, center dialogue and low-frequency effects without requiring additional spatial audio software or licenses.

#### Spatial Audio Output — Compatibility Mode

Provides audio and positional information to compatible third-party spatial audio renderers through the Windows Spatial Audio interface. Spatial Bridge handles head tracking and spatial positioning while the selected renderer produces the final headphone mix. Enable Spatial sound effects on your output device not on Virtual Cable Input. 

#### Built-in Surround Processing (Experimental)

Delivers dynamically repositioned 5.1 or 7.1 surround audio to headphones equipped with compatible built-in surround processing. The headphone device must expose a multichannel audio interface to Windows.

### 🔊 Home Theater — Early Development

Transform your existing surround system into a head-tracked spatial audio environment. Spatial Bridge dynamically redistributes audio across physical speakers as you turn, retaining discrete surround output, center dialogue and dedicated subwoofer effects.

Particularly suited for seated VR experiences, including racing simulators, flight simulators and watching movies in virtual theaters. Enjoy the immersion of virtual reality with the power, fidelity and physical bass response of your existing home theater system.

As you turn your head, the soundstage follows your orientation, allowing physical surround speakers to complement your virtual environment.

Supports 5.1 and 7.1 surround soundbars and home theater systems through compatible multichannel audio connections, including HDMI.

---

## Sound

The **Sound** tab lets you adjust the tone of your headphones or speakers while keeping head tracking active. Choose a ten-band graphic or parametric equalizer, adjust bass and treble, and compare three presets per output. Effects start off for new outputs.

[Explore the Sound controls](FAQ.md#sound)

## Supported Tracking Sources

### Audeze Maxwell 2 ANC

Native head tracking using the built-in inertial measurement unit (IMU) of compatible Audeze Maxwell 2 ANC headphones.

- Direct communication with the headset's motion sensors.
- Wireless USB dongle or wired USB connectivity.
- Integrated calibration and automatic drift correction.
- No additional tracking software required.

### Android Head Tracker (Bluetooth) — Experimental

Use a compatible Bluetooth headset’s motion sensor directly in Windows. No Android phone is required. Windows must expose a sensor that uses the Android Head Tracker 1.x report layout. Individual models are still unverified.

Pair your headset in Windows, select **Android Head Tracker (Bluetooth)** under **Overview → Tracking source**, then face forward and press **Alt+C**. Turn, nod and tilt to check all three readings before starting audio.

### SteamVR Direct (Experimental)

Use your VR headset’s motion sensors to experience head-tracked spatial audio while playing flat-screen games on a virtual monitor.

**Using Virtual Desktop with Meta Quest**

1. Connect your Quest to your Windows PC using Virtual Desktop and its Streamer app.
2. Launch SteamVR and wait for the environment to load.
3. Double-tap the menu button on your left controller to return to the virtual desktop.
4. In Spatial Bridge, select **Overview → Tracking source → SteamVR Direct**.
5. Face the center of your virtual monitor and press **Alt+C** to recenter.
6. Turn your head right and nod. Verify that **Yaw** and **Pitch** respond to your movements on the Overview tab.
7. Select **Start audio**.

Alternatively, you can play flat-screen games directly inside SteamVR using **Theater Mode**.

> [!TIP]
> **Choosing your audio output**
>
> For flat-screen gaming in VR applications such as Virtual Desktop, we recommend separate headphones or a physical home theater system. These applications may redirect audio directly to your headset before Spatial Bridge processes it, leaving the soundstage fixed relative to your head.
>
> Using a separate audio output allows your VR headset to provide motion tracking while Spatial Bridge dynamically positions sound through your preferred listening equipment.
>
> For native VR games, the headset’s own spatial audio is generally recommended. However, Spatial Bridge’s **Home Theater** mode offers an alternative, recreating a head-tracked listening experience through physical surround speakers.

### [OpenTrack](https://github.com/opentrack/opentrack)

Integrates with OpenTrack, expanding compatibility to a wide range of external head-tracking solutions.

- VR headsets, including Meta Quest devices with compatible tracking configurations.
- Webcam-based head tracking.
- Infrared and optical tracking devices.
- Compatible third-party motion tracking applications.

### Static

Maintains a fixed soundstage without responding to head movement. Ideal for speaker calibration, audio testing, conventional spatial playback and games that already manage their own positional audio.

---

## System Requirements

| Component | Requirements |
|---|---|
| Operating system | Windows 10 or Windows 11 (64-bit) |
| Audio format | 48 kHz PCM |
| Supported inputs | Stereo, 5.1 and 7.1 |
| Headphone output | Stereo or compatible multichannel headphones |
| Home theater output | 5.1 or 7.1 multichannel audio |
| Virtual audio device | [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) or compatible alternative |
| Head tracking | Audeze Maxwell 2 ANC, a compatible Android Head Tracker 1.x Bluetooth sensor (experimental), a headset tracked by SteamVR on PC, or [OpenTrack](https://github.com/opentrack/opentrack) |
| Internet connection | Not required for normal operation |

Spatial Bridge is portable and requires no separate Python installation. Standard binaural rendering requires no additional spatial audio licenses.

---

## Getting Started

1. Extract the entire portable ZIP to a new folder. Keep `openvr_api.dll` beside the EXE for SteamVR Direct.
2. Install a compatible virtual audio cable if one is not already available.
3. Launch Spatial Bridge.
4. Select your listening environment and preferred audio mode.
5. Configure your virtual audio input and physical playback device.
6. Select and calibrate your tracking source.
7. Route your game or application's audio through the virtual audio cable.
8. Select **Start Audio**.

For optimal results, configure all audio devices at 48 kHz and disable unnecessary audio enhancements on the virtual audio cable.

[Detailed Installation Guide](https://github.com/contraplays/Spatial-Bridge/blob/main/README.txt) · [FAQ](FAQ.md) · [Troubleshooting](https://github.com/contraplays/Spatial-Bridge/blob/main/SUPPORT.md)

---

## ⚠️ Multiplayer and Anti-Cheat Notice

Spatial Bridge operates independently of games, using Windows audio interfaces and external tracking data. It does not inject code into games, modify game files or access game memory.

However, compatibility with anti-cheat systems cannot be guaranteed. Game publishers may impose restrictions on third-party applications, regardless of their intended functionality.

We recommend avoiding use with multiplayer and anti-cheat-protected games. Always review the applicable game's terms of service before use.

**Use at your own risk.** The developer makes no claims and assumes no responsibility for account restrictions, suspensions, bans or other enforcement actions.

---

## Privacy

Spatial Bridge processes audio and head-tracking data locally on your computer. Optional OpenTrack forwarding sends only head angles and zeroed position fields over unencrypted UDP. It defaults to this PC and can be configured for a trusted private network.

- No developer telemetry.
- No audio recording.
- No mandatory accounts.
- No advertisements.
- No mandatory internet connection.

Audio and motion data are processed in real time and are not transmitted to the developer.

---

## Support Development

**Enjoying Spatial Bridge?**

Support its continued development with a one-time contribution. Your support helps improve audio quality, expand hardware compatibility and develop new features.

### [♥ Support the Developer on Patreon](https://www.patreon.com/cw/u4449480/shop)

Spatial Bridge will remain free for personal use. All features and releases remain available regardless of financial contributions.

---

## Release Status

**v2.6.0 RC3 — Public Release Candidate**

Select **Settings → Check for updates** to see whether a newer portable version is available on GitHub. You can read the release notes or download the ZIP in your browser. Spatial Bridge only checks when you ask and never installs updates automatically.

You can forward tracking from **Android Head Tracker (Bluetooth)**, **SteamVR Direct** or **Audeze Maxwell 2 ANC** to [OpenTrack](https://github.com/opentrack/opentrack) even when audio is stopped. In **Settings → Head Tracking**, choose which axes to recenter. Press **Alt+C** to recenter while another app is in focus.

Spatial Bridge is currently undergoing public testing. Hardware compatibility, audio rendering and tracking accuracy continue to be evaluated.

Use GitHub Issues for bugs, feature requests and hardware compatibility reports. Issues are public. [Report security vulnerabilities privately](SECURITY.md).

[Report an Issue](https://github.com/contraplays/Spatial-Bridge/issues/new/choose) · [View Changelog](https://github.com/contraplays/Spatial-Bridge/blob/main/CHANGELOG.md)

---

## License and Attribution

Spatial Bridge is independently developed and distributed free of charge for personal, noncommercial use, subject to the terms of its [End User License Agreement](EULA.txt).

All product names, logos, brands, trademarks and registered trademarks belong to their respective owners. References to third-party products are solely for identification and compatibility purposes.

Spatial Bridge is independently developed and is not affiliated with, sponsored by or endorsed by any referenced manufacturer or software provider.

[End User License Agreement](https://github.com/contraplays/Spatial-Bridge/blob/main/EULA.txt) · [Privacy Policy](https://github.com/contraplays/Spatial-Bridge/blob/main/PRIVACY.txt) · [Third-Party Notices](https://github.com/contraplays/Spatial-Bridge/blob/main/OPEN_SOURCE_NOTICES.txt)

---

*Developed by [Contraplays](https://github.com/contraplays)*
