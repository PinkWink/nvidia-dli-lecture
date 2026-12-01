# 7. ROS 2 로 데이터 보내기: LaserScan · 카메라 · RViz2 — 명령 모음

- 영상에서 입력하는 터미널 명령과 화면에 넣는 값을 순서대로 모았음. [6. 센서 달기](../06_sensors/README.md) 다음 내용임.

## 1. ROS 2 Jazzy 설치

- 이미 설치되어 있으면 건너뜀 (`ls /opt/ros/jazzy` 에 파일이 보이면 설치된 것).

```bash
sudo apt install -y software-properties-common curl
sudo add-apt-repository -y universe
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

```bash
sudo apt update
sudo apt install -y ros-jazzy-desktop
```

### 확인

- 터미널 1:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker
```

- 터미널 2:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_py listener
```

- 터미널 2 에 `I heard: [Hello World: N]` 이 나오면 됨. 둘 다 `Ctrl` + `C` 로 멈춤.

## 2. ROS 2 와 함께 Isaac Sim 열기

- `source` 를 Isaac Sim 보다 먼저 함.

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list
~/isaacsim/isaac-sim.sh
```

- `File > Open Recent` → `simple_robot.usd`
- `Window > Extensions` → 검색칸에 `ros2` → `isaacsim.ros2.bridge` 가 켜져 있는지 확인

- 같은 네트워크에 다른 ROS 2 장비가 있어 모르는 토픽이 섞이면, 이 강의에서 여는 모든 터미널에서 먼저:

```bash
export ROS_DOMAIN_ID=83
```

## 3. 화면에서 누르는 순서

- 모두 ■ Stop 상태에서 함.

### 라이다 → LaserScan

| 순서 | 동작 | 값 |
|---|---|---|
| 1 | World 우클릭 → `Create > Visual Scripting > Action Graph` → 이름 바꾸기 | `ROS2_LidarStream` |
| 2 | ROS2_LidarStream 우클릭 → `Open Graph` | |
| 3 | 노드 검색 → 캔버스로 끌어 놓기 (4개) | `On Playback Tick` · `Isaac Read Lidar Beams` · `ROS2 Publish Laser Scan` · `Isaac Read Simulation Time` |
| 4 | 선 잇기 | 아래 표 |
| 5 | Read Lidar Beams 선택 → Lidar Prim → `Add Target...` | `/World/SimpleRobot/Front_Sensor/Lidar` |
| 6 | Publish Laser Scan 선택 → Topic Name | `scan_lidar` |
| 7 | Frame Id 확인 | `sim_lidar` (기본값) |

| 출력 (어디서) | 입력 (어디로) |
|---|---|
| On Playback Tick 의 `Tick` | Read Lidar Beams 의 `Exec In` |
| Read Lidar Beams 의 `Exec Out` | Publish Laser Scan 의 `Exec In` |
| Read Lidar Beams 의 `Azimuth Range` · `Depth Range` · `Horizontal Fov` · `Horizontal Resolution` · `Intensities Data` · `Linear Depth Data` · `Num Cols` · `Num Rows` · `Rotation Rate` | Publish Laser Scan 의 같은 이름 입력 |
| Read Simulation Time 의 `Simulation Time` | Publish Laser Scan 의 `Time Stamp` |

### 카메라 → Image

| 순서 | 동작 | 값 |
|---|---|---|
| 8 | World 우클릭 → `Create > Visual Scripting > Action Graph` → 이름 바꾸기 → `Open Graph` | `ROS2_Camera` |
| 9 | 노드 3개 끌어 놓기 | `On Playback Tick` · `Isaac Create Render Product` · `ROS2 Camera Helper` |
| 10 | 선 잇기 | `Tick` → `Exec In`, `Exec Out` → `Exec In`, `Render Product Path` → `Render Product Path` |
| 11 | Create Render Product → Camera Prim → `Add Target...` | `Robot_Camera` |
| 12 | Camera Helper → Type · Topic Name · Frame Id | `rgb` · `rgb` · `sim_camera` |
| 13 | ▶ Play | |

## 4. 토픽 확인 (새 터미널)

- Isaac Sim 이 ▶ Play 중이어야 함.

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list | grep -E 'scan_lidar|rgb'
ros2 topic hz /scan_lidar
ros2 topic echo /scan_lidar --once --no-arr
```

- `ros2 topic hz` 는 `Ctrl` + `C` 로 멈춤.

## 5. RViz2

```bash
source /opt/ros/jazzy/setup.bash
rviz2
```

| 순서 | 동작 | 값 |
|---|---|---|
| 1 | Global Options → Fixed Frame (직접 타이핑) | `sim_lidar` |
| 2 | Add → By topic → `/scan_lidar` → LaserScan → OK, Size (m) | `0.05` |
| 3 | Add → By topic → `/rgb` → Image → OK | |

- 저장소의 설정 파일로 한 번에 열 수도 있음.

```bash
rviz2 -d ~/nvidia-dli-lecture/07_ros2/rviz/simple_robot.rviz
```

## 6. 같은 것을 코드로

- Isaac Sim 창을 닫은 뒤 실행함.

- 터미널 1:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/nvidia-dli-lecture
git pull
~/isaacsim/python.sh 07_ros2/publish_ros2.py
```

```text
토픽을 내보내는 중: /scan_lidar (frame_id sim_lidar), /rgb (frame_id sim_camera)
끝내려면 Ctrl+C 를 누릅니다.
```

- 터미널 2:

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list
ros2 topic hz /scan_lidar
ros2 topic echo /scan_lidar --once --no-arr
rviz2 -d ~/nvidia-dli-lecture/07_ros2/rviz/simple_robot.rviz
```

```text
header:
  stamp:
    sec: 36
    nanosec: 700001914
  frame_id: sim_lidar
angle_min: -3.1415927410125732
angle_max: 3.134611129760742
angle_increment: 0.006981316953897476
time_increment: 5.555555617320351e-05
scan_time: 0.05000000074505806
range_min: 0.4000000059604645
range_max: 100.0
ranges: '<sequence type: float, length: 900>'
intensities: '<sequence type: float, length: 900>'
```

### 로봇을 몰면서 보기

```bash
source /opt/ros/jazzy/setup.bash
~/isaacsim/python.sh 07_ros2/publish_ros2.py --keyboard
```

- Isaac Sim 창의 뷰포트를 클릭한 뒤 W · A · S · D. RViz2 의 점과 영상이 함께 움직임.

## 막힐 때

| 증상 | 해결 |
|---|---|
| `ros2: command not found` | 이 터미널에서 `source /opt/ros/jazzy/setup.bash` |
| `ROS 2 환경이 없습니다` (publish_ros2.py) | 같은 터미널에서 `source /opt/ros/jazzy/setup.bash` 를 먼저 실행 |
| `source` 에서 `setup.sh` 를 못 찾는다는 오류 | 셸이 zsh 임. `source /opt/ros/jazzy/setup.zsh` 를 씀 |
| `ros2 topic list` 에 `/scan_lidar` 가 없음 | Isaac Sim 이 ▶ Play 중인지, 두 터미널의 `ROS_DOMAIN_ID` 가 같은지 확인 |
| RViz2 에 점이 안 보임 | Fixed Frame 이 `sim_lidar` 인지 확인 |
| 점이 로봇 바로 옆에 동그랗게 찍힘 | 라이다가 바퀴를 보고 있음 → Lidar 의 Translate Z 를 더 위로 |

## 옵션 전체

| 옵션 | 뜻 |
|---|---|
| `--seconds S` | 이 시간이 지나면 끝냄 (없으면 계속) |
| `--keyboard` | 창을 띄우고 W A S D 로 조종 |
| `--gui` | 창을 띄움 |
| `--save USD` | Play 전 장면을 파일로 저장 |

## 코드 읽기 (7-1)

- 영상 7-1 의 내용을 글로 옮긴 것임. 주제: "마우스로 누른 것이 **코드의 어느 줄** 인가"
- 읽는 파일: `03_first_scene/falling_cube.py`, `common/sim.py`, `04_build_robot/build_robot.py`, `05_control/drive_robot.py`, `06_sensors/add_sensors.py`, `07_ros2/publish_ros2.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### 시작 — Isaac Sim 을 먼저 켬

- `03_first_scene/falling_cube.py` 20 · 32 ~ 37번 줄

```python
20  from isaacsim import SimulationApp
    ⋮
32  app = SimulationApp({"headless": not args.gui})
33
34  import omni.physx
35  import omni.timeline
36  import omni.usd
37  from pxr import Gf, Sdf, UsdGeom, UsdLux, UsdPhysics
```

- 20 · 32번 줄: `SimulationApp` — 스크립트에서 Isaac Sim 을 켜는 줄. `headless` 면 창 없이 돎
- 34 ~ 37번 줄: **주의** — `omni · pxr` 모듈은 SimulationApp 을 만든 **다음에** import 해야 함
    - 파일 맨 위로 올리면 '모듈이 없다' 는 오류가 남 — 그래서 import 가 중간에 있음
    - Isaac Sim 스크립트가 보통의 파이썬과 다른 첫 번째 점

### 큐브 — 모양과 물리는 따로

- `03_first_scene/falling_cube.py` 50 ~ 64번 줄

```python
50  # ── 큐브: 한 변 1 m. 여기까지는 보이는 모양일 뿐 ────────────────────
51  cube = UsdGeom.Cube.Define(stage, "/World/Cube")
52  cube.CreateSizeAttr(1.0)
53  translate = cube.AddTranslateOp()
54  translate.Set(Gf.Vec3d(0.0, 0.0, args.height))
55
56  # ── 물리 장면: 중력 ────────────────────────────────────────────────
57  scene = UsdPhysics.Scene.Define(stage, "/World/PhysicsScene")
58  scene.CreateGravityDirectionAttr(Gf.Vec3f(0.0, 0.0, 1.0 if args.gravity_up else -1.0))
59  scene.CreateGravityMagnitudeAttr(9.81)
60
61  # ── 강체(힘을 받아 움직임) + 충돌체(부딪힘) ─────────────────────────
62  if not args.no_rigid_body:
63      UsdPhysics.RigidBodyAPI.Apply(cube.GetPrim())
64      UsdPhysics.CollisionAPI.Apply(cube.GetPrim())
```

- 51 ~ 54번 줄: `UsdGeom.Cube` — 큐브를 만들고 높이를 줌. 여기까지는 **보이는 모양** 일 뿐
- 57 ~ 59번 줄: `UsdPhysics.Scene` — 물리 장면: 중력의 방향과 크기 (화면의 Physics Scene)
- 63 ~ 64번 줄: `RigidBodyAPI` (움직임) + `CollisionAPI` (부딪힘) — 화면의 Rigid Body with Colliders
    - **주의** — 둘은 별개: 강체만 주면 바닥을 뚫고, 충돌체만 주면 떨어지지 않음
    - 화면의 Add > Physics 메뉴가 코드에서는 **API 를 Apply** 하는 줄

### Play — 시간을 세는 법

- `03_first_scene/falling_cube.py` 92 ~ 94 · 102 ~ 103 · 107 ~ 116번 줄

```python
 92  def on_physics_step(dt):
 93      global sim_time
 94      sim_time += dt
     ⋮
102  physics_sub = omni.physx.get_physx_interface().subscribe_physics_step_events(on_physics_step)
103  timeline = omni.timeline.get_timeline_interface()
     ⋮
107  timeline.play()
108
109  print(f"{'시간[s]':>8} {'큐브 높이 z[m]':>14}", flush=True)
110  print(f"{sim_time:8.2f} {cube_z():14.3f}", flush=True)
111  next_print = PRINT_EVERY
112  while sim_time < args.seconds - 1e-6:
113      app.update()                      # 화면 한 프레임. 그 안에서 물리 스텝이 진행된다
114      if sim_time >= next_print - 1e-6:
115          print(f"{sim_time:8.2f} {cube_z():14.3f}", flush=True)
116          next_print += PRINT_EVERY
```

- 107 · 113번 줄: `timeline.play()` = ▶ Play. 그 뒤 `app.update()` 를 부를 때마다 화면 한 프레임이 진행됨
- 92 ~ 94 · 102번 줄: **주의** — 시간은 벽시계가 아니라 **물리 스텝** 으로 셈 (스텝마다 dt 를 더함)
    - 창 없이 돌리면 실제보다 빨리 가므로, 벽시계로 재면 결과가 PC 마다 달라짐
    - '2초 동안 시뮬레이션' = 물리 시간으로 2초
- 112 ~ 116번 줄: 정한 시간이 될 때까지 진행하며 0.25초마다 큐브 높이를 읽어 출력

### `common/sim.py` 함께 쓰는 도구

- `common/sim.py` 15 ~ 21 · 80 ~ 81 · 101 ~ 106번 줄

```python
 15  def new_scene():
 16      """강의 3 의 장면: 단위 미터 · 위쪽 Z · 조명 · 물리 장면 · 바닥. 만든 stage 를 돌려준다."""
 17      omni.usd.get_context().new_stage()
 18      stage = omni.usd.get_context().get_stage()
 19      UsdGeom.SetStageUpAxis(stage, UsdGeom.Tokens.z)
 20      UsdGeom.SetStageMetersPerUnit(stage, 1.0)
 21      world = UsdGeom.Xform.Define(stage, "/World")
     ⋮
 80  class Sim:
 81      """Play 를 누르고 물리 시간으로 정해진 만큼 진행한다."""
     ⋮
101      def run(self, seconds, every=None, report=None):
102          """seconds 만큼 진행. every 초마다 report(시간) 을 부른다."""
103          end = self.time + seconds
104          next_report = self.time + every if every else None
105          while self.time < end - 1e-6:
106              self.app.update()
```

- 15 ~ 21번 줄: `new_scene()` — 3강의 장면 만들기(단위 · 위쪽 축 · 조명 · 물리 · 바닥)를 함수 하나로
- 80 ~ 81 · 101 ~ 106번 줄: `Sim` — 3강의 'Play 하고 물리 시간으로 진행' 을 묶은 것. **sim.run(초)**
    - 4강부터 55강까지 스크립트가 이 파일을 가져다 씀

### `add_mesh() · make_rigid()` 부품 만들기

- `04_build_robot/build_robot.py` 63 ~ 78번 줄

```python
63  def add_mesh(stage, path, shape):
64      """Create > Mesh > Cube · Cylinder. 메뉴와 같은 명령이라 GUI 로 만든 것과 점 하나까지 같은 Mesh 가 생긴다.
65
66      Cylinder 는 완전한 원이 아니라 32각 기둥이다 (지름 1 m · 높이 1 m, 축 Z).
67      """
68      omni.kit.commands.execute("CreateMeshPrimWithDefaultXform", prim_type=shape, prim_path=path,
69                                select_new_prim=False, prepend_default_prim=False)
70      return stage.GetPrimAtPath(path)
71
72
73  def make_rigid(prim):
74      """Rigid Body with Colliders Preset."""
75      UsdPhysics.RigidBodyAPI.Apply(prim)
76      UsdPhysics.CollisionAPI.Apply(prim)
77      if prim.IsA(UsdGeom.Mesh):      # 움직이는 Mesh 의 충돌 모양: 점들을 감싸는 볼록 껍질
78          UsdPhysics.MeshCollisionAPI.Apply(prim).CreateApproximationAttr("convexHull")
```

- 68 ~ 69번 줄: `omni.kit.commands.execute` — 메뉴(Create > Mesh)가 내부에서 부르는 **같은 명령**
    - 그래서 화면에서 만든 것과 똑같은 물체가 생김
- 75 ~ 78번 줄: `make_rigid` — 강체 + 충돌체. 움직이는 Mesh 의 충돌 모양은 `convexHull` (볼록 껍질)
    - 화면의 Rigid Body with Colliders Preset 이 해 주던 일
- 66번 줄: **주의** — 메뉴의 Cylinder 는 완전한 원이 아니라 **32각 기둥**
    - 바퀴로 쓰면 제자리 회전이 조금 덜 돎 (강의 4 의 --round-wheels 비교)

### 회전 관절 — 화면의 칸과 같은 값

- `04_build_robot/build_robot.py` 116 ~ 125번 줄

```python
116          joint = UsdPhysics.RevoluteJoint.Define(stage, f"{ROBOT}/{name}_Wheel/{name}_Joint")
117          joint.CreateBody0Rel().SetTargets([BODY])
118          joint.CreateBody1Rel().SetTargets([wheel.GetPath()])
119          joint.CreateAxisAttr("Y")                               # 바퀴 축 = 로봇의 왼쪽 방향
120          # 관절 위치는 각 몸체의 좌표로 적는다. 몸체는 Scale 이 걸려 있으므로 나눠 준다.
121          local = [p / s for p, s in zip(position, BODY_SCALE)]   # (0.5, 0.75, 0) → (0.25, 0.75, 0)
122          joint.CreateLocalPos0Attr(Gf.Vec3f(*local))
123          joint.CreateLocalRot0Attr(quat_x(0.0))                  # Local Rotation 0 = (0, 0, 0)
124          joint.CreateLocalPos1Attr(Gf.Vec3f(0.0, 0.0, 0.0))
125          joint.CreateLocalRot1Attr(quat_x(-90.0))                # Local Rotation 1 = (−90, 0, 0): 눕힌 만큼 되돌림
```

- 116 ~ 119번 줄: `RevoluteJoint` — Body 0 = 몸체, Body 1 = 바퀴, 축 = Y. 화면에서 고르던 세 가지
- 120 ~ 122번 줄: **주의** — 관절 위치는 **각 몸체의 좌표** 로 적음. 몸체에 Scale 이 걸려 있으면 **나눠 줘야** 함
    - 바퀴 자리 (0.5, 0.75, 0) → 몸체 Scale (2, 1, 0.5) 로 나눠 (0.25, 0.75, 0)
    - 화면에서 0.25 를 넣던 이유
- 125번 줄: `Local Rotation 1 = -90` — 바퀴를 눕히느라 돌린 90도를 관절 쪽에서 되돌림

### 뒷바퀴 구동

- `04_build_robot/build_robot.py` 129 ~ 134번 줄

```python
129          if name in DRIVEN:
130              drive = UsdPhysics.DriveAPI.Apply(joint.GetPrim(), "angular")
131              drive.CreateTypeAttr("force")
132              drive.CreateStiffnessAttr(0.0)
133              drive.CreateDampingAttr(10000.0)
134              drive.CreateTargetVelocityAttr(0.0)
```

- 130 ~ 134번 줄: `DriveAPI` — 관절에 모터를 다는 것. Stiffness 0 · Damping 10000 · Target Velocity
    - Damping 을 크게 주면 **속도** 를 따라가는 모터가 됨 (화면의 Angular Drive)
    - 8-1 의 URDF 가져오기에서는 이 값을 Importer 가 계산해 줬음

### 5강 — 앞 강의의 함수를 가져다 씀

- `05_control/drive_robot.py` 36 ~ 40 · 47 ~ 49번 줄

```python
36  HERE = os.path.dirname(os.path.abspath(__file__))
37  sys.path.insert(0, os.path.join(HERE, ".."))
38  sys.path.insert(0, os.path.join(HERE, "..", "04_build_robot"))
39  from build_robot import BODY, ROBOT, WHEEL_DISTANCE, WHEEL_RADIUS, build_robot, print_header, print_pose
40  from common.sim import Sim, new_scene, pose_of, save_stage, set_view
    ⋮
47  def add_articulation_root(stage):
48      """관절로 이어진 강체들을 하나의 로봇으로 묶는다. 제어기가 관절을 이름으로 찾을 수 있게 된다."""
49      UsdPhysics.ArticulationRootAPI.Apply(stage.GetPrimAtPath(ROBOT))
```

- 39 ~ 40번 줄: `from build_robot import …` — 4강의 로봇 만들기를 그대로 가져옴. 로봇을 다시 적지 않음
- 47 ~ 49번 줄: `ArticulationRootAPI` — 관절로 이어진 강체들을 **로봇 하나** 로 묶음
    - 묶어야 제어기가 관절을 이름으로 찾음
    - 제어기 그래프(og.Controller.edit)는 14-1 에서 읽은 것과 같은 모양

### 6강 — 센서를 달 때 걸리는 두 곳

- `06_sensors/add_sensors.py` 64 ~ 68 · 78 ~ 79 · 84 ~ 90번 줄

```python
64      UsdPhysics.RigidBodyAPI.Apply(front.GetPrim())
65
66      joint = UsdPhysics.FixedJoint.Define(stage, FRONT_SENSOR + "/FixedJoint")   # 움직임이 없는 관절
67      joint.CreateBody0Rel().SetTargets([BODY])
68      joint.CreateBody1Rel().SetTargets([FRONT_SENSOR])
    ⋮
78      # 충돌체만 준다. 강체(Front_Sensor) 아래에 또 강체를 두면 5.1 은 오류를 낸다.
79      UsdPhysics.CollisionAPI.Apply(mount.GetPrim())
    ⋮
84      camera = UsdGeom.Camera.Define(stage, CAMERA)
85      camera.CreateFocalLengthAttr(18.15)
86      camera.CreateClippingRangeAttr(Gf.Vec2f(0.01, 1000.0))
87      xform = UsdGeom.Xformable(camera.GetPrim())
88      xform.AddTranslateOp().Set(Gf.Vec3d(0.5, 0.0, 0.0))    # 마운트가 0.1 배라 실제 5 cm = 큐브 앞면
89      # USD 카메라는 자기 −Z 쪽을 보고 +Y 가 위입니다. GUI 의 Orient (90, −90, 0) 과 같은 회전.
90      xform.AddOrientOp().Set(Gf.Quatf(0.5, Gf.Vec3f(0.5, -0.5, -0.5)))
```

- 64 ~ 68번 줄: 센서 자리 — 강체 Xform 을 `FixedJoint` 로 몸체에 붙임 (8-1 의 type="fixed" 와 같은 생각)
- 78 ~ 79번 줄: **주의** — 강체 아래에 **또 강체** 를 두면 Isaac Sim 5.1 은 오류를 냄
    - 그래서 표시용 큐브에는 충돌체만 줌
- 89 ~ 90번 줄: **주의** — USD 카메라는 자기 **-Z 쪽** 을 보고 +Y 가 위
    - 로봇의 앞(+X)을 보게 하려면 돌려야 함 — 화면에서 넣던 Orient (90, -90, 0)
    - 카메라를 달았는데 하늘이나 바닥만 보이면 이 회전을 확인

### 7강 — 다 모으면

- `07_ros2/publish_ros2.py` 38 ~ 41 · 109 ~ 119번 줄

```python
 38  from add_sensors import CAMERA, LIDAR, add_camera, add_lidar, add_obstacles, add_sensor_mount
 39  from build_robot import build_robot
 40  from common.sim import Sim, new_scene, save_stage, set_view
 41  from drive_robot import add_articulation_root, add_differential_controller, add_keyboard_control
     ⋮
109      build_robot(stage)
110      add_articulation_root(stage)
111      add_differential_controller()
112      if args.keyboard:
113          add_keyboard_control()
114      add_sensor_mount(stage)
115      add_camera(stage)
116      add_lidar(stage, draw=args.gui or args.keyboard)
117      add_obstacles(stage)
118      add_lidar_publisher()
119      add_camera_publisher()
```

- 38 ~ 41번 줄: 7강의 import — 4 · 5 · 6강의 함수를 모두 가져옴
- 109 ~ 119번 줄: 실행 부분은 함수를 **차례로 부를 뿐** — 장면 → 로봇 → 제어기 → 센서 → 장애물 → ROS 2
    - 강의 3 ~ 7 에서 마우스로 한 일의 순서와 같음
    - 이 구조가 Pinky Pro 에서도 이어짐. (14-1 · 16-1)

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 시작 | SimulationApp 을 먼저 만들고, 그다음 omni · pxr 를 import | 순서를 바꾸면 모듈을 못 찾음 |
| 물리 | RigidBodyAPI + CollisionAPI 를 Apply | 모양과 물리는 따로.  둘은 별개 |
| 시간 | 물리 스텝으로 셈 (common/sim.py 의 Sim) | 벽시계로 재면 PC 마다 달라짐 |
| 관절 | Body 0 · Body 1 · 축 · Local Position | Scale 이 걸린 몸체는 위치를 나눠 줌 |
| 쌓기 | 뒤 강의가 앞 강의의 함수를 import | 강체 아래 강체 금지.  카메라는 -Z 를 봄 |
