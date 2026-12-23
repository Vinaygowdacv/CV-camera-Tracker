# CV Camera Tracker

CV Camera Tracker (TrackForge Virtual Camera) turns an Android phone into a live wireless virtual camera controller for Blender. It streams phone orientation, ARCore 6DoF motion, manual joystick movement, lens controls, and keyframe recording commands directly to a dedicated Blender camera over a private local network, with an optional live viewport monitor back on the phone.

There is no relay server, no cloud account, no extra Python package installation, and no external tracking service required.

## Core Features

- **Direct LAN Pairing:** QR code pairing (offline, built into the Blender add-on) or manual IP, port, and 6-digit PIN pairing.
- **3DoF and 6DoF Tracking:**
  - `3DoF` uses gyroscope, rotation vector, and accelerometer fusion for rotation, plus on-screen virtual joysticks for movement.
  - `6DoF` uses Google Play Services for AR (ARCore) for physical translation and orientation, with automatic fallback to 3DoF if tracking is interrupted.
- **Virtual Joysticks:** On-screen strafe/dolly pad and vertical elevation strip that work in both 3DoF and 6DoF modes.
- **Axis Locks:** Individually lock `X`, `Y`, `Z`, `Pitch`, `Yaw`, or `Roll` without replaying discarded motion on unlock.
- **Invert Axes (v1.1.1):** Individually invert `Pitch`, `Yaw`, or `Roll` directly from the mobile app (`Motion` panel). Saved automatically and safe to toggle mid-session without jumps.
- **Optics and Depth of Field:** Adjust focal length (`8–300 mm` plus presets `18`, `24`, `35`, `50`, `85`, `135 mm`), focus distance (`0.05–100 m`), aperture (`f/0.7–32`), and Depth of Field live in Blender.
- **Keyframe Recording:** Records animation keyframes (location, quaternion rotation, lens, focus distance, aperture, and DoF state) directly onto a dedicated camera named `TrackForge Take`, leaving your original scene camera untouched.
- **Live Viewport Preview:** Streams compressed RGBA8 frames (up to 480 px) from Blender's active 3D Viewport back to the phone over TCP.
- **Response Tuning:** Selectable send rate (`60`, `90`, or `120 Hz`), movement scale, joystick speed, shake intensity, stabilization, and smoothing controls.

## Requirements

- **PC:** Windows, macOS, or Linux running Blender `4.2+` (verified working on Blender `5.3.1`).
- **Phone:** Android `8.0+` (API `26` or higher). Google Play Services for AR is optional and only required for `6DoF` tracking.
- **Network:** Both devices connected to the same trusted private Wi-Fi network or personal hotspot (TCP and UDP on the configured port, default `47800`).

## How to Use

### 1. Install the Blender Add-on

1. Open Blender and go to **Edit -> Preferences -> Add-ons**.
2. Open the top-right menu and select **Install from Disk**.
3. Choose the TrackForge Python add-on file and enable **TrackForge Virtual Camera**.

### 2. Start the Server in Blender

1. Ensure timeline playback is paused.
2. In a 3D Viewport, press `N` to open the sidebar and select the **TrackForge** tab.
3. Click **Start Server** (default port `47800`).
4. Blender creates a separate active perspective camera named **TrackForge Take** and displays a pairing QR code in the viewport. Press Numpad `0` to view through the active camera.

### 3. Connect the Android App

1. Install the TrackForge Virtual Camera APK on your Android phone and open it in landscape mode.
2. **QR Pairing:** Tap **Scan QR code**, grant camera access, and point the rear camera at the QR code in Blender (keep the full white border inside the frame). Connection starts automatically.
3. **Manual Pairing:** Tap **Pair manually**, enter the PC IPv4 address, port (`47800`), and 6-digit pairing code shown in Blender's TrackForge sidebar, then tap **Connect**.
4. If prompted by Windows Firewall, allow Blender on private networks for both TCP and UDP traffic.

### 4. Track, Adjust, and Record

- Tap **Start tracking** to begin driving the camera (`3DoF` by default). The phone's current orientation becomes neutral.
- Use the left thumb pad to strafe and dolly, and the vertical strip to lift or lower the camera.
- Tap **Center** to re-zero orientation (keeps position) or **Reset XYZ** to reset position (keeps orientation).
- Tap the lens readout (`50 mm ...`) to change focal length, focus distance, aperture, and Depth of Field.
- Open **Motion** to switch between `3DoF` and `6DoF`, adjust packet rate (`60 / 90 / 120 Hz`), toggle **Axis locks**, toggle **Invert axes** (`Invert Pitch`, `Invert Yaw`, `Invert Roll`), or tune movement scale, speed, shake, stabilization, and smoothing. Pause tracking before changing the tracking source or send rate.
- Tap **Grid** or **Preview** in the bottom bar to toggle the thirds overlay or viewport stream. Double-tap the live preview to hide or restore HUD controls.
- Once the received `UDP Hz` readout is above zero, tap **REC** to record keyframes. A red border and frame counter confirm active recording in Blender. Tap **STOP** to finish.

### 5. Play Back and Save

1. Pause tracking and click **Stop Server** in Blender's TrackForge sidebar.
2. Press `Spacebar` to play back the recorded animation on `TrackForge Take`.
3. Save your `.blend` file.

## Protocol Summary (v1)

- **Port:** Single IPv4 port (default `47800`) for both TCP and UDP.
- **Control (TCP, newline-delimited JSON):** Handles `identify`, `hello` (PIN check), `welcome` (session token and initial optics), `state`, `ack`, and `error`.
- **Motion (UDP, JSON datagrams under 1,536 bytes):** Carries session token, epoch, sequence number, monotonic timestamp, tracking mode (`3DoF` / `6DoF`), position, unit quaternion rotation, confidence heuristic, and recording state.
- **Preview (separate TCP stream):** Binary header (width, height, compressed size) followed by a zlib-compressed RGBA8 frame.
- **Safety:** Constant-time PIN verification, rate-limited pairing failures, server-ID verification before sending PIN during QR pairing, automatic drop after 3.5 s of silence, and automatic recording stop after 1 s without motion.

## Changes in v1.1.1 (Android App)

- Added **Invert axes** controls (`Invert Pitch`, `Invert Yaw`, `Invert Roll`) in the **Motion** dialog, persisted in `SharedPreferences` and safe to toggle mid-session.
- Fixed landscape display-basis rotation sign (`ROTATION_90` and `ROTATION_270`) that inverted pitch and yaw in `3DoF` and affected ARCore IMU bridging between frames.
- Fixed low-contrast **Depth of field** label inside the Camera lens dialog.
- Fixed cursor scrambling during rapid input or paste inside `Computer IP`, `Port`, and `Code` fields by preserving selection state with `TextFieldValue`.
- Changed preview zlib decompression to bounded 16 KB chunks to reduce ART JNI critical lock warnings during streaming.
- Updated quaternion construction to read all four components directly from `SensorManager.getQuaternionFromVector`.

## Security Notice

Pairing credentials, control commands, motion packets, and viewport preview frames are transmitted **unencrypted** over the LAN. Use TrackForge only on a trusted private Wi-Fi network or personal hotspot, and do not share active QR codes or pairing PINs publicly.

## License and Dependencies

- Android app targets `minSdk 26` and `compileSdk / targetSdk 35`, built with Kotlin, Jetpack Compose, ARCore (`com.google.ar:core:1.51.0`), and ZXing / JourneyApps (`Apache 2.0`).
- Blender add-on bundles Project Nayuki's QR Code generator `1.8.0` (`MIT`).
