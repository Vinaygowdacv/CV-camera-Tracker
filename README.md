# CV camera Tracker

CV camera Tracker turns an Android phone into a wireless virtual camera controller for Blender. Move the phone in your hand to drive a dedicated Blender camera in real time, monitor the viewport on your phone, adjust lens and depth of field settings, and record animation keyframes over a private Wi-Fi network or hotspot.

No relay server, cloud account, extra Python package installation, or external tracking service is required.

---

## Downloads (v1.2.0)

You only need **two files** to start using CV camera Tracker: the **Android APK** for your phone and the **Blender add-on Python file** for your PC.

| File | Where to Install | Size | Direct Download |
| --- | --- | --- | --- |
| `CV-camera-Tracker-1.2.0.apk` | Android phone (`8.0+`, API `26+`) | 10.95 MB | [Download APK (Release)](https://github.com/Vinaygowdacv/CV-camera-Tracker/releases/download/v1.2.0/CV-camera-Tracker-1.2.0.apk) / [Repo file](Mobile%20app%20download/CV-camera-Tracker-1.2.0.apk) |
| `cv_camera_tracker.py` | Blender PC (`4.2+`, tested on `4.3.2` and `5.3.1`) | 69 KB | [Download Add-on (Release)](https://github.com/Vinaygowdacv/CV-camera-Tracker/releases/download/v1.2.0/cv_camera_tracker.py) / [Repo file](Blender%20Addon/cv_camera_tracker.py) |
| `CV-camera-Tracker-1.2.0-source.zip` | Optional: Android Studio source and tests | 162 KB | [Download Source (Release)](https://github.com/Vinaygowdacv/CV-camera-Tracker/releases/download/v1.2.0/CV-camera-Tracker-1.2.0-source.zip) / [Repo file](source/CV-camera-Tracker-1.2.0-source.zip) |
| `Output_video0001-1005.mkv` | Sample recorded Blender output video | 4.21 MB | [Download Video (Release)](https://github.com/Vinaygowdacv/CV-camera-Tracker/releases/download/v1.2.0/Output_video0001-1005.mkv) / [Repo file](output/Output_video0001-1005.mkv) |

**SHA-256 Checksums:**
- `CV-camera-Tracker-1.2.0.apk`: `068696BF4B9C6289D397839D1448F73EAD6F417FB95C1144F7502B68E0357959`
- `cv_camera_tracker.py`: `64B95F0591B5F59AEF18A6F503978630338A7B6C3554FC32BABD8917A18801DE`
- `Output_video0001-1005.mkv`: `40C6FB51A5233BE38D8267567F1A6488EAE456F1121CC02782A81BECB4DF18A2`

---

## Output Video

Sample animation rendered in Blender from a camera take driven by CV camera Tracker (`1920 x 1080`, `24 fps`, `1,005` frames, `41.88 s`, `4.21 MB`).

| Frame 550 | Frame 880 |
| :---: | :---: |
| ![Output Video Frame 550](output/output_frame_550.png) | ![Output Video Frame 880](output/output_frame_880.png) |

Download or watch the full output file: [output/Output_video0001-1005.mkv](output/Output_video0001-1005.mkv) (also attached to the [v1.2.0 release](https://github.com/Vinaygowdacv/CV-camera-Tracker/releases/tag/v1.2.0)).

Note: Recording inside Blender writes camera animation keyframes (`CV Take`), not a video file. Render the timeline in Blender to export a video like the sample above.

---

## How It Works

1. **Blender Receiver (`cv_camera_tracker.py`):** Opens a local IPv4 listener on a single port (default `47800`) for both TCP and UDP, creates a dedicated perspective camera named **CV Take** from your active camera (leaving the original camera and its keyframes untouched), and draws an offline pairing QR code directly inside the 3D Viewport.
2. **Android Controller (`CV-camera-Tracker-1.2.0.apk`):** Scans the QR code (or connects manually with IP, port, and 6-digit PIN), verifies the server identifier before sending the PIN, and streams live motion poses plus control commands to Blender:
   - **Control channel (TCP):** JSON lines for `identify`, `hello`, `welcome`, `state`, `ack`, and `error`.
   - **Motion channel (UDP with automatic TCP fallback):** Sends position, unit quaternion rotation, tracking mode (`3DoF` or `6DoF`), confidence, and timestamp. If UDP packets stop arriving, v1.2.0 automatically falls back to sending the latest motion over TCP while continuing to retry UDP.
   - **Live preview (separate TCP stream):** Blender captures the active 3D Viewport offscreen (up to `480 x 270`, scaling down to `320 x 180` on slow captures), zlib-compresses RGBA8 frames, and streams them to the phone.
3. **Keyframe Recording:** When recording is confirmed by Blender, it inserts location, quaternion rotation, focal length, focus distance, aperture, and Depth of Field keyframes on **CV Take** at the scene frame rate. Subsequent takes in the same session append after previous keys.

---

## Installation and First Shot

### Requirements

- **PC:** Windows, macOS, or Linux with Blender `4.2+` (verified on Blender `4.3.2` and `5.3.1`).
- **Phone:** Android `8.0+` (API `26` or higher). Google Play Services for AR is optional and only required for `6DoF` tracking.
- **Network:** Both devices connected to the same trusted private Wi-Fi network or personal hotspot.

### Step 1: Install the Android App

1. Download **`CV-camera-Tracker-1.2.0.apk`** on your Android phone.
2. Tap the APK to install (allow **Install unknown apps** if prompted).
3. This build uses its own package ID (`dev.cvcamera.tracker`, `versionCode 3`), so it can be installed alongside older TrackForge builds without overwriting them.

### Step 2: Install the Blender Add-on

1. Save your `.blend` file, pause timeline playback, and stop any previous virtual camera server.
2. In Blender, open **Edit -> Preferences -> Add-ons**.
3. Open the top-right menu and choose **Install from Disk**.
4. Select **`cv_camera_tracker.py`** and enable **CV camera Tracker**.

### Step 3: Start the Server in Blender

1. Keep a **3D Viewport** open in Blender.
2. Press **`N`** to open the sidebar and select the **`CV Camera`** tab.
3. Click **`Start Server`** (default port **`47800`**).
4. Blender creates the **`CV Take`** camera and shows a pairing QR code in the viewport. Press **Numpad `0`** to look through the active camera.
5. Leave the legacy v1.1.0 landscape compatibility checkbox **unchecked** when using the v1.2.0 APK.

### Step 4: Connect the Phone to Blender

1. Connect your PC and phone to the **same private Wi-Fi network or mobile hotspot**.
2. Open **CV camera Tracker** on your phone (runs in landscape).
3. **QR Pairing (recommended):** Tap **`Scan QR code`**, grant camera access, and fit all four white edges of the Blender QR code inside the scanner. Connection starts automatically and hides the QR in Blender.
4. **Manual Pairing (fallback):** Tap **`Pair manually`**, enter the PC IPv4 address, port (`47800`), and 6-digit pairing code shown in Blender's **`CV Camera`** sidebar, then tap **`Connect`**.
5. If Windows Firewall asks for permission, allow Blender on **Private networks** (TCP and UDP).

### Step 5: Track, Tune, and Record

1. Hold the phone steady in landscape and tap **`Start tracking`**. Turn left and right to confirm camera motion.
2. Tap **`Center`** to set the current phone orientation as neutral (keeps position). Tap **`Reset XYZ`** to return to the starting position (keeps angle).
3. Use the left thumb pad to strafe left/right and dolly forward/back, and the vertical strip to lift or lower the camera.
4. Once the shutter is active (motion rate above `0`), tap the red **`REC`** button. A red border and frame counter confirm Blender is recording keyframes.
5. Tap **`STOP`** to finish recording, pause tracking, and click **`Stop Server`** in Blender.
6. Scrub or press **`Spacebar`** in Blender to review the animation on **`CV Take`**, then save your `.blend` file.

---

## Controls: Direction, Locks, and Speed

| What You Want | Control |
| --- | --- |
| Reverse left/right panning | **Motion -> Invert & lock -> Invert direction -> Yaw** |
| Reverse up/down tilting | **Pitch** in the same row |
| Reverse horizon tilt | **Roll** |
| Reverse physical/manual movement | **X** (side to side), **Y** (elevation), **Z** (forward/back) |
| Hold an axis still | Select it in **Lock movement** (locks override inversion) |
| Reset axis controls | **Clear all axes** (clears both rows) |
| Restore tuning defaults | **Reset response** (restores scale, speed, and filtering) |
| Quickest camera response | **Motion -> Response -> Fast** (default) or **Raw response** |
| Reduce hand shake | Try **Smooth**, then tune stabilization and smoothing |
| Scale movement and turns | **Turn sensitivity** (`0.2x` to `3x`), **Movement scale**, **Joystick speed** |
| Change lens and DoF | Tap the lens readout (`50 mm ...`) for `8–300 mm` (presets `18–135 mm`), focus (`0.05–100 m`), aperture (`f/0.7–32`), and DoF |
| Clean live monitor | Tap **Grid** or **Preview**, or double-tap the live image to hide/restore HUD controls |

Direction changes apply to new movement. The **`INV`** and **`LOCK`** indicators show active overrides. Inversion, response settings, and send rate (`60 / 90 / 120 Hz`) persist across app restarts; locks clear between sessions.

### Tracking Modes

- **`3DoF` (default):** Uses gyroscope, rotation vector, and accelerometer fusion for rotation. Translation comes from the on-screen thumb pad and vertical lift strip.
- **`6DoF · ARCore`:** Pause tracking, open **Motion -> Tracking -> 6DoF · ARCore**, grant camera permission, and install/update Google Play Services for AR if prompted. Start tracking and move slowly near well-lit, textured surfaces until **`6DoF`** appears. If visual tracking is lost, rotation continues with IMU sensors and position holds without jumping on recovery.

---

## Screenshots

UI flow captured during testing (home screen, pairing, motion settings, live preview, tracking, recording, and Blender viewport/QR states):

### Android App

| Home Screen | Manual Pairing |
| :---: | :---: |
| ![Home Screen](screenshots/android_home.png) | ![Manual Pairing](screenshots/android_pairing.png) |

| Motion Controls | Live Blender Preview (50 mm) |
| :---: | :---: |
| ![Motion Controls](screenshots/android_motion.png) | ![Live Blender Preview](screenshots/android_live_preview.png) |

| Active 3DoF Tracking (24 mm) | Active Recording |
| :---: | :---: |
| ![Active 3DoF Tracking](screenshots/android_tracking.png) | ![Active Recording](screenshots/android_recording.png) |

### Blender Add-on

| Sidebar Panel | QR Pairing Overlay |
| :---: | :---: |
| ![Sidebar Panel](screenshots/blender_stopped.png) | ![QR Pairing Overlay](screenshots/blender_qr_overlay.png) |

| Active Tracking in Blender | Active Recording in Blender |
| :---: | :---: |
| ![Active Tracking in Blender](screenshots/blender_tracking.png) | ![Active Recording in Blender](screenshots/blender_recording.png) |

Note: The pairing code shown in the QR overlay screenshot came from a stopped, disposable local test server.

---

## Troubleshooting

| Symptom | Check |
| --- | --- |
| No QR code shown | Confirm the add-on is version `1.2.0`, click **Start Server** in the **CV Camera** tab, widen the 3D Viewport, and click **Show QR**. A paired server hides the QR. |
| QR does not scan | Use the app's **Scan QR code** button, brighten the monitor, avoid glare, step back slightly, and keep the full white border inside the frame. |
| Stuck retrying / unreachable | Confirm both devices are on the same private Wi-Fi (not guest Wi-Fi with isolation), allow Blender through the firewall for TCP + UDP, and click **Refresh QR** after switching networks. |
| Camera stays still | Ensure tracking is active, clear locks under **Motion -> Invert & lock**, and verify the `UDP` / `TCP` packet rate is above `0`. |
| No live preview | Keep a 3D Viewport open in Blender, switch shading to **Solid**, and toggle **Preview** off and on. |
| Lag or low FPS | Use **Solid** viewport shading, set send rate to **`60 Hz`**, choose the **Fast** preset, or disable **Preview** and watch the shot on the PC monitor. |
| Only `3DoF` available | Check camera permission, Google Play Services for AR, device ARCore support, lighting, and surface texture. |

---

## Verification and Building From Source

- **APK checks (`CV-camera-Tracker-1.2.0.apk`):** Package `dev.cvcamera.tracker`, `versionCode 3`, `versionName 1.2.0`, `minSdk 26`, `targetSdk 35`, `zipalign -c -P 16 4` passed (`0`), APK Signature Scheme v2 verified.
- **Blender add-on checks (`cv_camera_tracker.py`):** Exact byte-for-byte match with `blender/cv_camera_tracker.py` inside the source ZIP; all 4 headless checks (`blender_checks.py`) passed on **Blender 5.3.1**.
- **Source build prerequisites:** Android Studio with AGP `8.9.2`, JDK `17`, Android SDK Platform `35`, Build Tools `35.0.0`, and Platform-Tools. Extract `CV-camera-Tracker-1.2.0-source.zip` and open the folder containing `settings.gradle.kts`:

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
adb install -r .\app\build\outputs\apk\debug\app-debug.apk
```

---

## Security Notice

Pairing codes, control messages, motion packets, and preview frames travel **unencrypted** on the local network. Use only on a trusted private Wi-Fi network or personal hotspot, keep active pairing codes out of public screenshots and streams, and stop the server when done. Phone camera images stay on the phone.

## Dependencies

- Android app: Kotlin `2.1.20`, Jetpack Compose BOM `2025.05.01`, ARCore `1.51.0`, JourneyApps ZXing Android Embedded `4.3.0`, ZXing Core `3.5.3` (`Apache 2.0`).
- Blender add-on: embeds Project Nayuki QR Code generator `1.8.0` (`MIT`).
