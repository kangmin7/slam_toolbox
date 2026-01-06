<!-- GitHub Copilot / AI agent instructions for slam_toolbox -->
# copilot-instructions for slam_toolbox

Concise, actionable notes to help an AI code agent be productive in this ROS 2 SLAM package.

Big picture
- This package implements SLAM (online/offline, async/sync, localization, lifelong). Node entrypoints live in `src/` (files suffixed `_node.cpp`) while core algorithm code and helpers are in `src/` and public headers are under `include/slam_toolbox/`.

Key files & components
- Node entrypoints: [src/slam_toolbox_sync_node.cpp](src/slam_toolbox_sync_node.cpp), [src/slam_toolbox_async_node.cpp](src/slam_toolbox_async_node.cpp), [src/slam_toolbox_localization_node.cpp](src/slam_toolbox_localization_node.cpp)
- Core mapper logic: [src/slam_mapper.cpp](src/slam_mapper.cpp) and `include/slam_toolbox/slam_mapper.hpp`
- Configs: `config/mapper_params_*.yaml` (online_sync, online_async, offline, localization, lifelong)
- RViz plugin: [rviz_plugin/slam_toolbox_rviz_plugin.cpp](rviz_plugin/slam_toolbox_rviz_plugin.cpp)
- Services: `srv/` (e.g. [srv/SaveMap.srv](srv/SaveMap.srv)); saving/loading map logic in [src/map_saver.cpp](src/map_saver.cpp)
- Solver integrations: `solvers/` and CMake helpers in `CMake/` (e.g. `CMake/FindG2O.cmake`) and vendored `lib/karto_sdk/`.

Build & run (practical)
- Build in a ROS 2 workspace:

  ```bash
  # from workspace root
  colcon build --packages-select slam_toolbox
  source install/setup.bash
  ```
- Launch or run a node:

  ```bash
  ros2 launch slam_toolbox online_sync_launch.py
  # or
  ros2 run slam_toolbox slam_toolbox_sync_node
  ```
- Tests:

  ```bash
  colcon test --packages-select slam_toolbox
  colcon test-result --verbose
  ```

Repository conventions & patterns (explicit)
- Node vs core split: `_node.cpp` files parse/declare parameters and manage lifecycle; heavy logic lives in `*.cpp` + `include/slam_toolbox/*.hpp`.
- YAML-driven tuning: prefer changing `config/mapper_params_*.yaml` rather than hard-coding defaults. Nodes call `declare_parameter` — search `declare_parameter` in `src/` to find examples.
- Add parameter pattern: (1) declare in `*_node.cpp`, (2) add default to relevant `config/mapper_params_*.yaml`, (3) use in `src/slam_mapper.cpp` or other core file.
- Public API: keep interfaces in `include/slam_toolbox/`; place non-public helpers in `src/` or `src/experimental/`.

Integration & platform notes
- Solver libraries (Ceres, g2o, GTSAM) are integrated via `CMake/Find*.cmake`. For linker or flag changes edit `CMakeLists.txt` and the matching `CMake/` find module.
- `lib/karto_sdk/` is vendored — modifying it affects linking and CI; treat carefully and run full builds after changes.

Debugging tips (repo-specific)
- Visualize with `rviz2` using `config/slam_toolbox_default.rviz` and the local RViz plugin.
- Increase node verbosity when launching: `--ros-args --log-level DEBUG`.
- Map persistence: inspect [src/map_saver.cpp](src/map_saver.cpp) and the `SaveMap` service when investigating save/load bugs.

Where to look first (quick path)
- [README.md](README.md) — high-level overview
- Node entrypoints under `src/` and public headers in `include/slam_toolbox/`
- `config/` and `launch/` for runtime wiring and defaults

What to avoid
- Do not rename parameter keys without updating all `config/*.yaml` and launch files referencing them.
- Avoid changing `CMake/` find modules or `lib/karto_sdk/` without running CI-style full builds; these changes often require platform-specific fixes.

If any section needs more detail (examples of parameter declarations, CI commands, or a short test harness), tell me which and I will expand.
