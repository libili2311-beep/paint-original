# ČAWASAŁị Paint Studio Android 0.4 prototype

## Build the APK from a phone or computer using GitHub Actions
1. Create a new GitHub repository.
2. Upload the contents of this folder (including the `.github` folder).
3. Open the repository's **Actions** tab and run **Build Android APK** (or push to `main`).
4. Download the `Cawasali-Paint-0.4-debug` artifact from the completed workflow.
5. Extract it and install `app-debug.apk` on the Galaxy S25 Ultra. Android may ask you to allow installs from that source.

## Controller mapping
- L1 / L3: previous ink
- R1 / R3: next ink
- D-pad up/down: brush size
- L2 / R2: draw at left-stick position

## Prototype limitations
- The controller mapping uses Android generic gamepad/joystick events. Exact DualShock 4 axis behavior can vary by Android version and controller firmware; test and adjust after pairing.
- Android's standard public game-controller API does not provide a general way to set the DualShock 4 light bar. The on-screen LED preview follows ink color, but physical light-bar sync is not implemented.
- This is an unsigned debug APK, not a Play Store release.
