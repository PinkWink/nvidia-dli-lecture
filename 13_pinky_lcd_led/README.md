# 13. Pinky Pro 화면(LCD)과 LED 바 — 명령 모음

- 영상에서 입력하는 터미널 명령과 화면에 넣는 값을 순서대로 모았음. [12. Pinky Pro 센서](../12_pinky_sensors/README.md) 다음 내용임.

- 표정 그림은 강의 11 의 1절에서 만든 `~/nvidia-dli-lecture/work/pinky_faces/` 의 PNG 를 씀 (angry · basic · bored · fun · happy · hello · interest · sad).

## 1. 준비

```bash
cd ~/isaacsim
./isaac-sim.sh
```

- `File > Open` → `~/nvidia-dli-lecture/work/pinky_gui.usd`

## 2. 화면에서 누르는 순서

### 화면 (LCD)

| 순서 | 동작 | 값 |
|---|---|---|
| 1 | `pinky > screen_mount` 우클릭 → `Create > Mesh > Plane` | |
| 2 | `Plane` 더블클릭 → 이름 | `LCD` |
| 3 | Translate | `0.0173`, `0`, `-0.0035` |
| 4 | Orient | `90`, `90`, `0` |
| 5 | Scale | `0.052`, `0.039`, `1` |
| 6 | `LCD` 를 선택한 채 `Create > Materials > OmniPBR` | `World > Looks > OmniPBR` 이 생김 |
| 7 | `OmniPBR` 더블클릭 → 이름 | `LCD_Material` |
| 8 | `LCD_Material` 선택 → Property 의 `Albedo` 펼치기 → Albedo Map | 아래 경로 → Enter |
| 9 | `Emissive` 펼치기 → Enable Emission 체크 | |
| 10 | Emissive Color map | 같은 경로 → Enter |
| 11 | Emissive Color 의 R · G · B (숫자 칸을 `Ctrl` + 클릭하고 입력) | `1`, `1`, `1` |

- 그림 경로 (`내이름` 은 내 사용자 이름으로):

```text
/home/내이름/nvidia-dli-lecture/work/pinky_faces/basic.png
```

### LED 바

| 순서 | 동작 | 값 |
|---|---|---|
| 12 | `pinky > robot_lamp > visuals` 클릭 | |
| 13 | `Create > Materials > OmniPBR` → 새 `OmniPBR` 의 이름 | `LED_Material` |
| 14 | 다시 `visuals` 선택 → Property 의 Materials on selected models → Strength | `Stronger than Descendants` |
| 15 | `LED_Material` 선택 → `Emissive` 펼치기 → Enable Emission 체크 | |
| 16 | Emissive Color 의 R · G · B (`Ctrl` + 클릭) | `0`, `1`, `0.2` |
| 17 | Emissive Intensity | `2000` |
| 18 | 색 바꾸기: Emissive Color | `1`, `0`, `0` (빨강) |
| 19 | ▶ Play → ■ Stop → `Ctrl` + `S` | |

## 3. 같은 일을 코드로

- Isaac Sim 창을 닫은 뒤 실행함.

```bash
cd ~/nvidia-dli-lecture
git pull
~/isaacsim/python.sh 13_pinky_lcd_led/pinky_face_led.py
```

```text
화면: /World/pinky/screen_mount/LCD — 가로 52 mm × 세로 39 mm, 표정 basic
LED : /World/pinky/robot_lamp/visuals ← /World/Looks/LED_Material, 색 (0, 1, 0.2)
사진 저장: /home/pw/nvidia-dli-lecture/work/pinky_face.png
결과: 화면에 표정을 띄우고 LED 바를 켰습니다.
```

- 로봇 사진이 `work/pinky_face.png` 로 저장됨.

## 4. 바꿔 보기

```bash
~/isaacsim/python.sh 13_pinky_lcd_led/pinky_face_led.py --face happy --led 1 0 0
~/isaacsim/python.sh 13_pinky_lcd_led/pinky_face_led.py --led 0 0 0
~/isaacsim/python.sh 13_pinky_lcd_led/pinky_face_led.py --show
~/isaacsim/python.sh 13_pinky_lcd_led/pinky_face_led.py --keyboard
```

| 옵션 | 결과 |
|---|---|
| `--face 이름` | 표정 바꾸기 (angry · basic · bored · fun · happy · hello · interest · sad) |
| `--led R G B` | LED 색 (0 ~ 1). `0 0 0` 이면 끔 |
| `--show` | 창을 띄우고 표정 8개와 LED 색을 2초마다 바꿈 |
| `--keyboard` | 창을 띄우고 W A S D 로 조종 |

## 막힐 때

| 증상 | 해결 |
|---|---|
| `표정 그림이 없습니다` | 강의 11 의 1절(준비)을 먼저 실행 |
| 화면이 붉게 보임 | Emissive Color 가 기본값 (1, 0.1, 0.1) → (1, 1, 1) 로 |
| 표정이 옆으로 누움 | `LCD` 의 Orient 가 (`90`, `90`, `0`) 인지 확인 |
| 숫자 칸에 입력이 안 됨 | 색 칸은 슬라이더라 `Ctrl` + 클릭해야 숫자를 직접 넣을 수 있음 |
| LED 색이 안 바뀜 | `visuals` 의 Strength 가 `Stronger than Descendants` 인지 확인 |

## 옵션 전체

| 옵션 | 뜻 |
|---|---|
| `--face 이름` | 표정 (기본 `basic`) |
| `--led R G B` | LED 색 (기본 `0 1 0.2`) |
| `--image 경로` | 로봇 사진 저장 경로 (기본 `work/pinky_face.png`) |
| `--show` | 표정 · LED 색을 차례로 바꿈 (창) |
| `--keyboard` | 창을 띄우고 W A S D 로 조종 |
| `--gui` | 창을 띄움 |
| `--save USD` | Play 전 장면을 저장 |

## 코드 읽기 (13-1)

- 영상 13-1 의 내용을 글로 옮긴 것임. 주제: "가져온 로봇에 **제어기 · 센서 · 화면** 을 붙이기"
- 읽는 파일: `09_carter_drive/drive_carter.py`, `10_carter_sensors/nova_carter.py`, `12_pinky_sensors/pinky_sensors.py`, `13_pinky_lcd_led/pinky_face_led.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### 9강 — 제어기에 넣는 값의 출처

- `09_carter_drive/drive_carter.py` 48 ~ 54번 줄

```python
48  GRAPH = "/Graphs/differential_controller"
49  WHEEL_RADIUS = 0.24          # carter.urdf 의 바퀴 collision: <cylinder radius="0.240">
50  WHEEL_DISTANCE = 0.62        # 좌우 바퀴 y = ±0.314 → 0.628. 공식 과정 값 0.62 를 쓴다
51  # Differential Controller 는 바퀴 속도를 [왼쪽, 오른쪽] 순서로 냅니다. 관절 이름도 같은 순서로 적습니다.
52  JOINT_NAMES = ["left_wheel", "right_wheel"]
53  KEY_LINEAR = 5.0             # 메뉴가 만드는 키보드 그래프의 기본값: W · S = 5 m/s
54  KEY_ANGULAR = 3.0            # A · D = 3 rad/s
```

- 49 ~ 50번 줄: `WHEEL_RADIUS 0.24` · `WHEEL_DISTANCE 0.62` — 8-1 에서 읽은 URDF 의 숫자
    - 반지름은 바퀴 collision, 거리는 좌우 바퀴 관절의 y (±0.314)
    - 제어기의 값은 감으로 넣는 것이 아니라 **로봇의 설계도에서** 가져옴
- 51 ~ 52번 줄: **주의** — 관절 이름의 순서는 **[왼쪽, 오른쪽]**. 제어기가 바퀴 속도를 이 순서로 내보냄
    - 순서가 바뀌면 회전 방향이 반대가 됨 — 화면의 제어기 창에서 겪은 그 문제
    - 화면(5.1)에서는 Right 칸에 왼쪽 관절을 넣어야 맞았음 (강의 5 · 9 · 11)

### 9강 — 속도 제한

- `09_carter_drive/drive_carter.py` 75 ~ 84번 줄

```python
75              keys.SET_VALUES: [
76                  ("DifferentialController.inputs:wheelRadius", WHEEL_RADIUS),
77                  ("DifferentialController.inputs:wheelDistance", WHEEL_DISTANCE),
78                  ("DifferentialController.inputs:linearVelocity", linear),
79                  ("DifferentialController.inputs:angularVelocity", angular),
80                  ("DifferentialController.inputs:maxLinearSpeed", max_linear or 0.0),
81                  ("DifferentialController.inputs:maxAngularSpeed", max_angular or 0.0),
82                  ("ArticulationController.inputs:targetPrim", ROBOT),
83                  ("ArticulationController.inputs:jointNames", JOINT_NAMES),
84              ],
```

- 80 ~ 81번 줄: `maxLinearSpeed · maxAngularSpeed` — 제어기가 낼 수 있는 최대 속도
    - **주의** — **0 은 '제한 없음'** 이라는 뜻. 0 으로 두면 키보드의 5 m/s 가 그대로 나감
    - 강의 9 에서 제한을 주기 전후를 비교했던 값

### 10강 — 준비된 로봇을 참조로

- `10_carter_sensors/nova_carter.py` 29 ~ 42번 줄

```python
29  ASSET = "/Isaac/Robots/NVIDIA/NovaCarter/nova_carter.usd"      # Create > Robots > Nova Carter with Sensors
30  BODY = ROBOT + "/chassis_link"
31  SENSORS = BODY + "/sensors"
32
33
34  def add_nova_carter(stage):
35      """에셋을 참조로 넣는다. 파일을 복사하지 않고 "이 파일을 여기에 불러와라" 라고 적는 방식."""
36      root = get_assets_root_path()
37      if root is None:
38          print("에셋 서버에 연결하지 못했습니다. 인터넷 연결을 확인하세요.", flush=True)
39          sys.exit(1)
40      prim = stage.DefinePrim(ROBOT, "Xform")
41      prim.GetReferences().AddReference(root + ASSET)
42      return prim, root + ASSET
```

- 40 ~ 41번 줄: `AddReference` — 로봇 파일을 복사하지 않고 '이 파일을 여기에 불러와라' 라고만 적음
    - 화면의 Create > Robots 가 하는 일
    - 원본이 바뀌면 내 장면도 따라 바뀜. 장면 파일은 작게 유지됨
- 29 · 36 ~ 39번 줄: **주의** — 에셋은 **서버에** 있음 (get_assets_root_path)
    - 인터넷이 안 되면 로봇이 뜨지 않음 — 스크립트는 그때 알려 주고 끝냄
    - 27-1 의 창고 · 팔레트잭도 같은 방식으로 불러왔음

### 12강 — 센서를 다는 자리

- `12_pinky_sensors/pinky_sensors.py` 46 ~ 57번 줄

```python
46  LIDAR_LINK = ROBOT + "/rplidar_mount/rplidar_link"            # URDF 의 빈 링크 = 센서 자리
47  CAMERA_LINK = ROBOT + "/front_camera_mount/front_camera_link"
48  ULTRASONIC_LINK = BODY + "/ultrasonic_link"
49  IMU_LINK = BODY + "/imu_link"
50  IMU = IMU_LINK + "/Imu_Sensor"
51  LIDAR = LIDAR_LINK + "/Lidar"
52  CAMERA = CAMERA_LINK + "/Camera"
53  ULTRASONIC = ULTRASONIC_LINK + "/Ultrasonic"
54  LIDAR_RANGE = (0.15, 12.0)        # RPLidar C1 은 0.05 m 부터지만, 로봇 자기 몸(LED 바 · 화면)을 보지 않게 0.15 m 부터
55  ULTRASONIC_RANGE = (0.02, 4.0)
56  ULTRASONIC_FOV = 15.0             # 초음파가 퍼지는 각도 [°]
57  CAMERA_HFOV = 66.0                # 공식 Gazebo 설정의 horizontal_fov 1.1519 rad
```

- 46 ~ 49번 줄: 센서의 자리는 **URDF 의 빈 링크** — 11-1 에서 본 rplidar_link · front_camera_link …
    - 새로 자리를 재지 않고, 설계도에 있는 자리의 자식으로 붙임
- 54번 줄: **주의** — 라이다의 최소 거리를 `0.15 m` 로 올림 (실물은 0.05 m 부터)
    - 그대로 두면 라이다가 **로봇 자기 몸** (LED 바 · 화면)을 장애물로 봄
    - 센서를 달면 먼저 자기 몸이 잡히는지 확인
- 57번 줄: 카메라 화각 **66도** 는 공식 Gazebo 설정의 값 — 실물 카메라와 같은 넓이로 보게 함

### 12강 — 초음파 센서

- `12_pinky_sensors/pinky_sensors.py` 83 ~ 91번 줄

```python
83  def add_ultrasonic(stage, draw=False):
84      """초음파 센서: 전용 센서가 없어 PhysX Lidar 를 좁은 부채꼴(15°)로 만들고, 가장 가까운 값을 거리로 쓴다."""
85      enable_extension("isaacsim.sensors.physx")
86      omni.kit.commands.execute(
87          "RangeSensorCreateLidar", path="/Ultrasonic", parent=ULTRASONIC_LINK,
88          min_range=ULTRASONIC_RANGE[0], max_range=ULTRASONIC_RANGE[1], horizontal_fov=ULTRASONIC_FOV, horizontal_resolution=1.0,
89          vertical_fov=1.0, vertical_resolution=1.0, rotation_rate=0.0, high_lod=False, yaw_offset=0.0,
90          draw_points=False, draw_lines=draw, enable_semantics=False)
91      return stage.GetPrimAtPath(ULTRASONIC)
```

- 83 ~ 90번 줄: **주의** — Isaac Sim 에 초음파 전용 센서가 없어 **라이다를 좁은 부채꼴(15도)** 로 만들어 흉내 냄
    - 그 안에서 가장 가까운 값을 거리로 씀 — 실제 초음파의 반사 특성까지 같지는 않음
    - 시뮬레이터에 없는 센서는 있는 것으로 근사하고, 그 사실을 적어 둠

### 12강 — 카메라

- `12_pinky_sensors/pinky_sensors.py` 110 ~ 119번 줄

```python
110  def add_camera(stage, robot=ROBOT):
111      """카메라: front_camera_link 의 자식. 링크의 +X 가 카메라가 보는 방향이 되게 돌린다."""
112      camera = UsdGeom.Camera.Define(stage, of_robot(CAMERA, robot))
113      aperture = 20.955                                                   # 가로 센서 크기 [mm] (USD 기본값)
114      camera.CreateHorizontalApertureAttr(aperture)
115      camera.CreateVerticalApertureAttr(aperture * 9.0 / 16.0)             # 16 : 9 (1280 × 720)
116      camera.CreateFocalLengthAttr(aperture / 2.0 / math.tan(math.radians(CAMERA_HFOV / 2.0)))   # 화각 66° → 16.1 mm
117      camera.CreateClippingRangeAttr(Gf.Vec2f(0.01, 100.0))
118      # USD 카메라는 자기 −Z 쪽을 보고 +Y 가 위입니다. GUI 의 Orient (90, −90, 0) 과 같은 회전.
119      UsdGeom.Xformable(camera.GetPrim()).AddOrientOp().Set(Gf.Quatf(0.5, Gf.Vec3f(0.5, -0.5, -0.5)))
```

- 113 ~ 116번 줄: 화각으로 **초점 거리** 를 계산해 넣음 — USD 카메라는 화각 대신 센서 크기와 초점 거리를 받음
    - 66도 → 약 16.1 mm (코드의 주석에 적힌 값)
- 118 ~ 119번 줄: 카메라 회전 — 7-1 에서 본 것과 같음: USD 카메라는 -Z 를 보므로 링크의 +X 를 보게 돌림

### 13강 — 화면(LCD)

- `13_pinky_lcd_led/pinky_face_led.py` 72 ~ 84번 줄

```python
72  def add_screen(stage, image):
73      """화면: 그림을 입힐 수 있는 평면을 유리판 앞에 붙이고, 스스로 빛나는(Emission) 재질에 표정 그림을 넣는다."""
74      omni.kit.commands.execute("CreateMeshPrimWithDefaultXform", prim_type="Plane", prim_path=LCD,
75                                select_new_prim=False, prepend_default_prim=False)
76      # 평면은 처음에 바닥처럼 누워 있다 (법선 +Z). 세워서 앞(+X)을 보게 돌린다.
77      # 여기서는 X 로 90° → Z 로 90° 순서(USD 의 rotateXYZ)로 적었고, GUI 의 Orient 칸에는 같은 회전이 (90, 90, 0) 으로 보인다.
78      set_pose(stage.GetPrimAtPath(LCD), translate=LCD_POSITION, rotate_xyz=(90.0, 0.0, 90.0), scale=(*LCD_SIZE, 1.0))
79      material, shader = new_material(stage, LCD_MATERIAL)
80      shader.CreateInput("enable_emission", Sdf.ValueTypeNames.Bool).Set(True)
81      shader.CreateInput("emissive_color", Sdf.ValueTypeNames.Color3f).Set(Gf.Vec3f(1.0))
82      shader.CreateInput("emissive_intensity", Sdf.ValueTypeNames.Float).Set(LCD_BRIGHTNESS)
83      UsdShade.MaterialBindingAPI.Apply(stage.GetPrimAtPath(LCD)).Bind(material)
84      set_face(stage, image)
```

- 74 ~ 78번 줄: 화면 = 평면 하나를 세워서 유리판 앞에 붙인 것. 평면은 처음에 누워 있어 돌려 세움
- 79 ~ 83번 줄: `enable_emission` — 재질이 **스스로 빛나게** 함. 그래야 어두운 곳에서도 화면처럼 보임
    - 표정 그림은 재질의 그림 칸(Albedo · Emissive)에 넣음
    - 화면의 Create > Materials > OmniPBR 과 Property 의 Emissive 칸

### 13강 — LED 바

- `13_pinky_lcd_led/pinky_face_led.py` 94 ~ 99번 줄

```python
94  def add_led(stage, color):
95      """LED 바: 빛나는 재질을 만들어 robot_lamp 의 보이는 모양 전체에 덮어씌운다."""
96      material, _ = new_material(stage, LED_MATERIAL)
97      # visuals 는 인스턴스라 안쪽 재질을 직접 고칠 수 없다. 바깥에서 "자식보다 강하게(Stronger than Descendants)" 묶는다.
98      UsdShade.MaterialBindingAPI.Apply(stage.GetPrimAtPath(LAMP_VISUAL)).Bind(material, UsdShade.Tokens.strongerThanDescendants)
99      set_led(stage, color)
```

- 97 ~ 98번 줄: **주의** — URDF 로 가져온 보이는 모양(visuals)은 **인스턴스** 라 안쪽 재질을 직접 고칠 수 없음
    - 바깥에서 `strongerThanDescendants` (자식보다 강하게)로 묶어 덮어씌움
    - 화면에서 Strength 를 Stronger than Descendants 로 바꾸던 일

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 제어기 값 | 바퀴 반지름 · 거리는 URDF 에서 | 관절 이름은 [왼쪽, 오른쪽] 순서 |
| 속도 제한 | maxLinearSpeed · maxAngularSpeed | 0 은 '제한 없음' |
| 참조 | AddReference 로 준비된 로봇을 불러옴 | 에셋 서버에 연결되어야 함 |
| 센서 | URDF 의 빈 링크 아래에 붙임 | 자기 몸이 잡히지 않게.  없는 센서는 근사 |
| 재질 | Emission 으로 빛나게 | 인스턴스는 바깥에서 강하게 묶어 덮음 |
