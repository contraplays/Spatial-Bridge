# Spatial Bridge

**Real-time head-tracked spatial audio for headphones and home theaters on Windows x64**

[**Download Spatial Bridge 2.9.0 RC15 for Windows x64**](https://github.com/contraplays/Spatial-Bridge/releases/download/v2.9.0-rc15/Spatial-Bridge-v2.9.0-rc15-Portable.zip) · [Release notes and checksum](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.9.0-rc15)

Free for personal use · Unsigned portable prerelease · [License](EULA.txt) · [Privacy](PRIVACY.txt)

*Transform your existing audio hardware into an immersive 3D positional sound environment with integrated real-time head tracking and a fully customizable virtual soundstage.*

Spatial Bridge is a hardware-independent spatial audio engine that combines stereo, 5.1 and 7.1 audio streams with motion data from compatible devices and head-tracking applications to dynamically position sound in three-dimensional space.

Spatial Bridge delivers immersive binaural 3D audio through standard stereo headphones and supports 3D headphones with built-in surround processing. It can also send audio and positional information to compatible third-party spatial renderers or dynamically redistribute audio across surround soundbars and home theater systems.

Spatial Bridge connects existing audio equipment, tracking hardware and software into a unified spatial audio experience for both personal and room-scale listening.

**Upgrading from RC12?** New headphone profiles start at −4 dB. Saved Standard levels carry over when you reuse your Data folder. Check each mode under **Overview → Audio routing** before playback. [How to keep your settings](FAQ.md#keep-settings)

[Published versions](https://github.com/contraplays/Spatial-Bridge/releases) · [Installation guide](README.txt) · [FAQ](FAQ.md) · [Changes](CHANGELOG.md) · [Support on Patreon](https://www.patreon.com/cw/u4449480/shop)

---

## Listening Modes
 
> [!IMPORTANT]
> Keep **Spatial Sound off** on your virtual input device so games send separate surround channels to Spatial Bridge.
> 

### 🎧 Headphones

#### Standard — Recommended

Experience immersive, head-tracked binaural 3D audio through any stereo headphones. Spatial Bridge handles all spatial rendering, preserving directional cues, center dialogue and low-frequency effects without requiring additional spatial audio software or licenses.

All three headphone modes start at −4 dB. Home Theater starts at −6 dB. Each mode remembers its own level. Equal digital headroom does not guarantee equal perceived loudness across renderers. Use one renderer and compare the same passage before adjusting gain.

#### Spatial Audio Output — Compatibility Mode

Provides audio and positional information to existing Windows spatial audio solutions: **Windows Sonic for Headphones**, **Dolby Atmos for Headphones**, and **DTS Headphone:X**. In this mode, Spatial Bridge handles head tracking and spatial positioning, then passes the audio and positional information through the Windows Spatial Audio interface to your selected renderer, which produces the final headphone mix.

> [!NOTE]
> Enable your chosen option **only on headphone output devices** in Windows Sound settings, and keep spatial sound off on the virtual cable. Enabling it on the cable collapses the audio to stereo before Spatial Bridge can process the separate surround channels, and enabling it on both devices also processes the sound twice and risks distortion. 

#### Built-in Surround Processing (Experimental)

Choose this mode if your headphones accept discrete 5.1 or 7.1 PCM and perform their own surround processing. Spatial Bridge rotates the channels horizontally and leaves the final headphone mix to the device. Check that Windows offers a 5.1 or 7.1 speaker layout for the device. If it only offers stereo, use Standard.

### 🔊 Home Theater Mode *(Early Development)*

Transform your existing physical surround sound system into a head-tracked spatial audio environment. Spatial Bridge dynamically redistributes audio across your physical speakers as you turn your head, preserving discrete surround channels, center-channel dialogue, and a dedicated LFE channel. Home Theater follows yaw only.

* **Built for VR & Simulators:** Ideal for racing sims, flight sims, and VR games played inside a real speaker setup. Enjoy the immersion of virtual reality with the power, fidelity and physical bass response of your existing home theater system.
* **Orientation-Synced Soundstage:** As you look around, the virtual soundstage shifts smoothly across your physical speakers so real-world surround channels align with what you see in VR.
* **Wide Compatibility:** Supports 5.1 and 7.1 surround soundbars and home theater receivers via multichannel connections (such as HDMI). Works best with full-size discrete home theater speaker layouts.

> [!NOTE]
> **Setup Requirement:** Your AVR or soundbar must appear to Windows as a native **5.1 or 7.1 multichannel device**.
---

## Sound

The **Sound** tab lets you adjust the tone of your headphones or speakers while keeping head tracking active. Choose a ten-band graphic or parametric equalizer, adjust bass and treble, and compare three presets per output. Effects start off for new outputs.

[Explore the Sound controls](FAQ.md#sound)

> [!NOTE]
>
> ## Important Windows Audio Setup
>
> A **7.1 audio device** is recommended for your input. If you have one, set it as the default playback device in Windows. Spatial Bridge takes that audio and routes it to a different output.
>
> If you don't have one, we recommend [VB-CABLE](https://vb-audio.com/Cable/). It provides a virtual 7.1 device: set **CABLE Input** as your Windows default playback device instead.
>
> In Spatial Bridge, go to **Overview → Input** and choose **Automatic selection (Default)** to follow your Windows default, or select a specific device to keep it fixed. Then set **Output** to your intended listening device, such as headphones. Spatial Bridge sends the virtualized audio to your output device.
>
> **Important: The input and output devices must be different.**
>
> **For full surround, set both your input device and your game to 7.1.** For best results, use **24-bit, 48 kHz** audio.
>
> ### Configure VB-CABLE for Surround
>
> Press **Win + R**, type `mmsys.cpl`, and press **Enter**.
>
> 1. Under **Playback**, select **CABLE Input → Configure**. Choose **7.1 Surround** for full surround (or **5.1 Surround** or **Stereo** to match your source), then complete the setup.
> 2. Turn off **Audio Enhancements** and **Spatial Sound**, where available, on both **Playback → CABLE Input** and **Recording → CABLE Output**. This lets games send separate surround channels to Spatial Bridge.
> 3. In **Properties → Advanced**, set both devices to **24-bit, 48,000 Hz (Studio Quality)** where supported, or otherwise **48,000 Hz**.
> 4. Under **Playback**, right-click **CABLE Input** and select **Set as Default Device**.
>    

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

### SteamVR (Experimental)

Use your VR headset’s motion sensors to experience head-tracked spatial audio while playing flat-screen games on a virtual monitor.

**Using Virtual Desktop with Meta Quest**

1. Connect your Quest to your Windows PC using Virtual Desktop and its Streamer app.
2. Launch SteamVR and wait for the environment to load.
3. Double-tap the menu button on your left controller to return to the virtual desktop.
4. In Spatial Bridge, select **Overview → Tracking source → SteamVR**.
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

### Direct Tracker (UDP)

Use [Spatial Webcam](https://github.com/contraplays/Spatial-Webcam) or another compatible tracker on the same PC to position sound as you move your head. Choose **Overview → Tracking source → Direct Tracker (UDP)** and [set up your tracker](FAQ.md#direct-tracker-udp). You can also forward those movements to OpenTrack for camera control.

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
| Operating system | Windows 10 (1607 or later) or Windows 11 on x64 |
| Audio format | 48 kHz PCM |
| Supported inputs | Stereo, 5.1 and 7.1 |
| Headphone output | Stereo or compatible multichannel headphones |
| Home theater output | 5.1 or 7.1 multichannel audio |
| Optional virtual audio device | [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) or compatible alternative |
| Head tracking | Audeze Maxwell 2 ANC, a compatible Android Head Tracker 1.x Bluetooth sensor (experimental), a headset tracked by SteamVR on PC, a local UDP tracker or [OpenTrack](https://github.com/opentrack/opentrack) |
| Internet connection | Not required for normal operation |

Spatial Bridge is portable and requires no separate Python installation. Standard binaural rendering requires no additional spatial audio licenses.

---

## Getting Started

1. Extract the entire portable ZIP to a new folder. Keep `openvr_api.dll` beside the EXE for SteamVR. The supplied `portable.ini` gives each folder its own Data. Back up the old folder before upgrading.
2. If you want to isolate one app, install a compatible virtual audio cable or use an existing one.
3. Launch `SpatialBridge-2.9.0-rc15.exe` at low volume.
4. Select your listening environment and preferred audio mode.
5. Choose your input and a separate output under **Overview → Audio routing**.
6. Select and calibrate your tracking source. If Audeze pitch and roll stay at zero, finish the guided nod or use Load calibration. Alt+C only recenters.
7. Send your game or app to the selected playback device, or connect a supported capture or line input.
8. Check the gain at low volume and select **Start Audio**.

For optimal results, configure all audio devices at 48 kHz and disable unnecessary audio enhancements on the virtual audio cable.

[Detailed Installation Guide](README.txt) · [FAQ](FAQ.md) · [Troubleshooting](SUPPORT.md)

---

## Multiplayer and Anti-Cheat Notice

Spatial Bridge only processes Windows audio, using head-tracking data to
reposition sound. It does not inject code, modify game files, access game
memory or intercept game assets, and it is not designed to give a competitive
advantage.

Audio add-on software is generally a gray area. Equalizers, headphone apps and
virtual surround tools are often allowed if they don't add overlays, automate
inputs or show visual directional indicators. This does not mean Spatial Bridge
is allowed or safe in any particular game.

Compatibility with games and anti-cheat systems is not guaranteed, and game and
platform policies may change. You are responsible for checking each game's
terms before using Spatial Bridge in multiplayer and for assuming all risks,
which may include suspensions or bans. Spatial Bridge is provided “as is.” Use
it at your own risk.

---

## Privacy

Spatial Bridge processes audio and head-tracking data locally on your computer. Optional OpenTrack forwarding sends selected head rotations and optional XYZ position data over unencrypted UDP. It defaults to this PC and can be configured for a trusted private network.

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

**2.9.0 RC15 · Public release candidate**

**Calibration** now lets you select six tracking axes. Yaw, pitch and roll are on by default. Enable X, Y and Z with SteamVR or a compatible UDP tracker to see position in centimeters. SteamVR and Direct Tracker (UDP) can forward all six axes to OpenTrack. In Standard, leaning changes the direction and apparent distance of virtual speakers. The listening radius is 1.5 m. Stereo bypass and other modes omit translation.

Choose **Settings → Audio Devices → Audio Buffering** to set Low Latency, Balanced (Recommended) or High Stability for each output device.

Select **Settings → Check for updates** to see whether a newer portable version is available on GitHub. You can read the release notes or download the ZIP in your browser. Spatial Bridge only checks when you ask and never installs updates automatically.

You can forward tracking from **Direct Tracker (UDP)**, **Android Head Tracker (Bluetooth)**, **SteamVR** or **Audeze Maxwell 2 ANC** to [OpenTrack](https://github.com/opentrack/opentrack) even when audio is stopped. In **Settings → Head Tracking**, choose which axes to recenter. Press **Alt+C** to recenter while another app is in focus.

Hardware compatibility, audio rendering and tracking accuracy continue to be evaluated.

Use GitHub Issues for bugs, feature requests and hardware compatibility reports. Issues are public. [Report security vulnerabilities privately](SECURITY.md).

[Report an Issue](https://github.com/contraplays/Spatial-Bridge/issues/new/choose) · [View Changelog](CHANGELOG.md)

---

## License and Attribution

Spatial Bridge is independently developed and distributed free of charge for personal, noncommercial use, subject to the terms of its [End User License Agreement](EULA.txt).

All product names, logos, brands, trademarks and registered trademarks belong to their respective owners. References to third-party products are solely for identification and compatibility purposes.

Spatial Bridge is independently developed and is not affiliated with, sponsored by or endorsed by any referenced manufacturer or software provider.

[End User License Agreement](EULA.txt) · [Privacy Policy](PRIVACY.txt) · [Third-Party Notices](OPEN_SOURCE_NOTICES.txt)

---

*Developed by [Contraplays](https://github.com/contraplays)*
