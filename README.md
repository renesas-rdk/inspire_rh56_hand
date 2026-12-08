# inspire_rh56_hand

ROS 2 Jazzy packages for the Inspire RH56 6-DOF dexterous hand, controlled over serial through ros2_control.

## Packages

| Package | Description |
|---|---|
| [inspire_rh56_hand_ros2_control](inspire_rh56_hand_ros2_control/README.md) | ros2_control hardware interface for the hand serial protocol |
| [inspire_rh56_hand_description](inspire_rh56_hand_description/README.md) | URDF (left and right), meshes, and Foxglove display launch file |
| [inspire_rh56_hand_bringup](inspire_rh56_hand_bringup/README.md) | Launch files, controller configurations, and test scripts |

## Build

```bash
colcon build --packages-up-to inspire_rh56_hand_bringup
```

## Launch

The hand connects through a USB-to-serial adapter. Add your user to the `dialout` group (`sudo usermod -a -G dialout $USER`) and log in again before the first launch.

```bash
# Joint position control
ros2 launch inspire_rh56_hand_bringup inspire_rh56_hand_joint_position_control.launch.py

# Joint trajectory control
ros2 launch inspire_rh56_hand_bringup inspire_rh56_hand_joint_trajectory_control.launch.py
```

Common launch arguments are `serial_port` (default `/dev/ttyUSB0`), `baudrate` (default `115200`), `hand_side` (default `left`), and `use_mock_hardware` (default `false`). See [inspire_rh56_hand_bringup](inspire_rh56_hand_bringup/README.md) for all launch modes and arguments.

## License

Apache-2.0
