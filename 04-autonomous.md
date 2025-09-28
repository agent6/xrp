# 04 — Autonomous Selection via SendableChooser

[« Prev: 03 — Triggers](03-triggers.md) | [Next: 05 — Gyro Turn »](05-gyro-turn.md)

Goal: Offer multiple autonomous routines selectable on the dashboard.

Files
- `src/main/java/frc/robot/Constants.java` (Auto constants)
- `src/main/java/frc/robot/RobotContainer.java` (chooser and autos)
- `src/main/java/frc/robot/Robot.java` (schedule selected auto)

Constants.java (add inside `Constants`)
```java
public static final class Auto {
  public static final double AUTO_FWD_SPEED = 0.4;
  public static final double AUTO_TURN_SPEED = 0.35;
  public static final double DRIVE_STRAIGHT_TIME_S = 2.0;
}
```

RobotContainer.java
```java
package frc.robot;

import static frc.robot.Constants.Auto.*;
import static frc.robot.Constants.OI.*;

import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj.smartdashboard.SendableChooser;
import edu.wpi.first.wpilibj.smartdashboard.SmartDashboard;
import edu.wpi.first.wpilibj2.command.Command;
import edu.wpi.first.wpilibj2.command.Commands;

import frc.robot.subsystems.Drivetrain;

public class RobotContainer {
  private final Drivetrain drivetrain = new Drivetrain();
  private final XboxController driver = new XboxController(DRIVER_PORT);

  private final SendableChooser<Command> autoChooser = new SendableChooser<>();

  public RobotContainer() {
    configureDefaultDrive();
    configureBindings();
    configureAutonomousChooser();
  }

  private void configureDefaultDrive() {
    drivetrain.setDefaultCommand(
        Commands.run(
            () -> drivetrain.arcadeDrive(-driver.getLeftY(), -driver.getRightX()),
            drivetrain));
  }

  private void configureBindings() { /* from 03-triggers.md */ }

  private void configureAutonomousChooser() {
    // Safety-first default: do nothing unless a specific auto is chosen
    autoChooser.setDefaultOption("Do nothing (safe)", Commands.none());
    autoChooser.addOption("Simple: drive forward", simpleAuto());
    autoChooser.addOption("Complex: out-and-turn", complexAuto());
    SmartDashboard.putData("Auto Selector", autoChooser);
  }

  public Command getAutonomousCommand() {
    return autoChooser.getSelected();
  }

  private Command simpleAuto() {
    return Commands.sequence(
        Commands.run(() -> drivetrain.arcadeDrive(AUTO_FWD_SPEED, 0.0), drivetrain)
            .withTimeout(DRIVE_STRAIGHT_TIME_S),
        Commands.runOnce(drivetrain::stop, drivetrain));
  }

  private Command complexAuto() {
    return Commands.sequence(
        Commands.run(() -> drivetrain.arcadeDrive(AUTO_FWD_SPEED, 0.0), drivetrain).withTimeout(1.5),
        Commands.run(() -> drivetrain.arcadeDrive(0.0, AUTO_TURN_SPEED), drivetrain).withTimeout(1.0),
        Commands.runOnce(drivetrain::stop, drivetrain));
  }
}
```

Imports checklist (chooser + autos)
```java
import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj.smartdashboard.SendableChooser;
import edu.wpi.first.wpilibj.smartdashboard.SmartDashboard;
import edu.wpi.first.wpilibj2.command.Command;
import edu.wpi.first.wpilibj2.command.Commands;
import frc.robot.subsystems.Drivetrain;
```

Robot.java
```java
package frc.robot;

import edu.wpi.first.wpilibj.TimedRobot;
import edu.wpi.first.wpilibj2.command.Command;

public class Robot extends TimedRobot {
  private RobotContainer container;
  private Command autonomousCommand;

  @Override
  public void robotInit() {
    container = new RobotContainer();
  }

  @Override
  public void autonomousInit() {
    autonomousCommand = container.getAutonomousCommand();
    if (autonomousCommand != null) {
      autonomousCommand.schedule();
    }
  }

  @Override
  public void teleopInit() {
    // Best practice: cancel autonomous when teleop starts
    if (autonomousCommand != null) {
      autonomousCommand.cancel();
      autonomousCommand = null;
    }
  }
}
```

Imports checklist (Robot)
```java
import edu.wpi.first.wpilibj.TimedRobot;
import edu.wpi.first.wpilibj2.command.Command;
```

Test
- Open SmartDashboard/Shuffleboard and find “Auto Selector”.
- By default, "Do nothing (safe)" runs. Choose another and enable Autonomous to observe behavior.

Chooser screenshot
![SmartDashboard with Auto Selector chooser](assets/auto-chooser.png)

References
- Readme → References 5 (Choosing an Autonomous Program), 10 (Commands)

---

[« Prev: 03 — Triggers](03-triggers.md) | [Next: 05 — Gyro Turn »](05-gyro-turn.md)

Note: Runnable-style vs Command-style autos
- This section uses Command-style autos (`SendableChooser<Command>`), which integrates with the scheduler (lifecycle, interruptions, and dashboard visibility).
- Runnable-style autos use `SendableChooser<Runnable>` and call `.run()` in `autonomousInit()`. It’s concise but bypasses some scheduler features.

Runnable alternative (minimal):
```java
// In RobotContainer
private final edu.wpi.first.wpilibj.smartdashboard.SendableChooser<Runnable> runnableChooser = new edu.wpi.first.wpilibj.smartdashboard.SendableChooser<>();

private void configureAutonomousChooserRunnable() {
  runnableChooser.setDefaultOption("Do nothing (safe)", () -> {});
  runnableChooser.addOption("Simple: forward", () ->
      edu.wpi.first.wpilibj2.command.Commands
        .run(() -> drivetrain.arcadeDrive(AUTO_FWD_SPEED, 0.0), drivetrain)
        .withTimeout(DRIVE_STRAIGHT_TIME_S)
        .andThen(() -> drivetrain.stop())
        .schedule());
  edu.wpi.first.wpilibj.smartdashboard.SmartDashboard.putData("Auto Selector (Runnable)", runnableChooser);
}

public Runnable getSelectedAutoRunnable() {
  return runnableChooser.getSelected();
}

// In Robot.autonomousInit()
Runnable auto = container.getSelectedAutoRunnable();
if (auto != null) auto.run();
```
