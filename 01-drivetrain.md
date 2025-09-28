# 01 — Drivetrain Subsystem (XRPMotor + DifferentialDrive)

[« Prev: 00 — Setup](00-setup.md) | [Next: 02 — Teleop Drive »](02-teleop-drive.md)

What you’ll add
- Constants for drivetrain + driver port
- `Drivetrain` subsystem using `XRPMotor` and `DifferentialDrive`

Files
- `src/main/java/frc/robot/Constants.java`
- `src/main/java/frc/robot/subsystems/Drivetrain.java`

Constants.java
```java
package frc.robot;

public final class Constants {
  public static final class Drive {
    public static final int LEFT_MOTOR_ID  = 0;
    public static final int RIGHT_MOTOR_ID = 1;

    public static final double DEADBAND = 0.08;
    public static final double MAX_OUTPUT = 1.0;

    public static final boolean LEFT_INVERTED = false;
    public static final boolean RIGHT_INVERTED = true; // flip if needed
  }

  public static final class OI {
    public static final int DRIVER_PORT = 0;
  }
}
```

Drivetrain.java
```java
package frc.robot.subsystems;

import static frc.robot.Constants.Drive.*;

import edu.wpi.first.wpilibj2.command.SubsystemBase;
import edu.wpi.first.wpilibj.xrp.XRPMotor;
import edu.wpi.first.wpilibj.drive.DifferentialDrive;
import edu.wpi.first.wpilibj.motorcontrol.MotorControllerGroup;
import edu.wpi.first.math.MathUtil;

public class Drivetrain extends SubsystemBase {
  private final XRPMotor leftMotor  = new XRPMotor(LEFT_MOTOR_ID);
  private final XRPMotor rightMotor = new XRPMotor(RIGHT_MOTOR_ID);

  private final MotorControllerGroup leftGroup  = new MotorControllerGroup(leftMotor);
  private final MotorControllerGroup rightGroup = new MotorControllerGroup(rightMotor);

  private final DifferentialDrive drive = new DifferentialDrive(leftGroup, rightGroup);

  public Drivetrain() {
    leftGroup.setInverted(LEFT_INVERTED);
    rightGroup.setInverted(RIGHT_INVERTED);
    drive.setMaxOutput(MAX_OUTPUT);
  }

  public void arcadeDrive(double fwd, double rot) {
    double x = MathUtil.applyDeadband(fwd, DEADBAND);
    double z = MathUtil.applyDeadband(rot, DEADBAND);
    drive.arcadeDrive(x, z, true);
  }

  public void tankDrive(double left, double right) {
    double l = MathUtil.applyDeadband(left, DEADBAND);
    double r = MathUtil.applyDeadband(right, DEADBAND);
    drive.tankDrive(l, r, true);
  }

  public void stop() {
    drive.stopMotor();
  }

  // Optional: used later in triggers section for slow-mode
  public void enableSlowMode(boolean slow) {
    drive.setMaxOutput(slow ? 0.5 : MAX_OUTPUT);
  }
}
```

Imports checklist
```java
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import edu.wpi.first.wpilibj.xrp.XRPMotor;
import edu.wpi.first.wpilibj.drive.DifferentialDrive;
import edu.wpi.first.wpilibj.motorcontrol.MotorControllerGroup;
import edu.wpi.first.math.MathUtil;
```

Notes
- `XRPMotor` is the XRP-specific motor controller and plugs into WPILib’s motor interfaces, so it works seamlessly with `DifferentialDrive`.
- `DifferentialDrive` converts forward/turn inputs into left/right outputs and includes built-in squaring and safety helpers.
- `stop()` calls `stopMotor()` on the drive to immediately command zero output on both sides.

Pitfalls
- If the robot drives backward when pushing forward, flip one or both inversion flags in `Constants.Drive`.

Test quickly
- Ensure the project compiles. You’ll wire controls next (02-teleop-drive.md).

---

[References]
- Readme → References 9 (XRPMotor), 4 (DifferentialDrive), 3 (XRP API)

[« Prev: 00 — Setup](00-setup.md) | [Next: 02 — Teleop Drive »](02-teleop-drive.md)
