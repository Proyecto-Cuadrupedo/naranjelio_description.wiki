# Running the Simulation

## Launch Gazebo
```bash
source /opt/ros/jazzy/setup.bash
source ~/Naranjelio_ws/install/setup.bash
ros2 launch naranjelio_description gazebo.launch.py
```

This starts:
- Gazebo Harmonic with an empty world
- Naranjelio robot spawned at z=0.5m
- `gz_ros2_control` hardware plugin
- `joint_state_broadcaster`
- `joint_trajectory_controller`

## Verify Controllers are Active

In another terminal:
```bash
ros2 control list_controllers
```

Expected output:

joint_trajectory_controller  joint_trajectory_controller/JointTrajectoryController  active
joint_state_broadcaster      joint_state_broadcaster/JointStateBroadcaster          active

## Verify Hardware Interfaces
```bash
ros2 control list_hardware_interfaces
```

You should see 12 command interfaces (one per joint) and 36 state interfaces
(position, velocity, effort per joint), all `[available] [claimed]`.

## Verify Topics
```bash
ros2 topic list
ros2 topic echo /joint_states --once
```

### Controlled Joints

| Joint | Type | Description |
|---|---|---|
| HipFrontIzq / HipFrontDer | revolute Y axis | Lateral tilt front legs |
| HipBackIzq / HipBackDer | revolute -Y axis | Lateral tilt rear legs |
| FemurFrontIzq / FemurFrontDer | revolute X axis | Front femur |
| FemurBackIzq / FemurBackDer | revolute X axis | Rear femur |
| FemurTibiaFrontIzq / FemurTibiaFrontDer | revolute X axis | Front tibia |
| FemurTibiaBackIzq / FemurTibiaBackDer | revolute X axis | Rear tibia |

> **Note:** Joints `Revolute 45-52` from the four-bar linkage mechanism
> are defined as `fixed` — they are passive articulations with no actuator.

## Visualize in RViz
```bash
ros2 launch naranjelio_description display.launch.py
```
