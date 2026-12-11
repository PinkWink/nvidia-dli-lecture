# 21. 카메라로 차선을 따라 달리기: 세그먼테이션 + 제어기 — 명령 모음

- 강의 20 의 모델을 ROS 2 노드로 만들어, Pinky Pro 가 카메라 영상만 보고 핑크시티의 오른쪽 차로를 따라 달리게 함. [20. 도로를 알아보는 모델 학습](../20_road_segmentation/README.md) 다음 내용임.

## 1. 준비

- `work/road_model/road_seg.onnx` 가 있어야 함 (강의 20).

```bash
sudo apt install ros-jazzy-rqt-image-view      # 한 번만 (이미 있으면 넘어감)
cd ~/nvidia-dli-lecture
git pull
ls work/road_model/road_seg.onnx
```

- 모든 터미널에서 먼저 `source /opt/ros/jazzy/setup.bash`. 다른 ROS 2 장비와 같은 네트워크라면 이어서 `export ROS_DOMAIN_ID=83` 처럼 같은 번호를 정함.

## 2. 터미널 1: 핑크시티 + Pinky Pro

```bash
source /opt/ros/jazzy/setup.bash
cd ~/nvidia-dli-lecture
~/isaacsim/python.sh 16_pink_city/pink_city.py --ros2 --gui --hide-lidar --start -1.15 0.5 -90
```

- `--start -1.15 0.5 -90` = 순환 도로 왼쪽 변의 바깥 차로에서, 아래(−Y)를 보고 시작
- `--hide-lidar` = 라이다 빔을 그리지 않음 (빔이 로봇 카메라 영상에 찍히면 인식이 흐트러짐)
- 시뮬레이터 창에서 `F7` 을 누르면 패널이 숨고 장면만 크게 보임. 다시 누르면 돌아옴.

## 3. 터미널 2: 인식 결과 보기

```bash
source /opt/ros/jazzy/setup.bash
ros2 run rqt_image_view rqt_image_view /lane/debug
```

- 노드를 켜기 전에는 빈 화면임.

## 4. 터미널 3: 차선 추종 노드

```bash
source /opt/ros/jazzy/setup.bash
python3 ~/nvidia-dli-lecture/21_lane_follow/lane_follow.py
```

```text
[INFO] [lane_follow]: 모델 road_seg.onnx, 속도 0.15 m/s, 게인 1.6. /camera/image_raw 를 기다립니다.
[INFO] [lane_follow]: 차선 추종: 영상 42 장/초, error -0.04
[INFO] [lane_follow]: 차선 추종: 영상 42 장/초, error +0.04
[INFO] [lane_follow]: 차선 추종: 영상 41 장/초, error -0.07
```

- `Ctrl` + `C` 로 끝내면 노드가 정지 명령을 보내고 끝나서 로봇이 섬.

## 5. 확인

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic echo /cmd_vel --once
```

```text
linear:
  x: 0.1406158312958435
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.10009779951100257
```

## 6. 값을 바꿔 보기

```bash
python3 ~/nvidia-dli-lecture/21_lane_follow/lane_follow.py --ros-args -p speed:=0.2 -p gain:=1.8
```

| 파라미터 | 기본값 | 뜻 |
|---|---|---|
| `speed` | 0.15 | 직진 속도 [m/s]. 많이 틀 때는 자동으로 줄어듦 (최소 35 %) |
| `gain` | 1.6 | 목표가 화면 끝에 있을 때의 회전 속도 [rad/s] |
| `model` | `work/road_model/road_seg.onnx` | 강의 20 의 모델 |

## 7. 한계 보기: 안쪽 차로로 돌면

- 터미널 1 을 끄고 `--start` 없이 다시 켠 뒤, 터미널 3 의 노드를 다시 실행함.

```bash
~/isaacsim/python.sh 16_pink_city/pink_city.py --ros2 --gui --hide-lidar
```

- 이 방향으로는 오른쪽 차로가 안쪽이라 삼거리 입구가 오른쪽에 열려 있음. 강의 PC 에서는 삼거리에서 옆길로 들어간 뒤 사거리에서 공원 모퉁이 쪽으로 붙어, 약 20초 만에 모퉁이의 나무에 걸려 더 나아가지 못했음. 이때 노드는 계속 `차선 추종` 이라고 출력함 (도로는 보이지만 갈 길이 아님). 이 문제는 다음 강의에서 지도상 위치를 더해 풂.

## 강의 PC 의 결과

| 항목 | 값 |
|---|---|
| 한 바퀴 (약 8 m) | 59초 |
| 연속 주행 | 129초 동안 17.7 m (두 바퀴 넘게), 평균 0.137 m/s |
| 직선 구간에서 차로 가운데와의 차이 | 평균 1 cm, 최대 5 cm (모두 안쪽으로) |
| 영상 처리 | 1초에 35 ~ 48장 (CPU. 화면 녹화처럼 다른 일을 같이 하면 내려감) |

## 막힐 때

| 증상 | 해결 |
|---|---|
| "모델이 없음" | 강의 20 의 `train.py` 를 먼저 실행 |
| 노드는 켜졌는데 로봇이 안 움직임 | 터미널 1 과 같은 `ROS_DOMAIN_ID` 인지, `ros2 topic hz /camera/image_raw` 로 영상이 나오는지 확인 |
| "도로를 놓쳐 정지" | 카메라에 도로가 안 보임 (벽을 보고 있거나 보도 위). 시뮬레이터를 다시 켜서 시작 위치로 |
| 옆길로 빠지거나 사거리에서 멈춤 | `--start` 없이 켜면 안쪽 차로에서 시작해 갈림길을 만남. 이 강의는 바깥 차로(`--start -1.15 0.5 -90`)에서 함 |
| 좌우로 흔들림 | `gain` 을 낮추기 (예: 1.2) |
| 곡선에서 바깥으로 밀림 | `speed` 를 낮추거나 `gain` 을 높이기 |

## 코드 읽기 (21-1)

- 영상 21-1 의 내용을 글로 옮긴 것임. 주제: "카메라 영상 한 장이 **바퀴 명령** 이 되기까지"
- 읽는 파일: `21_lane_follow/lane_follow.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### `segment()` 영상 한 장 → class 번호 그림

- `21_lane_follow/lane_follow.py` 32 · 39 ~ 44번 줄

```python
32  WIDTH, HEIGHT, MEAN, STD = 320, 180, 0.5, 0.25            # 강의 20 의 train.py 와 같은 값
    ⋮
39  def segment(net, rgb):
40      """RGB 영상 한 장 → class 번호 그림 (180 × 320)."""
41      small = cv2.resize(rgb, (WIDTH, HEIGHT), interpolation=cv2.INTER_AREA)
42      x = ((small.astype(np.float32) / 255.0 - MEAN) / STD).transpose(2, 0, 1)[None]
43      net.setInput(x)
44      return net.forward()[0].argmax(0).astype(np.uint8)
```

- ① `segment()` — 카메라 영상 한 장을 받아, 픽셀마다 **class 번호** 를 돌려줌
- 41번 줄: 영상을 `320 × 180` 으로 줄임 — 모델을 학습할 때와 같은 크기
    - `WIDTH, HEIGHT = 320, 180` 강의 20 의 train.py 와 같은 값
- 32 · 42번 줄: 값을 0 ~ 1 로 바꾼 뒤 **0.5 를 빼고 0.25 로 나눔** — 학습할 때와 **똑같이**
    - transpose · [None] 은 모델이 받는 모양 (1, 3, 180, 320) 으로 바꾸는 것
    - `MEAN, STD = 0.5, 0.25` 이것도 train.py 와 같은 값
- 43 ~ 44번 줄: 모델에 넣으면 픽셀마다 class 5개의 점수가 나옴 → 가장 높은 것을 고름 (`argmax`)
    - `0` 그 밖 `1` 보도 · 공원 `2` 도로 `3` 중앙선 `4` 횡단보도 · 정지선
- 32 · 42번 줄: **주의** — 정규화가 학습 때와 다르면 **오류 없이** 결과만 틀려짐
    - MEAN · STD · 영상 크기는 반드시 train.py 와 같게
    - 도로의 많은 부분이 보도(분홍)로 나옴. 오류 메시지는 없음 → 찾기 어려움

### `lane_target()` class 번호 그림 → 목표 열

- `21_lane_follow/lane_follow.py` 47 · 49 ~ 62번 줄

```python
47  def lane_target(mask):
    ⋮
49      band = mask[ROWS[0]:ROWS[1]]
50      drivable = band >= ROAD
51      if drivable.sum() < 200:
52          return None                                       # 도로가 거의 안 보인다
53      columns = np.arange(WIDTH)
54      road_columns = drivable.sum(0) > (ROWS[1] - ROWS[0]) * 0.4       # 띠의 40 % 이상이 도로인 열
55      if not road_columns.any():
56          return None
57      yellow = band == LANE
58      if yellow.sum() >= 12:                                # 중앙선이 보인다: 중앙선과 도로 오른쪽 끝의 가운데로
59          lane_x = float((yellow.sum(0) * columns).sum() / yellow.sum())
60          right = columns[road_columns & (columns > lane_x)]
61          right_x = min(float(right.max()) if len(right) else lane_x + LANE_WIDTH, lane_x + LANE_WIDTH + 10.0)
62          return (lane_x + right_x) / 2.0, lane_x, right_x
```

- ② `lane_target()` — class 번호 그림에서 **오른쪽 차로의 가운데** 가 몇 번째 열인지 찾음
- 49번 줄: 그림 전체가 아니라 **띠** 하나만 봄 — 행 105 ~ 135, 로봇 앞 약 0.2 ~ 0.3 m
    - `ROWS = (105, 135)` 180 행 가운데 30 행만 씀
- 50 ~ 56번 줄: 띠에서 **차가 다니는 곳** (class 2 이상)을 고름 — 거의 없으면 `None` (못 찾음)
    - 열마다, 띠의 40 % 이상이 도로면 '도로인 열' 로 봄
    - `None` 을 돌려주면 부른 쪽(on_image)이 따로 처리함
- 57 ~ 59번 줄: **중앙선** (class 3) 픽셀이 12개 이상 보이면 — 그 픽셀들의 **열 번호 평균** 이 중앙선 위치
    - 띠 안의 중앙선 픽셀 **54개** `lane_x = 46.5`
- 60 ~ 61번 줄: 중앙선 **오른쪽** 의 도로인 열 가운데 가장 오른쪽 = **도로의 오른쪽 끝**
    - 단, 중앙선에서 차로 폭(190) + 10 보다 멀리는 잡지 않음
    - `right_x = 220` 도로가 넓게 열린 곳에서도 목표가 멀리 끌려가지 않음
- 62번 줄: 둘의 가운데 = **오른쪽 차로의 가운데** — 이 열이 목표
    - (46.5 + 220) / 2 = `133.2` 번째 열

### `lane_target()` 중앙선이 안 보일 때

- `21_lane_follow/lane_follow.py` 34 ~ 35 · 63 ~ 68번 줄

```python
34  ROWS = (105, 135)                                         # 목표를 찾는 띠 (모델 출력의 행). 로봇 앞 약 0.2 ~ 0.3 m
35  LANE_WIDTH = 190.0                                        # 그 거리에서 차로 하나(0.2 m)가 차지하는 폭 [픽셀]
    ⋮
63      left_x, right_x = float(columns[road_columns].min()), float(columns[road_columns].max())
64      if right_x - left_x < 30:
65          return None
66      if right_x < WIDTH - 2:                               # 중앙선은 안 보이지만 도로 오른쪽 끝은 보인다: 끝에서 차로 반 폭 안쪽
67          return right_x - LANE_WIDTH / 2.0, None, right_x
68      return left_x + LANE_WIDTH * 1.5, None, right_x       # 왼쪽 끝만 보인다: 왼쪽 끝에서 차로 하나 반
```

- 63 ~ 67번 줄: 중앙선이 띠에 없을 때 — 도로 **오른쪽 끝** 에서 차로 반 폭(95) 안쪽을 목표로 함
    - 곡선에서 중앙선이 띠 밖으로 나가도 계속 갈 수 있음
    - 띠 안의 중앙선 픽셀 **3개** (12개 미만) 206 - 95 = `111` 번째 열
- 68번 줄: 도로가 화면 오른쪽 끝까지 이어져 끝이 안 보이면 — **왼쪽 끝** 에서 차로 하나 반(285)
- 34 ~ 35번 줄: **주의** — `ROWS` 와 `LANE_WIDTH` 는 이 로봇의 카메라에 맞춰 잰 숫자 (단위: 픽셀)
    - 카메라 높이 · 각도나 영상 크기를 바꾸면 다시 재야 함
    - 띠의 위치 = 얼마나 앞을 볼지 190 = 그 거리에서 차로 0.2 m 의 폭

### `on_image()` 목표 열 → 속도 명령

- `21_lane_follow/lane_follow.py` 95 ~ 106번 줄

```python
 95          mask = segment(self.net, rgb)
 96          target = lane_target(mask)
 97          if target is not None:
 98              self.error = (target[0] - WIDTH / 2) / (WIDTH / 2)
 99              self.lost = 0
100          else:
101              self.lost += 1
102          command = Twist()
103          if self.lost < 30:                                # 잠깐 놓친 동안은 마지막 방향대로 간다. 오래 놓치면 선다
104              command.angular.z = float(np.clip(-self.gain * self.error, -1.5, 1.5))     # 목표가 오른쪽(+)이면 오른쪽(−)으로 돈다
105              command.linear.x = float(self.speed * max(0.35, 1.0 - abs(self.error)))   # 많이 틀어야 할수록 천천히
106          self.command.publish(command)
```

- 95 ~ 96번 줄: ③ `on_image()` — 영상이 한 장 올 때마다 불림. ① 알아보고 → ② 목표를 찾은 다음
- 97 ~ 99번 줄: 목표가 화면 가운데(열 160)에서 얼마나 벗어났는지 = **error**
    - -1 (왼쪽 끝) ~ 0 (가운데) ~ +1 (오른쪽 끝)
    - (133.2 - 160) / 160 = `-0.17` (왼쪽으로 조금)
- 104번 줄: 회전 속도 = **- gain × error** (최대 ±1.5 rad/s)
    - **부호 주의** — ROS 에서 + 는 **왼쪽** 회전. 목표가 오른쪽(+)이면 - 로 돌아야 함
    - - 1.6 × (-0.17) = `+0.27 rad/s` + 이므로 **왼쪽** 으로 돎
- 105번 줄: 직진 속도 = speed × (1 - |error|) — **많이 틀수록 천천히**
    - 아무리 많이 틀어도 35 % 는 유지 (0.35)
    - 0.15 × (1 - 0.17) = `0.12 m/s`
- 100 ~ 103번 줄: 목표를 못 찾으면(None) — **30장** 까지는 마지막 error 대로 계속 감
    - 그보다 오래 못 찾으면 속도를 채우지 않음 → 0 → **정지**
    - 강의 21 에서 1초에 30 ~ 36장 → 30장 = 약 **1초**
- 106번 줄: 이렇게 만든 속도 명령을 **영상 한 장마다** 한 번씩 `/cmd_vel` 로 보냄

### `main() · stop()` 끝낼 때

- `21_lane_follow/lane_follow.py` 138 ~ 142 · 148 ~ 157번 줄

```python
138      def stop(self):
139          try:                                              # Ctrl+C 뒤에는 이미 닫혀 있을 수 있다
140              for _ in range(5):                            # 한 번만 보내면 놓칠 수 있어 조금씩 띄워 다섯 번
141                  self.command.publish(Twist())
142                  time.sleep(0.05)
     ⋮
148      rclpy.init(signal_handler_options=SignalHandlerOptions.NO)     # Ctrl+C 를 우리가 받아, 끝내기 전에 정지 명령을 보낸다
149      node = LaneFollow()
150      try:
151          rclpy.spin(node)
152      except KeyboardInterrupt:
153          pass
154      except Exception:                                     # Ctrl+C 와 겹쳐 난 오류는 무시하고, 그 밖의 오류는 그대로 알린다
155          if rclpy.ok():
156              raise
157      node.stop()
```

- 148번 줄: 끝낼 때 — `Ctrl + C` 를 rclpy 가 처리하지 않고 **이 코드가 직접** 받게 함
    - 그래야 꺼지기 전에 할 일을 할 수 있음
    - `SignalHandlerOptions.NO` = rclpy 가 Ctrl + C 를 가로채지 않음
- 150 ~ 153 · 157번 줄: `spin` 으로 영상을 기다리다가 Ctrl + C 가 오면 `KeyboardInterrupt` 로 빠져나와
    - `node.stop()` 을 부름
    - `rclpy.spin(node)` = 영상이 올 때마다 on_image 를 불러 줌
- 138 ~ 142번 줄: `stop()` — 속도 0 을 **다섯 번** 보냄 (한 번만 보내면 놓칠 수 있어서)
    - **주의** — 로봇을 움직이는 노드는 끝날 때 정지 명령을 보내야 함
    - `Twist()` = 모든 속도가 0 정지 명령 없이 꺼지면 로봇은 멈추라는 말을 못 들음

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| ① segment() | 줄이고 → 정규화 → 모델 → argmax | 정규화 · 크기는 학습 때(train.py)와 같게 |
| ② lane_target() | 띠에서 중앙선과 도로 끝 → 그 가운데 | ROWS · LANE_WIDTH 는 이 카메라에 맞춘 값 |
| ③ on_image() | error → 회전 속도 · 직진 속도 → /cmd_vel | 부호: + 는 왼쪽 회전.  놓쳐도 30장은 계속 |
| 끝낼 때 | Ctrl + C 를 직접 받아 stop() 을 부름 | 정지 명령을 보내고 끝냄 |
| 한계 | 보이는 차로만 따라감 | 어느 길로 갈지는 코드에 없음 → 강의 22 |
