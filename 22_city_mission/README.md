# 22. 장소 이름으로 명령하기: 위치 추정 + 차선 추종 — 명령 모음

- "핑크랩에서 공원까지" 처럼 장소 이름을 주면, Pinky Pro 가 차선을 지키며 교차로에서 방향을 골라 찾아감. 강의 18 의 위치 추정(AMCL)과 강의 21 의 차선 추종을 합침. [21. 카메라로 차선을 따라 달리기](../21_lane_follow/README.md) 다음 내용임.

## 1. 준비

- 필요한 것: 강의 17 의 지도(`work/pink_city/pink_city_map.yaml`), 강의 20 의 모델(`work/road_model/road_seg.onnx`).

```bash
cd ~/nvidia-dli-lecture
git pull
ls work/pink_city/pink_city_map.yaml work/road_model/road_seg.onnx
```

- 모든 터미널에서 먼저 `source /opt/ros/jazzy/setup.bash`. 다른 ROS 2 장비와 같은 네트워크라면 이어서 `export ROS_DOMAIN_ID=83` 처럼 같은 번호를 정함.

## 2. 터미널 1: 핑크시티 + Pinky Pro

```bash
source /opt/ros/jazzy/setup.bash
cd ~/nvidia-dli-lecture
~/isaacsim/python.sh 16_pink_city/pink_city.py --ros2 --gui --hide-lidar
```

- 이번에는 `--start` 를 주지 않음. 지도를 만들 때와 같은 자리에서 시작해야 위치 추정이 바로 맞음.

## 3. 터미널 2: robot_state_publisher

```bash
source /opt/ros/jazzy/setup.bash
ros2 run robot_state_publisher robot_state_publisher --ros-args -p use_sim_time:=true \
    -p robot_description:="$(cat ~/nvidia-dli-lecture/work/pinky_description/urdf/pinky.urdf)"
```

## 4. 터미널 3: 위치 추정 (지도 서버 + AMCL)

```bash
source /opt/ros/jazzy/setup.bash
ros2 launch nav2_bringup localization_launch.py \
    map:=$HOME/nvidia-dli-lecture/work/pink_city/pink_city_map.yaml \
    params_file:=$HOME/nvidia-dli-lecture/18_pinky_nav2/nav2_params.yaml use_sim_time:=True
```

- Nav2 중에서 위치 추정 부분만 켬. 경로 계획 · 제어는 켜지 않음 (운전은 우리 노드가 함).

## 5. 터미널 4 · 5: 지켜볼 화면

```bash
source /opt/ros/jazzy/setup.bash
source ~/pinky_pro/install/setup.bash
rviz2 -d ~/nvidia-dli-lecture/22_city_mission/rviz/city.rviz --ros-args -p use_sim_time:=true
```

```bash
source /opt/ros/jazzy/setup.bash
ros2 run rqt_image_view rqt_image_view /lane/debug
```

- 창 세 개(시뮬레이터 · RViz2 · rqt_image_view)를 나란히 놓고 보려면: RViz2 의 `Displays` · `Navigation 2` 패널을 `X` 로 닫고 마우스 휠로 지도를 조금 멀리서 봄. 시뮬레이터 창에서는 `F7` 로 패널을 숨김.

## 6. 터미널 6: 명령

```bash
source /opt/ros/jazzy/setup.bash
python3 ~/nvidia-dli-lecture/22_city_mission/city_driver.py 핑크랩 공원
```

```text
[INFO] [city_driver]: 갈 곳: 핑크랩 → 공원. 위치(map → base_footprint)와 카메라 영상을 기다립니다.
[INFO] [city_driver]: 출발 → 핑크랩: 지금 '남-서' 도로, 지나갈 교차로 서 → 가운데
[INFO] [city_driver]: 교차로 '서': 우회전 → 가운데-서
[INFO] [city_driver]: 교차로 통과: 위치 (-1.00, -0.32), 목적지 핑크랩
[INFO] [city_driver]: 차선 추종: 위치 (-0.71, -0.11), 목적지 핑크랩
[INFO] [city_driver]: 교차로 '가운데': 직진 → 가운데-동
[INFO] [city_driver]: 교차로 통과: 위치 (-0.29, -0.09), 목적지 핑크랩
[INFO] [city_driver]: 교차로 통과: 위치 (+0.12, -0.10), 목적지 핑크랩
[INFO] [city_driver]: 도착: 핑크랩  (도시 좌표 +0.53, -0.09)
[INFO] [city_driver]: 출발 → 공원: 지금 '가운데-동' 도로, 지나갈 교차로 동 → 남
[INFO] [city_driver]: 차선 추종: 위치 (+0.62, -0.11), 목적지 공원
[INFO] [city_driver]: 교차로 '동': 우회전 → 동-남
[INFO] [city_driver]: 교차로 통과: 위치 (+0.90, -0.23), 목적지 공원
[INFO] [city_driver]: 차선 추종: 위치 (+0.93, -0.50), 목적지 공원
[INFO] [city_driver]: 차선 추종: 위치 (+0.80, -0.83), 목적지 공원
[INFO] [city_driver]: 차선 추종: 위치 (+0.42, -0.91), 목적지 공원
[INFO] [city_driver]: 교차로 '남': 우회전 → 가운데-남
[INFO] [city_driver]: 교차로 통과: 위치 (+0.12, -0.79), 목적지 공원
[INFO] [city_driver]: 도착: 공원  (도시 좌표 +0.09, -0.52)
[INFO] [city_driver]: 모든 장소에 들렀습니다. 끝냅니다.
```

- `교차로 통과` · `차선 추종` 줄은 4초마다 지금 상태와 위치(도시 좌표)를 알려 주는 것이라, 숫자는 실행할 때마다 조금씩 다름.
- 장소를 여러 개 적으면 순서대로 들름.

```bash
python3 ~/nvidia-dli-lecture/22_city_mission/city_driver.py 아파트 아카데미 핑크랩 공원
python3 ~/nvidia-dli-lecture/22_city_mission/city_driver.py --list
```

- 다시 하려면 터미널 1 · 3 을 껐다 켬 (로봇과 위치 추정을 처음 자리로).

## 장소

| 장소 이름 | 도로 위의 점 (도시 좌표) | 어느 도로 |
|---|---|---|
| `핑크랩` | (0.525, 0) | 가운데 ~ 동 (본사 앞) |
| `아카데미` | (−0.655, 0) | 가운데 ~ 서 (핑크 아카데미 앞) |
| `공원` | (0, −0.525) | 가운데 ~ 남 (공원 옆) |
| `아파트` | (1.05, −0.55) | 동 ~ 남 순환 도로 (아파트 옆) |

- 장소를 더하려면 `city_driver.py` 의 `PLACES` 에 이름과 도로 중심선 위의 점을 한 줄 넣음.

## 강의 PC 의 결과

| 명령 | 결과 | 걸린 시간 | 달린 거리 | 교차로 |
|---|---|---|---|---|
| `핑크랩 공원` | 두 곳 모두 도착 | 46초 | 4.0 m | 4번 (우회전 3, 직진 1) |
| `아파트 아카데미 핑크랩 공원` | 네 곳 모두 도착 | 약 2분 | 10.5 m | 10번 (우회전 6, 좌회전 2, 직진 2) |

- 걸린 시간은 화면을 녹화하면서 잰 값임 (첫 `출발` 부터 마지막 `도착` 까지).

## 막힐 때

| 증상 | 해결 |
|---|---|
| "위치와 카메라 영상을 기다림" 에서 멈춤 | 터미널 3(위치 추정)이 `Managed nodes are active` 까지 갔는지, 터미널 2 가 켜져 있는지 확인 |
| 교차로에서 엉뚱한 쪽으로 돎 | 위치 추정이 틀어짐. RViz2 에서 빨간 라이다 점과 지도의 벽이 겹치는지 확인. 터미널 1 · 3 을 다시 켬 |
| "모르는 장소" | `--list` 로 이름 확인 (`핑크랩` · `아카데미` · `공원` · `아파트`) |
| 터미널 1 을 `--start` 로 켰음 | 지도의 원점과 로봇의 자리가 달라 위치가 틀림. `--start` 없이 켜기 |
| 한글 입력이 어려움 | 이름을 영문으로 바꾸려면 `PLACES` 의 키를 고치면 됨 |

## 코드 읽기 (22-1)

- 영상 22-1 의 내용을 글로 옮긴 것임. 주제: "**어디에 있나 · 어느 길로 · 어떻게 달릴까**"
- 읽는 파일: `22_city_mission/city_driver.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### 도시의 도로망

- `22_city_mission/city_driver.py` 39 ~ 48번 줄

```python
39  RING, CORNER, LANE = 1.05, 0.30, 0.10          # 순환 도로 중심선까지의 거리, 모퉁이 반지름, 차로 가운데까지의 거리
40  START = (-1.05, -0.5, 90.0)                    # 지도를 만들 때 로봇이 있던 자리 = 지도 좌표의 원점 (강의 17)
41  NODES = {"가운데": (0.0, 0.0), "북": (0.0, RING), "남": (0.0, -RING), "동": (RING, 0.0), "서": (-RING, 0.0)}      # 교차로
42  ZONE = {"가운데": 0.48, "북": 0.36, "남": 0.36, "동": 0.36, "서": 0.36}                                          # 교차로로 치는 반지름
43  PLACES = {            # 장소 이름 → 그 앞 도로 위의 점
44      "핑크랩": (0.525, 0.0),            # 본사 앞 (가운데 ~ 동 도로)
45      "아카데미": (-0.655, 0.0),         # 핑크 아카데미 앞 (가운데 ~ 서 도로)
46      "공원": (0.0, -0.525),            # 공원 옆 (가운데 ~ 남 도로)
47      "아파트": (RING, -0.55),           # 아파트 옆 (동 ~ 남 순환 도로)
48  }
```

- 41번 줄: 교차로 5개 — 가운데 · 북 · 남 · 동 · 서 의 좌표 (도시 좌표)
- 43 ~ 48번 줄: 장소 네 곳 — 이름마다 **그 앞 도로 위의 점** 하나
    - 건물 안이 아니라 도로 위의 점: 로봇은 도로로만 다니므로
- 42번 줄: `ZONE` — 교차로 중심에서 이 거리 안이면 '교차로 안' (사거리 0.48 m · 삼거리 0.36 m)
- 39 ~ 40번 줄: **주의** — 이 표는 16-1 의 도시 치수를 **손으로 옮겨 적은 것** (RING · CORNER)
    - 도시의 모양을 바꾸면 이 도로망도 같이 고쳐야 함

### `read_pose()` 어디에 있나

- `22_city_mission/city_driver.py` 40 · 164 ~ 167 · 189 ~ 195번 줄

```python
 40  START = (-1.05, -0.5, 90.0)                    # 지도를 만들 때 로봇이 있던 자리 = 지도 좌표의 원점 (강의 17)
     ⋮
164  def map_to_city(x, y, yaw):
165      """지도 좌표(출발점이 원점, 처음 보던 방향이 +x) → 도시 좌표."""
166      a = math.radians(START[2])
167      return START[0] + x * math.cos(a) - y * math.sin(a), START[1] + x * math.sin(a) + y * math.cos(a), yaw + a
     ⋮
189          try:
190              t = self.tf.lookup_transform("map", "base_footprint", Time()).transform
191          except Exception:
192              return None
193          q = t.rotation
194          yaw = math.atan2(2 * (q.w * q.z + q.x * q.y), 1 - 2 * (q.y * q.y + q.z * q.z))
195          return map_to_city(t.translation.x, t.translation.y, yaw)
```

- 190번 줄: tf 에서 `map → base_footprint` 를 읽음 — 18-1 의 amcl 이 계산해 주는 위치
- 189 ~ 192번 줄: **주의** — 위치가 아직 안 나오면 오류 대신 `None` 을 돌려주고 기다림
    - 노드를 켠 직후에는 tf 가 준비되지 않았을 수 있음
- 40 · 164 ~ 167번 줄: 지도 좌표의 원점은 **지도를 만들 때의 시작 자리** (17-1) → 돌리고 옮겨 **도시 좌표** 로 바꿈
    - **주의** — START 가 실제와 다르면 로봇이 자기 위치를 통째로 잘못 앎
    - 16-1 의 기본 시작 위치, 17-1 의 drive_city.py 와 같은 값

### `plan()` 어느 길로

- `22_city_mission/city_driver.py` 134 ~ 143 · 253 ~ 256번 줄

```python
134          node = end_node(last_edge, last_dir)
135          for name, (a, b, _) in EDGES.items():
136              if name == last_edge or node not in (a, b):
137                  continue                                              # 왔던 길로 되돌아가지 않는다
138              d = 1 if a == node else -1
139              count += 1
140              if name == goal_edge:
141                  reach = goal_along if d > 0 else LENGTH[name] - goal_along
142                  heapq.heappush(queue, (cost + reach, count, path + [(name, d)], True))
143              heapq.heappush(queue, (cost + LENGTH[name], count + 1000000, path + [(name, d)], False))
     ⋮
253          self.goal = self.todo.pop(0)
254          edge, along, off = locate(position)
255          direction = 1 if float(np.dot(tangent(edge, along, 1), heading)) > 0 else -1
256          self.route = plan(edge, along, direction, self.goal)
```

- 253 ~ 256번 줄: 지금 위치에서 가장 가까운 도로와 달리는 방향을 찾고(locate) → 장소까지의 경로를 계획(plan)
    - 지나갈 교차로: **서 → 가운데**
- 134 ~ 143번 줄: 교차로에서 갈 수 있는 도로를 하나씩 이어 붙여 보며, **거리가 가장 짧은 것** 부터 꺼냄
    - 가장 먼저 목적지에 닿는 것이 가장 짧은 경로
- 136 ~ 137번 줄: **주의** — **왔던 길로 되돌아가지 않음** (유턴 없음)
    - 그래서 핑크랩에서 공원은 가운데로 되돌아가지 않고 순환 도로로 돌아서 감
    - 지나갈 교차로: **동 → 남**

### `on_image()` 차선 추종 ↔ 교차로 통과

- `22_city_mission/city_driver.py` 221 ~ 226 · 228 ~ 232번 줄

```python
221              elif len(self.route) > 1 and np.linalg.norm(position - np.array(NODES[node])) < ZONE[node]:
222                  d_in = tangent(edge, LENGTH[edge] if direction > 0 else 0.0, direction)
223                  next_edge, next_dir = self.route[1]
224                  d_out = tangent(next_edge, 0.0 if next_dir > 0 else LENGTH[next_edge], next_dir)
225                  self.path, self.index = crossing(node, position, d_in, d_out), 0
226                  self.state = "교차로 통과"
     ⋮
228              else:                                                     # 강의 21 의 차선 추종
229                  if target is not None:
230                      self.error = (target[0] - WIDTH / 2) / (WIDTH / 2)
231                  command.angular.z = float(np.clip(-self.gain * self.error, -1.5, 1.5))
232                  command.linear.x = float(self.speed * max(0.35, 1.0 - abs(self.error)))
```

- 228 ~ 232번 줄: 교차로 사이 — 21-1 의 차선 추종 그대로. segment · lane_target 을 가져다 씀
- 221번 줄: 지도상 위치가 다음 교차로의 범위(ZONE) 안에 들어오면 —
- 222 ~ 226번 줄: 들어온 방향 · 나갈 방향으로 **곡선** 을 만들고, 상태를 **교차로 통과** 로 바꿈
- 221 · 226번 줄: **주의** — 교차로 안에서는 **카메라를 쓰지 않음**
    - 21-1 에서 본 한계: 차선이 끊기는 곳에서는 띠 안에 보이는 것만으로 길을 고를 수 없음
    - 그래서 교차로 안은 지도상 위치를 보고 지나감

### `crossing()` 교차로를 지나는 곡선

- `22_city_mission/city_driver.py` 149 ~ 156번 줄

```python
149      center = np.array(NODES[node])
150      exit_point = center + d_out * (ZONE[node] + 0.04) + right_of(d_out) * LANE
151      if abs(float(np.dot(d_in, d_out))) > 0.9:                         # 직진
152          corner = center + right_of(d_in) * LANE
153      else:                                                             # 우회전 · 좌회전: 들어온 차로와 나갈 차로가 만나는 점
154          corner = center + right_of(d_in) * LANE + right_of(d_out) * LANE
155      t = np.linspace(0.0, 1.0, 25)[:, None]
156      return (1 - t) ** 2 * np.array(position) + 2 * (1 - t) * t * corner + t ** 2 * exit_point
```

- 150번 줄: 나갈 곳 — 교차로 범위 바로 밖, 나갈 도로의 **오른쪽 차로** (오른쪽으로 0.10 m)
- 151 ~ 154번 줄: 꺾이는 점 — 들어온 차로와 나갈 차로가 만나는 곳. 직진이면 들어온 차로 위
- 155 ~ 156번 줄: 지금 위치 → 꺾이는 점 → 나갈 곳을 부드럽게 잇는 곡선 (점 25개)
    - 좌회전 · 우회전 · 직진이 모두 이 한 함수에서 나옴

### 교차로 통과 — 곡선 따라가기

- `22_city_mission/city_driver.py` 233 ~ 242번 줄

```python
233          if self.state == "교차로 통과":                                 # 지도상 위치를 보고 정해 둔 곡선을 따라간다
234              while self.index < len(self.path) - 1 and np.linalg.norm(self.path[self.index] - position) < 0.10:
235                  self.index += 1                                       # 0.1 m 앞의 점을 겨눈다
236              aim = self.path[self.index] - position
237              turn = (math.atan2(aim[1], aim[0]) - pose[2] + math.pi) % (2 * math.pi) - math.pi
238              command.angular.z = float(np.clip(2.5 * turn, -1.6, 1.6))
239              command.linear.x = float(self.speed * max(0.25, 1.0 - abs(turn) / 0.8))
240              if self.index >= len(self.path) - 1 and np.linalg.norm(aim) < 0.06:
241                  self.route.pop(0)
242                  self.state, self.error = "차선 추종", 0.0
```

- 234 ~ 236번 줄: 곡선 위에서 **0.1 m 앞의 점** 을 겨눔 — 가까워지면 다음 점으로 넘어감
- 237 ~ 239번 줄: 그 점 쪽으로 방향을 틀고, 많이 틀수록 천천히 — 17-1 의 drive_city.py 와 같은 방식
- 240 ~ 242번 줄: 곡선의 끝에 닿으면 — 지나온 도로를 목록에서 빼고 다시 **차선 추종** 으로

### 도착

- `22_city_mission/city_driver.py` 218 ~ 220 · 263 ~ 265번 줄

```python
218              if len(self.route) == 1 and self.arrived(position, edge, direction):
219                  self.get_logger().info(f"도착: {self.goal}  (도시 좌표 {position[0]:+.2f}, {position[1]:+.2f})")
220                  self.state, self.wait_until = "도착", self.get_clock().now().nanoseconds * 1e-9 + 2.0
     ⋮
263          place = np.array(PLACES[self.goal])
264          along = locate(place, edge)[1]
265          return float(np.dot(place - position, tangent(edge, along, direction))) <= 0.0 and np.linalg.norm(place - position) < 0.3
```

- 263 ~ 265번 줄: **도착** 판정 — 장소가 진행 방향으로 **앞에서 뒤로 넘어가는 순간** (남은 거리 0 이하)
    - 정확히 그 점에 서는 것이 아니라 그 앞을 지나는 순간에 멈춤
- 218 ~ 220번 줄: 도착하면 2초 서 있다가 → 다음 장소까지의 경로를 다시 계획함

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 도로망 | 교차로 5 · 도로 8 · 장소 4 를 표로 적어 둠 | 도시를 바꾸면 이 표도 같이 고침 |
| 어디에 있나 | tf  map → base_footprint → 도시 좌표 | START 는 지도를 만들 때의 시작 자리와 같게 |
| 어느 길로 | 가장 짧은 경로, 유턴 없음 | 바로 뒤의 장소도 돌아서 감 |
| 어떻게 달릴까 | 교차로 사이 = 카메라,  안 = 지도 위치 | 교차로 안에서는 카메라를 쓰지 않음 |
| 도착 | 장소 앞을 지나는 순간 | 2초 섰다가 다음 장소로 |
