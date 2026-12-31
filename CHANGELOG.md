# Release history

## [2.9.0 RC16](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.9.0-rc16) • Pre-release

- Windows file properties show Contraplays and the copyright notice. License revision 5 identifies the licensor. The app asks you to accept the updated license on first use.
- Sound now groups Equalizer, Effects, Loudness and Peak Limiter above Preamp.
- Effects turns stereo spatial rendering on or off in Standard. Previous Stereo bypass settings carry over with the switch reversed. Equalizer controls the selected preset independently.
- Audio processing, gain defaults and saved settings are unchanged.

## [2.9.0 RC15](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.9.0-rc15) • Pre-release

- New profiles start all three headphone modes at −4 dB. Home Theater starts at −6 dB. Each mode remembers its level independently.
- Standard preserves changes in level as you move. It retains linked peak protection and removes continuous scene gain correction.
- Saved Standard levels carry over. Check each routing gain before playback, especially when migrating older shared settings. See the [upgrade guide](FAQ.md#keep-settings).

## [2.9.0 RC12](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.9.0-rc12) • Pre-release

- Replaced the fixed 10 dB cut for positional audio with linked gain adjustment. Fresh Standard configurations started at −2 dB.
- Added a reminder for Audeze pitch and roll calibration and support for importing a compatible nod calibration.

## [2.9.0 RC11](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.9.0-rc11) • Pre-release

- Added listener movement to Standard headphones with a combined 1.5 m radius. Propagation delays stay tied to the configured speakers.
- Enabled folder-local storage in the portable package.

## [2.9.0 RC3](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.9.0-rc3) • Pre-release

- SteamVR and compatible UDP trackers can supply six axes. SteamVR and Direct Tracker (UDP) can forward selected axes to OpenTrack. Only rotation affects audio.
- Calibration shows the update rate and remembers axis selections per source. Position is optional and measured in centimeters. Use Settings to choose which axes Alt+C resets.
- Renamed SteamVR Direct to **SteamVR** and alphabetized the tracking source list.

## [2.8.0 RC2](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.8.0-rc2) • Pre-release

- Added **Direct Tracker (UDP)** for Spatial Webcam and compatible local trackers on port 4243.
- Use the same yaw, pitch and roll for spatial audio and optional OpenTrack forwarding, even with audio stopped.
- During tracking loss, Direct Tracker holds the soundstage and pauses forwarding. Fresh data restores tracking automatically. The existing OpenTrack input remains receive-only.

## [2.8.0 RC1](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.8.0-rc1) • Pre-release

- Added **Low Latency**, **Balanced (Recommended)** and **High Stability** in Settings → Audio Devices → Audio Buffering. Balanced preserves the timing of 2.7.0 RC3.
- Spatial Bridge remembers the profile for each output device. Changing it briefly restarts active playback and leaves stopped audio stopped.
- Improved vertical spacing in the audio status box.

## 2.7.0 RC3 • Pre-release

- **Automatic selection (Default)** follows Windows playback changes. Manual inputs stay selected across restarts.
- Added wired playback, compatible capture cards and line inputs alongside virtual cables. Bluetooth audio and microphone inputs are excluded.
- Routing pauses if the input and output match. Settings explains how to resolve the conflict.
- Stereo at 48 kHz remains available for spatial processing. All eight meter positions remain visible, with inactive channels dimmed.

## 2.6.0 RC3 • Pre-release

- Added the **Sound** tab with ten-band graphic and parametric EQ, preamp, bass, treble, loudness and a linked peak limiter.
- Added three automatic preset slots per output and individual `.sbeq` import and export. Moved **Stereo bypass** to Sound.
- Added optional `portable.ini` storage and improved handling of long and non-English paths.
- Restricted DLL lookup and added an integrity check for the OpenVR loader beside the executable.

## 2.5.0 RC2 • Pre-release

- Added **Android Head Tracker (Bluetooth)** as an experimental Windows tracking source for compatible Android Head Tracker 1.x sensors.
- Use the same centered yaw, pitch and roll for spatial audio and optional OpenTrack forwarding, even with audio stopped.
- The tracker preserves an active sensor’s reporting interval and checks for changes before restoring settings on exit.
- Offline simulations passed. Physical Bluetooth headset compatibility remains unverified.

## 2.4.0 RC3 • Pre-release

- Use **Settings → Check for updates** to check GitHub for newer portable versions, including release candidates.
- Open release notes or download the ZIP in your browser. Checks are manual and updates are never installed automatically.
- Updated the installation guide and privacy policy to explain the optional GitHub connection.

## 2.4.0 RC2 • Pre-release

- SteamVR Direct reads yaw, pitch and roll from an active PC SteamVR session. Headset position is ignored.
- Forward the same orientation to OpenTrack, even when audio is stopped.
- The tracking menu now identifies Audeze Maxwell 2 ANC by name. The Settings toggle now reads Auto-center.
- Extract the full ZIP and keep `openvr_api.dll` beside the EXE. The package includes Valve’s OpenVR license.

## 2.3.0 RC4 • Pre-release

- Forward Maxwell Direct tracking to OpenTrack over UDP with or without playback. Set the destination in Settings.
- Choose yaw, pitch and roll for manual and automatic recentering. All three start selected.
- Press Alt+C to recenter from another app or the tray. Settings shows if the shortcut is unavailable.
- Headphone auto-center works with audio stopped. Hold steady for 10 seconds for a 2.5-second correction.
- The multiplayer warning appears when starting live audio. OpenTrack forwarding alone does not trigger it.

## 2.2.0 RC4 • Pre-release

- Settings gives optional Patreon support its own coral banner.
- Headphone auto-center works at any yaw after 10 steady seconds. Turning interrupts the 2.5-second correction.
- Audio starts stopped. X quits the app. Use Tray to keep a session running.
- Choose devices on Overview. Listening mode changes use inline guidance.
- Includes the revised personal-use license (revision 4).

## 2.2.0 RC2 • Pre-release

Adds an optional link to the Patreon Shop in Settings and updates the privacy policy and personal-use license. No audio engine changes from RC1.

## 2.2.0 RC1

Adds the Public Release Candidate label and clarifies third-party trademark notices.

## 2.1.11

Adds in-app privacy and attribution notices alongside the personal-use license.
