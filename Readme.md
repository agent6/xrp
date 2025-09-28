# XRP Command-Based Programming Tutorial (Java)

Build a Command-based WPILib project to control the XRP robot from your PC (simulation client talks to the robot over Wi‑Fi). This tutorial is hands-on: copy/paste snippets into a fresh WPILib XRP project and run.

What You’ll Have at the End
- Drives arcade/tank via `XboxController`
- Uses an XRP-specific drivetrain subsystem built with `XRPMotor` + `DifferentialDrive`
- Has trigger/button bindings for actions
- Offers selectable autonomous routines via `SendableChooser`
- (Stretch) Uses the XRP’s gyro (`XRPGyro`) to turn to angle

How to use this tutorial:
- Start at 00-setup, then proceed in order. Each section compiles independently as you go.
- All code references assume a Java project created from WPILib → Example → “XRP Reference”.

WPILib Version
- Season: 2025 (Java)
- Tested with: WPILib 2025.3.x
- Note: WPILib APIs evolve each season. If using a different year, confirm class/package names and links in References still match your installed version.

Code Snippet Style
- Snippets are drop‑in full files unless otherwise labeled.
- Each code block includes a file hint (e.g., “RobotContainer.java” or the full path) above the block.
- “Imports checklist” blocks list the minimal imports to add if your IDE doesn’t auto‑import.

Common Pitfalls
- Inversions: If forward/backward is reversed, flip `LEFT_INVERTED` or `RIGHT_INVERTED` in `Constants.Drive`.
- Deadband creep: Increase `DEADBAND` if the robot moves with sticks centered.
- USB index: Ensure the Xbox controller is at USB 0 in the Driver Station; change `OI.DRIVER_PORT` if needed.
- Sim focus: Keep the VS Code simulation window focused for controller input to be read.

Table of Contents
- 00 — Setup and mental model: 00-setup.md
- 01 — Drivetrain subsystem: 01-drivetrain.md
- 02 — Default teleop driving: 02-teleop-drive.md
- 03 — Trigger/button bindings: 03-triggers.md
- 04 — Autonomous chooser: 04-autonomous.md
- 05 — Stretch: Gyro turn-to-angle: 05-gyro-turn.md
- 06 — Testing & tips: 06-testing-tips.md
- 07 — Optional extensions: 07-extensions.md

Agenda (120 minutes)
- Part A — Setup & mental model (15 min) → 00-setup.md
- Part B — Build the drivetrain subsystem (25 min) → 01-drivetrain.md
- Part C — Default teleop driving (20 min) → 02-teleop-drive.md
- Part D — Button/trigger commands (15 min) → 03-triggers.md
- Part E — Autonomous with SendableChooser (20 min) → 04-autonomous.md
- Part F — Stretch: Gyro turn-to-angle (20 min) → 05-gyro-turn.md
- Part G — Testing & tips (5 min) → 06-testing-tips.md

Quick run checklist:
- Create the “XRP Reference” example (Java)
- Ensure `HALSIMXRP_HOST` in `build.gradle` is your XRP IP (default 192.168.42.1)
- Connect to `XRP-<IDENT>` Wi‑Fi
- Plug in an Xbox controller (USB 0)
- Press F5 (Simulate Robot Code)
 - Keep the VS Code sim window focused to read controller input

If you need a starter constants file, begin in 01-drivetrain.md.

Screenshots
- Controller mapping: assets/controller-mapping.png
- Auto chooser: assets/auto-chooser.png
 - VS Code sim UI: assets/vscode-sim.png

References
- [1] Command-Based Programming — FIRST Robotics Competition documentation: https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html
- [2] Programming the XRP — FIRST Robotics Competition documentation: https://docs.wpilib.org/en/stable/docs/xrp-robot/programming-xrp.html
- [3] WPILib XRP API (edu.wpi.first.wpilibj.xrp): https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/xrp/package-summary.html
- [4] DifferentialDrive (WPILib API): https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/drive/DifferentialDrive.html
- [5] Choosing an Autonomous Program — WPILib Docs: https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/choosing-an-autonomous-program-from-smartdashboard.html
- [6] Structuring a Command-Based Robot Project — WPILib Docs: https://docs.wpilib.org/en/stable/docs/software/commandbased/structuring-command-based-project.html
- [7] Binding Commands to Triggers — WPILib Docs: https://docs.wpilib.org/en/stable/docs/software/commandbased/binding-commands-to-triggers.html
- [8] XRPGyro (WPILib API): https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/xrp/XRPGyro.html
- [9] XRPMotor (WPILib API): https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/xrp/XRPMotor.html
- [10] Commands — WPILib Docs: https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html
- [11] Subsystem (WPILib API): https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj2/command/Subsystem.html
- [12] XRP Hardware Support — WPILib Docs: https://docs.wpilib.org/en/stable/docs/xrp-robot/hardware-support.html
- [13] Robot Telemetry with Annotations (Java Only) — WPILib Docs (2025): https://docs.wpilib.org/en/stable/docs/software/telemetry/robot-telemetry-with-annotations.html
- [14] Drivetrain Simulation Tutorial — WPILib Docs: https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/drivesim-tutorial/index.html
