# 06 — Testing & Tips

[« Prev: 05 — Gyro Turn](05-gyro-turn.md) | [Next: 07 — Optional Extensions »](07-extensions.md)

Dashboards
- Use Shuffleboard/Glass to see the autonomous chooser and command/subsystem widgets.
- Ensure the SmartDashboard key is visible: "Auto Selector" from 04-autonomous.md.

Inversion fixes
- If forward is backward, flip `LEFT_INVERTED` / `RIGHT_INVERTED` in `Constants.Drive`.
- If turning feels reversed, swap which stick axis you negate in `RobotContainer`.

Deadband
- Adjust `DEADBAND` if the robot creeps with centered sticks.

XRP specifics
- Code runs on your PC; ensure `HALSIMXRP_HOST` is set and you are on the XRP Wi‑Fi.
- Prefer XRP classes (`XRPMotor`, `XRPGyro`, `XRPServo`) over PWM-based motor controllers.
- Ensure the VS Code simulation window has focus so controller input is read.

Platform notes (controllers + sim focus)
- Windows: Use an Xbox controller (XInput). Verify it in the Driver Station USB tab and Windows Game Controllers. If the controller is not index 0, change `OI.DRIVER_PORT`.
- macOS: Grant VS Code “Input Monitoring” permissions if prompts appear. Some third‑party controllers may map axes differently; prefer Xbox/official.
- Linux: Ensure your user can read joystick devices (e.g., in the `input` group). Some desktops require granting VS Code focus to capture inputs.
- All platforms: Keep the VS Code sim/debug window focused while driving; otherwise inputs may be ignored.

Next steps
- Add a “Do Nothing” autonomous as a safety default.
- Try tank drive teleop (two sticks) for practice.

References
- Readme → References 1 (Command-Based overview), 14 (Drivetrain Simulation Tutorial)

---

[« Prev: 05 — Gyro Turn](05-gyro-turn.md) | [Next: 07 — Optional Extensions »](07-extensions.md)
