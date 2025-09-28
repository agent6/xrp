# 00 — Setup and Mental Model

[Next: 01 — Drivetrain »](01-drivetrain.md)

Goal: Run Java code on your PC that talks to the XRP via the WPILib simulation client.

Prerequisites
- VS Code with WPILib extension (Java)
- Xbox controller (Driver Station sees it on USB 0)
- Connect to `XRP-<IDENT>` Wi‑Fi

Create the project (VS Code)
1) Open the Command Palette and run: “WPILib: Create a new project”
2) Choose “Example” → select “XRP Reference” → Language: Java
3) Pick a project folder and name; click Generate Project
4) Click “Open in New Window” when prompted

USB index (Driver Station)
- Plug the Xbox controller in and confirm it appears as USB 0. If it’s not 0, update `OI.DRIVER_PORT` in `Constants`.

Configure XRP host — exact Gradle block (in `build.gradle`)
```gradle
// Sets the XRP Client Host (update IP if you changed the XRP network)
wpi.sim.envVar("HALSIMXRP_HOST", "192.168.42.1")
wpi.sim.addXRPClient().defaultEnabled = true
```

Notes
- The default XRP AP IP is `192.168.42.1`. Change it if your XRP is different.
- Alternative: set the environment variable in your shell instead of Gradle, e.g.
  - Windows (PowerShell): `$env:HALSIMXRP_HOST="192.168.42.1"`
  - macOS/Linux (bash/zsh): `export HALSIMXRP_HOST=192.168.42.1`
  The Gradle setting above is sufficient for workshop consistency.

Run (Simulate Robot Code)
1) Connect your computer to the `XRP-<IDENT>` Wi‑Fi network
2) Ensure the Xbox controller is plugged in and recognized by the Driver Station
3) Press F5 (or run “WPILib: Simulate Robot Code”) to start the sim client
4) The code runs on your PC and talks to the XRP over Wi‑Fi; use the controller to drive when Teleop is enabled in the sim UI
5) Stop the simulation from the VS Code debug toolbar when finished

VS Code Sim UI
![VS Code simulation UI running XRP client](assets/vscode-sim.png)

---

[References]
- Readme → References 2 (Programming the XRP), 1 (Command-Based overview)

[Next: 01 — Drivetrain »](01-drivetrain.md)
[Next: 01 — Drivetrain »](01-drivetrain.md)

Mental model: Command-based structure
- `Robot` owns a `RobotContainer`
- `RobotContainer` wires Subsystems, Commands, and inputs
- Subsystems expose robot capabilities; Commands call methods on subsystems

Next: Build the drivetrain subsystem → 01-drivetrain.md
