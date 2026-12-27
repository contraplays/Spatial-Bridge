# Spatial Bridge

I built Spatial Bridge after trying a new pair of headphones and wondering why dialogue sounded faint and surround effects were hard to place. I wanted to hear what would happen if I could put a set of virtual speakers around my desk and turn my head between them.

**Imagine someone speaking from the center of your screen.** With head tracking on and headphones in Standard mode, turn your head to the right. You should hear the voice to your left, as though the speaker stayed by the screen.

Spatial Bridge takes stereo, 5.1 or 7.1 audio from a Windows game or media app and adjusts what you hear as you move. You can use everyday stereo headphones, or rotate the sound across your home theater speakers as you turn.

**[Download Spatial Bridge for Windows x64](https://github.com/contraplays/Spatial-Bridge/releases/download/v2.2.0-rc2/Spatial-Bridge-v2.2.0-rc2-Portable.zip)** · [Release notes and checksum](https://github.com/contraplays/Spatial-Bridge/releases/tag/v2.2.0-rc2) · [Full setup guide](README.txt)

Free for personal use. **2.2.0 RC2** is an unsigned public release candidate for Windows 10 (1607 or newer) and Windows 11, 64-bit. Hardware testing is ongoing.

> [!WARNING]
> **Playing multiplayer?** We recommend closing Spatial Bridge before launching multiplayer or anti-cheat protected games. It processes audio outside the game and does not inject code into the game. That doesn’t guarantee a publisher allows it or that anti-cheat software won’t block it. Check the game’s rules. If you use it anyway, you do so at your own risk, including possible suspension or a permanent ban.
>
> To exit completely, right-click the tray icon and choose **Quit**. Closing the window leaves it running.

## Hear it for yourself

You can try the built-in speaker test without a tracker, a virtual cable or a running game.

1. Extract the ZIP. Quit any older copy from the system tray, then run `SpatialBridge-2.2.0-rc2.exe`. Start with the volume low. You don’t need Python or an earlier version.
2. On **Overview**, choose **Headphones → Standard** and select your headphones under **Output**. If you’re using physical surround speakers, choose **Home Theater** and your receiver instead.
3. Set **Tracking source** to **Static**. Click **Test speakers**, then select **C** for the center channel.
4. Try **0°**, **+90°** and **−90°**. These buttons simulate turning your head. In Standard mode, a simulated right turn should move the pulse to your left. In Home Theater, it should move to your right. Choose **Live** to clear the simulated angle and **Return to live** to end the test.

## Which audio mode should I use?

### Headphones

There are three ways to listen. **Start with Standard** if you’re unsure.

| Mode | What it does | When to choose it |
| --- | --- | --- |
| **Standard** | Spatial Bridge creates a two-channel binaural mix. It uses small differences in what reaches each ear to give sounds direction. Surround mixes keep the center dialogue and low-frequency effects. | For ordinary stereo headphones. Set the output to 48 kHz and turn off other spatial effects to avoid processing the sound twice. |
| **Spatial Audio Output** | Spatial Bridge sends sounds and their positions to a compatible Windows spatial audio provider, which creates the headphone mix. | If you prefer your Windows spatial audio provider. Enable it on the headphone output first. If positioning or sound quality suffers, switch back to Standard. |
| **Built-in Surround Processing (Experimental)** | Spatial Bridge rotates the surround channels and sends them to your headset’s own processor. | If Windows lets you configure the headset as a 5.1 or 7.1 playback device. A headset that appears only as stereo can use Standard. |

### Home Theater

**Dynamic Surround** moves the soundstage in the direction you turn. Imagine wearing a VR headset and looking 90° to the right. On a typical 7.1 system, the right side speaker takes over the center dialogue. On 5.1, you may hear a blend of the front and surround speakers.

This mode follows left and right turns only. You’ll need a receiver or sound device that accepts 5.1 or 7.1 uncompressed audio (PCM) at 48 kHz. Open **Speakers** to match the on-screen layout to your room.

## What can track my head?

| Tracking source | What you need | How to connect |
| --- | --- | --- |
| **Maxwell Direct** | A compatible Audeze Maxwell 2 ANC headset with built-in motion sensors. The Xbox/PC dongle is supported. | Set the paired dongle to **PC**, or remove it and use a USB data cable. Bluetooth alone won’t provide tracking. In **Calibration**, face forward, select **Begin calibration**, nod down about 20°, return to center and select **Finish**. |
| **[OpenTrack](https://github.com/opentrack/opentrack)** | A tracker that already works in OpenTrack. This can include a VR headset such as Quest 3 if your PC setup feeds its movement into OpenTrack. | In OpenTrack, select your tracker as **Input** and **UDP over network** as **Output**. Send to `127.0.0.1` on port `4243` and click **Start**. In Spatial Bridge, choose **OpenTrack**, face forward and click **Recenter**. |
| **Static** | No tracker needed. | Use it to set up your speakers, compare tracking on and off, or let the game handle positioning. Spatial Bridge won’t respond to head movement. |

For OpenTrack, start with a 1:1 rotation profile. If a game already turns its audio when you move your head, try **Static** to check whether the sound is rotating twice.

## Connect a game, movie or music app

Spatial Bridge works with apps that can send sound to a Windows playback device. A virtual audio cable carries that sound into Spatial Bridge. Your headphones or speakers play the result.

1. **Set up the cable.** If you don’t already have a virtual audio device, install [VB-CABLE](https://vb-audio.com/Cable/) and restart Windows.
2. **Route your app.** In the app’s audio settings or Windows Volume Mixer, choose **CABLE Input** as its playback device. For surround, choose a 5.1 or 7.1 speaker mix in the game when available.
3. **Match the format.** Set the cable to 48 kHz and match the channel layout to the source. Disable audio enhancements and spatial sound on both cable ends. Leave **Listen to this device** off.
4. **Connect Spatial Bridge.** On **Overview**, set **Input** to **Loopback / CABLE Input** and **Output** to your actual headphones or receiver. Select your tracking source.
5. **Press Start audio** and play something. The meters along the bottom show which channels are active.

**No sound?** Check whether the meters move. If they’re flat, confirm the app is playing to **CABLE Input** and restart it after changing devices. If the meters move, check the selected **Output** and its volume. [More troubleshooting](SUPPORT.md)

Choosing 7.1 in Windows won’t bring back separate center or surround channels if the game has already mixed them down to stereo.

## Help shape Spatial Bridge

Have a headset you’d like to see supported, or a setup that works especially well? [Share your setup or request a feature](https://github.com/contraplays/Spatial-Bridge/issues). Please [report security concerns privately](SECURITY.md).

Enjoying Spatial Bridge? [Support development with a one-time contribution on Patreon](https://www.patreon.com/cw/u4449480/shop). All features and releases remain free for personal, noncommercial use.

Spatial Bridge is proprietary software. [License](EULA.txt) · [Privacy](PRIVACY.txt) · [Third-party notices](OPEN_SOURCE_NOTICES.txt) · [Release history](CHANGELOG.md)

— Contraplays
