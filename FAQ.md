# Spatial Bridge FAQ

For Spatial Bridge 2.4.0 RC2 on Windows. [Installation guide](README.txt) · [Troubleshooting and support](SUPPORT.md) · [Releases](https://github.com/contraplays/Spatial-Bridge/releases)

| Tab | Jump to a control |
|---|---|
| [Overview](#overview) | [Listening environment](#listening-environment) · [Tracking source](#tracking-source) · [Quest and Virtual Desktop](#how-do-i-use-quest-head-tracking-in-a-flat-screen-game-with-virtual-desktop) · [Recenter](#recenter) · [Audio routing](#audio-routing) · [Start audio](#start-audio) |
| [Speakers](#speakers) | [5.1 and 7.1](#51-and-71) · [Speaker position](#speaker-position) |
| [Calibration](#calibration) | [Live orientation](#live-orientation) · [Guided calibration](#guided-calibration) |
| [Settings](#settings) | [Head tracking](#head-tracking) · [Forward to OpenTrack](#forward-to-opentrack) · [Playback](#playback) · [Start at sign-in](#start-at-sign-in) · [Audio devices](#audio-devices) · [Reset notices](#reset-notices) · [Quit Spatial Bridge](#quit-spatial-bridge) |

<!-- FAQ maintenance: Keep tabs and controls in app order. Add each new question under the control where the user starts. Group shared playback controls under Overview. Cross-link related controls instead of duplicating answers. Update the navigation table and preserve existing anchors when moving entries. -->

## Overview

<a name="listening-environments"></a>

### Listening environment

#### Which listening environment should I choose?

Choose based on **where you hear the audio**, even when wearing a VR headset.

- **Headphones** creates a virtual surround soundstage using stereo headphones, a Windows spatial audio renderer or a device with its own surround processing. For flat-screen gaming inside Virtual Desktop, start with **Standard** or choose **Spatial Audio Output** if you use a Windows spatial renderer.
- **Home Theater** redistributes audio across physical surround speakers or a compatible surround soundbar as you turn your head.

#### Headphones

##### Standard (Recommended)

Spatial Bridge renders stereo, 5.1 or 7.1 audio as a two-channel binaural mix for ordinary stereo headphones. Each virtual speaker has a position in three-dimensional space. As you turn your head, the speakers stay anchored in the virtual room.

You can adjust each virtual speaker’s azimuth, elevation, distance and volume. The mix includes center dialogue and dedicated subwoofer effects when present in the source. No additional spatial audio software or license is required.

**Best suited to**

- PC gaming with stereo headphones.
- [Flat-screen gaming inside Virtual Desktop](#how-do-i-use-quest-head-tracking-in-a-flat-screen-game-with-virtual-desktop).
- Watching movies on virtual screens using headphones.
- Head-tracked virtual 5.1 and 7.1 surround sound.

**Setup:** Select a 48 kHz stereo output. Disable Windows Spatial Sound and additional headphone surround effects to avoid processing the same audio twice.

##### Spatial Audio Output

Spatial Bridge calculates each audio channel’s position relative to your head and sends directional audio objects to a compatible Windows spatial audio provider. The provider renders the final headphone mix. You can adjust virtual speaker positions in Spatial Bridge.

**Best suited to**

- Headphones using a compatible Windows spatial audio renderer.
- [Flat-screen gaming inside Virtual Desktop](#how-do-i-use-quest-head-tracking-in-a-flat-screen-game-with-virtual-desktop) with external spatial processing.
- Listening setups where you want to keep using your existing Windows spatial audio provider.

**Setup:** Enable your preferred Windows spatial audio provider on the headphone output before starting audio. External processing can affect fidelity, latency and positioning accuracy. If the provider cannot start, select **Standard** manually.

##### Built-in Surround Processing (Experimental)

Spatial Bridge rotates the soundstage horizontally and sends discrete 5.1 or 7.1 PCM channels to a compatible headset or USB audio processor. The receiving device handles the final surround virtualization.

**Setup:** Check that Windows offers a 5.1 or 7.1 speaker layout for the playback device. Some headsets advertised as virtual 7.1 expose only a stereo output. In that case, use **Standard** or **Spatial Audio Output**.

#### Home Theater

##### Dynamic Surround (Early Development)

Spatial Bridge redistributes audio across your physical speakers as you turn your head. It uses horizontal rotation (yaw) and discrete 5.1 or 7.1 PCM output, including a dedicated subwoofer channel.

For example, turn 90° to the right and center dialogue moves toward your right side, so it remains in front of you as you face the new direction. With the default 7.1 layout, the right side speaker takes the center role. With 5.1, the front right and right surround speakers can blend to create a virtual center.

**Best suited to**

- Seated VR experiences using physical surround speakers.
- Watching movies in VR using an existing home theater.
- Racing and flight simulators with physical surround systems.
- Surround soundbars and home theater systems that accept multichannel PCM.

**Setup:** Match the Windows speaker configuration to your physical layout. In **Speakers**, set each speaker’s angle from your seat. Use your receiver’s calibration system for distances, timing and individual channel levels.

#### Listening mode comparison

| Feature | Standard | Spatial Audio Output | Built-in Surround Processing | Home Theater |
|---|---|---|---|---|
| Best for | Stereo headphones | Windows spatial renderers | Surround-capable headphones | Physical speakers |
| Head tracking | Yes | Yes | Yes | Yes |
| Yaw | Yes | Yes | Yes | Yes |
| Pitch and roll | Yes | Yes | No | No |
| Final rendering | Spatial Bridge | Windows provider | Receiving device | Physical speaker system |
| Adjustable elevation | Yes | Yes | No | No |
| Stereo input | Yes | Yes | Yes | Yes |
| 5.1 / 7.1 input | Yes | Yes | Yes | Yes |
| Output format | Binaural stereo | Spatial audio objects | Multichannel PCM | Multichannel PCM |
| Status | Recommended | Compatibility mode | Experimental | Early development |

<a name="headsets-and-vr"></a>

### Tracking source

#### Do I need special headphones? Why is my Maxwell playing audio without tracking?

**Standard** works with ordinary stereo headphones. Tracking can come from a different device. Choose **Static** to listen without tracking.

The direct headphone input is **Audeze Maxwell 2 ANC**, previously called Maxwell Direct. For a dongle, select PC mode. For wired USB, remove the dongle and use a data cable. Bluetooth audio alone does not provide this USB tracking connection. Close other tools using the sensor. Run **Calibration** and complete the nod step for pitch and roll.

#### Which direction should I send tracking data?

| Goal | Spatial Bridge | OpenTrack |
|---|---|---|
| Use a Maxwell 2 ANC or SteamVR headset to drive a camera | Select **Audeze Maxwell 2 ANC** or **SteamVR Direct**. Enable **Settings → Forward to OpenTrack**. | Select **UDP over network** as the **input**, listen on port **4242** by default, choose the output your game supports and press **Start**. |
| Use a webcam or another OpenTrack tracker to rotate audio | Select **OpenTrack** as the tracking source. | Select your tracker as the input. Set **UDP over network** as the **output** to **127.0.0.1:4243** and press **Start**. |

Use one direction at a time. Forwarding is unavailable with **OpenTrack** input or **Static**. For a local receiver, keep the default destination **127.0.0.1:4242**. For a second PC, set **Settings → Destination** to its private LAN address and listening port. UDP is unencrypted. Saving a destination turns forwarding off, so enable it again.

#### Can I use these modes without head tracking?

Yes. Select **Static** as your tracking source to keep the soundstage fixed. This is useful for conventional surround virtualization, speaker calibration, audio comparisons and games that already manage their own head-tracked audio.

#### How do I use a Quest 3 without OpenTrack?

Connect the headset to your PC and confirm that SteamVR shows it as tracked. Select **SteamVR Direct**, face forward and press **Alt+C**. Check the angles before starting audio. A standalone Quest session alone does not supply a PC SteamVR pose.

If tracking is unavailable, check **Calibration** for a status or error code. Keep `openvr_api.dll` beside the EXE. After SteamVR reconnects, check center again. Spatial Bridge recentering leaves your SteamVR play space unchanged.

#### How do I use Quest head tracking in a flat-screen game with Virtual Desktop?

You can play a regular Windows game on a virtual monitor in **[Virtual Desktop](https://www.vrdesktop.net/)** while Spatial Bridge uses your Oculus or Meta Quest headset for spatial audio. If the game, a camera mod or another program accepts an [OpenTrack](https://github.com/opentrack/opentrack) output, you can also look around by turning your head left and right (**yaw**) or looking up and down (**pitch**). The game stays in 2D. Audio works even if the game has no camera tracking support.

##### 1. Check tracking on the virtual monitor

1. Connect your Quest to your Windows PC through Virtual Desktop and its Streamer app. Start **SteamVR** and wait for the VR environment to load.
2. Double-tap the **menu button on the left controller** to return to the desktop. Leave SteamVR running.
3. In Spatial Bridge, choose **Overview → Tracking source → SteamVR Direct**. Leave audio stopped for this check.
4. Face the center of your virtual monitor and press **Alt+C** to recenter. Turn your head to the right, then nod. On **Overview**, check that **Yaw** changes as you turn and **Pitch** changes as you nod.

If both values change, Spatial Bridge is receiving live SteamVR tracking data. You’re ready to start audio processing.

**We recommend headphones connected to your PC.** Virtual Desktop Audio can take over playback and send the unprocessed audio directly to your Quest. To hear the processed mix, connect your headphones to the PC and select them under **Overview → Audio routing → Output** in Spatial Bridge.

**If only some angles return to zero**, open **Settings → Head tracking → Recenter axes**. Check **Yaw**, **Pitch** and **Roll** to reset all three, or select just the axes you want to center. The same selection applies to **Auto-center** and manual recentering with **Alt+C**.

For a fixed front direction, turn **Auto-center** off. Otherwise, holding a sideways glance for 10 seconds can shift your reference. Use **Alt+C** again after moving the virtual monitor.

##### 2. Add immersive audio

1. In Windows Volume Mixer, route the game to **CABLE Input**. In Spatial Bridge, select **Loopback / CABLE Input** as the input. Use 48 kHz and disable effects on the virtual cable.
2. For headphones, select **Headphones → Standard** and choose your actual listening device as the output. If you listen through the Quest, choose the Windows playback device Virtual Desktop streams to the headset. For physical surround speakers, select **Home Theater** and the multichannel HDMI output instead.
3. Start audio at low volume. Try a steady sound with the camera stationary, then turn your head. Headphone rendering uses the headset’s orientation. Home Theater rotates the speaker mix using yaw only.

If you only want camera control, skip the audio steps. See [audio routing](#audio-routing) if the game is silent.

##### 3. Optionally send pitch and yaw to a camera mod or another program

1. Keep **SteamVR Direct** selected in Spatial Bridge. In **Settings**, enable **Forward to OpenTrack**. For both apps on the same PC, leave **Destination** at `127.0.0.1:4242`.
2. In OpenTrack, select **UDP over network** as **Input**, set port **4242** and choose the **Output** your target supports. For example, select **freetrack 2.0 Enhanced** if the mod calls for FreeTrack. Enable the matching head-tracking option in the game or mod.
3. For a camera that only pans and tilts, open **Options → Output → Axis assignment**. Set the **Yaw** source to **Yaw**, **Pitch** to **Pitch** and **Roll** to **Disabled**. Disable **X**, **Y** and **Z** as well for rotation only. These settings leave Spatial Bridge’s audio tracking unchanged.
4. Press **Start** in OpenTrack. Turn, nod and tilt. **Raw tracker data** should reflect all three rotations. **Game data** should show yaw and pitch with roll at zero. Adjust camera sensitivity under **Mapping** so you can look around without turning away from the virtual screen.

**If the camera is off-center**, follow [OpenTrack and recentering](#opentrack-and-recentering). If Game data moves but the camera does not, check the receiving program’s supported protocol and profile. If audio turns twice when the camera moves, compare with forwarding off to isolate the game’s own audio rotation.

Use this setup with compatible offline games. Avoid multiplayer and anti-cheat-protected titles.

#### Why does the sound seem to turn twice in VR?

Some games already rotate their audio with the camera. Compare **Static** and **SteamVR Direct** using a stationary sound. If Static already gives the correct direction, leave it selected for that title. A movie with a fixed surround soundtrack is a useful test of Spatial Bridge’s rotation.

<a name="opentrack-and-recentering"></a>

### Recenter

#### Why does Spatial Bridge show 0° yaw while OpenTrack Game data still shows 40°?

Compare the **same axis** in all three displays while holding still. If Spatial Bridge and OpenTrack’s **Raw tracker data** both show 0°, the centered yaw reached OpenTrack. **Game data** shows the result after OpenTrack processes that input. A second center reference or an output offset can move it away from zero. Spatial Bridge sends angles over UDP. Its Recenter button does not reset OpenTrack’s profile.

To let Spatial Bridge handle centering, try these steps in a copy of your OpenTrack profile. The menu names below are from [OpenTrack 2026.1.0](https://github.com/opentrack/opentrack/blob/opentrack-2026.1.0/gui/options-dialog.ui).

1. Stop tracking in OpenTrack. Open **Options → Shortcuts**.
2. Set **Centering method** to **Disabled** and clear **Center at startup**.
3. Under **Options → Output**, set the **Custom center pose** offsets to zero. Save the profile and restart tracking.
4. In Spatial Bridge, check **Settings → Head Tracking → Recenter axes**. Select **Yaw**, **Pitch** and **Roll** if you want all three reset.
5. Face forward, press **Alt+C** once and hold still while any smoothing settles. Compare **Raw tracker data** and **Game data** again.

| What you see | What to check next |
|---|---|
| Raw angles match Spatial Bridge, but Game data stays offset | Try a fresh OpenTrack profile with centering disabled, zero offsets and a 1:1 mapping. Temporarily disable filtering to isolate the cause. |
| Raw angles stay frozen or disagree substantially | Turn your head to confirm the values are live. Check the UDP direction and port below, and close any other sender using that port. |
| Both displays return near zero, but the camera stays off-center | Check the game or camera mod’s own center setting and verify it uses the selected OpenTrack output. |

Small differences between live displays can come from movement, timing or rounding. A single screenshot cannot identify which profile setting caused an offset.

See [Guided calibration](#guided-calibration) for tracker setup and [Head tracking](#head-tracking) to choose which axes return to center.

### Audio routing

#### Test speakers works, but my game or music is silent. Where do I look first?

**Test speakers** generates its own sound. It checks playback without testing the live input. Start music, then follow the signal.

1. **No green bars on CABLE Input in Windows?** In Windows Volume Mixer, route the game or music app to **CABLE Input**. Check its volume and mute state. Restart the player if it kept its previous device.
2. **Windows shows activity but Spatial Bridge does not?** On Overview, select **Loopback / CABLE Input** or **Recording / CABLE Output**. Match the format at both ends, use **48 kHz**, disable enhancements and spatial sound on both cable endpoints, and leave **Listen to this device** off.
3. **Spatial Bridge meters move but you hear nothing?** Choose your actual headphones or HDMI receiver as **Output**. End the speaker test, start live audio at low volume and check the output volume. Use **Settings → Rescan devices** if the device is missing.

#### Why does HDMI crackle only during live playback?

Watch which counters **increase while you hear the problem**. Compare the same passage after each change.

| Counter | First check |
|---|---|
| Gaps in | Match capture rates and channel counts. Compare loopback with the recording endpoint. |
| Gaps out | The playback queue ran empty. Check the HDMI output format and compare with a low-volume speaker test. |
| Clips | Lower Spatial Bridge gain by 3 dB and replay the passage. |

If it continues, include the input method, output channel count, sample rate and changing counters in your [support report](SUPPORT.md).

### Start audio

<a name="multiplayer-games-and-anti-cheat-compatibility"></a>

<a name="why-does-spatial-bridge-warn-about-multiplayer-games"></a>

#### Why does Spatial Bridge display a multiplayer warning?

Game publishers independently determine which third-party applications are permitted. Anti-cheat systems may also restrict legitimate software because of technical compatibility or security requirements.

The warning exists to inform users of these uncertainties. Spatial Bridge processes audio already delivered by Windows and uses independently measured physical head orientation. It does not require access to the game's internal operations.

#### Is Spatial Bridge considered cheating software?

Spatial Bridge is a spatial audio processing application designed to enhance immersion through head-tracked audio rendering.

When operating exclusively as a head-tracked audio renderer, Spatial Bridge presents a comparatively low apparent policy risk because it processes Windows audio externally without modifying game files, accessing game memory, injecting code or automating gameplay.

However, compatibility with individual games and anti-cheat systems remains unverified.

#### How is Spatial Bridge different from other audio applications?

Spatial Bridge shares architectural similarities with conventional Windows audio applications such as Voicemeeter, Equalizer APO, HeSuVi and SteelSeries Sonar.

Its distinguishing feature is the ability to dynamically reposition audio using physical head-tracking telemetry.

| Functionality | Spatial Bridge |
|---|---|
| Windows audio capture | Yes |
| External audio processing | Yes |
| Virtual surround rendering | Yes |
| Physical head tracking | Yes |
| Game memory access | No |
| Game file modification | No |
| Game process injection | No |
| Gameplay automation | No |
| Enemy or footstep identification | No |
| Proprietary kernel driver | No |
| Optional tracking telemetry forwarding | Yes |

#### What do game publishers say about third-party applications?

| Publisher | Games | Official policy |
|---|---|---|
| Bungie | Destiny 2, Marathon | [Account Restrictions and Banning Policies](https://safety.bungie.net/hc/en-us/articles/42308518654100-Bungie-Game-Account-Restrictions-and-Banning-Policies) |
| Electronic Arts | Apex Legends | [Play by the Rules](https://help.ea.com/en/articles/apex-legends/play-by-the-rules/) |
| Activision | Call of Duty, Modern Warfare, Warzone | [Security and Enforcement Policy](https://support.activision.com/articles/call-of-duty-security-and-enforcement-policy) |
| Embark Studios | ARC Raiders | [Ban and Enforcement Policy](https://id.embark.games/arc-raiders/support/faq/161-ban-and-enforcement-policy) |
| Epic Games | Fortnite | [Third-Party Software Policy](https://www.epicgames.com/help/c-34254770/c-40491939/a15028164?lang=en-US) |

These policies generally address unauthorized modifications, unfair advantages, automation and interference with game integrity. None constitutes explicit approval of Spatial Bridge.

#### Does OpenTrack forwarding change the risk?

Potentially. Spatial Bridge supports two distinct use cases.

- **Audio rendering:** Head orientation controls the spatial audio environment.
- **Telemetry forwarding:** Head orientation is transmitted to external applications that may control game cameras or other functionality.

The second use case introduces additional software and game-policy considerations. Users are responsible for determining whether their chosen tracking applications, camera integrations and modifications are permitted.

#### Can you guarantee I will not receive an account ban?

**No.** Spatial Bridge has not been officially certified or approved by the game publishers listed above or their anti-cheat providers.

We recommend avoiding Spatial Bridge while playing multiplayer or anti-cheat-protected games. Quit the application completely before launching these games.

**Use at your own risk.** The software is provided as is, without warranties. Users are responsible for complying with applicable game and platform Terms of Service. To the fullest extent permitted by law, the developers assume no liability for restrictions, suspensions, bans or other enforcement actions.

See the [End User License Agreement](https://github.com/contraplays/Spatial-Bridge/blob/main/EULA.txt) for complete terms.

<a name="speakers-and-surround"></a>

## Speakers

### 5.1 and 7.1

#### Does 7.1 input mean the game is sending surround? What happens to center and LFE?

An eight-channel device can still carry stereo. Select a 5.1 or 7.1 speaker mix in the game, match the Windows layout and check individual channel meters during playback. Spatial Bridge cannot recover discrete channels after another app mixes them down.

**Standard** includes center dialogue and the low-frequency effects (LFE) channel in the stereo headphone mix. **Home Theater** sends discrete multichannel PCM to a compatible output. Check the receiver’s bass management if the subwoofer is quiet.

### Speaker position

#### Why does Speakers show only Angle? Where are elevation, distance and trim?

The controls depend on the listening mode. **Angle** is the horizontal direction, also called azimuth.

| Mode | Speaker controls |
|---|---|
| Headphones → Standard or Spatial Audio Output | Virtual speaker azimuth, elevation, distance and trim |
| Headphones → Built-in Surround Processing or Home Theater → Dynamic Surround | Horizontal speaker angles |

For the full virtual layout, select **Overview → Headphones → Standard**, then reopen **Speakers**. For physical speakers, use receiver calibration for distance, timing and level corrections.

#### Why does my home theater play mostly through the center?

Start with **Static → Test speakers** at low volume. Check each speaker separately. If channels play in the wrong places, verify the HDMI device and Windows speaker configuration. A 5.1 output should expose six channels and a 7.1 output eight. A stereo-only endpoint cannot deliver discrete surround.

If the test passes, check which input meters move during live playback. To test rotation, simulate a **+90°** turn with the center test signal. With the default 7.1 layout it should move toward the right side speaker. With 5.1 it can blend across the right front and surround speakers. Select **Live** afterward.

## Calibration

### Live orientation

#### How do I check that my tracker is working?

Select your **Tracking source** on **Overview**, then open **Calibration**. Turn left and right to check yaw, nod to check pitch and tilt your head sideways to check roll. You can leave audio stopped. **Static** keeps the stage fixed.

### Guided calibration

#### How do I calibrate the Audeze Maxwell 2 ANC?

Face the screen and hold still. Select **Begin calibration**, nod down slowly about 20°, then return to center and pause. Check your movement and select **Finish**. Select **Use yaw only** to skip the nod if you only need left and right rotation.

#### What should I do if Calibration says “Waiting for OpenTrack”?

When **OpenTrack** is the tracking source, set its output to **UDP over network**. On the same PC, send to `127.0.0.1` on port `4243` with 1:1 rotation. Start tracking, face forward and select **Recenter**. To send data in the opposite direction, see [Forward to OpenTrack](#forward-to-opentrack).

#### How do I set a fixed front direction with SteamVR Direct?

Start SteamVR and put on the headset. Once **Calibration** shows that Spatial Bridge is receiving headset orientation, face your virtual screen and press **Alt+C**. Turn off [Auto-center](#head-tracking) to keep that direction fixed.

## Settings

### Head tracking

#### Why did my view drift, or move back to center while I was looking sideways?

With **Auto-center** enabled in Headphones mode, holding any direction steady for 10 seconds starts a 2.5-second correction. Turning interrupts it. A long look to the side can become the new center, including when audio is stopped. Turn Auto-center off for a fixed VR reference, or select only **Yaw** to correct horizontal drift.

Manual and automatic centering use the same checked axes. If **Alt+C** is unavailable, use **Recenter** on Overview or in the tray menu. Check for a keyboard shortcut conflict and restart Spatial Bridge after freeing the shortcut.

### Forward to OpenTrack

#### Can I use tracking without starting audio?

Yes. Select a direct source, enable forwarding and check **Raw tracker data** in OpenTrack. You can leave audio stopped and skip the virtual cable. Only yaw, pitch and roll are forwarded. X, Y and Z stay at zero. Adjust camera sensitivity in OpenTrack. Forwarding starts off each time Spatial Bridge launches.

See [Which direction should I send tracking data?](#which-direction-should-i-send-tracking-data) for input, output and port settings.

### Playback

#### Why does direct playback sound different? Should I enable another spatial effect?

**Standard** creates a binaural stereo mix. Disable additional headphone spatial processing in this mode. For a comparison with stereo music, turn off early reflections and try **Settings → Stereo bypass**. Bypass applies only to stereo sources.

**Spatial Audio Output** requires a compatible Windows spatial provider enabled on the selected headphone output. **Built-in Surround Processing** requires a device that accepts multichannel PCM. Keep effects off on the virtual cable in every mode.

<a name="updates-and-startup"></a>

### Start at sign-in

#### Do my settings survive a restart? Why is tracking still active after Stop audio?

Saved preferences carry over. A fresh launch starts with audio and forwarding off. **Stop audio** stops playback while tracking can continue. **Tray** or **Esc** keeps the current session running. To end the session, choose **Quit Spatial Bridge** or close the window with **X** in this release.

### Audio devices

Use **Windows Sound** to check your devices and **Rescan devices** to refresh the list. Choose **Input** and **Output** under [Overview → Audio routing](#audio-routing).

### Reset notices

See [Why does Spatial Bridge display a multiplayer warning?](#why-does-spatial-bridge-display-a-multiplayer-warning) for the notice shown when you start audio.

### Quit Spatial Bridge

#### I downloaded an update. Why do I still see the old version?

Quit the old copy from its tray menu, extract the entire **Portable.zip** into a new folder and run the versioned EXE there. Check the title bar and any pinned shortcuts. GitHub’s automatic source archives contain the public documentation. The Windows executable is in the [portable release](https://github.com/contraplays/Spatial-Bridge/releases).

---

Still stuck? [Check support options](SUPPORT.md). GitHub issues are public. Leave out private logs, account details, recordings and serial numbers.
