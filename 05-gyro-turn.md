# 05 — Stretch: Turn-to-Angle with XRPGyro + PID

[« Prev: 04 — Autonomous](04-autonomous.md) | [Next: 06 — Testing & Tips »](06-testing-tips.md)

Goal: Use the XRP’s gyro to turn to a heading using a PID loop.

Files
- `src/main/java/frc/robot/Constants.java` (TurnPID constants)
- `src/main/java/frc/robot/subsystems/GyroIO.java`
- `src/main/java/frc/robot/commands/TurnToAngle.java`
- `src/main/java/frc/robot/RobotContainer.java` (Y button binding)

Constants.java (add inside `Constants`)
```java
public static final class TurnPID {
  public static final double KP = 0.02;
  public static final double KI = 0.0;
  public static final double KD = 0.001;
  public static final double TOLERANCE_DEG = 2.0;
  public static final double MAX_TURN_SPEED = 0.6;
}
```

GyroIO.java
```java
package frc.robot.subsystems;

import edu.wpi.first.wpilibj2.command.SubsystemBase;
import edu.wpi.first.wpilibj.xrp.XRPGyro;

public class GyroIO extends SubsystemBase {
  private final XRPGyro gyro = new XRPGyro();
  private double offsetDeg = 0.0;

  public void zeroHeading() {
    offsetDeg = gyro.getAngle();
  }

  public double getAngleDeg() {
    return gyro.getAngle() - offsetDeg;
  }
}
```

Imports checklist (GyroIO)
```java
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import edu.wpi.first.wpilibj.xrp.XRPGyro;
```

TurnToAngle.java
```java
package frc.robot.commands;

import edu.wpi.first.math.controller.PIDController;
import edu.wpi.first.wpilibj2.command.Command;
import frc.robot.subsystems.Drivetrain;
import frc.robot.subsystems.GyroIO;

import static frc.robot.Constants.TurnPID.*;

public class TurnToAngle extends Command {
  private final Drivetrain drive;
  private final GyroIO gyro;
  private final double targetDeg;
  private final PIDController pid = new PIDController(KP, KI, KD);

  public TurnToAngle(Drivetrain drive, GyroIO gyro, double targetDeg) {
    this.drive = drive;
    this.gyro = gyro;
    this.targetDeg = targetDeg;
    addRequirements(drive);
    pid.enableContinuousInput(-180.0, 180.0);
    pid.setTolerance(TOLERANCE_DEG);
  }

  @Override
  public void execute() {
    double out = pid.calculate(gyro.getAngleDeg(), targetDeg);
    if (out > MAX_TURN_SPEED) out = MAX_TURN_SPEED;
    if (out < -MAX_TURN_SPEED) out = -MAX_TURN_SPEED;
    drive.arcadeDrive(0.0, out);
  }

  @Override
  public boolean isFinished() { return pid.atSetpoint(); }

  @Override
  public void end(boolean interrupted) { drive.stop(); }
}
```

Imports checklist (TurnToAngle)
```java
import edu.wpi.first.math.controller.PIDController;
import edu.wpi.first.wpilibj2.command.Command;
import frc.robot.subsystems.Drivetrain;
import frc.robot.subsystems.GyroIO;
```

Bind to Y button (in `RobotContainer.configureBindings()`)
```java
new edu.wpi.first.wpilibj2.command.button.Trigger(driver::getYButton)
    .onTrue(new frc.robot.commands.TurnToAngle(drivetrain, new frc.robot.subsystems.GyroIO(), 90.0));
```

Tuning tips
- Increase `KP` if it’s too slow; reduce if oscillating.
- Keep `KD` small for damping; `KI` usually stays 0.

References
- Readme → References 8 (XRPGyro), 10 (Commands)

---

[« Prev: 04 — Autonomous](04-autonomous.md) | [Next: 06 — Testing & Tips »](06-testing-tips.md)
