# AERO Addons SIM

A password-protected VEX autonomous route simulation and telemetry comparison workbench for macOS, Windows and Linux.

## Robot Rig and SDKs

SIM v0.4 brings a unified device registry, dedicated chassis and localization configuration, optional add-on settings, and a five-file editable C++ workspace. Profile Lab explains timed trajectory planning separately from full autonomous tests and recorded-run comparison. The [Robot Rig SDK guide](https://official-3796b.github.io/AERO-Addons-Developer-SDK/robot-rig.html) explains the authenticated, declarative configuration and localization provider contract.

SIM includes a reference layout for RECF Achieve Pinnacle v4.0 and configurable generic arenas. Use the [Field SDK](https://github.com/Official-3796B/AERO-Addons-Field-SDK) to validate and import custom field geometry. The [unified Developer SDK](https://official-3796b.github.io/AERO-Addons-Developer-SDK/simulation.html) documents the required simulator companion workflow for future Depot features. Compatible authenticated companions can be added independently, without rebuilding the app. Detailed protected feature documentation is available only after unlocking.

## Code editor and project menus

SIM includes local C++ syntax highlighting, editor themes and completion suggestions. v0.4.3 fixes project file selection and editor refresh and organizes secondary commands into macOS menus or compact portable tool groups. Claw and other pneumatic commands use normal virtual ADI digital outputs; there is no separate simulated pin-transfer fixture. Existing project code remains supported. Practice results are modeled, not physical scoring or robot-validation evidence.

## Field appearance and object physics

SIM v0.5.0 expands the built-in RECF Achieve Pinnacle v4.0 practice field with richer goal, pin, cup, loader and surface visuals. Solid objects can be fixed or movable: the robot can push loose pins and cups, fixed field structures block motion, and simulated distance sensors observe the current object positions. Playback shows the movement of field pieces as well as the robot. Older saved projects keep their embedded field and recorded runs; the previous static Pinnacle layout is also available for compatibility.

Create your own fixed or movable field objects using the [Field SDK v1.1.0](https://github.com/Official-3796B/AERO-Addons-Field-SDK/releases/tag/v1.1.0). Schema 1 remains backwards compatible: omitted physics leaves solid elements fixed; optional appearance changes their rendering. Physics is a deterministic top-down approximation of planar collisions, not a full 3D rigid-body or match-scoring simulator. It does not model lifting, grasping, stacking, falling or pin scoring, and field dimensions and object behavior must be checked against real hardware before relying on a practice run.

## CAD artwork and editable hitboxes

SIM v0.5.1 supports embedded PNG field artwork and separate static compound hitboxes. Use the [Field SDK v1.2.0](https://github.com/Official-3796B/AERO-Addons-Field-SDK/releases/tag/v1.2.0) offline field editor to calibrate an orthographic CAD export, draw and rotate collision rectangles, and export a self-contained `.aerofield.json`. Import it in SIM and turn on the contact and range hitbox overlay to verify alignment. Artwork never determines physical geometry automatically.

The bundled Pinnacle practice field now separates decorative loader frames from centered fixed pin-and-cup targets. These targets represent a loaded/restocked practice fixture, not the official starting configuration. Existing saved fields remain pinned, and the earlier dynamic layout remains a legacy preset. Planar shape approximations do not model gripping or scoring.

## Custom robot footprint and artwork

SIM v0.5.2 adds a robot footprint editor to Robot Rig. Import a top-down orthographic CAD export or PNG image, calibrate the robot’s dimensions in inches, then draw and rotate up to 16 rectangular hitboxes around its rigid geometry. The image is visual only; the configured rectangles determine planar collision and pushing in guarded and native simulation. The editor is available on macOS and the portable workbench, and the artwork and collision geometry are stored with the project. Existing saves without custom hitboxes retain the rectangular chassis model.

This is a calibrated 2D approximation, not automated native CAD reconstruction, articulated 3D geometry, or physical scoring verification. Use the contact overlay to inspect alignment and confirm geometry on the actual robot before practice.

## Contact response, editor diagnostics and field coordinates

SIM v0.6.0 improves planar collision response. A blocked chassis can keep attempting its commanded motion; a glancing impact may slide or pivot, and movable objects respond to their mass, friction and contact geometry. The simulator distinguishes motor shaft motion from achieved chassis motion and includes achieved lateral movement in modeled tracking sensors. Ordinary C++ exit conditions and motion timeouts still apply. This is a bounded top-down practice model, not a physical collision or scoring certificate.

The editor now runs debounced, syntax-only C++ diagnostics in the existing authenticated isolated compiler. Errors and warnings are marked in red and yellow, including across editable source and header files, with explanations and source navigation. A missing compiler or locked/unverified dependencies is reported as unavailable. Syntax checks do not link or execute the autonomous routine; use Compile & Run C++ for a complete simulation. On Windows and Linux, this requires an available supported isolated toolchain. Hover over the field to see the corresponding X/Y coordinates in inches, using the field center as origin.

## Collision performance

SIM v0.6.1 uses conservative spatial filtering and meters actual collision work instead of repeatedly charging unrelated field geometry. Detailed robot footprints and longer motions can run without prematurely reaching the work limit, while the same collision response, simulation time step and safety cap remain intact. Existing projects do not need to be simplified or converted.

## Download

Use the [latest release](https://github.com/Official-3796B/AERO-Addons-SIM/releases/latest) for your platform. The release contains the compiled program and authenticated encrypted runtime, not the source. The detailed user guide is available after unlocking the app.

- macOS (Apple silicon): extract the ZIP, then move AERO Addons SIM.app to Applications. The application is ad-hoc signed, not Apple-notarized.
- Windows x64: extract the ZIP, then launch AERO-Addons-SIM.exe.
- Linux x64: unpack the tar.gz, then launch AERO-Addons-SIM from that folder in a terminal.

Enter the team passphrase at the authorized unlock prompts. On supported Macs, v0.4.1 adds optional Touch ID or Mac login-password unlock after a successful team-passphrase sign-in. Only a device-bound encrypted credential is remembered; direct team-password entry remains available. Windows and Linux use the existing unlock flow. Verify the downloaded archive with the release's SHA256SUMS.txt. Use the published binaries only from this repository.

AERO Addons SIM compares simulated and recorded onboard-pose estimates, not external physical ground truth. It is a supervised practice tool, not a full V5 firmware emulator. It never runs or uploads robot firmware. Every candidate modification needs real, supervised validation; follow the applicable competition's student-centered and AI rules.

Project credit: Bird’s Aren’t Real (RECF Team 3796B), core contributors Offbrand_Window and SilentZ870. Independent project; not endorsed by VEX, RECF, PROS, or LemLib.
