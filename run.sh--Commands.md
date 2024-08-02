## 1. Basic Usage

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

## 3. Arguments: `gazebo-classic-sitl`

```bash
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

## 4. Arguments: `gazebo-classic-airsim-sitl`

```bash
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

## 5. Arguments: `px4`

```bash
scripts/run.sh px4 <argument(s)>
```

- The argument is related to the PX4-Autopilot.
- You can do source control of PX4-Autoilot codes and can also develop PX4-Autopilot related components.
- You can also perform PX4 - Gazebo-Classic SITL in the container.
  - PX4 - Gazebo-Classic SITL perfomred in this container runs in "attached" mode.
  - That is, PX4-Autopilot and Gazebo-Classic runs simulatenouslt in one container unlike the case of `type` `gazebo-classic-sitl`.

| No. | Argument                         | Definition                                                        | Misc.                          |
| :-: | :-                               | :-                                                                | :-                             |
| 1   | `debug`                          | Run PX4-Autopilot container in debug mode            | `sleep infinity`                            |
| 2   | `stop`                           | Remove PX4-Autopilot container                       | -                                           |
| 3   | `clone`                          | Clone PX4-Autopilot from the repository              | Clones `v1.14.3` by default                 |
| 4   | `build`                          | Build PX4-Autopilot with Gazebo-Classic SITL plugins | `make px4_sitl gazebo-classic` (Build only) |
| 5   | `clean`                          | Clean PX4-Autopilot builds                           | `make distclean`                            |
| 6   | `sitl-gazebo-classic-standalone` | Run PX4 - Gazebo-Classic - SITL                      | `make px4_sitl gazebo-classic`              |

## 6. Arguments: `gazebo-classic`

```bash
scripts/run.sh gazebo-classic <argument(s)>
```

- The argument is related to the Gazebo-Classic.
- You can develop Gazebo-Classic worlds and `.sdf` models in this continaer.
- You can also run Gazebo-Classic part of the PX4-Autopilot - Gazebo SITL simulation separetely.

| No. | Argument                     | Definition                                                                     | Misc.                    |
| :-: | :-                           | :-                                                                             | :-                       |
| 1   | `debug`                      | Run Gazebo-Classic container in debug mode                                     | `sleep infinity`         |
| 2   | `stop`                       | Remove deployed Gazebo-Classic container                                       | -                        |
| 3   | `sitl-px4`                   | Run Gazebo-Classic container in Gazebo-Classic part of the PX4 SITL simulation | `sitl_run.sh` (modified) |

## 7. Arguments: `airsim`