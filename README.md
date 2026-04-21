# ROS 2 Jazzy Compatibility Fixes

This PR fixes `smach_viewer_gui.py` .

## Usage

```bash
ros2 run smach_viewer smach_viewer_gui.py
```

## Fixes

**base64 decode crash** — The `local_data` field in ROS 2 messages is a `bytearray`. It is now explicitly converted to `bytes` before decoding, and empty or invalid payloads are skipped instead of raising `binascii.Error`.

## Tested on

- ROS 2 Jazzy
- Gazebo Harmonic
- Ubuntu 24.04