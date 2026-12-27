SPATIAL BRIDGE 2.2.0-rc2   /   Read before use

MULTIPLAYER WARNING
We strongly recommend that you do not use Spatial Bridge with multiplayer
or anti-cheat protected games. Quit from the tray before starting a game
of that kind. Closing the window hides the app. Stopping audio leaves
tracking active. Check the rules of each game before use.

Use at your own risk. Anti-cheat blocks, suspensions and permanent bans
are possible. To the extent permitted by law, the developers accept no
liability for these outcomes. No guarantee of compatibility is made.

Enjoying Spatial Bridge? Support development with a one-time contribution
through the Shop. Settings > Support on Patreon opens
https://www.patreon.com/cw/u4449480/shop in your browser.
All features and releases are free for personal use.

Personal, noncommercial use only. Do not redistribute.
Contraplays — Spatial Bridge Developer | https://github.com/contraplays
Contact contrabang@outlook.com for privacy or license questions.
See PRIVACY.txt for local storage and deletion instructions.
See OPEN_SOURCE_NOTICES.txt for data attribution and third-party terms.
Use Privacy or Credits in the license window before accepting.
Read EULA.txt. Choose I agree to continue or Decline to exit.
Both initial notices have a "Do not display this message again" checkbox.
The first launch of 2.2.0-rc2 shows the revised license. Only I agree
or Start audio saves a checked box. Cancel, Decline and closing a notice
save nothing. Changed notices are shown again. Each preference is stored
separately under %LOCALAPPDATA%\Spatial Bridge in hide-eula.txt and
hide-multiplayer.txt. No acceptance data is sent to a server.
Settings > Legal and privacy opens the full agreement at any time.
Settings > Reset notices restores both prompts without changing audio
settings. The EULA returns next launch and the warning next live start.

Audio starts stopped, including at Windows sign-in. Start audio from
the window or tray and confirm the warning if shown.
Finishing calibration from idle or returning to live playback from a
speaker test also asks unless hidden. Choosing Cancel cancels
the transition. During a live session device recovery remains automatic.
Use offline media or a single-player test scene for the tests below.

SPATIAL BRIDGE 2.2.0-rc2   /   Auto-center headphones

Quit the previous version from the tray. Extract the whole ZIP.
Run SpatialBridge-2.2.0-rc2.exe. Select Headphones on Overview, then go
to Settings > Preferences > Auto-center headphones. Turn it ON.
Look straight ahead and press C with the window focused, or click
Recenter. Start live audio. No additional software is required.

The option defaults to OFF and is saved across restarts. Previous 2.1
audio preferences carry over. The correction itself resets each session.
Maxwell Direct and OpenTrack work in all three headphone modes.
Static and Home Theater use no automatic yaw correction.

During live playback, small, steady yaw offsets within 30 degrees of
forward are gradually corrected after four seconds of low movement.
The correction rate is limited to 0.5 degrees per second. Pitch and
roll remain unchanged. Larger turns, calibration, test signals and
interrupted tracking pause learning. The app cannot distinguish a
small intentional off-center hold from drift. For large errors, face
forward and use Recenter to clear the offset and reset the reference.

HOME THEATER 2.2.0-rc2   /   HDMI playback test

Keep HDMI at 24 bit, 48000 Hz, 7.1 if supported. Set CABLE Input
to eight channels at 48000 Hz. Turn off enhancements and spatial
processing on the cable and output. Use multichannel PCM on the receiver.

1. Quit the previous version from its tray menu. Start SpatialBridge-2.2.0-rc2.exe.
2. Select Home Theater and Static. Confirm the HDMI output shows 8 ch.
   Set gain to -9 dB for testing. Play the same game scene for one minute.
3. Watch the Overview counters while playing. A single gap on startup
   can occur. Look for increases during crackling.
   Gaps in    Capture discontinuity or queue overflow. Compare Playback
              loopback (CABLE Input) with Recording (CABLE Output).
   Gaps out   Playback queue ran empty during active playback.
   Clips      Samples exceeded full scale. Reduce gain by 3 dB and retry.
4. Repeat with tracking enabled. Note whether turning your head changes
   the noise. Report the input mode, gain and all three counter changes.
   Zero counters cannot rule out distortion in the source or receiver.

This build gives Home Theater a larger reserve, typically around 50 ms
of queued audio before device-specific latency. It handles clock drift
across all channels together. Headphone buffering is unchanged.

SPATIAL BRIDGE 2.2.0-rc2   /   Upgrade check

Extract to a new folder and run SpatialBridge-2.2.0-rc2.exe directly.
The title bar and tray tooltip should say Spatial Bridge 2.2.0-rc2.
Settings shows Public Release Candidate next to Preferences.
If a previous copy is open, use Settings > Quit Spatial Bridge in that
copy and click Retry in the new prompt. The X only hides the old window.
A shortcut pointing to an older folder will still open that copy.
The portable app does not replace your old files or desktop shortcuts.

AUDIO DEVICES   /   2.2.0-rc2

Quit the previous build via Settings > Quit Spatial Bridge.
In Settings use the arrows beside Input and Output or click either
device name to open the list. Overview uses the same selections.
Choose Maxwell Game for stereo headphones, or a compatible 5.1 or 7.1
endpoint for Home Theater. Choose the environment first. Each mode
remembers its own output. Switching devices while playing restarts the
stream. If stopped, click Start audio. Rescan after connecting a device.

WINDOW SIZE   /   2.2.0-rc2

Quit the previous version from its tray menu before opening this EXE.
The existing audio configuration is shared with previous 2.1 releases.
If prompted, choose Yes to update the sign-in shortcut to this folder.

Double-click the title bar or click Maximize for the largest view.
Drag a window corner to resize. The speaker map keeps its proportions.
Click + or - beside the title, or press Ctrl + Plus or Ctrl + Minus.
Windows Settings > System > Display > Scale sets the baseline for each
monitor. Moving between displays adjusts the GUI automatically.
The displayed zoom is relative to Windows scaling. A 100% app zoom
respects the selected Windows scale. Click the percentage or press
Ctrl + 0 to return to this baseline. The app fits within the work area
if the display is too small. Your first launch resets old pixel-based
zoom to the Windows scale and retains saved audio preferences.
The app remembers the size on exit. Zoom is limited by available space.
On wide screens you may see dark margins around the centered controls.

SPATIAL BRIDGE 2.2.0-rc2    |    Public Release Candidate    |    Windows 10 (1607+) or 11 x64

FIRST TEST   /   No headset, OpenTrack or virtual cable needed

1. Extract this ZIP. Quit any earlier Maxwell Rotate bridge, including
   its tray icon. Launch SpatialBridge-2.2.0-rc2.exe. Begin with low volume.
   You need no Python, previous download, installer or internet access.
   This is an unsigned test build.
2. Click Home Theater. Choose the receiver or multichannel sound device
   under Output. Windows must expose six or eight channels at 48000 Hz.
   In Win+R > mmsys.cpl > Playback, choose your receiver, Configure
   speakers, then use Properties > Advanced to check the sample rate.
   A stereo-only TV or soundbar connection cannot do discrete rotation.
3. Select Static under Tracking source. Click Test speakers and select C.
   A pulsing noise plays. Click 0 degrees, then +90, then -90.
   With default 7.1, listen for center, right side, then left side.
   With default 5.1, expect a blend of front and surround on that side.
   The perceived location depends on speaker placement and room acoustics.
4. Select LFE. The low pulse should stay on the LFE channel. The receiver
   controls bass management and what actually reaches your subwoofer.
   For receiver testing use multichannel PCM with upmixing disabled.
5. Click Live to release the simulated angle. Return to live exits the
   speaker test. Stop audio stops playback. Changing listening environments
   or headphone modes stops playback so you can confirm the output first.

The speaker check uses a synthetic 7.1 source, even with 5.1 output.
The buttons select SOURCE channels. The map highlights where the selected
test signal is sent. During live Home Theater playback it illustrates the
center channel's destination. The bottom meters show input activity.

HEAD TRACKING

OpenTrack
  Set your tracker as INPUT in OpenTrack and choose UDP over network as
  its OUTPUT. Set destination 127.0.0.1 and port 4243. Start OpenTrack.
  Choose OpenTrack in Spatial Bridge. Use a 1:1 profile without amplified
  game curves. Face the screen and click Recenter. If turning right shows
  negative yaw, use Settings > Reverse yaw. A VR headset requires its own
  compatible PC tracking path into OpenTrack. Only local 48-byte packets
  are accepted. The first three translation fields are ignored.
  https://github.com/opentrack/opentrack/wiki/UDP-Protocol

Maxwell Direct
  For compatible Maxwell 2 ANC headsets with built-in IMU only. Put the
  paired dongle in PC mode, power on and wear the headset. The Xbox/PC
  3329:4BA8 dongle is included. A USB data cable with the dongle removed
  is another option. Bluetooth alone cannot provide the USB motion link.
  Open Calibration. Face forward, click Begin calibration, nod down about
  20 degrees and return to center briefly. Click Finish. Use yaw only or
  Recenter skips the nod. Close other tools using the same motion sensor.

Static
  Keeps the soundstage fixed while you calibrate, test or listen. The
  game can still change the direction of sounds in its own mix.

If tracking stops, the renderer faces forward after about half a second.
It resumes when valid samples arrive. Recenter after reconnecting.
C recenters when the app is focused. Use the tray menu while gaming.

LIVE GAME OR MEDIA AUDIO

If your previous VB-CABLE configuration works, keep it. Otherwise use
Settings > Get VB-CABLE when no supported virtual device is detected.
This opens the vendor site only after confirmation. The separate
driver requires administrator access to install and a Windows restart.
https://vb-audio.com/Cable/

1. Set your GAME output to CABLE Input (playback). Use Windows Volume
   mixer or the game's output selector. Restart games that cache devices.
   The bridge leaves Windows defaults unchanged.
2. In mmsys.cpl configure CABLE Input for stereo, 5.1 or 7.1 at 48000 Hz.
   Use a speaker or home theater mix in the game. Disable enhancements
   and spatial sound on both cable ends. Leave Listen to this device off.
3. On Overview select Input > Loopback / CABLE Input. Alternatively use
   Recording / CABLE Output with matching channels and rate. Ensure the
   game is sending audio to the corresponding playback endpoint.
4. Choose your real playback Output, then Start audio. Confirm meters.
   The number of channels is the format Windows exposes. A stereo game
   can still be playing through a 7.1 endpoint. The bridge cannot recover
   lost channels or original game object metadata.
5. If silent, check cable activity in Windows, volume, effects, channel
   layout and sample rates. Try the other capture path or Settings >
   Rescan devices. For a new device, rescan before opening the selector.
   Invalidated audio streams retry automatically. A saved disconnected
   device waits for reconnection. Select Automatic to clear the choice.

LISTENING ENVIRONMENTS

Headphones / Standard (recommended)
  Built-in head-tracked binaural processing. Choose a 48 kHz stereo
  endpoint such as Maxwell Game. Disable additional spatial processing.
  Stereo near center stays direct with Room off. W toggles early
  reflections. Settings offers stereo bypass. Surround keeps center and
  LFE in the two-ear mix. Speakers edits the virtual layout and trims.

Headphones / Spatial Audio Output
  Sends directional objects to a compatible Windows spatial provider.
  Enable one on the selected headphone endpoint before starting. External
  processing can affect timing, positioning and fidelity. Standard is
  recommended. If object activation fails, select Standard manually.
  This path requires 48 kHz mono float objects. It requests a dedicated
  LFE object when available, otherwise uses a centered dynamic object.

Headphones / Built-in Surround Processing (Experimental)
  Sends rotated 5.1 or 7.1 PCM to a headphone device exposing a compatible
  multichannel endpoint. A stereo-only USB device will not accept it.

Home Theater / Dynamic Surround
  Rotates the stage in the direction of your head across 5.1 or 7.1
  physical speakers. This mode follows yaw only. A turn right moves
  center dialogue right. Speakers lets you adjust actual speaker angles
  for your seat. Match the output layout and drag speakers into place.
  Use receiver calibration for distances, timing and levels. Coverage
  depends on placement. The bridge uses discrete PCM, with no compressed
  bitstream encoding or decoding. It does not identify individual sounds
  inside a channel. A game may already rotate its audio with the VR view.
  Compare OpenTrack with Static using a stationary in-game sound.
  There is no automatic detection of game-side head tracking.

GENERAL

Start at low volume. The release candidate uses -6 dB for speaker and external
modes, -9 dB for native surround, 0 dB for direct stereo. Lower the
level if clips rise. Buffer estimates exclude driver and wireless delay.
Close hides the window in the tray. Right-click the tray icon to quit.
Start at sign-in is optional. Turn it off before moving or deleting the
EXE. Preferences are stored in %LOCALAPPDATA%\Spatial Bridge\v21.bin.
To reset, quit and delete that file. Switch games back to their normal
output before removing the bridge.

Only the executable is required. Audio stays in memory. No telemetry
service, recording, firmware modification or game injection is used.
This release candidate was cross-compiled and tested offline. Windows launch,
device routing, actual tracking, spatial providers and reconnection
still require testing on real equipment. The interface uses native
drawing and simplified speaker graphics based on the concept image.

CREDITS
Motion interface references
https://github.com/opentrack/opentrack/pull/2279
https://github.com/migwag/maxwell2-ht
KEMAR data by Bill Gardner and Keith Martin, MIT Media Laboratory,
Machine Listening Group, 1994. Normal pinna, converted via libmysofa
at 48 kHz. This data is Copyright 1994 by the MIT Media Laboratory.
It is provided free with no restrictions on use, provided the authors
are cited when the data is used in any research or commercial application.
