To make your robot move toward an AprilTag in autonomous mode, you’ll need:
	1.	PhotonVision for AprilTag Detection
	2.	A way to process AprilTag positions and determine movement
	3.	A drivetrain subsystem to move the robot
	4.	A command to drive toward the tag

⸻

🛠 Steps to Implement:

1️⃣ Make Sure PhotonVision is Installed

Your build.gradle should include:

dependencies {
    implementation 'org.photonvision:photonlib:2025.2.1'
}

Then, run ./gradlew build to ensure it compiles.

⸻

2️⃣ Update Your Vision Subsystem

Modify Vision.java to calculate the robot’s movement based on AprilTag detection.

package frc.robot.subsystems;

import org.photonvision.PhotonCamera;
import org.photonvision.targeting.PhotonPipelineResult;
import org.photonvision.targeting.PhotonTrackedTarget;
import edu.wpi.first.math.geometry.Transform2d;
import edu.wpi.first.wpilibj2.command.SubsystemBase;

public class Vision extends SubsystemBase {
    private final PhotonCamera camera = new PhotonCamera("FHD_Camera"); // Replace with your camera name

    public Vision() {}

    public PhotonTrackedTarget getBestTarget() {
        PhotonPipelineResult result = camera.getLatestResult();
        if (result.hasTargets()) {
            return result.getBestTarget();
        }
        return null;
    }

    public Transform2d getTargetTransform() {
        PhotonTrackedTarget target = getBestTarget();
        if (target != null) {
            return target.getBestCameraToTarget();
        }
        return null;
    }

    public double getTargetYaw() {
        PhotonTrackedTarget target = getBestTarget();
        return (target != null) ? target.getYaw() : 0.0;
    }

    public double getTargetDistance() {
        PhotonTrackedTarget target = getBestTarget();
        return (target != null) ? target.getBestCameraToTarget().getX() : -1;
    }
}



⸻

3️⃣ Add a Drivetrain Subsystem

Make sure you have a Drivetrain subsystem that supports basic movement:

package frc.robot.subsystems;

import edu.wpi.first.wpilibj2.command.SubsystemBase;
import edu.wpi.first.wpilibj.drive.DifferentialDrive;
import edu.wpi.first.wpilibj.motorcontrol.PWMSparkMax;

public class Drivetrain extends SubsystemBase {
    private final PWMSparkMax leftMotor = new PWMSparkMax(0);
    private final PWMSparkMax rightMotor = new PWMSparkMax(1);
    private final DifferentialDrive drive = new DifferentialDrive(leftMotor, rightMotor);

    public Drivetrain() {}

    public void arcadeDrive(double speed, double rotation) {
        drive.arcadeDrive(speed, rotation);
    }

    public void stop() {
        drive.arcadeDrive(0, 0);
    }
}



⸻

4️⃣ Create an Autonomous Command

Now, we create a command that makes the robot move toward the AprilTag.

package frc.robot.commands;

import frc.robot.subsystems.Drivetrain;
import frc.robot.subsystems.Vision;
import edu.wpi.first.wpilibj2.command.CommandBase;

public class DriveToAprilTag extends CommandBase {
    private final Drivetrain drivetrain;
    private final Vision vision;

    public DriveToAprilTag(Drivetrain drivetrain, Vision vision) {
        this.drivetrain = drivetrain;
        this.vision = vision;
        addRequirements(drivetrain, vision);
    }

    @Override
    public void execute() {
        double yaw = vision.getTargetYaw();
        double distance = vision.getTargetDistance();

        if (distance > 0) {
            double forwardSpeed = (distance > 1.0) ? 0.5 : 0.2;  // Slows down when close
            double turnSpeed = yaw * 0.02; // Adjust turning based on yaw

            drivetrain.arcadeDrive(forwardSpeed, -turnSpeed);
        } else {
            drivetrain.stop();
        }
    }

    @Override
    public boolean isFinished() {
        return vision.getTargetDistance() < 0.3; // Stop when close enough
    }

    @Override
    public void end(boolean interrupted) {
        drivetrain.stop();
    }
}



⸻

5️⃣ Update RobotContainer.java

Ensure your RobotContainer.java initializes the subsystems and commands:

package frc.robot;

import frc.robot.commands.DriveToAprilTag;
import frc.robot.subsystems.Drivetrain;
import frc.robot.subsystems.Vision;
import edu.wpi.first.wpilibj2.command.Command;

public class RobotContainer {
    private final Drivetrain drivetrain = new Drivetrain();
    private final Vision vision = new Vision();

    public RobotContainer() {}

    public Command getAutonomousCommand() {
        return new DriveToAprilTag(drivetrain, vision);
    }
}



⸻

6️⃣ Test It
	•	Deploy the code using ./gradlew deploy
	•	Make sure PhotonVision is running and detecting AprilTags
	•	Put the robot in Autonomous Mode, and it should move toward the AprilTag

⸻

🚀 Final Notes
	•	Adjust speeds and turning sensitivity as needed.
	•	If the robot spins too much, reduce the yaw multiplier in DriveToAprilTag.java.
	•	If the robot moves too fast, lower the forward speed values.

Let me know if you hit any issues! 🔧🚀