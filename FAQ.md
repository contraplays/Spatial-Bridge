# Spatial Bridge FAQ

Spatial Bridge for Windows · [Installation guide](README.txt) · [Troubleshooting and support](SUPPORT.md) · [Releases](https://github.com/contraplays/Spatial-Bridge/releases)

| Tab | Jump to a control |
|---|---|
| [Overview](#overview) | [Listening environment](#listening-environment) · [Tracking source](#tracking-source) · [Quest and Virtual Desktop](#how-do-i-use-quest-head-tracking-in-a-flat-screen-game-with-virtual-desktop) · [Recenter](#recenter) · [Audio routing](#audio-routing) · [Start audio](#start-audio) |
| [Speakers](#speakers) | [5.1 and 7.1](#51-and-71) · [Speaker position](#speaker-position) |
| [Sound](#sound) | [Equalizer](#equalizer) · [Presets](#presets) · [Playback](#playback) |
| [Calibration](#calibration) | [Live orientation](#live-orientation) · [Guided calibration](#guided-calibration) |
| [Settings](#settings) | [Head tracking](#head-tracking) · [Forward to OpenTrack](#forward-to-opentrack) · [Check for updates](#check-for-updates) · [Start at sign-in](#start-at-sign-in) · [Audio devices](#audio-devices) · [Reset notices](#reset-notices) · [Quit Spatial Bridge](#quit-spatial-bridge) |

## Overview

**Quick setup** — Select a listening environment, choose **Static** and run **Test speakers** at low volume. End the test, configure [Audio routing](#audio-routing) and select a [Tracking source](#tracking-source) before starting live playback.

<a name="listening-environments"></a>

### Listening environment

#### Which listening environment should I choose?

Select the listening environment that matches your audio output, including when using a VR headset.

- **Headphones** — Recommended for stereo headphones and flat-screen gaming in Virtual Desktop. Start with **Standard** or select **Spatial Audio Output** to use Windows Spatial Sound.
- **Home Theater** — Designed for physical surround speakers and soundbars that accept 5.1 or 7.1 audio.

#### Headphones

##### Standard (Recommended)

Transforms ordinary stereo headphones into a head-tracked virtual surround sound system.

Spatial Bridge renders stereo, 5.1 and 7.1 audio through individually positioned virtual speakers. The binaural headphone mix preserves center dialogue, directional surround effects and dedicated subwoofer content when present in the source.

As you turn your head, the virtual speakers maintain their positions in three-dimensional space, recreating the experience of listening to physical speakers in a room.

**Setup** — Select a stereo output at **48 kHz**. Disable Windows Spatial Sound and additional headphone surround effects. No separate spatial audio software or license is required.

##### Spatial Audio Output

Extends head-tracked spatial audio to compatible Windows spatial audio renderers.

Spatial Bridge calculates the position of each virtual speaker relative to your head and sends the audio and its position to the selected Windows renderer. The renderer creates the final headphone mix.

**Setup** — Enable **Spatial Sound** on the headphone output in Windows before starting audio. If playback is delayed or fails to start, disable Spatial Sound and select **Standard**.

##### Built-in Surround Processing (Experimental)

Enables head-tracked surround playback through compatible headphones and external audio processors with their own surround processing.

Spatial Bridge rotates the soundstage horizontally and delivers discrete 5.1 or 7.1 PCM audio channels to the receiving device for final surround virtualization.

**Setup** — Check that Windows offers a 5.1 or 7.1 speaker layout for the playback device. Some headsets advertised as virtual 7.1 expose only a stereo output. In that case, use **Standard** or **Spatial Audio Output**.

#### Home Theater

##### Dynamic Surround (Early Development)

Transforms an existing physical surround sound system into a head-tracked listening environment.

Spatial Bridge dynamically redistributes audio across your physical speakers as you turn your head, preserving discrete surround playback and dedicated subwoofer effects.

For example, when you turn your head 90 degrees to the right, dialogue originally assigned to the center speaker moves toward the right surround speaker, keeping it in front of you as you face the new direction.

This mode is designed for seated VR experiences, watching movies in VR and using racing or flight simulators with physical surround speakers.

**Setup** — Match the Windows speaker layout to your room. Under **Speakers**, set each speaker’s angle relative to your seat. Use your receiver’s calibration tools to adjust distance and volume.

#### Listening mode comparison

All four modes accept stereo, 5.1 and 7.1 audio.

| Mode | Surround processing | Tracked movements |
|---|---|---|
| Standard | Spatial Bridge | Turning, nodding and tilting |
| Spatial Audio Output | Windows Spatial Sound | Turning, nodding and tilting |
| Built-in Surround Processing | Your headset or audio device | Turning left or right |
| Home Theater | Spatial Bridge distributes audio across physical speakers | Turning left or right |

<a name="headsets-and-vr"></a>

### Tracking source

<a name="do-i-need-special-headphones-why-is-my-maxwell-playing-audio-without-tracking"></a>

#### Do I need special headphones?

No. **Standard** supports any stereo headphones. A compatible headset’s built-in motion sensor or a separate tracking device provides head orientation. Select **Static** for playback without head tracking.

#### Built-in headset tracking

Uses the motion sensor in a supported headset to track head movements directly. Select your headset under **Overview → Tracking source** and complete [Guided calibration](#guided-calibration).

<a name="why-can-i-hear-audio-through-my-headphones-but-head-tracking-isnt-working"></a>

#### Why do I hear sound but get no head tracking?

Audio playback and motion tracking use separate inputs. Under **Overview → Tracking source**, select your tracker and turn your head. The **Yaw** reading should change.

If it stays still, open [Calibration](#calibration). Some headsets play music over Bluetooth but need a USB cable or wireless dongle for tracking.

#### Android Head Tracker (Bluetooth) — Experimental

Uses a compatible Bluetooth headset’s motion sensor to track head movements directly in Windows. You don’t need an Android phone.

Pair your headset in Windows and choose **Overview → Tracking source → Android Head Tracker (Bluetooth)**. Leave audio stopped. Once connected, face the screen and press **Alt+C**. Turn, nod and tilt to check **Yaw**, **Pitch** and **Roll**.

##### Why can I hear Bluetooth audio while Spatial Bridge is still searching?

Windows can play audio from a headset without giving apps access to its motion sensor. This experimental mode requires the Android Head Tracker 1.x sensor layout. Individual models haven’t been verified yet.

Wake your headset, close other tracking apps and reconnect it. If you have several trackers connected, disconnect the others. Spatial Bridge selects the first compatible sensor it finds.

#### OpenTrack

Extends head-tracking compatibility to webcams, infrared trackers, smartphones and other devices supported by [OpenTrack](https://github.com/opentrack/opentrack).

Spatial Bridge receives head orientation from OpenTrack and adjusts the soundstage to match your movements.

##### How do I use OpenTrack as a tracking source?

For both applications running on the same PC, use the following settings.

1. In Spatial Bridge, choose **Overview → Tracking source → OpenTrack**.
2. In OpenTrack, select your tracker as **Input** and **UDP over network** as **Output**.
3. Set the address to `127.0.0.1` and the port to `4243`. Press **Start** and turn your head to check that **Yaw** changes in Spatial Bridge.

<a name="can-i-use-these-modes-without-head-tracking"></a>

#### Static

Provides a fixed soundstage without head tracking.

Designed for conventional surround playback, speaker calibration, audio comparisons and applications that already manage their own spatial audio positioning.

#### SteamVR Direct

Provides real-time head tracking through compatible VR headsets connected to SteamVR.

Spatial Bridge reads headset orientation directly from SteamVR for flat-screen gaming on virtual monitors, movies in VR and seated simulations.

<a name="how-do-i-use-a-quest-3-without-opentrack"></a>

#### How do I use Quest head tracking in a flat-screen game with Virtual Desktop?

Use [Virtual Desktop](https://www.vrdesktop.net/) to display a Windows game on a virtual monitor while **SteamVR Direct** tracks your Quest headset.

##### 1. Check tracking on the virtual monitor

1. Connect your Quest to the Windows PC through Virtual Desktop and its Streamer app. Start **SteamVR** and wait for the environment to load. Double-tap the left controller button to go back to the desktop.
2. In Spatial Bridge, choose **Overview → Tracking source → SteamVR Direct**. Leave audio stopped for this check. Face the center of your virtual monitor and press **Alt+C**. Turn right and nod. Verify that **Yaw** and **Pitch** still change on Spatial Bridge’s **Overview**.

Changes in both readings confirm that Spatial Bridge is receiving live head movements from SteamVR. Audio processing can now begin.

**Recommended output** — Headphones connected to your PC. Virtual Desktop Audio can send unprocessed game audio directly to your Quest. Select your headphones as **Output** in Spatial Bridge.

##### 2. Add immersive audio

1. In Windows Volume Mixer, route the game to **CABLE Input**. In Spatial Bridge, select **Loopback / CABLE Input** as the input. Use 48 kHz and disable effects on the virtual cable.
2. Select **Headphones → Standard** and choose your headphones as **Output**. If you use Windows Spatial Sound, choose **Spatial Audio Output**.
3. Start audio at low volume. Keep the game camera still and turn your head to check the soundstage.

See [Audio routing](#audio-routing) if the game is silent.

**Optional camera control.** To send your headset’s pitch and yaw to a camera mod or another program, keep **SteamVR Direct** selected and follow [Forward to OpenTrack](#forward-to-opentrack).

#### Why does the sound seem to turn twice in VR?

Some games rotate the soundstage with the camera. Applying head tracking a second time can exaggerate the movement. Compare **Static** and **SteamVR Direct** near a stationary sound source. Use **Static** if the game already maintains the correct direction.

<a name="opentrack-and-recentering"></a>

### Recenter

#### How do I make the screen the center again?

**Recenter** sets your current head orientation as the forward reference for the selected axes. Face the center of your screen and select **Recenter** or press **Alt+C**. Choose which movements to reset under [Recenter axes](#recenter-axes).

<a name="why-does-spatial-bridge-show-0-yaw-while-opentrack-game-data-still-shows-40"></a>

#### Why is my camera still off-center after I press Recenter?

If you’re forwarding to OpenTrack, face forward and check **Yaw** in **Raw tracker data**. If it reads 0°, Spatial Bridge sent the correct angle. OpenTrack may be applying its own center to **Game data**.

To let Spatial Bridge handle centering, try these steps in a copy of your OpenTrack profile.

1. Stop tracking in OpenTrack. Under **Options → Shortcuts**, set **Centering method** to **Disabled** and uncheck **Center at startup**.
2. Under **Options → Output**, set **Custom center pose** values to zero. Save and restart tracking.
3. Face forward, press **Alt+C** and check **Game data** again.

If **Raw tracker data** doesn’t move, check [Forward to OpenTrack](#forward-to-opentrack). If both readings are near zero but the camera is still off-center, check the game’s own camera settings.

### Audio routing

#### What should I select for Input and Output?

**Input** selects the audio Spatial Bridge processes. **Output** selects the headphones, receiver or sound system that plays the result.

For a game or music app using VB-CABLE, configure the devices in this order.

1. In **Windows Volume Mixer**, select **CABLE Input** as the output for your game or music app.
2. In **Overview → Audio routing**, choose **Loopback / CABLE Input** as **Input**.
3. Choose your headphones or HDMI receiver as **Output**. Start at low volume and select **Start audio**.

If you haven’t set up a virtual audio cable yet, follow the [installation guide](README.txt).

<a name="test-speakers-works-but-my-game-or-music-is-silent-where-do-i-look-first"></a>

#### Why can I hear the speaker test but not my game or music?

**Test speakers** checks the output independently of the game or music app. To check live audio, end the test, select **Start audio** at low volume and begin playback.

1. **No movement on the Windows CABLE Input meter?** Check the [routing steps](#audio-routing), unmute the app and restart it if needed.
2. **Windows shows sound but the Spatial Bridge meters stay still?** Set both ends of the cable to **48 kHz** with the same channel count. Disable audio enhancements and spatial sound on both ends. Leave **Listen to this device** off. If needed, try **Recording / CABLE Output** as the input.
3. **Spatial Bridge meters move but you hear nothing?** Check your output device and volume. If your device is missing, select **Settings → Rescan devices**.

#### Why does HDMI crackle only during live playback?

Check that your audio input and output use the same sample rate. We recommend **48,000 Hz (48 kHz)** on both devices, including both ends of your virtual audio cable.

**24-bit, 48,000 Hz (Studio Quality)** is recommended for both input and output where supported. Matching sample rates is more important than matching bit depth.

### Start audio

<a name="multiplayer-games-and-anti-cheat-compatibility"></a>

<a name="why-does-spatial-bridge-warn-about-multiplayer-games"></a>

#### Why does Spatial Bridge display a multiplayer warning?

Spatial Bridge uses audio from Windows and movement from your head tracker to adjust where you hear sounds as you turn. It works outside the game, without modifying game files or accessing game memory.

Compatibility with individual games and their anti-cheat systems has not been independently verified. The use of third-party applications is subject to each publisher’s respective policies and Terms of Service.

**Spatial Bridge is provided “as is,” without any guarantee of compatibility.** You use it at your own risk and are responsible for following the rules of your game and platform. Those rules may carry penalties, including account suspension or a permanent ban. See the [End User License Agreement](EULA.txt) for the full terms.

**We recommend quitting Spatial Bridge before playing multiplayer games or games with anti-cheat protection.** If the app is running in the Windows system tray, open its menu and select **Quit**.

#### What do game publishers say about third-party applications?

| Publisher | Games | Official policy |
|---|---|---|
| Bungie | Destiny 2, Marathon | [Account Restrictions and Banning Policies](https://safety.bungie.net/hc/en-us/articles/42308518654100-Bungie-Game-Account-Restrictions-and-Banning-Policies) |
| Electronic Arts | Apex Legends | [Play by the Rules](https://help.ea.com/en/articles/apex-legends/play-by-the-rules/) |
| Activision | Call of Duty, Modern Warfare, Warzone | [Security and Enforcement Policy](https://support.activision.com/articles/call-of-duty-security-and-enforcement-policy) |
| Embark Studios | ARC Raiders | [Ban and Enforcement Policy](https://id.embark.games/arc-raiders/support/faq/161-ban-and-enforcement-policy) |
| Epic Games | Fortnite | [Third-Party Software Policy](https://www.epicgames.com/help/c-34254770/c-40491939/a15028164?lang=en-US) |

These policies describe each publisher’s rules. They do not indicate approval of Spatial Bridge.

<a name="speakers-and-surround"></a>

## Speakers

### 5.1 and 7.1

#### Does 7.1 input mean the game is sending surround? What happens to center and LFE?

A **7.1** input supports eight channels, but the game may still be sending stereo audio. Select **5.1** or **7.1** in both the game and Windows, then check the individual speaker meters during playback.

The **center** channel typically carries dialogue. The **low-frequency effects (LFE)** channel carries dedicated bass effects. **Standard** includes both in the headphone mix when available. **Home Theater** preserves a separate subwoofer channel. If the subwoofer is quiet, check your receiver’s bass settings.

### Speaker position

<a name="why-does-speakers-show-only-angle-where-are-elevation-distance-and-trim"></a>

#### Why are some speaker adjustments unavailable?

Available controls depend on whether Spatial Bridge is positioning virtual speakers or routing audio to physical speakers.

- **Standard** and **Spatial Audio Output** allow you to adjust each virtual speaker’s direction (azimuth), height (elevation), distance and volume (trim).
- **Built-in Surround Processing** and **Home Theater** allow you to adjust speaker angles to match your listening environment. Distance, volume and other calibration settings should be managed through your headset’s surround processor, AV receiver or sound system.

Physical speakers should be calibrated using your equipment’s own calibration tools.

#### Why does my home theater play mostly through the center?

Choose **Static** as your tracking source and run **Test speakers** at low volume. If sounds come from the wrong places, select the correct HDMI device in Windows and check that its speaker layout matches your room.

If the test sounds right, check [whether your game is sending surround sound](#51-and-71). To test a right turn, play the center test sound and select **+90°**. With the default 7.1 layout, you should hear it on your right. With 5.1, you may hear it between the front right and right surround speakers. Select **Live** when you finish.

## Sound

### Equalizer

#### How do I adjust the sound without changing the speaker positions?

Choose your output on **Overview**, then open **Sound**. The gray curve previews your settings. Select **Enable** to hear them. You can switch effects off at any time while head tracking stays active.

In **Graphic**, drag a dot up or down to adjust one of ten fixed bands. In **Parametric**, drag sideways to change frequency. A higher **Q** narrows the range you adjust.

If boosting a band causes distortion, lower **Preamp**. The optional **Peak limiter** reduces all channels together to preserve their balance.

### Presets

#### Can I keep different settings for headphones and speakers?

Each Windows output has three slots, **A**, **B** and **C**. Choose a slot before editing. Spatial Bridge saves your changes automatically for that output.

**Export** saves one slot as a `.sbeq` file. **Import** replaces the selected slot after confirmation. Imported effects start off so you can check the settings before enabling them.

### Playback

#### Why does direct playback sound different? Should I enable another spatial effect?

**Standard** recreates the effect of listening to speakers positioned around you. Additional surround effects can process the same audio twice and alter its direction or tone.

For a direct comparison with stereo music, disable **Early reflections** under **Speakers** and enable **Sound → Stereo bypass**. This applies only to stereo sources in Standard mode. Turn **Effects** off as well to compare without EQ.

If you want Windows to handle spatial sound, choose **Spatial Audio Output** instead. Leave effects off on both ends of the virtual cable in every mode.

## Calibration

### Live orientation

#### How do I check that my tracker is working?

**Live orientation** displays head movements in real time, even when audio is stopped. Select a tracker under **Overview → Tracking source**, open **Calibration** and compare each movement with the corresponding reading.

| Move your head | Watch this reading |
|---|---|
| Turn left and right | Yaw |
| Nod up and down | Pitch |
| Tilt one ear toward your shoulder | Roll |

### Guided calibration

<a name="how-do-i-calibrate-the-audeze-maxwell-2-anc"></a>

#### How do I calibrate a headset with a built-in motion sensor?

Select your headset under **Overview → Tracking source**. If your dongle has a PC mode, select it. For a wired connection, use a USB data cable. Close other apps using the sensor.

If **Guided calibration** asks you to nod, follow these steps.

1. Face the screen, hold still and select **Begin calibration**.
2. Nod down slowly about 20°, then return to center and pause.
3. Check that the readings follow your movements and select **Finish**.

If you only need left and right turns, select **Use yaw only** to skip the nod.

#### What should I do if Calibration says “Waiting for OpenTrack”?

Check the [OpenTrack input setup](#how-do-i-use-opentrack-as-a-tracking-source). Make sure OpenTrack is running and sending to port **4243**. Once the readings move, face forward and select **Recenter**.

#### How do I set a fixed front direction with SteamVR Direct?

Start SteamVR and put on the headset. Once **Calibration** shows that Spatial Bridge is receiving headset orientation, face your virtual screen and press **Alt+C**. Turn off [Auto-center](#head-tracking) to keep that direction fixed.

If the readings stay still, check that SteamVR sees your headset. Make sure you extracted the entire download into one folder. After reconnecting, face forward and recenter again.

## Settings

### Head tracking

#### Auto-center

Automatically compensates for gradual orientation drift during extended listening sessions.

In **Headphones** mode, holding a relatively stable head position in any direction for 10 seconds starts a gradual correction. Spatial Bridge returns the selected axes to center over 2.5 seconds. Head movement interrupts the correction. Auto-center also works when audio is stopped.

<a name="why-did-my-view-drift-or-move-back-to-center-while-i-was-looking-sideways"></a>

#### Why does my view move back to center when I look sideways?

Auto-center can interpret a prolonged sideways glance as a new forward direction. Disable **Auto-center** to maintain a fixed reference during VR sessions or extended turns.

#### Recenter axes

Determines which movements reset during manual and automatic centering.

Select **Yaw** for left and right turns, **Pitch** for nodding and **Roll** for sideways tilt. To correct horizontal drift while preserving pitch and roll, leave only **Yaw** selected. The same selection applies to **Recenter** and **Alt+C**.

### Forward to OpenTrack

Extends Spatial Bridge’s tracking capabilities to compatible games, camera mods and external applications.

Spatial Bridge sends the same head orientation to its spatial audio engine and OpenTrack, allowing a single tracking device to control both audio positioning and camera movement.

#### Can I use tracking without starting audio?

Yes. Audio processing is optional. Leave audio stopped and enable forwarding to use Spatial Bridge exclusively for head tracking. A virtual audio cable is unnecessary for camera control alone.

<a name="which-direction-should-i-send-tracking-data"></a>

<a name="3-optionally-send-pitch-and-yaw-to-a-camera-mod-or-another-program"></a>

#### How do I forward head movements to a camera mod or another program?

1. In Spatial Bridge, select **SteamVR Direct**, **Android Head Tracker (Bluetooth)** or a supported headset under **Overview → Tracking source**.
2. In OpenTrack, choose **UDP over network** as **Input** and set the port to **4242**. Choose the **Output** your game or mod requires, then press **Start**.
3. In Spatial Bridge, open **Settings**. For the same PC, leave **Destination** at `127.0.0.1:4242`. Turn on **Forward to OpenTrack**.
4. Turn your head and check that **Raw tracker data** changes in OpenTrack. Use **Mapping** to adjust camera sensitivity. If the camera is off-center, see [Recenter](#recenter).

For a camera that only pans and tilts, open **Options → Output → Axis assignment** in OpenTrack. Keep **Yaw** and **Pitch** enabled and disable **Roll**. This leaves headphone tracking unchanged.

Forwarding starts off each time you launch Spatial Bridge. It’s unavailable when **Tracking source** is **OpenTrack** or **Static**. For a second PC, use only a trusted local network. Enter that PC’s address and port in **Destination**, save, then turn forwarding back on.

Use camera control with compatible offline games. See the [multiplayer warning](#why-does-spatial-bridge-display-a-multiplayer-warning).

<a name="updates-and-startup"></a>

### Check for updates

Checks GitHub for newer portable versions, including release candidates, when you select **Check for updates** in Settings.

If a newer version is available, select **Release notes** to review the changes or **Download update** to open the ZIP download in your browser. Spatial Bridge never installs updates automatically. Audio and tracking remain available offline.

### Start at sign-in

Launches Spatial Bridge when you sign in to Windows. Audio and forwarding remain off until you start them.

#### Can I keep settings beside the app?

Quit Spatial Bridge and create an empty file named `portable.ini` beside the executable. On the next launch, the app uses a separate **Data** folder and disables **Start at sign-in**. Disable any existing sign-in entry before switching. Remove the marker while the app is closed to return to your original settings.

#### Do my settings survive a restart? Why is tracking still active after Stop audio?

Spatial Bridge saves your preferences between sessions. **Stop audio** ends playback while head tracking remains available for camera control. Turn off **Forward to OpenTrack** to stop sending head movements.

**Tray** or **Esc** keeps the current session running in the background. **Quit Spatial Bridge** or the window’s **X** closes the application.

### Audio devices

Use **Windows Sound** to check your devices and **Rescan devices** to refresh the list. Choose **Input** and **Output** under [Overview → Audio routing](#audio-routing).

### Reset notices

Select **Reset notices** to see previously dismissed messages again, including the [multiplayer warning](#why-does-spatial-bridge-display-a-multiplayer-warning) the next time you start audio.

### Quit Spatial Bridge

#### I downloaded an update. Why do I still see the old version?

An older copy may still be running in the Windows system tray, or a shortcut may point to the previous folder.

1. Quit the running copy from the system tray.
2. Extract the entire **Portable.zip** from [Releases](https://github.com/contraplays/Spatial-Bridge/releases) into a new folder.
3. Launch Spatial Bridge from that folder, confirm the version in the title bar and update any pinned shortcuts.

---

Still stuck? [Check support options](SUPPORT.md). GitHub issues are public. Leave out private logs, account details, recordings and serial numbers.
