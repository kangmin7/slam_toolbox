# slam_toolbox for m-explore-ros2

Custom [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) for integration
with [m-explore-ros2](https://github.com/robo-friends/m-explore-ros2),
targeting ROS 2 Humble

---

## Changes

- Changed base frame parameter from `base_footprint` to `base_link`

---

## Running

```bash
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true
```
