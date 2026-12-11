# 17. 핑크시티 지도 만들기: slam_toolbox — 명령 모음

- Pinky Pro 로 핑크시티를 돌아다니며 라이다로 지도를 만들고 저장함. [16. 핑크시티 만들기](../16_pink_city/README.md) 다음 내용임.

- 도로는 바닥 그림이라 라이다에 잡히지 않음. 이 강의의 지도에는 벽 · 건물 · 나무만 나옴.

## 1. 준비 (한 번만)

```bash
sudo apt install ros-jazzy-slam-toolbox ros-jazzy-navigation2 ros-jazzy-nav2-bringup ros-jazzy-teleop-twist-keyboard
```

- 터미널이 5개 필요함. 모든 터미널에서 먼저 `source /opt/ros/jazzy/setup.bash` 를 함. 같은 네트워크에 다른 ROS 2 장비가 있으면 이어서 `export ROS_DOMAIN_ID=83` 처럼 같은 번호를 정해 둠.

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

## 4. 터미널 3: slam_toolbox

```bash
source /opt/ros/jazzy/setup.bash
ros2 launch slam_toolbox online_async_launch.py \
    slam_params_file:=$HOME/nvidia-dli-lecture/17_pinky_slam/mapper_params.yaml use_sim_time:=true
```

## 5. 터미널 4: RViz2

```bash
source /opt/ros/jazzy/setup.bash
source ~/pinky_pro/install/setup.bash
rviz2 -d ~/nvidia-dli-lecture/17_pinky_slam/rviz/slam.rviz --ros-args -p use_sim_time:=true
```

## 6. 터미널 5: 로봇 몰기

- 손으로:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

- 또는 자동으로 한 바퀴 (약 100초):

```bash
source /opt/ros/jazzy/setup.bash
python3 ~/nvidia-dli-lecture/17_pinky_slam/drive_city.py
```

```text
점 1 / 21 통과
...
점 21 / 21 통과
도착. 로봇을 세웠습니다.
```

## 7. 지도 저장

- 터미널 5 에서 (slam_toolbox 는 켜 둔 채로):

```bash
ros2 run nav2_map_server map_saver_cli -f ~/nvidia-dli-lecture/work/pink_city/pink_city_map --ros-args -p use_sim_time:=true
```

```text
[INFO] [map_saver]: Map saved successfully
```

```bash
cat ~/nvidia-dli-lecture/work/pink_city/pink_city_map.yaml
```

```text
image: pink_city_map.pgm
mode: trinary
resolution: 0.020
origin: [-1.100, -2.599, 0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196
```

- `pink_city_map.pgm`(그림) 과 `pink_city_map.yaml`(설명) 두 파일이 생김. `origin` 의 숫자는 주행에 따라 조금씩 다름.

## 공식 설정에서 바꾼 값

- `17_pinky_slam/mapper_params.yaml` 은 [공식 저장소](https://github.com/pinklab-art/pinky_pro)의 `pinky_navigation/params/mapper_params.yaml` 에서 출발해 작은 도시에 맞게 고쳤음.

| 값 | 공식 설정 | 이 강의 | 이유 |
|---|---|---|---|
| `resolution` | 0.05 | 0.02 | 지도 한 칸의 크기 [m]. 도로 폭 0.4 m 가 8칸 → 20칸 |
| `minimum_travel_distance` | 0.5 | 0.1 | 이만큼 움직일 때마다 스캔을 지도에 더함 [m] |
| `minimum_travel_heading` | 0.5 | 0.1 | 이만큼 돌 때마다 더함 [rad] |
| `map_update_interval` | 5.0 | 1.0 | 지도를 내보내는 간격 [s] |
| `max_laser_range` | 10.0 | 6.0 | 지도에 쓰는 라이다 최대 거리 [m] |

## 막힐 때

| 증상 | 해결 |
|---|---|
| RViz2 에 지도가 안 나옴 | slam_toolbox 터미널에 오류가 없는지, `use_sim_time:=true` 를 줬는지 확인. `ros2 topic hz /scan` 으로 라이다가 나오는지 확인 |
| slam_toolbox 에 "Message Filter dropping message" 가 계속 나옴 | robot_state_publisher(터미널 2)가 꺼져 있거나 `use_sim_time` 이 빠짐 |
| 지도가 겹쳐 그려지거나 벽이 두 겹 | 너무 빨리 돌았을 때. 천천히 몰고, 다시 하려면 slam_toolbox 를 껐다 켬 |
| 다른 장비의 지도 · 좌표가 섞임 | 모든 터미널에서 같은 새 `ROS_DOMAIN_ID` |
| `drive_city.py` 가 엉뚱한 곳으로 감 | 시뮬레이터를 새로 켠 직후(로봇이 시작 위치에 있을 때) 실행해야 함 |

## 코드 읽기 (17-1)

- 영상 17-1 의 내용을 글로 옮긴 것임. 주제: "지도는 **누가 · 무엇으로 · 얼마나 촘촘히** 만드는가"
- 읽는 파일: `17_pinky_slam/mapper_params.yaml`, `work/pink_city/pink_city_map.yaml`, `17_pinky_slam/drive_city.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### 연결 — 어느 frame · 어느 토픽

- `17_pinky_slam/mapper_params.yaml` 19 ~ 24번 줄

```yaml
19      odom_frame: odom
20      map_frame: map
21      base_frame: base_footprint
22      scan_topic: /scan
23      mode: mapping
24      use_sim_time: true
```

- 19 ~ 21번 줄: frame 의 이름 셋 — `map` (지도) · `odom` (출발점) · `base_footprint` (로봇)
    - 14-1 의 그래프가 내보내는 이름과 **같아야** 함
- 19 ~ 20번 줄: slam_toolbox 가 하는 일 = 라이다로 `map → odom` 을 계산해 내보내는 것
    - 바퀴로 잰 위치(odom)가 조금씩 틀어지는 것을 지도에 맞춰 바로잡는 구간
- 22번 줄: `scan_topic: /scan` — 14-1 의 센서 그래프가 내보내는 라이다 토픽
- 24번 줄: **주의** — `use_sim_time: true` : 시뮬레이션 시간을 쓰겠다는 뜻 (14-1 의 /clock)
    - 빠지면 센서 값과 tf 의 시각이 서로 맞지 않게 됨
    - 강의 17 의 명령에도 `use_sim_time:=true` 가 붙어 있음

### 크기 — 작은 도시에 맞춘 값

- `17_pinky_slam/mapper_params.yaml` 27 ~ 38번 줄

```yaml
27      map_update_interval: 1.0
28      resolution: 0.02
29      min_laser_range: 0.15
30      max_laser_range: 6.0
31      minimum_time_interval: 0.2
32      transform_timeout: 0.4
33      tf_buffer_duration: 30.0
34      stack_size_to_use: 40000000
35      use_scan_matching: true
36      use_scan_barycenter: true
37      minimum_travel_distance: 0.1
38      minimum_travel_heading: 0.1
```

- 28번 줄: `resolution: 0.02` — 지도 한 칸의 크기 [m]. 공식 설정은 0.05
    - 도로 폭 0.4 m 가 8칸 → 20칸. 3 m 짜리 작은 도시라 촘촘하게
- 37 ~ 38번 줄: `minimum_travel_distance · heading` — 0.1 m 가거나 0.1 rad 돌 때마다 스캔을 더함
    - 공식 설정은 0.5 — 넓은 공간에 맞춘 값
- 27 · 30번 줄: `map_update_interval: 1.0` — 지도를 1초마다 내보냄
    - `max_laser_range: 6.0` — 라이다 값을 6 m 까지만 씀
- **주의** — 이 값들을 고르는 기준은 **공간의 크기**
    - 나머지 40여 줄은 공식 설정 그대로 둠 (스캔 맞추기 · 루프 닫기의 세부 값)
    - 출발점: 공식 저장소 pinky_pro 의 pinky_navigation/params/

### 저장된 지도의 설명

- `work/pink_city/pink_city_map.yaml` 1 ~ 7번 줄

```yaml
1  image: pink_city_map.pgm
2  mode: trinary
3  resolution: 0.020
4  origin: [-1.100, -2.599, 0]
5  negate: 0
6  occupied_thresh: 0.65
7  free_thresh: 0.196
```

- 1번 줄: 지도는 파일 두 개 — 그림(`.pgm`)과 이 설명(`.yaml`)
    - 이 파일이 그림을 실제 크기로 읽는 법을 알려 줌
- 3번 줄: `resolution: 0.020` — 한 픽셀이 0.02 m. 설정에서 정한 값이 그대로 들어옴
    - 158 × 156 픽셀 = 3.16 × 3.12 m
- 4번 줄: `origin` — 그림의 **왼쪽 아래** 모서리가 map 좌표의 어디인지
    - **주의** — map 의 원점은 지도를 만들기 시작한 자리. 도시의 가운데가 아님
    - 주행할 때마다 조금씩 달라짐. 강의 17 영상에서는 -1.020, -2.578
- 6 ~ 7번 줄: `occupied_thresh · free_thresh` — 그림의 밝기를 occupied · free · unknown 으로 나누는 기준
    - 강의 18 의 지도 서버가 이 파일을 읽음

### `drive_city.py` 지나갈 점

- `17_pinky_slam/drive_city.py` 16 ~ 17 · 19 ~ 25번 줄

```python
16  START = (-1.05, -0.5)          # 로봇의 시작 위치 (도시 좌표). 시작 방향은 +Y — pink_city.py 의 ROBOT_START 와 같아야 한다
17  R = 1.05                       # 순환 도로 중심선
    ⋮
19  CITY_POINTS = [(-R, 0.75), (-0.75, R), (0.75, R), (R, 0.75), (R, -0.75), (0.75, -R), (-0.75, -R), (-R, -0.75), (-R, -0.1),   # 순환 도로
20                 (-0.9, 0.0), (0.9, 0.0), (R, 0.2), (R, 0.75), (0.75, R), (0.2, R),                                            # 가로 도로
21                 (0.0, 0.85), (0.0, -0.85), (-0.2, -R), (-0.75, -R), (-R, -0.75), (-R, -0.5)]                                  # 세로 도로 → 출발점
22  # /odom 은 "시작 위치가 원점, 시작할 때 보던 쪽이 +x" 인 좌표다. 도시 좌표의 점을 그 좌표로 바꾼다.
23  POINTS = [(y - START[1], -(x - START[0])) for x, y in CITY_POINTS]
24  SPEED = 0.18                   # 직진 속도 [m/s]
25  REACHED = 0.08                 # 이 거리 안에 들어오면 다음 점으로 [m]
```

- 19 ~ 21번 줄: `CITY_POINTS` — 지나갈 점 21개 (도시 좌표). 순환 도로 → 가로 → 세로 → 출발점
- 22 ~ 23번 줄: **주의** — /odom 의 좌표는 도시 좌표가 아님
    - **시작 위치가 원점, 시작할 때 보던 쪽이 +x** → 점들을 그 좌표로 바꿔 둠
- 16번 줄: 그래서 `START` 는 pink_city.py 의 시작 위치와 같아야 함
    - 다르면 점들이 통째로 어긋남 (16-1 의 --start)

### `on_odom()` 다음 점을 향해

- `17_pinky_slam/drive_city.py` 41 ~ 51번 줄

```python
41              p, q = message.pose.pose.position, message.pose.pose.orientation
42              yaw = math.atan2(2 * (q.w * q.z + q.x * q.y), 1 - 2 * (q.y * q.y + q.z * q.z))
43              dx, dy = POINTS[self.index][0] - p.x, POINTS[self.index][1] - p.y
44              if math.hypot(dx, dy) < REACHED:
45                  self.index += 1
46                  print(f"점 {self.index} / {len(POINTS)} 통과", flush=True)
47              else:
48                  error = (math.atan2(dy, dx) - yaw + math.pi) % (2 * math.pi) - math.pi      # 목표 방향과의 차이
49                  command.angular.z = max(-1.5, min(1.5, 2.5 * error))
50                  command.linear.x = SPEED * max(0.0, 1 - abs(error) / 0.6)                   # 많이 틀어져 있으면 먼저 제자리에서 돈다
51          self.publisher.publish(command)
```

- 41 ~ 42번 줄: /odom 에서 지금 위치(p)와 방향을 꺼냄 — 방향은 쿼터니언이라 **yaw 각도** 로 바꿈
- 43 ~ 46번 줄: 다음 점까지의 거리가 0.08 m 안이면 → 그다음 점으로 넘어감
- 48 ~ 49번 줄: 목표 방향과 지금 방향의 차이(error)에 비례해 회전 — 21-1 의 error 와 같은 생각
    - 둘째 줄의 나머지 계산은 차이를 -180 ~ +180도로 접는 것
- 50번 줄: 직진 속도는 차이가 클수록 줄임 — 0.6 rad 넘게 틀어져 있으면 **제자리에서 먼저 돎**

### `main()` 끝낼 때

- `17_pinky_slam/drive_city.py` 57 ~ 65번 줄

```python
57      try:
58          while rclpy.ok() and not node.done:
59              rclpy.spin_once(node, timeout_sec=0.5)
60      except KeyboardInterrupt:
61          pass
62      for _ in range(10):                                   # 멈춤 명령
63          node.publisher.publish(Twist())
64          rclpy.spin_once(node, timeout_sec=0.05)
65      print("도착. 로봇을 세웠습니다.", flush=True)
```

- 62 ~ 64번 줄: 다 돌았거나 Ctrl + C 로 끝낼 때 — **멈춤 명령** 을 열 번 보냄
    - 21-1 의 stop() 과 같은 습관: 로봇을 움직인 노드는 세우고 끝냄

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| frame · 토픽 | map · odom · base_footprint · /scan | 14-1 의 그래프와 이름이 같아야 함.  use_sim_time 도 |
| slam_toolbox | 라이다로 map → odom 을 계산 | 나머지 tf 는 Isaac Sim · robot_state_publisher |
| 크기 | resolution 0.02 · travel 0.1 | 공간의 크기에 맞춰 고름.  나머지는 공식 설정 그대로 |
| 지도 파일 | .pgm + .yaml (resolution · origin) | map 의 원점 = 지도를 만들기 시작한 자리 |
| 운전 노드 | 점 목록을 odom 좌표로 바꿔 따라감 | /odom 은 시작 위치가 원점, 시작 방향이 +x |
