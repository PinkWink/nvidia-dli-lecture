# 14. Pinky Pro 를 ROS 2 로 움직이기: cmd_vel 구독 · teleop — 명령 모음

- 영상에서 입력하는 터미널 명령과 화면에 넣는 값을 순서대로 모았음. [13. Pinky Pro 화면과 LED](../13_pinky_lcd_led/README.md) 다음 내용임.

- 강의 7 에서는 Isaac Sim 이 ROS 2 로 **내보내기만** 했음. 이번에는 ROS 2 의 속도 명령 `/cmd_vel` 을 **받아서** 로봇을 움직임. 실물 Pinky Pro 를 움직이는 것과 같은 토픽임 ([공식 저장소](https://github.com/pinklab-art/pinky_pro)).

## 1. 준비

- 키보드 조종 프로그램을 설치함 (한 번만).

```bash
sudo apt install -y ros-jazzy-teleop-twist-keyboard
```

- `source` 를 Isaac Sim 보다 먼저 함.

```bash
source /opt/ros/jazzy/setup.bash
cd ~/isaacsim
./isaac-sim.sh
```

- `File > Open` → `~/nvidia-dli-lecture/work/pinky_gui.usd` (강의 12 · 13 에서 저장한 장면)

## 2. 화면에서 누르는 순서

### 준비: 키보드 그래프 지우기 · 솔버 확인

| 순서 | 동작 | 값 |
|---|---|---|
| 1 | Stage 의 `Graphs > differential_controller` 우클릭 → `Delete` | 강의 11 의 키보드 그래프를 지움 |
| 2 | `physicsScene` 선택 → Property 의 Solver Type 확인 | `PGS` (강의 11 에서 바꿈. TGS 면 서 있는 로봇이 조금씩 틀어짐) |

### 그래프 만들기

| 순서 | 동작 | 값 |
|---|---|---|
| 3 | `pinky` 우클릭 → `Create > Visual Scripting > Action Graph` | 아래에 Action Graph 창이 열림 (창을 크게) |
| 4 | 왼쪽 검색칸에 이름을 넣고 노드를 캔버스로 끌어 놓기 | 아래 노드 10개 |
| 5 | `Make Array` 노드 선택 → Property 의 `+` (Add New Input) | input1 이 생김 |
| 6 | 노드 사이를 선으로 잇기 | 아래 연결 표 |

- 노드 10개 (검색어 → 노드 이름):

| 검색어 | 노드 | 개수 |
|---|---|---|
| `Playback Tick` | On Playback Tick | 1 |
| `ROS2 Context` | ROS2 Context | 1 |
| `Subscribe Twist` | ROS2 Subscribe Twist | 1 |
| `Break 3-Vector` | Break 3-Vector | 2 |
| `Differential Controller` | Differential Controller | 1 |
| `Constant Token` | Constant Token | 2 |
| `Make Array` | Make Array | 1 |
| `Articulation Controller` | Articulation Controller | 1 |

- 연결 (나가는 점을 끌어 들어가는 점에 놓음):

| 나가는 곳 (왼쪽 노드의 오른쪽 점) | 들어가는 곳 (오른쪽 노드의 왼쪽 점) |
|---|---|
| On Playback Tick › Tick | ROS2 Subscribe Twist › Exec In |
| On Playback Tick › Tick | Differential Controller › Exec In |
| On Playback Tick › Tick | Articulation Controller › Exec In |
| ROS2 Context › Context | ROS2 Subscribe Twist › Context |
| ROS2 Subscribe Twist › Linear Velocity | Break 3-Vector (위) › Vector |
| ROS2 Subscribe Twist › Angular Velocity | Break 3-Vector (아래) › Vector |
| Break 3-Vector (위) › X | Differential Controller › Linear Velocity |
| Break 3-Vector (아래) › Z | Differential Controller › Angular Velocity |
| Differential Controller › Velocity Command | Articulation Controller › Velocity Command |
| Constant Token (위) › Value | Make Array › Input0 |
| Constant Token (아래) › Value | Make Array › Input1 |
| Make Array › Array | Articulation Controller › Joint Names |

### 노드 값

| 순서 | 노드 | 속성 | 값 |
|---|---|---|---|
| 7 | Differential Controller | wheelRadius | `0.028` |
| 8 | Differential Controller | wheelDistance | `0.0961` |
| 9 | Differential Controller | maxLinearSpeed | `0.2` |
| 10 | Differential Controller | maxAngularSpeed | `2.0` |
| 11 | Articulation Controller | targetPrim → `Add Target...` → `pinky` → Select | `/World/pinky` |
| 12 | Constant Token (위) | Value | `l_wheel_joint` |
| 13 | Constant Token (아래) | Value | `r_wheel_joint` |
| 14 | ROS2 Subscribe Twist | topicName | `cmd_vel` (기본값 그대로) |

- `Ctrl` + `S` 로 저장한 뒤 ▶ Play.

## 3. ROS 2 로 움직이기

- Isaac Sim 이 ▶ Play 중일 때, 새 터미널에서 함.

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list
```

- `/cmd_vel` 이 보이면 Isaac Sim 이 듣고 있는 것임.

- 앞으로 (0.1 m/s). `Ctrl` + `C` 로 보내기를 멈춤.

```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1}}"
```

- 정지 (0 을 보내야 멈춤).

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{}"
```

- 제자리에서 왼쪽으로 (1 rad/s).

```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{angular: {z: 1.0}}"
```

- 키보드로 조종.

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

| 키 | 동작 |
|---|---|
| `i` | 앞으로 |
| `,` | 뒤로 |
| `j` · `l` | 왼쪽 · 오른쪽으로 돌기 |
| `k` | 정지 |

- 키는 teleop 을 실행한 터미널을 클릭한 상태에서 누름. 기본 속도 0.5 m/s 는 0.2 m/s 로 잘림.

## 4. 같은 일을 코드로

- Isaac Sim 창을 닫은 뒤, 터미널 1:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/nvidia-dli-lecture
git pull
~/isaacsim/python.sh 14_pinky_ros2/pinky_ros2.py
```

```text
ROS 2 연결: /cmd_vel 받기, /odom · /tf · /joint_states · /clock · /scan · /camera/image_raw · /imu 내보내기
ROS_DOMAIN_ID = 0. 끝내려면 Ctrl+C 를 누릅니다.
   시간[s]     x[m]     y[m]    방향[°]
       1    0.000    0.000      0.1
       2    0.000    0.000      0.1
       3    0.000    0.000      0.2
```

- 1초마다 로봇의 위치가 한 줄씩 나옴. 터미널 2 에서 3절의 명령을 보내면 숫자가 바뀜. 끝낼 때는 `Ctrl` + `C`.

- 터미널 2:

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list -t
```

```text
/camera/image_raw [sensor_msgs/msg/Image]
/clock [rosgraph_msgs/msg/Clock]
/cmd_vel [geometry_msgs/msg/Twist]
/imu [sensor_msgs/msg/Imu]
/joint_states [sensor_msgs/msg/JointState]
/odom [nav_msgs/msg/Odometry]
/scan [sensor_msgs/msg/LaserScan]
/tf [tf2_msgs/msg/TFMessage]
```

- 강의 PC 측정: `x: 0.1` 을 5초 보내면 0.41 m 전진, `z: 1.0` 을 3초 보내면 176° 회전 (명령이 도착하기까지의 지연 포함). 명령이 없는 동안은 위치 · 방향이 그대로임.

## 5. 바꿔 보기

```bash
~/isaacsim/python.sh 14_pinky_ros2/pinky_ros2.py --gui
~/isaacsim/python.sh 14_pinky_ros2/pinky_ros2.py --no-sensors
~/isaacsim/python.sh 14_pinky_ros2/pinky_ros2.py --seconds 30
```

| 옵션 | 결과 |
|---|---|
| `--gui` | 창으로 보기 |
| `--no-sensors` | `/scan` · `/camera/image_raw` · `/imu` 를 만들지 않음 (가볍게) |
| `--seconds S` | S 초 뒤 끝냄 |

## 막힐 때

| 증상 | 해결 |
|---|---|
| `ROS 2 환경이 없습니다` | 같은 터미널에서 `source /opt/ros/jazzy/setup.bash` 를 먼저 |
| `ros2 topic list` 에 `/cmd_vel` 이 없음 | Isaac Sim 이 ▶ Play 중인지, 두 터미널의 `ROS_DOMAIN_ID` 가 같은지 확인 |
| 명령을 멈췄는데 로봇이 계속 감 | 마지막 명령이 남아 있음 → 정지 명령(`"{}"`)을 보내거나 teleop 의 `k` |
| 앞으로 보냈는데 제자리에서 돎 | Constant Token 두 개의 값(위 `l_wheel_joint`, 아래 `r_wheel_joint`)과 Make Array 연결 확인 |
| 그래프에 `ROS2 ...` 노드가 없음 | `source` 를 하지 않고 Isaac Sim 을 켰음 → 닫고 1절부터 |
| teleop 키가 안 먹음 | teleop 을 실행한 터미널을 클릭한 뒤 누름 |

- 다음: Pinky Pro 의 센서와 위치를 ROS 2 로 내보내기 (`/scan` · `/camera/image_raw` · `/imu` · `/odom`) 와 RViz2.

## 코드 읽기 (14-1)

- 영상 14-1 의 내용을 글로 옮긴 것임. 주제: "그래프 세 개로 `ROS 2` 에 연결"
- 읽는 파일: `14_pinky_ros2/pinky_ros2.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### `add_cmd_vel_subscriber()` ① 노드 놓기

- `14_pinky_ros2/pinky_ros2.py` 74 ~ 86번 줄

```python
74      keys = og.Controller.Keys
75      og.Controller.edit(
76          {"graph_path": graph, "evaluator_name": "execution"},
77          {
78              keys.CREATE_NODES: [
79                  ("OnPlaybackTick", "omni.graph.action.OnPlaybackTick"),
80                  ("Context", "isaacsim.ros2.bridge.ROS2Context"),                    # ROS_DOMAIN_ID 등 ROS 2 설정
81                  ("SubscribeTwist", "isaacsim.ros2.bridge.ROS2SubscribeTwist"),      # /cmd_vel 받기
82                  ("BreakLinear", "omni.graph.nodes.BreakVector3"),                   # (x, y, z) 에서 x 만
83                  ("BreakAngular", "omni.graph.nodes.BreakVector3"),                  # (x, y, z) 에서 z 만
84                  ("DifferentialController", "isaacsim.robot.wheeled_robots.DifferentialController"),
85                  ("ArticulationController", "isaacsim.core.nodes.IsaacArticulationController"),
86              ],
```

- 75 ~ 76번 줄: `og.Controller.edit` — 그래프 하나를 만드는 명령
    - graph_path 가 Stage 에 생기는 자리 (/Graphs/ros2_cmd_vel)
- 78 ~ 85번 줄: `CREATE_NODES` = 노드 놓기 — ( 내가 붙이는 이름 , 노드의 종류 )
    - 강의 14 에서 검색해서 끌어다 놓던 일
    - 이름은 아래에서 값과 선을 적을 때 다시 씀

### `add_cmd_vel_subscriber()` ② 값 넣기

- `14_pinky_ros2/pinky_ros2.py` 87 ~ 95번 줄

```python
87              keys.SET_VALUES: [
88                  ("SubscribeTwist.inputs:topicName", "cmd_vel"),
89                  ("DifferentialController.inputs:wheelRadius", WHEEL_RADIUS),
90                  ("DifferentialController.inputs:wheelDistance", WHEEL_DISTANCE),
91                  ("DifferentialController.inputs:maxLinearSpeed", MAX_LINEAR),
92                  ("DifferentialController.inputs:maxAngularSpeed", MAX_ANGULAR),
93                  ("ArticulationController.inputs:targetPrim", robot),
94                  ("ArticulationController.inputs:jointNames", WHEEL_JOINTS),
95              ] + _namespaced(["SubscribeTwist"], namespace),
```

- 88번 줄: `SET_VALUES` = 칸에 값 넣기 — ( 노드 이름.inputs:칸 이름 , 값 )
    - 토픽 이름은 / 없이 `cmd_vel`
    - nodeNamespace 에 pinky1 을 넣으면 /pinky1/cmd_vel 이 됨 (강의 35)
- 89 ~ 92번 줄: 차동 제어기: 바퀴 반지름 · 바퀴 사이 거리 · 최대 속도
    - 11-1 에서 본 0.028 · 0.0961 — 강의 11 과 같은 숫자를 가져다 씀
- 93 ~ 94번 줄: Articulation Controller: **어느 로봇** 의 **어느 관절** 인지 — /World/pinky 의 바퀴 관절 두 개
    - 강의 14 에서는 관절 이름을 노드 세 개로 만들어 넣었음. 코드에서는 목록을 바로 넣음

### `add_cmd_vel_subscriber()` ③ 선 잇기

- `14_pinky_ros2/pinky_ros2.py` 96 ~ 106번 줄

```python
 96              keys.CONNECT: [
 97                  ("OnPlaybackTick.outputs:tick", "SubscribeTwist.inputs:execIn"),
 98                  ("OnPlaybackTick.outputs:tick", "ArticulationController.inputs:execIn"),
 99                  ("Context.outputs:context", "SubscribeTwist.inputs:context"),
100                  ("OnPlaybackTick.outputs:tick", "DifferentialController.inputs:execIn"),   # 메시지가 없어도 매 프레임 계산
101                  ("SubscribeTwist.outputs:linearVelocity", "BreakLinear.inputs:tuple"),
102                  ("SubscribeTwist.outputs:angularVelocity", "BreakAngular.inputs:tuple"),
103                  ("BreakLinear.outputs:x", "DifferentialController.inputs:linearVelocity"),
104                  ("BreakAngular.outputs:z", "DifferentialController.inputs:angularVelocity"),
105                  ("DifferentialController.outputs:velocityCommand", "ArticulationController.inputs:velocityCommand"),
106              ],
```

- 96 ~ 97번 줄: `CONNECT` = 선 잇기 — ( 출발 노드.outputs:칸 , 도착 노드.inputs:칸 )
- 97 ~ 98 · 100번 줄: `Tick` 을 세 노드의 `execIn` 에 — 시뮬레이션 한 프레임마다 그 노드를 실행하라는 뜻
- 100번 줄: **주의** — 차동 제어기에도 Tick 을 **직접** 이음
    - 메시지가 올 때만이 아니라 **매 프레임** 계산하게 됨
- 101 ~ 104번 줄: Twist 의 숫자 여섯 개 중 **직진 x** 와 **회전 z** 만 꺼내 씀
    - 바퀴 두 개짜리 로봇은 옆으로 갈 수 없어 나머지는 쓰지 않음
- 105번 줄: 차동 제어기가 계산한 좌우 바퀴 속도 → Articulation Controller → 바퀴

### `add_state_publishers()` 로봇의 상태

- `14_pinky_ros2/pinky_ros2.py` 131 ~ 140번 줄

```python
131              keys.SET_VALUES: [
132                  ("ComputeOdometry.inputs:chassisPrim", of_robot(BASE, robot)),
133                  ("PublishOdometry.inputs:topicName", "odom"),
134                  ("PublishOdometry.inputs:odomFrameId", "odom"),
135                  ("PublishOdometry.inputs:chassisFrameId", "base_footprint"),
136                  ("PublishOdomTF.inputs:parentFrameId", "odom"),
137                  ("PublishOdomTF.inputs:childFrameId", "base_footprint"),
138                  ("PublishJointState.inputs:targetPrim", of_robot(BASE, robot)),               # Articulation Root 가 있는 Prim
139                  ("PublishJointState.inputs:topicName", "joint_states"),
140              ] + _namespaced(["PublishOdometry", "PublishOdomTF", "PublishJointState"], namespace),
```

- 132 ~ 135번 줄: `/odom` — 출발점에서 본 로봇의 위치와 속도
    - 기준 frame 은 `odom`, 로봇 frame 은 `base_footprint`
    - base_footprint = 11-1 에서 본 '로봇의 자리'
- 136 ~ 137번 줄: `/tf` — 같은 내용을 좌표 변환으로: odom → base_footprint
- 138 ~ 139번 줄: `/joint_states` — 바퀴 관절이 지금 몇 도 돌아가 있는지
- 136 ~ 139번 줄: **주의** — 여기서 내보내는 tf 는 **odom → base_footprint 하나뿐**
    - 그 아래(라이다 · 카메라 자리)는 robot_state_publisher 가 URDF 와 /joint_states 로 계산
    - 강의 15 에서 robot_state_publisher 를 따로 켠 이유

### `add_state_publishers()` 시간

- `14_pinky_ros2/pinky_ros2.py` 124 ~ 125 · 154 ~ 155번 줄

```python
124                  ("SimTime", "isaacsim.core.nodes.IsaacReadSimulationTime"),
125                  ("PublishClock", "isaacsim.ros2.bridge.ROS2PublishClock"),
     ⋮
154                + [("SimTime.outputs:simulationTime", f"{node}.inputs:timeStamp")
155                   for node in ("PublishClock", "PublishOdometry", "PublishOdomTF", "PublishJointState")],
```

- 124 ~ 125번 줄: `/clock` — 시뮬레이션 안의 시간을 토픽으로 내보냄
- 154 ~ 155번 줄: 모든 메시지의 시각(timeStamp)을 **시뮬레이션 시간** 으로 찍음
    - **주의** — 받는 쪽 ROS 2 노드도 `use_sim_time` 을 켜야 시각이 맞음
    - 뒤 강의의 명령마다 붙는 옵션 예: 강의 18 의 `use_sim_time:=True`

### `add_sensor_publishers()` 센서

- `14_pinky_ros2/pinky_ros2.py` 178 ~ 189번 줄

```python
178                  ("ReadLidar.inputs:lidarPrim", of_robot(LIDAR, robot)),
179                  ("PublishScan.inputs:topicName", "scan"),
180                  ("PublishScan.inputs:frameId", "rplidar_link"),
181                  ("RenderProduct.inputs:cameraPrim", of_robot(CAMERA, robot)),
182                  ("RenderProduct.inputs:width", width),
183                  ("RenderProduct.inputs:height", height),
184                  ("CameraHelper.inputs:type", "rgb"),
185                  ("CameraHelper.inputs:topicName", "camera/image_raw"),
186                  ("CameraHelper.inputs:frameId", "front_camera_link"),
187                  ("ReadIMU.inputs:imuPrim", of_robot(IMU, robot)),
188                  ("PublishImu.inputs:topicName", "imu"),
189                  ("PublishImu.inputs:frameId", "imu_link"),
```

- 179 · 185 · 188번 줄: 센서 그래프도 같은 모양 — 읽는 노드 → 내보내는 노드
    - 토픽은 scan · camera/image_raw · imu
- 180 · 186 · 189번 줄: **주의** — `frameId` 는 URDF 의 링크 이름과 **똑같아야** 함
    - rplidar_link · front_camera_link · imu_link — 11-1 에서 본 센서 자리
    - 받는 쪽은 이 이름으로 tf 를 찾아 센서 값을 제자리에 그림 (RViz2)
- 182 ~ 183번 줄: 카메라 영상 크기는 `640 × 360` — 21-1 의 lane_follow.py 가 받는 영상

### 실행할 때

- `14_pinky_ros2/pinky_ros2.py` 36 ~ 41 · 212 ~ 213번 줄

```python
 36      if "ROS_DISTRO" not in os.environ:
 37          print("ROS 2 환경이 없습니다. 같은 터미널에서 먼저 실행하세요:  source /opt/ros/jazzy/setup.bash")
 38          sys.exit(1)
 39      # 창 없이 돌리면 시뮬레이션이 실제 시간보다 빨리 갑니다. 1초에 60프레임으로 맞춰 실제 시간과 같게 합니다.
 40      app = SimulationApp({"headless": not args.gui, "extra_args": [
 41          "--/app/runLoops/main/rateLimitEnabled=true", "--/app/runLoops/main/rateLimitFrequency=60"]})
     ⋮
212      enable_extension("isaacsim.ros2.bridge")              # ROS 2 노드들이 들어 있는 익스텐션
213      enable_extension("isaacsim.robot.wheeled_robots")
```

- 36 ~ 38번 줄: **주의** — 실행 전에 같은 터미널에서 `source /opt/ros/jazzy/setup.bash`
    - 안 하면 ROS 2 를 찾지 못함 — 이 스크립트는 바로 알려 주고 끝냄
    - Isaac Sim 의 ROS 2 연결은 터미널의 ROS 2 환경을 그대로 씀
- 40 ~ 41번 줄: 창 없이 돌리면 시뮬레이션이 실제보다 빨리 감
    - → 1초에 60프레임으로 묶어 실제 시간과 맞춤
    - `rateLimitFrequency=60`
- 212 ~ 213번 줄: `enable_extension` — ROS 2 노드가 든 익스텐션을 먼저 켜야 그래프를 만들 수 있음
    - `isaacsim.ros2.bridge` = ROS2… 로 시작하는 노드들

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 그래프 = 목록 셋 | CREATE_NODES · SET_VALUES · CONNECT | 화면에서 노드를 놓고, 값을 넣고, 선을 잇던 일 |
| /cmd_vel | Twist 의 x · z → 차동 제어기 → 바퀴 | Tick 을 제어기에도 이어 매 프레임 계산 |
| /odom · /tf | odom → base_footprint 하나만 내보냄 | 나머지 tf 는 robot_state_publisher 가 URDF 로 |
| 시간 | /clock 과 timeStamp = 시뮬레이션 시간 | 받는 쪽은 use_sim_time 을 켬 |
| 센서 | frameId = URDF 의 링크 이름 | 이름이 다르면 센서 값이 제자리에 안 그려짐 |
