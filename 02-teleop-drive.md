# 02 — Default Teleop Driving

[« Prev: 01 — Drivetrain](01-drivetrain.md) | [Next: 03 — Triggers »](03-triggers.md)

Goal: Set a default command that continuously drives with the Xbox controller.

Files
- `src/main/java/frc/robot/RobotContainer.java`

Option A: dedicated DefaultDrive command class
- `src/main/java/frc/robot/commands/DefaultDrive.java`

```java
package frc.robot.commands;

import java.util.function.DoubleSupplier;
import edu.wpi.first.wpilibj2.command.Command;
import frc.robot.subsystems.Drivetrain;

public class DefaultDrive extends Command {
  private final Drivetrain drive;
  private final DoubleSupplier fwd;
  private final DoubleSupplier rot;

  public DefaultDrive(Drivetrain drive, DoubleSupplier fwd, DoubleSupplier rot) {
    this.drive = drive;
    this.fwd = fwd;
    this.rot = rot;
    addRequirements(drive);
  }

  @Override
  public void execute() {
    drive.arcadeDrive(fwd.getAsDouble(), rot.getAsDouble());
  }

  @Override
  public boolean isFinished() { return false; }
}
```

Imports checklist (Option A)
```java
import java.util.function.DoubleSupplier;
import edu.wpi.first.wpilibj2.command.Command;
import frc.robot.subsystems.Drivetrain;
```

Using Option A in RobotContainer
```java
drivetrain.setDefaultCommand(
    new frc.robot.commands.DefaultDrive(
        drivetrain,
        () -> -driver.getLeftY(),
        () -> -driver.getRightX()));
```

RobotContainer.java
```java
package frc.robot;

import static frc.robot.Constants.OI.*;

import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj2.command.Commands;

import frc.robot.subsystems.Drivetrain;

public class RobotContainer {
  private final Drivetrain drivetrain = new Drivetrain();
  private final XboxController driver = new XboxController(DRIVER_PORT);

  public RobotContainer() {
    configureDefaultDrive();
  }

  private void configureDefaultDrive() {
    // Split‑stick arcade: left Y = forward (negated), right X = turn (negated)
    drivetrain.setDefaultCommand(
        Commands.run(
            () -> drivetrain.arcadeDrive(-driver.getLeftY(), -driver.getRightX()),
            drivetrain));
  }
}
```

Imports checklist (RobotContainer)
```java
import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj2.command.Commands;
import frc.robot.subsystems.Drivetrain;
```

Optional: tank drive
```java
drivetrain.setDefaultCommand(
    Commands.run(
        () -> drivetrain.tankDrive(-driver.getLeftY(), -driver.getRightY()),
        drivetrain));
```

Test
- Press F5 (Simulate). Move sticks and observe movement.
- If forward is backwards, flip the inversion booleans in `Constants.Drive`.

Controller mapping
![Xbox controller mapping for arcade drive (Left Y = forward/back, Right X = turn)](assets/controller-mapping.png)

ASCII fallback (quick reference)
```
   ┌───────────────────────────────┐
   │           Xbox One            │
   └───────────────────────────────┘

   Left Stick (Y)        Right Stick (X)
      ↑  forward             →  turn right
      │                         
      ↓  reverse             ←  turn left

   A (hold): drive forward slowly
   B (press): toggle slow‑mode
   X (hold): emergency stop
```

Pitfalls
- If the controller doesn’t respond, check the Driver Station USB order and ensure the VS Code sim window has focus.
- If the wrong USB index is used, change `OI.DRIVER_PORT` (default 0).

References
- Readme → References 10 (Commands), 11 (Subsystem), 1 (Command-Based overview)

---

[« Prev: 01 — Drivetrain](01-drivetrain.md) | [Next: 03 — Triggers »](03-triggers.md)
