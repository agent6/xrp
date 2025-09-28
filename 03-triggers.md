# 03 — Trigger/Button Bindings

[« Prev: 02 — Teleop Drive](02-teleop-drive.md) | [Next: 04 — Autonomous »](04-autonomous.md)

Goal: Bind controller buttons to actions (drive straight, toggle slow mode, stop).

Files
- `src/main/java/frc/robot/subsystems/Drivetrain.java` (already has `enableSlowMode` from 01)
- `src/main/java/frc/robot/RobotContainer.java`

RobotContainer.java (bindings)
```java
package frc.robot;

import static frc.robot.Constants.OI.*;

import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj2.command.Commands;
import edu.wpi.first.wpilibj2.command.button.Trigger;

import frc.robot.subsystems.Drivetrain;

public class RobotContainer {
  private final Drivetrain drivetrain = new Drivetrain();
  private final XboxController driver = new XboxController(DRIVER_PORT);

  private boolean slowMode = false;

  public RobotContainer() {
    configureDefaultDrive();
    configureBindings();
  }

  private void configureDefaultDrive() {
    drivetrain.setDefaultCommand(
        Commands.run(
            () -> drivetrain.arcadeDrive(-driver.getLeftY(), -driver.getRightX()),
            drivetrain));
  }

  private void configureBindings() {
    // Hold A: drive straight slowly
    new Trigger(driver::getAButton)
        .whileTrue(Commands.run(() -> drivetrain.arcadeDrive(0.25, 0.0), drivetrain));

    // Press B: toggle slow-mode
    new Trigger(driver::getBButton)
        .onTrue(Commands.runOnce(() -> {
          slowMode = !slowMode;
          drivetrain.enableSlowMode(slowMode);
        }, drivetrain));

    // Hold X: emergency stop
    new Trigger(driver::getXButton)
        .whileTrue(Commands.run(drivetrain::stop, drivetrain));
  }
}
```

Imports checklist (bindings)
```java
import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj2.command.Commands;
import edu.wpi.first.wpilibj2.command.button.Trigger;
import frc.robot.subsystems.Drivetrain;
```

Test
- Hold A to drive forward; release to stop.
- Tap B to toggle slow mode (reduced top speed).
- Hold X to stop immediately.

Notes
- WhileTrue bindings run only while the button is held; the default drive resumes on release.
- The slow‑mode toggle persists until toggled off again with B.

References
- Readme → References 7 (Binding Commands to Triggers), 10 (Commands)

---

[« Prev: 02 — Teleop Drive](02-teleop-drive.md) | [Next: 04 — Autonomous »](04-autonomous.md)
