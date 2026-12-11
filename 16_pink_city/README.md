# 16. 핑크시티 만들기: Pinky Pro 가 다니는 작은 도시 — 명령 모음

- Pinky Pro 가 돌아다닐 3 × 3 m 의 작은 도시 **City of Pink (핑크시티)** 를 코드로 만듦. 다음 강의들(지도 만들기 · 자율주행)의 무대임. [15. Pinky Pro 의 센서와 위치를 ROS 2 로 내보내기](../15_pinky_ros2_topics/README.md) 다음 내용임.

## 1. 준비

- 강의 11 의 준비(`bash 11_pinky_import/prepare_pinky.sh`)가 되어 있어야 함. 로봇 URDF 와 핑크랩 로고 그림([공식 저장소](https://github.com/pinklab-art/pinky_pro)의 `pinklab_logo.png`)을 거기서 가져옴.

```bash
cd ~/nvidia-dli-lecture
git pull
```

## 2. 도시 만들기

```bash
~/isaacsim/python.sh 16_pink_city/pink_city.py --save work/pink_city/pink_city.usd
```

```text
핑크시티: 3.0 × 3.0 m, 도로 폭 0.4 m, 블록 0.65 m
장면 저장: /home/사용자/nvidia-dli-lecture/work/pink_city/pink_city.usd
사진 저장: /home/사용자/nvidia-dli-lecture/work/pink_city/pink_city_overview.png
사진 저장: /home/사용자/nvidia-dli-lecture/work/pink_city/pink_city_top.png
...
```

- `work/pink_city/` 에 바닥 · 간판 그림(`floor.png`, `sign_*.png` …), 사진 7장, 장면 파일이 생김.

## 3. 창으로 보기 · 키보드로 몰기

```bash
~/isaacsim/python.sh 16_pink_city/pink_city.py --gui            # 도시만
~/isaacsim/python.sh 16_pink_city/pink_city.py --robot --gui    # Pinky Pro 를 올려 W A S D 로 운전
```

- 뷰포트를 한 번 클릭한 뒤 W(앞) S(뒤) A(왼쪽) D(오른쪽). 창을 닫으면 끝남.

## 4. ROS 2 에 연결해서 열기

```bash
source /opt/ros/jazzy/setup.bash
~/isaacsim/python.sh 16_pink_city/pink_city.py --ros2 --gui
```

- 강의 14 · 15 의 그래프가 붙음: `/cmd_vel` 받기, `/scan` · `/odom` · `/tf` · `/joint_states` · `/camera/image_raw` · `/imu` · `/clock` 내보내기. 다음 강의부터 이 명령으로 시작함.

## 도시의 치수

| 항목 | 값 |
|---|---|
| 전체 | 3 × 3 m, 가운데가 원점 |
| 바깥 벽 | 높이 0.35 m, 두께 0.04 m |
| 도로 폭 | 0.4 m (한 차로 0.2 m) |
| 순환 도로 | 중심선이 원점에서 1.05 m, 모퉁이는 반지름 0.3 m 의 곡선 |
| 십자 도로 | X 축 · Y 축을 따라 하나씩 |
| 교차로 | 가운데 사거리 1개 + 순환 도로와 만나는 삼거리 4개 |
| 블록 | 0.65 × 0.65 m 네 개 |
| 로봇 시작 위치 | (−1.05, −0.5), +Y 방향 (순환 도로의 왼쪽 변) |

| 블록 | 내용 | 높이 |
|---|---|---|
| 오른쪽 위 | 핑크랩 본사 (옥상에 로고 간판) | 0.55 m |
| 왼쪽 위 | 핑크 아카데미 (옥상 · 입구 간판) + 상가 | 0.26 m · 0.38 m |
| 오른쪽 아래 | ㄱ 자 아파트 | 0.44 m · 0.32 m |
| 왼쪽 아래 | 공원: 나무 5그루 · 연못 · 매점 | 나무 0.20 ~ 0.26 m |

## 옵션

| 옵션 | 뜻 |
|---|---|
| `--gui` | 창을 띄움 |
| `--robot` | Pinky Pro 를 올림 (키보드 운전) |
| `--ros2` | Pinky Pro 를 올리고 ROS 2 에 연결함 |
| `--seconds N` | `--ros2` 로 창 없이 돌릴 때 N 초 뒤 끝냄 |
| `--start X Y YAW` | 로봇의 시작 위치 [m] 와 방향 [도]. 기본 `-1.05 -0.5 90` (강의 21 에서 사용) |
| `--hide-lidar` | 창에서 라이다 빔을 그리지 않음 (강의 21 에서 사용) |
| `--sim-control` | ROS 2 서비스로 시뮬레이터를 조종할 수 있게 함. `--ros2` 와 함께 (강의 36 에서 사용) |
| `--save 파일.usd` | 만든 장면을 저장함 |
| `--photo 폴더` | 사진을 저장할 폴더 (기본 `work/pink_city`) |

## 막힐 때

| 증상 | 해결 |
|---|---|
| "핑크랩 로고 그림을 찾지 못해 글씨만 넣었음" | `bash 11_pinky_import/prepare_pinky.sh` 를 먼저 실행 |
| `--robot` 에서 URDF 가 없다고 나옴 | 위와 같음 |
| `--ros2` 에서 "ROS 2 환경이 없음" | 같은 터미널에서 `source /opt/ros/jazzy/setup.bash` |
| 간판 글씨가 작고 각져 보임 | DejaVu 글꼴이 없는 경우. `sudo apt install fonts-dejavu-core` |

## 코드 읽기 (16-1)

- 영상 16-1 의 내용을 글로 옮긴 것임. 주제: "도시는 **바닥 그림 한 장** 과 **collider 몇 개**"
- 읽는 파일: `16_pink_city/pink_city.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### 도시의 치수 (m)

- `16_pink_city/pink_city.py` 29 ~ 37번 줄

```python
29  SIZE = 3.0                    # 한 변
30  HALF = SIZE / 2
31  ROAD = 0.40                   # 도로 폭
32  RING = 1.05                   # 순환 도로 중심선까지의 거리
33  RING_CORNER = 0.30            # 순환 도로 모퉁이의 둥근 정도 (중심선 반지름)
34  BLOCK_MIN, BLOCK_MAX = ROAD / 2, RING - ROAD / 2        # 블록 한 변의 범위: 0.20 ~ 0.85
35  WALL_HEIGHT = 0.35
36  WALL_THICKNESS = 0.04
37  PX_PER_M = 800                # 바닥 그림의 해상도 (1 m = 800 px)
```

- 29 · 31 ~ 32번 줄: 도시는 숫자 몇 개에서 시작함 — 한 변 `3 m`, 도로 폭 `0.4 m`, 순환 도로까지 `1.05 m`
- 31번 줄: 도로 폭 0.4 m = 차로 둘 → **한 차로 0.2 m**
    - 21-1 의 LANE_WIDTH(190 픽셀)가 바로 이 0.2 m 를 카메라로 본 폭
    - Pinky Pro 의 폭이 약 0.1 m → 차로가 로봇의 두 배쯤
- 37번 줄: `PX_PER_M = 800` — 바닥 그림은 1 m 를 800 픽셀로 그림 → 2400 × 2400 픽셀

### `make_floor()` 바닥 그림 그리기

- `16_pink_city/pink_city.py` 88 ~ 89 · 101 ~ 104 · 109 ~ 111번 줄

```python
 88      def px(x, y):
 89          return (x + HALF) * PX_PER_M, (HALF - y) * PX_PER_M
     ⋮
101      # 순환 도로: 둥근 사각형 고리 = 바깥 모양에서 안쪽 모양을 뺀 것
102      outer, inner = RING + ROAD / 2, RING - ROAD / 2
103      rect(-outer, -outer, outer, outer, ASPHALT, radius=RING_CORNER + ROAD / 2)
104      rect(-inner, -inner, inner, inner, SIDEWALK, radius=max(RING_CORNER - ROAD / 2, 0.02))
     ⋮
109      # 십자 도로
110      rect(-ROAD / 2, -inner - 0.01, ROAD / 2, inner + 0.01, ASPHALT)
111      rect(-inner - 0.01, -ROAD / 2, inner + 0.01, ROAD / 2, ASPHALT)
```

- 88 ~ 89번 줄: `px()` — 미터 좌표를 그림의 픽셀로 바꿈
    - **주의** — 그림은 아래로 갈수록 숫자가 커짐 → y 를 **뒤집어** (HALF - y) 위쪽이 +Y 가 되게 함
    - 이것을 빼먹으면 도시가 위아래로 뒤집힘
- 102 ~ 103번 줄: 순환 도로 ① — 먼저 **큰** 둥근 사각형을 아스팔트 색으로 채움
- 104번 줄: ② 그 안에 **작은** 둥근 사각형을 보도 색으로 덮음 → 고리 모양의 도로가 남음
- 110 ~ 111번 줄: ③ 가운데에 세로 · 가로 띠를 더하면 십자 도로 — 차선 · 횡단보도도 이런 식으로 덧그림

### `make_floor(labels=True)` label 마스크

- `16_pink_city/pink_city.py` 50 · 79 ~ 85번 줄

```python
50  LABEL_OTHER, LABEL_SIDEWALK, LABEL_ROAD, LABEL_LANE, LABEL_CROSSWALK = 0, 1, 2, 3, 4
    ⋮
79      if labels:        # 색 이름은 그대로 두고 값만 class 번호로 바꾼다
80          SIDEWALK = TILE = GREEN = POND = LABEL_SIDEWALK
81          ASPHALT, YELLOW, WHITE = LABEL_ROAD, LABEL_LANE, LABEL_CROSSWALK
82      else:
83          SIDEWALK, ASPHALT, YELLOW, WHITE, GREEN = COLOR_SIDEWALK, COLOR_ASPHALT, COLOR_YELLOW, COLOR_WHITE, COLOR_GREEN
84          TILE, POND = (204, 170, 186), (150, 196, 230)
85      image = Image.new("L" if labels else "RGB", (n, n), SIDEWALK)
```

- 79 ~ 81번 줄: `labels=True` 면 — 색 이름은 그대로 두고, 값만 **class 번호** 로 바꿈
    - 아스팔트 → 2, 노란 선 → 3, 흰 선 → 4, 보도 · 잔디 → 1
- 50번 줄: 이 번호가 강의 19 의 label 이 되고, 21-1 에서 본 **2 도로 · 3 중앙선** 이 여기서 나옴
    - 0 은 바닥이 아닌 것 (건물 · 벽 · 하늘)
- 79 ~ 85번 줄: **주의** — 보이는 그림과 label 마스크 가 **같은 코드** 에서 나옴
    - 도로 모양을 바꾸면 둘이 함께 바뀜 — 따로 그리면 어긋나기 쉬움

### `add_floor() · add_shape()` 그림과 물체

- `16_pink_city/pink_city.py` 313 ~ 316 · 330 ~ 333번 줄

```python
313      if solid:
314          UsdPhysics.CollisionAPI.Apply(prim)
315          if kind != "Cube":
316              UsdPhysics.MeshCollisionAPI.Apply(prim).CreateApproximationAttr("convexHull")
     ⋮
330      """도로가 그려진 바닥 그림 한 장 (3 × 3 m). 충돌은 new_scene 의 바닥 평면이 맡는다."""
331      prim, base = _mesh(stage, "Plane", CITY + "/Floor")
332      set_pose(prim, translate=(0.0, 0.0, 0.001), scale=(SIZE / base[0], SIZE / base[1], 1.0))
333      UsdShade.MaterialBindingAPI.Apply(prim).Bind(material(stage, "Floor", texture=texture, roughness=0.8))
```

- 330 ~ 333번 줄: `add_floor()` — 평면 한 장에 바닥 그림을 입힘. 높이 0.001 m, 바닥 바로 위
    - 충돌은 원래 있던 바닥 평면이 맡음 — 이 그림에는 충돌이 없음
- 313 ~ 316번 줄: `add_shape()` — 벽 · 건물 · 나무는 `solid` 라서 **collider** 를 붙임 (CollisionAPI)
    - collider 가 있어야 로봇이 부딪히고 라이다에 잡힘
- 313 · 330번 줄: **주의** — 도로 · 차선 · 횡단보도는 **그림일 뿐** 이라 라이다에 잡히지 않음
    - 강의 17 의 지도에 도로가 없는 이유. 도로는 **카메라** 로 봐야 함 (강의 19 ~ 22)
    - 지도에는 벽 · 건물 · 나무만 남음

### 실행 부분 — 로봇 올리기

- `16_pink_city/pink_city.py` 470 ~ 475 · 484 ~ 491번 줄

```python
470          for folder in ("11_pinky_import", "12_pinky_sensors", "14_pinky_ros2"):
471              sys.path.insert(0, os.path.join(REPO, folder))
472          from import_pinky import DEFAULT_URDF, ROBOT, add_differential_controller, add_keyboard_control, find_urdf, import_pinky
473          import_pinky(stage, find_urdf(DEFAULT_URDF), height=0.0)
474          x, y, yaw = args.start or ROBOT_START
475          set_pose(stage.GetPrimAtPath(ROBOT), translate=(x, y, 0.0), rotate_xyz=(0.0, 0.0, yaw))
     ⋮
484              from pinky_ros2 import add_cmd_vel_subscriber, add_sensor_publishers, add_state_publishers
485              from pinky_sensors import add_camera, add_imu, add_lidar
486              add_lidar(stage, draw=args.gui and not args.hide_lidar)
487              add_camera(stage)
488              add_imu(stage)
489              add_cmd_vel_subscriber()
490              add_state_publishers()
491              add_sensor_publishers()
```

- 470 ~ 473번 줄: `--robot · --ros2` — 강의 11 · 12 · 14 의 파일에서 함수를 가져와 Pinky Pro 를 올림
    - 앞 강의의 코드가 그대로 부품이 됨
- 474 ~ 475번 줄: `--start X Y YAW` — 시작 위치와 방향. 안 주면 기본값 (-1.05, -0.5, 90도)
    - 기본은 도로의 **중심선 위**. 강의 21 에서는 바깥 차로에서 시작하려고 -1.15 0.5 -90 을 줬음
- 484 ~ 491번 줄: `--ros2` — 14-1 에서 읽은 세 함수를 그대로 부름: 센서를 달고, 그래프 세 개를 만듦
    - 뒤 강의(17 ~ 22)의 터미널 1 은 모두 이 줄들을 지나감
- 486번 줄: `--hide-lidar` — 창에서 라이다 빔을 그리지 않음
    - **주의** — 빔을 그리면 로봇 카메라 영상에도 찍힘 → 카메라를 쓰는 강의 21 부터 붙임
    - 빔을 안 그려도 /scan 은 그대로 나옴

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 치수 | SIZE 3 · ROAD 0.4 · RING 1.05 | 한 차로 0.2 m — 뒤 강의의 숫자가 여기서 나옴 |
| 바닥 그림 | make_floor() — 큰 사각형에서 작은 사각형을 뺌 | y 를 뒤집어야 위쪽이 +Y |
| label 마스크 | labels=True — 같은 모양을 class 번호로 | 그림과 label 이 같은 코드 → 어긋나지 않음 |
| collider | 벽 · 건물 · 나무에만 붙음 | 도로는 그림이라 라이다에 안 잡힘 → 카메라로 봄 |
| 로봇 | --ros2 · --start · --hide-lidar | 앞 강의의 함수를 불러 씀 |
