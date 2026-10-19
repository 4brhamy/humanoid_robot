# Humanoid Robot with YOLO Vision (ROS 2 + Gazebo)

A ROS 2 package for a wheeled humanoid robot that sees its surroundings with a head-mounted camera and
recognises objects in real time using **YOLOv8**. The robot is simulated in Gazebo, in a world containing
vehicles and everyday objects for it to detect.

## What's inside

- **Robot model (xacro).** A cylindrical torso on a differential-drive base (two wheels and a caster), with a
  spherical head, eyes, and a forward-facing camera mounted on the head.
- **Simulation plugins.** `gazebo_ros_camera` publishes images on `/camera/image_raw`, and `gazebo_ros_diff_drive`
  accepts velocity commands on `/cmd_vel`.
- **World.** `bright_world.world`: a lit scene with an ambulance, an SUV, a box and a bottle placed around
  the robot.
- **Perception node.** `yolo_detector` subscribes to the camera, runs YOLOv8n (Ultralytics) on every frame,
  and shows a live window with bounding boxes and labels.

```
Gazebo camera ──/camera/image_raw──▶ yolo_detector ──▶ YOLOv8n ──▶ annotated live view
```

## Requirements

- Ubuntu 22.04, **ROS 2 Humble**, Gazebo Classic with `gazebo_ros_pkgs`
- `cv_bridge`, OpenCV, and Ultralytics:

```bash
sudo apt install ros-humble-gazebo-ros-pkgs ros-humble-cv-bridge ros-humble-xacro
pip install ultralytics
```

The YOLOv8n weights (`yolov8n.pt`) download automatically on first run.

## Build and run

```bash
mkdir -p ~/robot_ws/src && cd ~/robot_ws/src
git clone https://github.com/4brhamy/humanoid-robot-yolo.git humanoid_robot
cd ~/robot_ws && colcon build && source install/setup.bash

# terminal 1: Gazebo world, robot, and RViz
ros2 launch humanoid_robot sim.launch.py

# terminal 2: object detection on the robot's camera feed
ros2 run humanoid_robot detect
```

Drive the robot to look around (in another terminal):

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

## Package layout

```
humanoid_robot/yolo_detector.py   Camera subscriber + YOLOv8 inference node
launch/sim.launch.py              Starts Gazebo with the world, spawns the robot, opens RViz
urdf/humanoid.xacro               Robot model with camera and diff-drive plugins
worlds/bright_world.world         Simulation scene with objects to detect
```

**Stack:** ROS 2 Humble · Gazebo · Ultralytics YOLOv8 · OpenCV · cv_bridge · xacro

---
Abrham Yilma
