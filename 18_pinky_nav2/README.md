# 18. 핑크시티 자율주행: AMCL · Nav2 — 명령 모음

- 강의 17 에서 저장한 지도 위에서 Pinky Pro 의 위치를 추정하고(AMCL), 목적지를 주면 스스로 가게 함(Nav2). [17. 핑크시티 지도 만들기](../17_pinky_slam/README.md) 다음 내용임.

- 이 강의의 로봇은 도로를 모름. 지도에는 벽 · 건물 · 나무만 있어서, 보도를 가로질러 가장 짧은 경로로 감.

## 1. 준비 (한 번만)

- 강의 17 의 지도(`work/pink_city/pink_city_map.yaml` · `.pgm`)가 있어야 함. Pinky Pro [공식 저장소](https://github.com/pinklab-art/pinky_pro)의 내비게이션 패키지를 빌드함 (저장소는 강의 11 에서 `~/pinky_pro` 에 받았음).

```bash
cd ~/pinky_pro
source /opt/ros/jazzy/setup.bash
colcon build --packages-select pinky_navigation
```

```text
Summary: 1 package finished
```

- 모든 터미널에서 먼저 `source /opt/ros/jazzy/setup.bash`. 다른 ROS 2 장비와 같은 네트워크라면 이어서 `export ROS_DOMAIN_ID=83` 처럼 같은 번호를 정함.

## 2. 터미널 1: 핑크시티 + Pinky Pro

```bash
source /opt/ros/jazzy/setup.bash
cd ~/nvidia-dli-lecture
git pull
~/isaacsim/python.sh 16_pink_city/pink_city.py --ros2 --gui
```

## 3. 터미널 2: robot_state_publisher

```bash
source /opt/ros/jazzy/setup.bash
ros2 run robot_state_publisher robot_state_publisher --ros-args -p use_sim_time:=true \
    -p robot_description:="$(cat ~/nvidia-dli-lecture/work/pinky_description/urdf/pinky.urdf)"
```

## 4. 터미널 3: Nav2 (지도 서버 · AMCL · 경로 계획 · 제어)

```bash
source /opt/ros/jazzy/setup.bash
source ~/pinky_pro/install/setup.bash
ros2 launch pinky_navigation bringup_launch.xml \
    map:=$HOME/nvidia-dli-lecture/work/pink_city/pink_city_map.yaml \
    params_file:=$HOME/nvidia-dli-lecture/18_pinky_nav2/nav2_params.yaml use_sim_time:=True
```

- `Managed nodes are active` 가 두 번(localization · navigation) 나오면 준비된 것임.

## 5. 터미널 4: RViz2

```bash
source /opt/ros/jazzy/setup.bash
source ~/pinky_pro/install/setup.bash
rviz2 -d ~/nvidia-dli-lecture/18_pinky_nav2/rviz/nav2.rviz --ros-args -p use_sim_time:=true
```

- 왼쪽 Navigation 2 패널에 Navigation: active, Localization: active 가 보여야 함.

## 6. 목적지 주기

- RViz2 위쪽의 `Nav2 Goal` 을 누르고, 지도에서 가고 싶은 곳을 누른 채 바라볼 방향으로 끌었다 놓음.

- 명령으로 줄 수도 있음 (터미널 5):

```bash
source /opt/ros/jazzy/setup.bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
    "{pose: {header: {frame_id: map}, pose: {position: {x: 1.0, y: -2.1}, orientation: {w: 1.0}}}}"
```

```text
Goal finished with status: SUCCEEDED
```

- 출발점으로 돌아오기:

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
    "{pose: {header: {frame_id: map}, pose: {position: {x: 0.0, y: 0.0}, orientation: {w: 1.0}}}}"
```

- 지도 좌표 = 출발점이 (0, 0), 로봇이 처음 보던 방향이 +x 임. 도시 좌표 (X, Y) 는 지도 좌표 (Y + 0.5, −X − 1.05) 가 됨.

## 7. 위치 추정이 틀어졌을 때

- RViz2 위쪽의 `2D Pose Estimate` 를 누르고, 지도에서 로봇이 실제로 있는 곳을 누른 채 로봇이 보는 방향으로 끌었다 놓음.

- 이 강의에서는 누르지 않아도 됨. 시뮬레이터를 새로 켜면 로봇이 지도를 만들 때와 같은 자리에서 시작하고, 설정의 `initial_pose: [0, 0, 0]` 이 그 자리이기 때문임.

## 공식 설정에서 바꾼 값

- `18_pinky_nav2/nav2_params.yaml` 은 공식 저장소의 `pinky_navigation/params/nav2_params.yaml` 에서 아래 값만 바꿨음. launch 파일(`bringup_launch.xml`)과 RViz2 설정(시점만 확대)은 공식 것을 씀.

| 값 | 공식 설정 | 이 강의 | 뜻 |
|---|---|---|---|
| costmap `resolution` | 0.05 | 0.02 | costmap 한 칸의 크기 [m]. 지도와 같게 |
| local_costmap `width` · `height` | 3 | 2 | 로봇 주변만 보는 costmap 의 크기 [m] |
| `lookahead_dist` | 0.6 | 0.25 | 경로에서 얼마나 앞의 점을 보고 따라갈지 [m] |
| `min` · `max_lookahead_dist` | 0.3 · 0.9 | 0.15 · 0.4 | 위 값의 범위 |
| `curvature_lookahead_dist` | 0.6 | 0.25 | 굽은 정도를 볼 때 내다보는 거리 [m] |
| `approach_velocity_scaling_dist` | 0.6 | 0.3 | 목표 앞에서 감속을 시작하는 거리 [m] |
| `xy_goal_tolerance` | 0.25 | 0.08 | 도착으로 인정하는 거리 [m] |
| `required_movement_radius` | 0.5 | 0.2 | 10초 동안 이만큼 못 움직이면 끼인 것으로 봄 [m] |
| planner `tolerance` | 0.5 | 0.1 | 목표 근처에서 경로를 못 찾을 때 허용하는 거리 [m] |
| `use_sim_time` | false | true | 시뮬레이션 시간 사용 |

## 강의 PC 의 결과

| 순서 | 목표 (지도 좌표) | 주는 방법 | 결과 | 걸린 시간 |
|---|---|---|---|---|
| 1 | 위쪽 도로 가운데, 약 (1.55, −1.05) | RViz2 의 `Nav2 Goal` | 도착 | 13초 |
| 2 | (1.0, −2.1) 본사 건너편 | 터미널 5 의 명령 | 도착 | 13초 |
| 3 | (0.0, 0.0) 출발점 | 터미널 5 의 명령 | 도착 | 29초 |

- 영상에서 차례로 보낸 세 목표임. 출발점 → 1 → 2 → 3 순서로 이어서 감.

## 막힐 때

| 증상 | 해결 |
|---|---|
| `Package 'pinky_navigation' not found` | 1절의 빌드를 하고, 그 터미널에서 `source ~/pinky_pro/install/setup.bash` |
| 지도가 안 나옴 · `map_server` 오류 | `map:=` 경로의 파일이 있는지 확인 (강의 17 의 지도 저장) |
| Navigation 패널이 inactive 인 채로 있음 | robot_state_publisher(터미널 2)와 시뮬레이터가 켜져 있는지, `use_sim_time:=True` 를 줬는지 확인 |
| 목표를 줘도 안 움직임 · "Failed to make progress" | 목표가 건물 안이나 벽에 너무 가까움. 빈 곳을 찍기 |
| 라이다 점과 지도의 벽이 어긋나 있음 | 위치 추정이 틀어짐 → `2D Pose Estimate` 로 다시 알려 주기 |
| 다시 처음부터 하고 싶음 | 터미널 3(Nav2)과 터미널 1(시뮬레이터)을 모두 껐다 켬 |

## 코드 읽기 (18-1)

- 영상 18-1 의 내용을 글로 옮긴 것임. 주제: "명령 한 줄이 **노드 여덟 개** 를 띄운다"
- 읽는 파일: `pinky_navigation/launch/bringup_launch.xml`, `18_pinky_nav2/nav2_params.yaml`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### `<arg>` 바깥에서 줄 수 있는 값

- `pinky_navigation/launch/bringup_launch.xml` 5 ~ 9번 줄

```xml
5      <arg name="namespace" default=""/>
6      <arg name="map" default=""/>
7      <arg name="use_sim_time" default="False"/>
8      <arg name="params_file" default="$(find-pkg-share pinky_navigation)/params/nav2_params.yaml"/>
9      <arg name="autostart" default="True"/>
```

- 5 ~ 9번 줄: `<arg>` — 이 launch 파일이 받는 값과 그 **기본값**
    - 명령 뒤의 **이름:=값** 이 기본값을 덮어씀
- 6 · 8번 줄: 강의 18 에서 준 것 — `map:=` 지도 파일, `params_file:=` 설정 파일
    - params_file 을 안 주면 공식 저장소의 설정을 씀
- 7번 줄: **주의** — `use_sim_time` 의 기본값은 `False` (실물 로봇용)
    - 시뮬레이션에서는 명령에 `use_sim_time:=True` 를 꼭 붙여야 함
    - 실물 Pinky Pro 에서 쓰는 launch 파일을 그대로 쓰기 때문

### 띄울 노드의 목록

- `pinky_navigation/launch/bringup_launch.xml` 14 ~ 20번 줄

```xml
14      <arg name="lifecycle_nodes_local" default="['map_server', 'amcl']"/>
15      <arg name="lifecycle_nodes_nav" default="['controller_server',
16                         'planner_server',
17                         'behavior_server',
18                         'bt_navigator',
19                         'waypoint_follower',
20                         'velocity_smoother']"/>
```

- 14번 줄: 첫째 묶음 — `map_server` (지도를 내보냄) · `amcl` (지도 위에서 내 위치를 찾음)
- 15 ~ 20번 줄: 둘째 묶음 — 경로를 **계획** 하고(planner), **따라가고**(controller), 막히면 **빠져나옴**(behavior)
    - bt_navigator 가 이들을 순서대로 부림
- 14 ~ 15번 줄: 강의 18 에서 `Managed nodes are active` 가 **두 번** 나온 이유 — 묶음이 둘이라서

### 노드를 띄우는 부분

- `pinky_navigation/launch/bringup_launch.xml` 24 ~ 28 · 34 ~ 37 · 45 ~ 47번 줄

```xml
24          <node pkg="rclcpp_components" exec="component_container_isolated" name='$(var container_name)' output="screen" args="--ros-args --log-level $(var log_level)">
25              <param from="$(var params_file)"/>
26              <param name='map' value="$(var map)"/>
27              <param name='autostart' value="$(var autostart)"/>
28              <param name='use_sim_time' value="$(var use_sim_time)"/>
    ⋮
34          <include file="$(find-pkg-share pinky_navigation)/launch/localization_launch.xml">
35              <arg name="params_file" value="$(var params_file)"/>
36              <arg name="map" value="$(var map)"/>
37              <arg name="use_sim_time" value="$(var use_sim_time)"/>
    ⋮
45          <include file="$(find-pkg-share pinky_navigation)/launch/navigation_launch.xml">
46              <arg name="params_file" value="$(var params_file)"/>
47              <arg name="use_sim_time" value="$(var use_sim_time)"/>
```

- 24번 줄: `<node>` — 실제로 띄우는 것은 **container 하나** (component_container)
    - 여덟 노드가 이 프로세스 하나 안에 들어가 돎
- 25 ~ 26 · 28번 줄: `<param from=…>` — 설정 파일을 통째로 넘김. map · use_sim_time 은 따로 덮어씀
- 34 ~ 37 · 45 ~ 47번 줄: `<include>` — 다른 launch 파일 둘을 불러옴 (localization · navigation)
    - 받은 값(`$(var …)`)을 그대로 넘겨 줌
    - 큰 launch 파일은 이렇게 작은 것들을 묶어 만듦

### `amcl` 지도 위에서 내 위치 찾기

- `18_pinky_nav2/nav2_params.yaml` 14 ~ 15 · 21 · 26 · 52 ~ 54번 줄

```yaml
14  amcl:
15    ros__parameters:
    ⋮
21      base_frame_id: "base_footprint"
    ⋮
26      global_frame_id: "map"
    ⋮
52      scan_topic: scan
53      set_initial_pose: true
54      initial_pose: [0, 0, 0]
```

- 14 ~ 15번 줄: yaml 의 맨 위 이름 = **노드 이름** (amcl · controller_server · local_costmap …)
    - launch 의 목록과 짝이 맞아야 그 노드가 이 설정을 받음
- 21 · 26 · 52번 줄: frame 과 토픽 — `base_footprint` · `map` · `scan`. 17-1 과 같은 이름
    - 지도를 만들 때 slam_toolbox 가 하던 `map → odom` 을 이제 amcl 이 맡음
- 53 ~ 54번 줄: **주의** — `initial_pose: [0, 0, 0]` : 처음 위치를 map 의 원점으로 가정함
    - 지도를 만들 때와 **같은 자리** 에서 시작해야 맞음 (16-1 의 기본 시작 위치)
    - 다른 자리에서 시작했다면 RViz2 의 2D Pose Estimate 로 알려 줌 (강의 18 의 7절)

### `local_costmap` 로봇 주변의 costmap

- `18_pinky_nav2/nav2_params.yaml` 191 ~ 198번 줄

```yaml
191        global_frame: odom
192        robot_base_frame: base_footprint
193        rolling_window: true
194        width: 2
195        height: 2
196        resolution: 0.02
197        #robot_radius: 0.22
198        footprint: '[[0.06, 0.06], [0.06, -0.06], [-0.06, -0.06], [-0.06, 0.06]]'
```

- 193 ~ 195번 줄: `rolling_window` — 로봇을 따라 움직이는 `2 × 2 m` 의 창. 이 안의 장애물만 피함
    - 공식 설정은 3 m — 도시 전체가 3 m 라서 2 m 로 줄임
- 196번 줄: `resolution: 0.02` — costmap 의 한 칸. 17-1 의 지도와 같은 크기로 맞춤
- 198번 줄: **주의** — `footprint` 는 로봇의 실제 크기 (가로 · 세로 0.12 m 의 사각형)
    - 작게 적으면 벽에 닿고, 크게 적으면 지나갈 수 있는 길도 못 지나감
    - 다른 로봇에 이 파일을 쓰려면 가장 먼저 고칠 값

### `controller_server` 경로를 따라가기

- `18_pinky_nav2/nav2_params.yaml` 101 ~ 106 · 171번 줄

```yaml
101        lookahead_dist: 0.25                    # [m] 기본 전방 주시 거리
102        use_velocity_scaled_lookahead_dist: true # 현재 속도에 비례해 주시 거리를 늘릴지 여부
103        lookahead_time: 1.5                    # [s] 속도 비례 주시 시간 (속도 * 시간 = 주시 거리)
104        min_lookahead_dist: 0.15                # [m] 최소 주시 거리
105        max_lookahead_dist: 0.4                # [m] 최대 주시 거리
106        curvature_lookahead_dist: 0.25          # [m] 경로의 곡률(커브)을 계산하기 위해 내다보는 거리
     ⋮
171        xy_goal_tolerance: 0.08                    # [m] 목표 지점 반경 0.25m 안에 들어오면 도착 인정
```

- 101번 줄: `lookahead_dist: 0.25` — 경로에서 **얼마나 앞의 점** 을 보고 따라갈지 [m]
    - 공식 설정 0.6 m 는 도로 폭(0.4 m)보다 큼 — 멀리 볼수록 모퉁이를 안쪽으로 질러 감
- 104 ~ 106번 줄: 범위(0.15 ~ 0.4)와 곡률용 거리도 비슷한 비율로 줄였음
- 171번 줄: `xy_goal_tolerance: 0.08` — 목적지에서 이 거리 안이면 도착으로 침. 공식 설정은 0.25
    - 0.25 m 면 도로 폭의 절반 넘게 빗나가도 도착이 됨
- 171번 줄: **주의** — 줄 끝의 주석에는 공식 설정의 숫자(0.25)가 남아 있음
    - 고쳐 쓴 설정 파일에서는 **주석이 아니라 값** 을 봐야 함
    - 171번 줄 끝의 주석 (화면에서는 생략): **# … 반경 0.25m 안에 들어오면 …** 바꾼 값의 목록은 파일 맨 위에 있음

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| launch | &lt;arg> · &lt;node> · &lt;include> | use_sim_time 의 기본값은 False → 시뮬레이션에서는 True 로 |
| 노드 | 위치 추정 2개 + 주행 6개, 프로세스 하나 | Managed nodes are active 가 두 번 나옴 |
| amcl | map → odom 을 맡음 | 처음 위치를 map 의 원점으로 가정 → 같은 자리에서 시작 |
| costmap | 로봇을 따라다니는 2 m 창, 한 칸 0.02 m | footprint = 로봇의 실제 크기 |
| controller | lookahead 0.25 · 도착 허용 0.08 | 공간과 로봇의 크기에 맞춰 줄임.  주석 말고 값을 봄 |
