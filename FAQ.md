# Spatial Bridge FAQ

Spatial Bridge for Windows · [Installation guide](README.txt) · [Troubleshooting and support](SUPPORT.md) · [Releases](https://github.com/contraplays/Spatial-Bridge/releases)

| Tab | Jump to a control |
|---|---|
| [Overview](#overview) | [Listening environment](#listening-environment) · [Tracking source](#tracking-source) · [Quest and Virtual Desktop](#how-do-i-use-quest-head-tracking-in-a-flat-screen-game-with-virtual-desktop) · [Recenter](#recenter) · [Audio routing](#audio-routing) · [Start audio](#start-audio) |
| [Speakers](#speakers) | [5.1 and 7.1](#51-and-71) · [Speaker position](#speaker-position) |
| [Calibration](#calibration) | [Live orientation](#live-orientation) · [Guided calibration](#guided-calibration) |
| [Settings](#settings) | [Head tracking](#head-tracking) · [Forward to OpenTrack](#forward-to-opentrack) · [Playback](#playback) · [Start at sign-in](#start-at-sign-in) · [Audio devices](#audio-devices) · [Reset notices](#reset-notices) · [Quit Spatial Bridge](#quit-spatial-bridge) |

## Overview

**First time here?** Choose your [listening environment](#listening-environment), select **Static** and try **Test speakers** at low volume. Once you hear the test, [connect your game or music](#audio-routing) and [choose a tracker](#tracking-source).

<a name="listening-environments"></a>

### Listening environment

#### Which listening environment should I choose?

Choose the device you’ll listen through, even if you’re wearing a VR headset.

- **Headphones** — Start with **Standard** for any pair of stereo headphones.
- **Home Theater** — Choose this for physical surround speakers or a soundbar that accepts 5.1 or 7.1 audio.

#### Headphones

##### Standard (Recommended)

Spatial Bridge makes your headphones sound like speakers placed around you. With head tracking on, turn to the right and a voice from the screen will sound like it’s coming from your left.

Choose a stereo output at **48 kHz**. Turn off Windows Spatial Sound and any extra surround effects on your headphones. You don’t need a separate spatial audio app or license.

##### Spatial Audio Output

Choose this if you want to keep using Windows Spatial Sound. Spatial Bridge tells Windows where each sound belongs as you move your head. Windows creates the headphone mix.

Turn on **Spatial Sound** for your headphones in Windows before starting audio. If you hear a delay or the sound doesn’t start, try **Standard** with Spatial Sound off.

##### Built-in Surround Processing (Experimental)

Spatial Bridge rotates the soundstage horizontally and sends discrete 5.1 or 7.1 PCM channels to a compatible headset or USB audio processor. The receiving device handles the final surround virtualization.

**Setup:** Check that Windows offers a 5.1 or 7.1 speaker layout for the playback device. Some headsets advertised as virtual 7.1 expose only a stereo output. In that case, use **Standard** or **Spatial Audio Output**.

#### Home Theater

##### Dynamic Surround (Early Development)

Use this for seated VR, movies or simulators when you listen through physical surround speakers. As you turn, Spatial Bridge shifts the sound between speakers. For example, turn 90° to the right and dialogue moves toward the speaker you’re now facing.

Match the Windows speaker layout to your room. In **Speakers**, set each speaker’s angle as seen from your seat. Use your receiver to adjust distance and volume.

#### Listening mode comparison

All four modes accept stereo, 5.1 and 7.1 audio.

| Mode | Who creates the surround effect? | Which movements affect sound? |
|---|---|---|
| Standard | Spatial Bridge | Turning, nodding and tilting |
| Spatial Audio Output | Windows Spatial Sound | Turning, nodding and tilting |
| Built-in Surround Processing | Your headset or audio device | Turning left or right |
| Home Theater | Your physical speakers | Turning left or right |

<a name="headsets-and-vr"></a>

### Tracking source

<a name="do-i-need-special-headphones-why-is-my-maxwell-playing-audio-without-tracking"></a>

#### Do I need special headphones?

**Standard** works with any stereo headphones. You can use a supported headset’s built-in motion sensor or a separate tracker. Choose **Static** to listen without head tracking.

<a name="why-can-i-hear-audio-through-my-headphones-but-head-tracking-isnt-working"></a>

#### Why do I hear sound but get no head tracking?

Playing audio doesn’t automatically turn on tracking. Under **Overview → Tracking source**, select your tracker and turn your head. The **Yaw** reading should change.

If it stays still, open [Calibration](#calibration). Some headsets play music over Bluetooth but need a USB cable or wireless dongle for tracking.

#### How do I use OpenTrack as a tracking source?

If you use a webcam or another tracker through [OpenTrack](https://github.com/opentrack/opentrack), set up both apps on the same PC.

1. In Spatial Bridge, choose **Overview → Tracking source → OpenTrack**.
2. In OpenTrack, select your tracker as **Input** and **UDP over network** as **Output**.
3. Set the address to `127.0.0.1` and the port to `4243`. Press **Start** and turn your head to check that **Yaw** changes in Spatial Bridge.

#### Can I use these modes without head tracking?

Yes. Choose **Static** to keep the soundstage fixed. Try it when testing speakers or when a game already adjusts the sound as you turn.

<a name="how-do-i-use-a-quest-3-without-opentrack"></a>

#### How do I use Quest head tracking in a flat-screen game with Virtual Desktop?

Spatial Bridge reads your Quest 3’s head movements directly from SteamVR while you play on a virtual monitor in [Virtual Desktop](https://www.vrdesktop.net/).

##### 1. Check tracking on the virtual monitor

1. Connect your Quest to the Windows PC through Virtual Desktop and its Streamer app. Start **SteamVR** and wait for the environment to load. Double-tap the left controller button to go back to the desktop.
2. In Spatial Bridge, choose **Overview → Tracking source → SteamVR Direct**. Leave audio stopped for this check. Face the center of your virtual monitor and press **Alt+C**. Turn right and nod. Verify that **Yaw** and **Pitch** still change on Spatial Bridge’s **Overview**.

If both numbers change, Spatial Bridge is receiving your head movements from SteamVR. You’re ready to start audio.

**We recommend headphones connected to your PC.** Virtual Desktop Audio can send the game’s sound straight to your Quest before Spatial Bridge processes it. Select your headphones as **Output** in Spatial Bridge.

##### 2. Add immersive audio

1. In Windows Volume Mixer, route the game to **CABLE Input**. In Spatial Bridge, select **Loopback / CABLE Input** as the input. Use 48 kHz and disable effects on the virtual cable.
2. Select **Headphones → Standard** and choose your headphones as **Output**. If you use Windows Spatial Sound, choose **Spatial Audio Output**.
3. Start audio at low volume. Keep the game camera still and turn your head to check the soundstage.

See [Audio routing](#audio-routing) if the game is silent.

**Optional camera control.** To send your headset’s pitch and yaw to a camera mod or another program, keep **SteamVR Direct** selected and follow [Forward to OpenTrack](#forward-to-opentrack).

#### Why does the sound seem to turn twice in VR?

Some games already move sounds when the camera turns. Stand still near a steady sound and compare **Static** with **SteamVR Direct**. If the sound stays in the right place with **Static**, use it for that game.

<a name="opentrack-and-recentering"></a>

### Recenter

#### How do I make the screen the center again?

Face the middle of your screen and select **Recenter** or press **Alt+C**. If you also want to reset nodding or tilting, check **Pitch** and **Roll** under **Settings → Head tracking → Recenter axes**.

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

**Input** is where Spatial Bridge picks up sound. **Output** is where you listen. If you use VB-CABLE, set up the audio path like this.

1. In **Windows Volume Mixer**, select **CABLE Input** as the output for your game or music app.
2. In **Overview → Audio routing**, choose **Loopback / CABLE Input** as **Input**.
3. Choose your headphones or HDMI receiver as **Output**. Start at low volume and select **Start audio**.

If you haven’t set up a virtual audio cable yet, follow the [installation guide](README.txt).

<a name="test-speakers-works-but-my-game-or-music-is-silent-where-do-i-look-first"></a>

#### Why can I hear the speaker test but not my game or music?

**Test speakers** plays its own sound. To check the game’s audio, end the test, select **Start audio** at low volume and play music or a game.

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

Spatial Bridge processes audio that Windows has already received from your game and uses your tracker to measure how you move your head. It does this outside the game, without modifying game files or accessing game memory.

Each publisher decides which third-party applications it allows. Anti-cheat systems can also block otherwise legitimate software for security or compatibility reasons. We haven’t verified how individual games and their anti-cheat systems handle Spatial Bridge, so we can’t rule out a block, account suspension or permanent ban.

**We recommend quitting Spatial Bridge before playing multiplayer games or games with anti-cheat protection.** If the app is running in the Windows system tray, open its menu and select **Quit**.

#### Is Spatial Bridge considered cheating software?

Spatial Bridge uses sound from Windows and movement from your tracker. It doesn’t change game files or read game memory. Only the game publisher can tell you whether your setup is allowed.

#### How is Spatial Bridge different from other audio applications?

Spatial Bridge adjusts where you hear sounds as you move your head. For example, a voice can stay near your virtual screen when you turn to look away.

#### What do game publishers say about third-party applications?

| Publisher | Games | Official policy |
|---|---|---|
| Bungie | Destiny 2, Marathon | [Account Restrictions and Banning Policies](https://safety.bungie.net/hc/en-us/articles/42308518654100-Bungie-Game-Account-Restrictions-and-Banning-Policies) |
| Electronic Arts | Apex Legends | [Play by the Rules](https://help.ea.com/en/articles/apex-legends/play-by-the-rules/) |
| Activision | Call of Duty, Modern Warfare, Warzone | [Security and Enforcement Policy](https://support.activision.com/articles/call-of-duty-security-and-enforcement-policy) |
| Embark Studios | ARC Raiders | [Ban and Enforcement Policy](https://id.embark.games/arc-raiders/support/faq/161-ban-and-enforcement-policy) |
| Epic Games | Fortnite | [Third-Party Software Policy](https://www.epicgames.com/help/c-34254770/c-40491939/a15028164?lang=en-US) |

These links explain each publisher’s rules. They don’t indicate approval of Spatial Bridge.

#### Does OpenTrack forwarding change the risk?

It can. If you forward head movements to control a game camera, the game’s rules for camera tools and mods may also apply.

#### Can you guarantee I will not receive an account ban?

**No.** Use Spatial Bridge at your own risk. You’re responsible for following the rules of your game and platform. See the [End User License Agreement](EULA.txt) for the full terms.

<a name="speakers-and-surround"></a>

## Speakers

### 5.1 and 7.1

#### Does 7.1 input mean the game is sending surround? What happens to center and LFE?

No. **7.1** tells you how many channels the device can carry. The game might still be sending stereo. Choose **5.1** or **7.1** in both the game and Windows, then watch the individual speaker meters during play.

The **center** channel often carries dialogue. **LFE** carries low bass effects. **Standard** includes both in your headphone mix when the game supplies them. **Home Theater** keeps a separate subwoofer channel. If the subwoofer is quiet, check the bass settings on your receiver.

### Speaker position

#### Why does Speakers show only Angle? Where are elevation, distance and trim?

The controls depend on your listening mode.

- **Standard** and **Spatial Audio Output** let you change a virtual speaker’s direction (**azimuth**), height (**elevation**), distance and volume (**trim**).
- **Built-in Surround Processing** and **Home Theater** let you adjust **Angle**, the direction of each speaker to your left or right.

For all four controls, choose **Overview → Headphones → Standard**, then reopen **Speakers**.

#### Why does my home theater play mostly through the center?

Choose **Static** as your tracking source and run **Test speakers** at low volume. If sounds come from the wrong places, select the correct HDMI device in Windows and check that its speaker layout matches your room.

If the test sounds right, check [whether your game is sending surround sound](#51-and-71). To test a right turn, play the center test sound and select **+90°**. With the default 7.1 layout, you should hear it on your right. With 5.1, you may hear it between the front right and right surround speakers. Select **Live** when you finish.

## Calibration

### Live orientation

#### How do I check that my tracker is working?

Choose a tracker under **Overview → Tracking source** and open **Calibration**. You can leave audio stopped.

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

<a name="why-did-my-view-drift-or-move-back-to-center-while-i-was-looking-sideways"></a>

#### Why does my view move back to center when I look sideways?

With **Auto-center** on in Headphones mode, holding any direction steady for 10 seconds makes it your new center. The adjustment takes 2.5 seconds. Turning interrupts it. This also works when audio is stopped.

Turn **Auto-center** off if you often look sideways for a while, especially in VR. To correct only left or right drift, leave just **Yaw** checked under **Recenter axes**. The same choices apply to **Recenter** and **Alt+C**.

### Forward to OpenTrack

#### Can I use tracking without starting audio?

Yes. Leave audio stopped and follow the steps below. You don’t need a virtual audio cable for camera control alone.

<a name="which-direction-should-i-send-tracking-data"></a>

<a name="3-optionally-send-pitch-and-yaw-to-a-camera-mod-or-another-program"></a>

#### How do I forward head movements to a camera mod or another program?

1. In Spatial Bridge, select **SteamVR Direct** or a supported headset under **Overview → Tracking source**.
2. In OpenTrack, choose **UDP over network** as **Input** and set the port to **4242**. Choose the **Output** your game or mod requires, then press **Start**.
3. In Spatial Bridge, open **Settings**. For the same PC, leave **Destination** at `127.0.0.1:4242`. Turn on **Forward to OpenTrack**.
4. Turn your head and check that **Raw tracker data** changes in OpenTrack. Use **Mapping** to adjust camera sensitivity. If the camera is off-center, see [Recenter](#recenter).

For a camera that only pans and tilts, open **Options → Output → Axis assignment** in OpenTrack. Keep **Yaw** and **Pitch** enabled and disable **Roll**. This leaves headphone tracking unchanged.

Forwarding starts off each time you launch Spatial Bridge. It’s unavailable when **Tracking source** is **OpenTrack** or **Static**. For a second PC, use only a trusted local network. Enter that PC’s address and port in **Destination**, save, then turn forwarding back on.

Use camera control with compatible offline games. See the [multiplayer warning](#why-does-spatial-bridge-display-a-multiplayer-warning).

### Playback

#### Why does direct playback sound different? Should I enable another spatial effect?

**Standard** makes your headphones sound like speakers around you. Leave extra surround effects off so the sound isn’t processed twice. To compare with ordinary stereo music, turn off **Early reflections** under **Speakers** and try **Settings → Stereo bypass**. Bypass only affects stereo sources.

If you want Windows to handle spatial sound, choose **Spatial Audio Output** instead. Leave effects off on both ends of the virtual cable in every mode.

<a name="updates-and-startup"></a>

### Start at sign-in

#### Do my settings survive a restart? Why is tracking still active after Stop audio?

Yes. Spatial Bridge saves your preferences. Audio and forwarding start off each time you launch the app, including at Windows sign-in.

**Stop audio** stops playback. Tracking can continue for camera control. Turn off **Forward to OpenTrack** to stop sending head movements. **Tray** or **Esc** keeps the session running in the background. To exit, select **Quit Spatial Bridge** or close the window with **X**.

### Audio devices

Use **Windows Sound** to check your devices and **Rescan devices** to refresh the list. Choose **Input** and **Output** under [Overview → Audio routing](#audio-routing).

### Reset notices

Select **Reset notices** to see previously dismissed messages again, including the [multiplayer warning](#why-does-spatial-bridge-display-a-multiplayer-warning) the next time you start audio.

### Quit Spatial Bridge

#### I downloaded an update. Why do I still see the old version?

Quit the old copy from the Windows system tray. Download the **Portable.zip** file from [Releases](https://github.com/contraplays/Spatial-Bridge/releases), extract the whole folder and open Spatial Bridge from there. Check the version in the title bar and update any pinned shortcuts.

---

Still stuck? [Check support options](SUPPORT.md). GitHub issues are public. Leave out private logs, account details, recordings and serial numbers.
