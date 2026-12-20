# Autonomous Needle Insertion

A Franka Emika Panda with an eye-in-hand Azure Kinect scans a skeleton phantom, finds a hidden target inside it, and plans a collision-checked needle path to that target. The whole chain runs as one modular ROS 2 Humble system and was demonstrated on the real robot.

This was a group project (team of five) at Hamburg University of Technology (TUHH), in the course "Robotics and Navigation in Medicine". It is a functional prototype, not a clinical system (see [Limits](#limits)).

<p align="center">
  <img src="docs/images/robot-and-phantom.jpg" alt="Franka Panda with a needle tool above the skeleton phantom" height="420">
</p>

## What it does

The target is not visible in the depth data, so it is carried over from a model. A high-resolution STL of the skeleton, with the target marked on it, is registered to the point cloud the robot scans of the real phantom. That gives the target position in the robot base frame, and entry points on the surface are ranked by clearance and insertion constraints.

| Step | What happens |
| --- | --- |
| 1. Calibrate | Azure Kinect RGB and depth cameras, then the camera pose on the robot hand (hand-eye) |
| 2. Scan | The arm moves the camera through scan poses and captures settled point clouds |
| 3. Reconstruct | Clouds are stitched into one scan in the robot base frame (`panda_link0`) |
| 4. Register | The STL model is aligned to the scan: PCA initialization, then trimmed point-to-point ICP |
| 5. Localize | The target is read off the registered model, in robot coordinates |
| 6. Plan entry | Candidate entry points on the surface are filtered and ranked by clearance and insertion constraints |
| 7. Plan path | Inverse kinematics along the insertion line, then quintic joint trajectories within velocity, acceleration and jerk limits |
| 8. Execute | The approach and the insertion can be sent as separate phases, so insertion does not start until the approach is verified |

<p align="center">
  <img src="docs/images/registered-skeleton.jpg" alt="STL model (orange) registered onto the scanned point cloud" width="48%">
  <img src="docs/images/target-and-entry.jpg" alt="Localized target and needle-entry candidates in the scanned point cloud" width="48%">
</p>
<p align="center"><em>Left: the STL model registered to the scan. Right: the localized target and the needle-entry candidates.</em></p>

## My part and the team's

I worked on the perception and planning half of the pipeline:

- RGB-D camera calibration of the Azure Kinect (reprojection error 0.15 px for RGB, 0.53 px for depth)
- Multi-view point-cloud reconstruction in the robot base frame
- Registration of the high-resolution STL model to the scan (PCA initialization and trimmed ICP)
- Target localization and needle-entry planning

The other team members built hand-eye calibration, automated scanning, inverse kinematics and path generation, and joint-trajectory execution on the robot.

## Results

One reference run on the phantom:

| Quantity | Result |
| --- | --- |
| RGB / depth calibration error | 0.153 px / 0.530 px |
| Target distance to nearest scan point | 4.1 mm |
| Valid insertion candidates | 286 |
| Selected path | 159.4 mm long, 40.1° elevation |
| Clearance along the selected path | 5.8 mm minimum, 29.2 mm mean |

## Limits

- Needle-tip placement accuracy was not measured. The numbers above show that each stage is geometrically consistent, not how close the needle lands to the target.
- Registration needs enough overlap between the scan and the reference STL, and ICP is sensitive to a poor starting alignment.
- The robot collision checks are lightweight and do not replace a full collision model of the arm and its surroundings.

## Repository

- [`rnm-workspace-main/`](rnm-workspace-main/README.md): the ROS 2 Humble workspace. Its README covers the packages, the Docker and devcontainer setups, and how to run each stage.
- [`rnm-workspace-main/docs/rnm_calibration_mapping_report.md`](rnm-workspace-main/docs/rnm_calibration_mapping_report.md): the calibration and mapping concepts in more depth.

Stack: ROS 2 Humble, Python, Franka Emika Panda, Azure Kinect, point clouds, ICP registration, quintic trajectories.
