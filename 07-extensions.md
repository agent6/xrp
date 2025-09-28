# 07 — Optional Extensions

[« Prev: 06 — Testing & Tips](06-testing-tips.md)

Use these stretch ideas to deepen command-based skills once the core tutorial runs.

Command composition
- Sequence: chain actions using `Commands.sequence(a, b, c)`.
- Parallel deadline: run in parallel but end when a “deadline” finishes: `Commands.deadline(deadline, others...)`.
- Example: drive forward for 2s, then stop.
```java
var driveThenStop = edu.wpi.first.wpilibj2.command.Commands.sequence(
  edu.wpi.first.wpilibj2.command.Commands
      .run(() -> drivetrain.arcadeDrive(0.4, 0.0), drivetrain)
      .withTimeout(2.0),
  edu.wpi.first.wpilibj2.command.Commands.runOnce(drivetrain::stop, drivetrain)
);
```
- Example: hold slow-mode while LB is held (deadline with a trigger)
```java
// In RobotContainer.configureBindings()
new edu.wpi.first.wpilibj2.command.button.Trigger(driver::getLeftBumper)
  .whileTrue(
    edu.wpi.first.wpilibj2.command.Commands.deadline(
      // deadline ends when button released
      edu.wpi.first.wpilibj2.command.Commands.waitUntil(() -> !driver.getLeftBumper()),
      // run while held
      edu.wpi.first.wpilibj2.command.Commands.startEnd(
        () -> drivetrain.enableSlowMode(true),
        () -> drivetrain.enableSlowMode(false),
        drivetrain))
  );
```

More autonomous options
- Build a longer path: drive → turn → drive.
```java
private edu.wpi.first.wpilibj2.command.Command threeStepAuto() {
  return edu.wpi.first.wpilibj2.command.Commands.sequence(
    edu.wpi.first.wpilibj2.command.Commands.run(() -> drivetrain.arcadeDrive(0.4, 0.0), drivetrain).withTimeout(1.0),
    edu.wpi.first.wpilibj2.command.Commands.run(() -> drivetrain.arcadeDrive(0.0, 0.35), drivetrain).withTimeout(0.9),
    edu.wpi.first.wpilibj2.command.Commands.run(() -> drivetrain.arcadeDrive(0.4, 0.0), drivetrain).withTimeout(1.0),
    edu.wpi.first.wpilibj2.command.Commands.runOnce(drivetrain::stop, drivetrain)
  );
}
```
- Add it to your `SendableChooser` in 04-autonomous.md alongside the others.

Telemetry (Java 2025)
- WPILib adds simple annotations to log fields/values.
- Minimal example in a subsystem:
```java
package frc.robot.subsystems;

import edu.wpi.first.wpilibj2.command.SubsystemBase;
import edu.wpi.first.wpilibj.telemetry.Telemetry; // example import; see docs for exact package

public class ExampleSubsystem extends SubsystemBase {
  @edu.wpi.first.wpilibj.telemetry.Logged
  private double lastSpeed = 0.0;

  public void setSpeed(double s) {
    lastSpeed = s;
    // set outputs ...
  }
}
```
- See Readme “References” for the latest docs and package names; API may change each season.

Drivetrain simulation (advanced)
- Follow the WPILib Drivetrain Simulation Tutorial to visualize motion.
- Typical flow:
  - Create a simulated drivetrain model (plant) and a pose estimator.
  - Update the sim each cycle (in `simulationPeriodic`).
  - Push robot pose and wheel speeds to a Field2d widget (Glass/Shuffleboard).
- Reference: Readme → Drivetrain Simulation Tutorial link.

References
- Readme → References 10 (Commands), 13 (Telemetry with Annotations), 14 (Drivetrain Simulation Tutorial)

---

[« Prev: 06 — Testing & Tips](06-testing-tips.md)
