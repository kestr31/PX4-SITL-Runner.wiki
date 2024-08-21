> [!WARNING]
> - 본 매뉴얼은 Quick Start Guide를 진행한 것으로 가정하고 작성된 문서입니다. Quick Start Guide를 진행하지 않았다면 [Quick Start Guide](https://github.com/kestr31/PX4-SITL-Runner/wiki/퀵-스타트-가이드) 문서를 따라 진행해주세요.

> [!WARNING]
> - 본 매뉴얼은 개별 알고리즘 패키지의 빌드가 정상적으로 된다는 가정하에 진행됩니다.
> - 개별 알고리즘 패키지 빌드가 정상적으로 되지 않은 상태에서 통합을 진행하면 디버깅이 어려울 수 있습니다.


# 1. 통합 환경 알고리즘 통합 여부 테스트

## 1.1. 새로운 ROS2 알고리즘 추가하기

- 아래 명령어로 기존 ROS2 알고리즘이 저장되어 있는 폴더를 엽니다.

```bash
open ~/Documents/A4VAI-SITL/ROS2/ros2_ws/src
```
> [!NOTE]
> 기본적으로 ROS2 알고리즘은 ~/Documents/A4VAI-SITL/ROS2/ros2_ws/src 폴더에 저장됩니다.

- 폴더에서 기존 ROS2 패키지를 삭제하고 변경된 알고리즘 ROS2 패키지를 추가합니다. 


## 1.2. 새로운 ROS2 알고리즘 빌드하기

- 이어서, 아래 명령어로 ROS2 패키지와 메시지들을 빌드합니다:

```bash
cd ~/PX4-SITL-Runner

./scripts/run.sh ros2 build ros2_ws
./scripts/run.sh ros2 stop
```
> [!WARNING]
> 터미널에서 빌드오류가 발생하는지 확인하세요.

> [!WARNING] 
> ./scripts/run.sh ros2 build 로 빌드를 하면 안됩니다. airsim 등 다른 ROS2 패키지와 같이 빌드가 되어 이경우엔 Quick Start Guide를 다시 실행하십시오.


## 1.3. 시뮬레이션 실행하기

- 아래 명령어로 debug.sh파일을 엽니다.
```bash
code ~/PX4-SITL-Runner/scripts/ros2/debug.sh
```

- debug.sh의 source ${BASE_DIR}/sourceAll.sh 아래 명령어를 입력합니다.

```bash

EchoGreen "[$(basename "$0")] SETTING SOURCE STATEMENT FOR ROS2 WORKSPACE"
source ${BASE_DIR}/sourceAll.sh

CheckFileExists ${BASE_DIR}/uxrce-dds.sh
CheckFileExecutable ${BASE_DIR}/uxrce-dds.sh

CheckFileExists ${BASE_DIR}/airsim-bridge.sh
CheckFileExecutable ${BASE_DIR}/airsim-bridge.sh

# CREATE DIRECTORY FOR LOGS
CheckDirExists ${WORKSPACE_DIR}/logs create
rm -rf ${WORKSPACE_DIR}/logs/*

# CREATE LOG FILES
touch ${WORKSPACE_DIR}/logs/uxrce-dds.log
touch ${WORKSPACE_DIR}/logs/airsim-bridge.log
touch ${WORKSPACE_DIR}/logs/controller.log
touch ${WORKSPACE_DIR}/logs/Plan2WP.log
touch ${WORKSPACE_DIR}/logs/node_MPPI_output.log
touch ${WORKSPACE_DIR}/logs/node_att_ctrl.log
touch ${WORKSPACE_DIR}/logs/collision_avoidance.log
touch ${WORKSPACE_DIR}/logs/pub_depth.log
touch ${WORKSPACE_DIR}/logs/plot.log

# RUN THE SHELL SCRIPTS AND LOG THE OUTPUT
${BASE_DIR}/uxrce-dds.sh 2>&1 | tee ${WORKSPACE_DIR}/logs/uxrce-dds.log &
${BASE_DIR}/airsim-bridge.sh 2>&1 | tee ${WORKSPACE_DIR}/logs/airsim-bridge.log &

pip install msgpack-rpc-python 
pip install airsim

mkdir -p /home/user/workspace/ros2/ros2_ws/log/point_mass_6d/datalogfile

ros2 run controller controller 2>&1 | tee ${WORKSPACE_DIR}/logs/controller.log &
ros2 run pathplanning Plan2WP 2>&1 | tee ${WORKSPACE_DIR}/logs/Plan2WP.log &
ros2 run pathfollowing node_MPPI_output 2>&1 | tee ${WORKSPACE_DIR}/logs/node_MPPI_output.log &
ros2 run pathfollowing node_att_ctrl 2>&1 | tee ${WORKSPACE_DIR}/logs/node_att_ctrl.log &
ros2 run collision_avoidance collision_avoidance 2>&1 | tee ${WORKSPACE_DIR}/logs/collision_avoidance.log &
ros2 run pub_depth pub_depth 2>&1 | tee ${WORKSPACE_DIR}/logs/pub_depth.log &
ros2 run plotter plot 2>&1 | tee ${WORKSPACE_DIR}/logs/plot.log &
```
![image](https://github.com/user-attachments/assets/fee87443-d759-4b11-afd2-4e8d3bc55239)


- 아래 명령어를 이용해 시뮬레이션을 시작합니다.

```bash
# xhost +는 매 재부팅 시마다 한 번씩만 실행해주시면 됩니다.
xhost +
cd ~/PX4-SITL-Runner
./scripts/run.sh gazebo-classic-airsim-sitl debug ros2
```

- 시뮬레이션 종료는 아래 명령어로 가능합니다.

```bash
cd ~/PX4-SITL-Runner
./scripts/run.sh gazebo-classic-airsim-sitl stop
```
> [!WARNING]
> 터미널에서 오류가 발생하는지 확인하세요. 오류 발생 시 아래 1.3.1. 디버깅 를 참고하세요.

### 1.3.1. 디버깅

- 디버깅 방법
> - 기본적으로 디버깅은 debug.sh shell script를 수정함으로써 수행됩니다.
> - debug.sh는 터미널과 동일한 방식으로 사용하면 됩니다.
> - debug.sh는 시뮬레이션 시작과 동시에 실행됩니다.

- 일반적으로 Error는 두가지가 발생합니다
> 1. 파이썬 패키지가 없는 경우(module import error)
> 2. 정해진 ICD 인터페이스와 다를 경우

- 

#### 1.3.1.1 파이썬 패키지가 없는 경우

- 아래 명령어로 debug.sh shell script를 엽니다.
```bash
code ~/PX4-SITL-Runner/scripts/ros2/debug.sh
```

- debug.sh 파일의 # USER-DEFINED SATEMENTS 하단에 pip install <패키지 이름>을 추가합니다. 그러면 시뮬레이션 시작과 동시에 파이썬 패키지가 설치됩니다. 

> EX)

```bash
# pip install msgpack-rpc-python 
# pip install airsim
```

- 다시 시뮬레이션을 실행하고 필요한 파이썬 패키지를 모두 추가합니다.

```bash
./scripts/run.sh gazebo-classic-airsim-sitl debug ros2
```


#### 1.3.1.2 정해진 ICD 인터페이스와 다를 경우

- 정해진 ICD 인터페이스와 다를 경우는 코드 수정이 필요합니다.
- 아래 명령어로 소스코드 폴더를 엽니다.

```bash
code ~/Documents/A4VAI-SITL/ROS2/ros2_ws/src 
```

- 이후 코드를 디버깅합니다.


- 코드 디버깅이 끝나면 시뮬레이션을 실행합니다.

```bash
./scripts/run.sh gazebo-classic-airsim-sitl debug ros2
```

### 1.3.2. 신규 노드 실행 추가 

- 신규 노드 실행 추가는 아래의 명령어로 debug.sh를 실행합니다.

```bash
code ~/PX4-SITL-Runner/scripts/ros2/debug.sh
```

- USER-DEFINED SATEMENTS에 아래와 같이 ros2 run을 추가하면 됩니다.

```bash
ros2 run <패키지 이름> <실행 노드> &
```

# 2. 통합 개발 환경 예시

- VS CODE
```bash
code ~/Documents/A4VAI-SITL/ROS2/ros2_ws/src 
code ~/PX4-SITL-Runner/scripts/ros2/debug.sh
```

- 실행 터미널 세팅
```bash
cd ~/PX4-SITL-Runner
./scripts/run.sh gazebo-classic-airsim-sitl debug ros2
```

![image](https://github.com/user-attachments/assets/0c453d01-c2bb-4e0e-af00-de40a8aabebe)
