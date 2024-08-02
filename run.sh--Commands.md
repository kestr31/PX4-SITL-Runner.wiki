## 1. Usage

```bash
scripts/run.sh <type> <argument(s)>
```

- `scripts/run.sh` is a script which controls deployment, run, kill of PX4-SITL containers.
- The script can control independent container one by one and can control federated containers at once.
- This feature uses `bash` and `profile` feature of `docker compose`.

## 2. Commands: `type`

| No. | Type                         | Definition                                           | Compose Services | Misc.                                |
| :-: | :-                           | :-                                                   | :-               | :-                                   |
| 1   | `gazebo-classic-sitl`        | Deploy PX4 - Gazebo-Classic SITL Containers          | `px4-env`<br/>`gz-sim`<br/>`ros2-env`<br/>`qgc-app` | SITL |
| 2   | `gazebo-classic-airsim-sitl` | Deploy PX4 - Gazebo-Classic - AirSim SITL Containers | `px4-env`<br/>`gz-sim-airsim`<br/>`airsim-binary`<br/>`ros2-env-airsim`<br/>`qgc-app` | SITL |
| 3   | `px4`                        | Deploy PX4-Autopilot Container                       | `px4-env`        | Only deploy one container            |
| 4   | `gazebo-classic`             | Deploy Gazebo-Classic Container                      | `gz-sim`         | Only deploy one container            |
| 5   | `airsim`                     | Deploy Airsim Container                              | `airsim-binary`  | Only deploy one container            |
| 6   | `ros2`                       | Deploy ROS2 Container                                | `ros2-env`       | Only deploy one container            |

### 2.1. Arguments: `gazebo-classic-sitl`

```
scripts/run.sh gazebo-classic-sitl <argument(s)>
```

- The argument is related to the PX4 - Gazebo-Classic SITL.
- You can selectively set specific containers to debug mode.
- Examples:
  - Set only QGroundControl in debug mode: `scripts/run.sh gazebo-classic-sitl debug qgc`
  - Set PX4-Autopilot and RSO2 in debug mode: `scripts/run.sh gazebo-classic-sitl debug px4 ros2`

| No. | Argument                     | Definition                                               | Misc.                                |
| :-: | :-                           | :-                                                       | :-                                   |
| 1   | `run`                        | Run PX4 - Gazebo-Classic SITL Containers                 | -                                    |
| 2   | `debug`                      | Run PX4 - Gazebo-Classic SITL Containers in debug mdoe   | Available second argument(s):<br/>`px4`<br/>`gazebo-classic`<br/>`ros2`<br/>`qgc` |
| 3   | `stop`                       | Remove deployed PX4 - Gazebo-Classic SITL Containers     | -                                    |

### 2.2. Arguments: `gazebo-classic-airsim-sitl`

```
scripts/run.sh gazebo-classic-airsim-sitl <argument(s)>
```

- The argument is related to the PX4 - Gazebo-Classic - AirSim SITL.
- You can selectively set specific containers to debug mode.
- Examples:
  - Set only QGroundControl in debug mode: `scripts/run.sh gazebo-classic-airsim-sitl debug qgc`
  - Set PX4-Autopilot and RSO2 in debug mode: `scripts/run.sh gazebo-classic-airsim-sitl debug px4 ros2`

| No. | Argument                     | Definition                                                        | Misc.                       |
| :-: | :-                           | :-                                                                | :-                          |
| 1   | `run`                        | Run PX4 - Gazebo-Classic - AirSim SITL Containers                 | -                           |
| 2   | `debug`                      | Run PX4 - Gazebo-Classic - AirSIm SITL Containers in debug mdoe   | Available second argument(s):<br/>`px4`<br/>`gazebo-classic`<br/>`airsim`<br/>`ros2`<br/>`qgc` |
| 3   | `stop`                       | Remove deployed PX4 - Gazebo-Classic - AirSim SITL Containers     | -                           |
