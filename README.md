# AERO Addons SIM

A password-protected VEX autonomous route simulation and telemetry comparison workbench for macOS, Windows and Linux.

## Robot Rig and SDKs

SIM v0.4 brings a unified device registry, dedicated chassis and localization configuration, optional add-on settings, and a five-file editable C++ workspace. Profile Lab explains timed trajectory planning separately from full autonomous tests and recorded-run comparison. The [Robot Rig SDK guide](https://official-3796b.github.io/AERO-Addons-Developer-SDK/robot-rig.html) explains the authenticated, declarative configuration and localization provider contract.

SIM includes a reference layout for RECF Achieve Pinnacle v4.0 and configurable generic arenas. Use the [Field SDK](https://github.com/Official-3796B/AERO-Addons-Field-SDK) to validate and import custom field geometry. The [unified Developer SDK](https://official-3796b.github.io/AERO-Addons-Developer-SDK/simulation.html) documents the required simulator companion workflow for future Depot features. Compatible authenticated companions can be added independently, without rebuilding the app. Detailed protected feature documentation is available only after unlocking.

## Practice clamp and code editing

SIM v0.4.2 adds an optional simulated one-pin clamp fixture driven by a configured virtual digital output, with playback of jaw state and virtual pickup/delivery counters. It also adds local C++ syntax highlighting, editor themes and completion suggestions. Practice results are modeled, not physical scoring or robot-validation evidence.

## Download

Use the [latest release](https://github.com/Official-3796B/AERO-Addons-SIM/releases/latest) for your platform. The release contains the compiled program and authenticated encrypted runtime, not the source. The detailed user guide is available after unlocking the app.

- macOS (Apple silicon): extract the ZIP, then move AERO Addons SIM.app to Applications. The application is ad-hoc signed, not Apple-notarized.
- Windows x64: extract the ZIP, then launch AERO-Addons-SIM.exe.
- Linux x64: unpack the tar.gz, then launch AERO-Addons-SIM from that folder in a terminal.

Enter the team passphrase at the authorized unlock prompts. On supported Macs, v0.4.1 adds optional Touch ID or Mac login-password unlock after a successful team-passphrase sign-in. Only a device-bound encrypted credential is remembered; direct team-password entry remains available. Windows and Linux use the existing unlock flow. Verify the downloaded archive with the release's SHA256SUMS.txt. Use the published binaries only from this repository.

AERO Addons SIM compares simulated and recorded onboard-pose estimates, not external physical ground truth. It is a supervised practice tool, not a full V5 firmware emulator. It never runs or uploads robot firmware. Every candidate modification needs real, supervised validation; follow the applicable competition's student-centered and AI rules.

Project credit: Bird’s Aren’t Real (RECF Team 3796B), core contributors Offbrand_Window and SilentZ870. Independent project; not endorsed by VEX, RECF, PROS, or LemLib.
