SPATIAL BRIDGE 2.9.0-rc3   /   Read before use

PUBLIC RELEASE CANDIDATE   /   Windows 10 or 11 x64   /   No installer

Spatial Bridge uses head tracking to position stereo, 5.1 or 7.1 audio
around you. Listen through stereo headphones, a compatible surround
headset, a multichannel soundbar or a home theater receiver. Choose
Static for a fixed soundstage without a tracker.

GETTING STARTED

Extract the entire ZIP into a trusted folder that other users cannot change.
Keep openvr_api.dll beside the EXE. Spatial Bridge checks the bundled DLL
before loading it. If it is missing or invalid, extract a clean copy from
the original package. Other tracking sources work independently.

Default settings use %LOCALAPPDATA%\Spatial Bridge, as in 2.5.0.
For folder-only settings, quit all copies and create an empty file named
portable.ini next to the EXE before launch. Check that the name does not
end in .txt. This mode uses a separate Data folder and disables Start at
sign-in. Disable any previous sign-in entry in the original copy first.
Remove portable.ini while closed to return to your original preferences.
If storage is read-only, changes last only for this session. Windows,
SteamVR and your browser may independently write files elsewhere.

1. Launch SpatialBridge-2.9.0-rc3.exe. Start at low volume.
2. On Overview, choose your listening environment and mode. For stereo
   headphones, start with Headphones > Standard.
3. Under Audio routing, choose two different devices. Input is where your
   game or app sends sound. Output is where you want to hear it.
4. Choose a tracking source. Calibrate it if needed, then face forward
   and press Alt+C. Choose Static to test without head tracking.
5. Start your game or media, select Start audio and check the meters.

IMPORTANT WINDOWS AUDIO SETUP

Use 48,000 Hz PCM for input and output. Choose 24-bit where supported.
For full 7.1 surround, set both the game and its playback device to 7.1.
Stereo and 5.1 sources also work. Keep Spatial Sound off on the virtual
input so Windows can deliver separate channels to Spatial Bridge.

If you already have a 7.1 playback device, you can use it as the Windows
default and listen through a separate output. If you need a virtual
device, VB-CABLE is an optional way to provide one.
https://vb-audio.com/Cable/

Configure VB-CABLE for surround
1. Press Win+R, enter mmsys.cpl and press Enter.
2. Under Playback, select CABLE Input > Configure. Choose 7.1 Surround
   for full surround, or choose 5.1 Surround or Stereo to match your
   source. Complete the wizard.
3. Open Properties for Playback > CABLE Input and Recording > CABLE
   Output. Turn off Audio Enhancements and Spatial Sound wherever
   available on both ends. Leave Listen to this device off.
4. Under Advanced on both ends, select 24-bit, 48,000 Hz (Studio Quality)
   where supported. Otherwise select an available 48,000 Hz format.
5. To route all default audio through the cable, right-click CABLE Input
   under Playback and select Set as Default Device. To route just one
   game, leave the Windows default alone and choose CABLE Input in the
   game or Windows Volume Mixer. Select that cable by name in the app.

AUDIO INPUTS

On Overview > Input, Automatic selection (Default) follows the Windows
default playback device, including while streaming. To keep a specific
cable or device selected, choose it by name. This choice survives restart.

When the default matches your output, live routing pauses to avoid
feedback. Choose a different output or change the Windows default.
If the default is unavailable or excluded, the app waits. An active
session resumes when the route is eligible. Stop audio cancels retries.
The app leaves your Windows settings unchanged.
Choose Output first if it currently matches the playback source you want.
Use a different endpoint for playback and output to avoid feedback.

Virtual Audio includes recognized VB-CABLE and Voicemeeter endpoints.
Playback Devices captures the entire mix on a wired Windows playback
device. The original device may still be audible alongside Spatial Bridge.
Capture Devices lists supported line, HDMI and digital audio inputs.
A USB interface or capture card needs an identifiable audio endpoint.
Microphone, ambiguous recording and Bluetooth sources are excluded.
Any sounds already mixed into a source will be processed together.

Use 48,000 Hz with 2, 6 or 8 channels. For spatial stereo, select
Headphones > Standard and leave Stereo bypass off under Sound. Yellow
"2 ch in" is informational. The other six meters remain dim. Check
Settings > Audio Devices for details. An amber rate needs correction.
A green border confirms the input format only. No automatic resampling.
If a driver replaces a device ID, select the device again on Overview.
Stop audio cancels retries. New launches always start with audio stopped.

LISTENING ENVIRONMENTS

Headphones / Standard (recommended)
  Spatial Bridge renders binaural 3D audio for stereo headphones. Choose
  a 48 kHz stereo output and disable extra spatial processing. No extra
  spatial audio license is needed. Center dialogue and LFE are included
  in the headphone mix. Use Speakers to adjust virtual positions and
  trim. W toggles early reflections. Stereo near center stays direct
  with Room off. Leave Stereo bypass off for head-tracked stereo.

Headphones / Spatial Audio Output (compatibility mode)
  Spatial Bridge tracks your head and sends audio and positions to
  Windows Sonic for Headphones, Dolby Atmos for Headphones or DTS
  Headphone:X. The selected renderer produces the final headphone mix.
  Enable one provider on the headphone output only. Keep Spatial Sound
  off on the virtual cable to preserve surround channels and avoid
  processing the sound twice. External processing can affect timing,
  positioning and fidelity. If activation fails, select Standard.
  This path requires 48 kHz mono float objects. It requests a dedicated
  LFE object when available, otherwise uses a centered dynamic object.

Headphones / Built-in Surround Processing (Experimental)
  Sends head-tracked 5.1 or 7.1 PCM to a compatible multichannel device.
  Windows must show a native 5.1 or 7.1 output. A stereo endpoint cannot
  accept this signal. For surround headphones, enable their built-in
  processing. You can also use multichannel speakers for flat-screen
  games in Virtual Desktop.

Home Theater / Dynamic Surround (early development)
  For VR, driving and flight simulators, choose a receiver or soundbar
  that Windows recognizes as a native 5.1 or 7.1 device, for example
  over HDMI. Discrete speakers give the most control over placement.
  This mode follows yaw only. Turning right moves center dialogue to
  the right while LFE stays on its own channel. Adjust speaker angles
  on Speakers. Match the output layout and drag speakers into place.
  Use receiver calibration for distances, timing and levels. Coverage
  depends on placement. The bridge uses discrete PCM, with no compressed
  bitstream encoding or decoding. It does not identify individual sounds
  inside a channel. A game may already rotate its audio with the VR view.
  Compare OpenTrack with Static using a stationary in-game sound.
  There is no automatic detection of game-side head tracking.

AUDIO BUFFERING   /   Settings > Audio Devices

Choose your output on Overview, then select a fixed buffering profile.
Balanced (Recommended) is the default for each output.
Low Latency reduces the audio reserve. Try it for responsive gameplay.
High Stability adds a reserve to help prevent gaps on busy systems.
If audio skips, try Balanced or High Stability.

Changing the profile briefly restarts an active audio stream. A stopped
stream stays stopped. Choices are saved locally for each output. Select
Balanced to restore the default. The buffered time shown during playback
is an estimate. Device, wireless and external processing delays are extra.
Windows spatial renderers control their own output timing. With Spatial
Audio Output, these choices only change the input side of the bridge.

MULTIPLAYER AND ANTI-CHEAT NOTICE

Spatial Bridge processes audio delivered through Windows and uses
independently measured head movements to reposition sound in real time.
It does not inject code into games, intercept game assets, modify game
files or access game memory. Its purpose is to enhance spatial audio
immersion. It has no features designed to give an unfair competitive
advantage.

Compatibility with individual games and their anti-cheat systems cannot
be guaranteed. Each publisher sets its own rules for third-party software.
These rules can change. Review the applicable Terms of Service and
third-party software policies before playing multiplayer games.

Spatial Bridge is provided "as is" and used at your own risk. You are
responsible for following game and platform policies and assume the risk
of account restrictions, suspensions or permanent bans arising from
your use of the software. See EULA.txt for full terms.

Stopping audio leaves tracking active. To exit completely, close the
window with X or choose Quit from the tray menu.

SUPPORT AND LICENSE

FAQ: https://github.com/contraplays/Spatial-Bridge/blob/main/FAQ.md
Troubleshooting: https://github.com/contraplays/Spatial-Bridge/blob/main/SUPPORT.md

Enjoying Spatial Bridge? Support development with a one-time contribution
through the Shop. Settings > Support on Patreon opens
https://www.patreon.com/cw/u4449480/shop in your browser.
All features and releases are free for personal use.

Personal, noncommercial use only. Do not redistribute.
Contraplays — Spatial Bridge Developer | https://github.com/contraplays
For bugs, feature requests and hardware reports, use GitHub Issues.
https://github.com/contraplays/Spatial-Bridge/issues/new/choose
Reports are public. Omit personal details, recordings and private logs.
Report security vulnerabilities privately at
https://github.com/contraplays/Spatial-Bridge/security/advisories/new
For private inquiries, see the contacts in PRIVACY.txt and EULA.txt.
See PRIVACY.txt for local storage and deletion instructions.
See OPEN_SOURCE_NOTICES.txt for data attribution and third-party terms.
Use Privacy or Credits in the license window before accepting.
Read EULA.txt. Choose I agree to continue or Decline to exit.
Both initial notices have a "Do not display this message again" checkbox.
The first launch of 2.9.0-rc3 shows the revised license. Only I agree
or Continue saves a checked box. Cancel, Decline and closing a notice
save nothing. Changed notices are shown again. Each preference is stored
by default under %LOCALAPPDATA%\Spatial Bridge in hide-eula.txt and
hide-multiplayer.txt. No acceptance data is sent to a server.
Settings > Legal and privacy opens the full agreement at any time.
Settings > Reset notices restores both prompts without changing audio
settings. The EULA returns next launch and the warning next live audio start.

SOUND   /   Equalizer and output processing

1. On Overview, choose the output you listen to. Open Sound and confirm
   the device name below the graph. Each Windows output has three presets
   (A, B and C). Select a slot to edit it. Changes save automatically.
2. Start with low volume. Effects start off on new outputs. The grey
   curve previews your preset. Select Enable to hear it. Bypass turns
   off the Sound effects while keeping tracking and spatial rendering.
   Changes apply live, including during Test speakers.
3. In Graphic mode, drag a dot up or down for gain. The ten fixed bands
   cover 31 Hz to 16 kHz. In Parametric mode drag horizontally as well
   to set frequency (20 Hz to 20 kHz). Use the arrows beside Equalizer
   to select overlapping dots. A higher Q narrows a band's effect.
   The two modes share gain values. Custom frequencies and Q are kept
   when switching to Graphic and restored on return to Parametric.
4. Dots show individual band gain. The curve includes the combined EQ,
   preamp, bass, treble and loudness settings. The display stops at
   +/-12 dB. Peak EQ gain estimates the combined response across the
   graph, before limiting. A positive peak may require more headroom.
5. Lower Preamp before boosting. Bass and Treble are 120 Hz and 6.5 kHz
   shelves. Loudness adds a fixed low-volume contour (+4 dB bass,
   +2 dB treble). It does not measure your Windows volume.
6. Peak limiter reduces all channels together when a sample would exceed
   98 percent of full scale. This is a sample limiter, not true-peak
   protection. It cannot prevent distortion upstream or in a downstream
   spatial renderer. The clipped sample count covers the current stream.
7. Export saves a single .sbeq preset without a device identifier.
   Import replaces the selected slot after confirmation and starts
   bypassed. Reset preset restores flat settings with effects off.
   Other equalizer formats are not supported. Export before changing
   drivers, as Windows may assign a different device identifier.

For Standard, processing follows binaural rendering. For Home Theater
and Built-in Surround Processing, it follows speaker redistribution
and includes the LFE channel. Spatial Audio Output applies the same
filters to individual audio objects before Windows renders them.

Find Stereo bypass under Sound. It bypasses spatial
processing for stereo sources in Standard mode and leaves the EQ
available. For stereo EQ alone, choose Standard, enable Stereo bypass
and route stereo audio through the bridge. Other Windows apps that
play directly to your headphones are unaffected.

QUICK START   /   Android Head Tracker (Bluetooth)   /   Experimental

1. Quit prior copies and extract the entire ZIP. Pair your headset with
   Windows over Bluetooth. Close other apps using the motion sensor.
2. Run SpatialBridge-2.9.0-rc3.exe. Under Overview > Tracking source
   choose Android Head Tracker (Bluetooth). Leave audio stopped.
3. Wait for Connected. Face the screen and press Alt+C. Turn right,
   nod and tilt. Check Yaw, Pitch and Roll on Overview. To recenter
   all three, select all three axes in Settings before pressing Alt+C.
4. Start audio separately or use Settings > Forward to OpenTrack.

No Android phone is required. Windows must expose a readable and writable
HID sensor with the Android Head Tracker 1.x reference report layout.
Bluetooth audio alone is insufficient. No specific model has been
verified with this build. Version 2.x and proprietary sensors are excluded.
If a tracker is already reporting, its interval is kept. When enabling
an idle sensor, Spatial Bridge checks the controls and attempts to restore
its prior state on exit if no other app has changed the settings.
The first matching sensor is selected. Disconnect other trackers if needed.
If searching continues, confirm the headset is awake and connected.
Sensor unavailable means Windows could not open the sensor. Unsupported
format can mean an incompatible descriptor or inaccessible feature report.
If you see Control unavailable, close other sensor apps and reconnect.
For No motion reports, reconnect the headset and close other tracker apps.
The app retries automatically. Face forward and recenter after reconnecting.

QUICK START   /   SteamVR (experimental, Windows x64)

1. Quit older copies from the tray. Extract the entire ZIP to a new folder.
   Keep openvr_api.dll beside SpatialBridge-2.9.0-rc3.exe. No Python,
   virtual tracking driver or separate OpenVR SDK installation is needed.
2. Connect the headset to your PC. For Quest 3, use your usual PC VR
   connection. Open SteamVR and verify that SteamVR sees a tracked headset.
   A standalone Quest session alone does not provide a PC SteamVR pose.
3. Run SpatialBridge-2.9.0-rc3.exe. On Overview choose SteamVR
   under Tracking source. The app waits for SteamVR without launching it.
   The first valid orientation becomes center. Face forward and press
   Alt+C or Recenter. No Maxwell calibration or OpenTrack input is needed.
4. With audio still stopped, turn right (positive yaw), look up (positive
   pitch) and tilt right (positive roll). Turn Reverse yaw off for this
   check. Recenter axes and headphone auto-center are shared with other
   inputs. For VR, turn auto-center off to keep a long look from shifting
   the reference. Alt+C resets only the checked axes in Spatial Bridge.
5. For tracking alone, optionally follow steps 3-5 of the next section.
   To hear audio, choose the output, test speakers at low volume, then
   use the live audio guide below. Turn off simulated rotation after tests.
   If the VR application already rotates the camera or sound for you,
   avoid applying the same rotation twice. Try a fixed movie soundtrack.

Using Virtual Desktop with Meta Quest
  Connect your Quest to the PC through Virtual Desktop and its Streamer
  app. Start SteamVR and wait for the environment to load. Double-tap
  the menu button on the left controller to return to the desktop.
  Choose Overview > Tracking source > SteamVR. Face the center
  of the virtual monitor and press Alt+C. Turn right and nod. Confirm
  that Yaw and Pitch respond on Overview before selecting Start audio.
  You can also play flat-screen games in SteamVR Theater Mode.

  For flat-screen games, use separate headphones or a physical home
  theater system. Virtual Desktop may send audio straight to the headset
  before Spatial Bridge processes it. Check that the game still sends
  audio to your selected input. The headset can continue tracking motion.
  For native VR games, the headset's own spatial audio is generally
  recommended. Try Home Theater for playback through physical speakers.

For 6DoF, enable X, Y and Z in Calibration, face the screen and press
Alt+C. Lean right (+X), rise (+Y) and lean forward (+Z). Readings are
in centimeters. Use Settings > Recenter axes to select manual resets.
Only rotation affects sound. Auto-center corrects rotation only.
It does not change the SteamVR play space or control SteamVR cameras.
Full tracking loss pauses forwarding and
returns audio to a fixed stage. Once tracking returns, check center again.
A prolonged loss or SteamVR restart can establish a new initial center.
The Calibration tab shows connection status and available error codes.
If the loader is missing, re-extract the complete ZIP. If connection
fails, verify SteamVR is running, the headset is awake and tracked and
both programs run in the same Windows session. Select Static and switch
back to SteamVR to retry. Switching sources turns forwarding off.

QUICK START   /   Direct Tracker (UDP)

1. In Overview > Tracking source, choose Direct Tracker (UDP).
2. In Spatial Webcam, face your screen, select Set center and enable
   Spatial Bridge. For another OpenTrack-compatible tracker on this PC,
   send UDP to 127.0.0.1:4243. Use one sender at a time.
3. Check Calibration for live yaw, pitch and roll. Press Alt+C to set
   the center in Spatial Bridge. This leaves the webcam's center intact.
4. Start audio if desired. To use OpenTrack too, enable Settings >
   Forward to OpenTrack and set its UDP input to port 4242. Keep its
   output pointed at the game. Never route it back to Spatial Bridge.
5. If tracking stops, the stage holds its last orientation and sending
   pauses. Tracking resumes automatically when fresh data arrives.

For compatible trackers, select X, Y and Z in Calibration to forward
position in centimeters. Spatial Webcam provides rotation only.
The OpenTrack tracking source remains receive-only.

QUICK START   /   Forward tracking to OpenTrack

No audio cable or live audio is required for tracking alone.
1. Quit any prior Spatial Bridge from the tray. Extract the whole ZIP.
   Run SpatialBridge-2.9.0-rc3.exe. Choose your direct tracker on Overview.
2. Face forward and press Alt+C. For Audeze Maxwell 2 ANC, first use
   Calibration to enable pitch and roll.
3. In OpenTrack set INPUT to UDP over network, listening on port 4242.
   Choose the OUTPUT supported by your offline game or camera mod.
   Press Start in OpenTrack. Close other senders using the same port.
4. In Spatial Bridge open Settings and turn Forward to OpenTrack ON.
   Leave Destination at 127.0.0.1:4242 for this PC. Turn, nod and tilt.
   Verify Raw tracker data in OpenTrack.
   Adjust camera response in OpenTrack. Sending does not prove receipt.
5. Start audio separately if desired. Stop audio leaves forwarding on.
   The slider or the tray stop command turns forwarding off. Quitting
   also stops it. Forwarding starts OFF at each launch.

Destination (Settings only)
  Enter IPv4:port in decimal, without spaces or leading zeros. Use
  127.0.0.1 for this PC or another trusted PC on 10.x.x.x,
  172.16.x.x through 172.31.x.x, or 192.168.x.x. Match OpenTrack's
  listening port (1-65535). Local 4243 is reserved for input.
  Example for another PC: 192.168.1.20:4242. Use that PC's actual IP.
  Saving the destination turns forwarding off and remembers the address.
  Use default then Save restores 127.0.0.1:4242. Only send to a trusted
  receiver. UDP is unencrypted. No audio is included.

  SteamVR and Direct Tracker can send selected XYZ values in centimeters.
  Angles use degrees. Disabled axes send zero.
  Manual Recenter and Reverse yaw affect both paths. Automatic headphone
  centering adjusts the same selected axes for audio and OpenTrack.
  Tests and calibration pause output. Loss
  of fresh tracking stops packets. A game may hold its last camera pose.
  OpenTrack input and Static turn forwarding off to prevent loops.
  If the game already rotates audio with its camera, check for double
  rotation. Use tracking alone if necessary.

RC3   /   Startup and shutdown

Audio starts stopped, including at Windows sign-in. Start audio from
the window or tray and confirm the multiplayer warning if shown.
Calibration and End test do not start live audio. Mode changes stop
playback without a prompt. Device recovery stays automatic only while
you have requested playback.

X, Alt+F4, Settings > Quit Spatial Bridge and tray > Quit exit RC3.
Tray and Escape intentionally leave the session running. Use the tray
icon to restore a running session. Opening the same RC3 EXE a second
time brings back the existing window and stops playback and forwarding.
Older builds can remain active after X. Quit them from the tray first.
If an old version launches at sign-in, remove its sign-in entry in
that version or accept the RC3 prompt to switch the executable.

Quick test with offline media
1. Start live audio, quit with X, reopen and check for Stopped.
2. Run Test speakers, then End test. Confirm it stays stopped.
3. Finish calibration from idle. Confirm it stays stopped.
4. Start audio, click Tray and reopen the EXE. Check for Stopped.
5. Quit and reconnect the output. Playback should stay stopped on
   next launch. Saved device choices are separate from playback.
If audio persists after exit, check Windows Volume Mixer for direct
output, other audio tools and the cable's Listen to this device option.
Spatial Bridge does not change default Windows playback assignments.

SPATIAL BRIDGE 2.9.0-rc3   /   Auto-center

Select Headphones on Overview, then Settings > Head tracking >
Auto-center. This preference is off by default. Existing
preferences carry over, including a previous ON setting. Recenter
while facing the monitor. Live audio is optional. Auto-center works
with tracking alone. Set camera sensitivity and ranges in OpenTrack.
Holding a deliberate turn for 10 seconds can recenter the camera.

Live head tracking works in the headphone modes.
Static, Home Theater and speaker tests do not auto-center.
Hold any orientation steady for 10 seconds. Checked axes ease to zero
over 2.5 seconds. Unchecked axes keep tracking. Movement beyond
1.5 degrees from the hold reference or a tracker gap over 250 ms
interrupts the correction. A new steady hold is required to continue.
A deliberate long look to one side can become the new center.
Settings > Head tracking > Recenter axes applies to both manual and
automatic centering. Yaw, pitch and roll start checked. Leave at least
one checked. Selections are saved. For the old behavior, select yaw only.
Calibrate Audeze Maxwell 2 ANC before using pitch and roll. Calibration itself
establishes a complete reference. Turning off auto-center pauses further
correction and keeps the current reference.

Press Alt+C to recenter while another app is focused or from the tray.
If Settings says Alt+C unavailable, use Recenter, the tray menu or C in
the focused window. Quit any app using the shortcut and restart Spatial
Bridge to retry registration. A live tracker is required. Disable auto-center
if you spend long periods looking away from the screen.

HOME THEATER 2.9.0-rc3   /   HDMI playback test

Keep HDMI at 24 bit, 48000 Hz, 7.1 if supported. Set CABLE Input
to eight channels at 48000 Hz. Turn off enhancements and spatial
processing on the cable and output. Use multichannel PCM on the receiver.

1. Quit the previous version from its tray menu. Start SpatialBridge-2.9.0-rc3.exe.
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

CHECK FOR UPDATES   /   Optional

In Settings, select Check for updates to compare this version with
public GitHub releases, including release candidates. No account is
needed. The app never checks automatically. If GitHub is unavailable,
try again later. Audio and tracking work offline.

If a newer version is available, choose Release notes to read about it
or Download update to open the portable ZIP link in your browser.
Quit Spatial Bridge, extract the entire new ZIP to a separate folder
and launch the new app there. Keep openvr_api.dll beside the program.
Default preferences carry over. For folder-only settings, copy portable.ini
and the Data folder while the app is closed. Nothing installs automatically.

SPATIAL BRIDGE 2.9.0-rc3   /   Upgrade check

Extract to a new folder and run SpatialBridge-2.9.0-rc3.exe directly.
The title bar and tray tooltip should say Spatial Bridge 2.9.0-rc3.
Settings shows Release Candidate in the right panel.
If a previous copy is open, use Settings > Quit Spatial Bridge in that
copy and click Retry in the new prompt. Older builds may hide on X.
A shortcut pointing to an older folder will still open that copy.
The portable app does not replace your old files or desktop shortcuts.

INPUT FORMAT WARNINGS   /   2.9.0-rc3

Click a yellow input reading in the footer to open Settings > Audio Devices.
Yellow "2 ch in" means the selected input is set to stereo. Stereo at
48 kHz supports head-tracked spatial effects. Leave Stereo bypass off in
Standard mode to hear them. For discrete surround, select your virtual
playback device in mmsys.cpl > Playback > Configure and choose 5.1 or 7.1.
This reading describes the device format, not which channels a game uses.

A yellow rate means the input is outside the supported 48 kHz format.
In Windows Sound > More sound settings, choose the relevant device under
Playback or Recording, then Properties > Advanced. Select 48,000 Hz and
apply. Check both cable ends. Select Rescan devices after making changes.
No settings are changed automatically. A stopped session stays stopped.
The speaker test uses its own signal and does not test the cable.

AUDIO DEVICES   /   2.9.0-rc3

Quit the previous build via Settings > Quit Spatial Bridge.
On Overview click Input or Output device names to open the lists.
Windows Sound and Rescan devices remain in Settings.
Choose your stereo headphone output, or a compatible 5.1 or 7.1
endpoint for Home Theater. Choose the environment first. Each mode
remembers its own output. Switching devices while playing restarts the
stream. If stopped, click Start audio. Rescan after connecting a device.

WINDOW SIZE   /   2.9.0-rc3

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

HOME THEATER TEST   /   No headset, OpenTrack or virtual cable needed

1. Extract this ZIP. Quit any earlier Maxwell Rotate bridge, including
   its tray icon. Launch SpatialBridge-2.9.0-rc3.exe. Begin with low volume.
   You need no Python, previous download, installer or internet access.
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
5. Click Live to release the simulated angle. End test stops the
   speaker test without starting live audio. Stop audio stops playback. Changing listening environments
   or headphone modes stops playback so you can confirm the output first.

The speaker check uses a synthetic 7.1 source, even with 5.1 output.
The buttons select SOURCE channels. The map highlights where the selected
test signal is sent. During live Home Theater playback it illustrates the
center channel's destination. The bottom meters show input activity.

HEAD TRACKING

OpenTrack input to Spatial Bridge (opposite direction)
  Set your tracker as INPUT in OpenTrack and choose UDP over network as
  its OUTPUT. Set destination 127.0.0.1 and port 4243. Start OpenTrack.
  Choose OpenTrack in Spatial Bridge. Use a 1:1 profile without amplified
  game curves. Face the screen and click Recenter. If turning right shows
  negative yaw, use Settings > Reverse yaw. For direct VR input, select
  SteamVR instead of OpenTrack. Only local 48-byte packets
  are accepted. Select X, Y and Z in Calibration to use position.
  https://github.com/opentrack/opentrack/wiki/UDP-Protocol

Audeze Maxwell 2 ANC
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

Direct Tracker holds its last orientation during tracking loss. Other
tracking sources face forward after about half a second without data.
It resumes when valid samples arrive. Recenter after reconnecting.
C recenters when the app is focused. Alt+C also works in the tray.

LIVE GAME OR MEDIA AUDIO

For a single game or media app, follow the VB-CABLE setup above. If you
need the driver, the VB-CABLE link in Settings opens the vendor site
after confirmation when no input or cable is found. Installation needs
administrator access and a Windows restart.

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
   device waits for reconnection. Select Automatic selection (Default) to follow Windows.

GENERAL

Start at low volume. The release candidate uses -6 dB for speaker and external
modes, -9 dB for native surround, 0 dB for direct stereo. Lower the
level if clips rise. Buffer estimates exclude driver and wireless delay.
X quits. Use Tray or Escape to keep running in the background.
Start at sign-in is optional. Turn it off before moving or deleting the
EXE. Default preferences are stored in %LOCALAPPDATA%\Spatial Bridge\v21.bin.
To reset, quit and delete that file. Switch games back to their normal
output before removing the bridge.

Extract the complete ZIP. SteamVR requires the bundled openvr_api.dll
beside the executable. Other tracking sources can run without that DLL.
Audio stays in memory. No telemetry service, recording, firmware modification
or game injection is used.
This release candidate is in public testing. Hardware compatibility,
audio rendering and tracking accuracy are still being evaluated.

CREDITS
Motion interface references
https://github.com/opentrack/opentrack/pull/2279
https://github.com/migwag/maxwell2-ht
KEMAR data by Bill Gardner and Keith Martin, MIT Media Laboratory,
Machine Listening Group, 1994. Normal pinna, converted via libmysofa
at 48 kHz. This data is Copyright 1994 by the MIT Media Laboratory.
It is provided free with no restrictions on use, provided the authors
are cited when the data is used in any research or commercial application.
