# 8. URDF 로봇 가져오기: carter.urdf 읽기 · URDF Importer — 명령 모음

- 영상에서 입력하는 터미널 명령과 화면에 넣는 값을 순서대로 모았음. 강의 4 ~ 7 에서는 로봇을 손으로 만들었고, 여기서는 설계도 파일(URDF)로 가져옴.

## 1. Carter URDF 준비

- Isaac Sim 안에 들어 있는 예제 로봇 Carter 의 URDF 를 작업 폴더로 복사함.

```bash
cd ~/nvidia-dli-lecture
git pull
mkdir -p work
cp -r ~/isaacsim/exts/isaacsim.asset.importer.urdf/data/urdf/robots/carter work/
ls work/carter work/carter/urdf work/carter/meshes
```

```text
work/carter:
meshes  urdf

work/carter/meshes:
caster_wheel.obj  chassis.obj  pivot.obj  side_wheel.obj

work/carter/urdf:
carter.urdf
```

## 2. URDF 읽기

```bash
grep -n "<link\|<joint" work/carter/urdf/carter.urdf
```

```bash
~/isaacsim/python.sh 08_urdf_import/import_carter.py --read-only
```

- 링크 7개 · 관절 6개의 표가 나옴 (아래 4절 출력의 앞부분과 같음). Isaac Sim 을 켜지 않아 바로 끝남.

## 3. 화면에서 누르는 순서

```bash
cd ~/isaacsim
./isaac-sim.sh
```

| 순서 | 동작 | 값 |
|---|---|---|
| 1 | `File > New` | 저장할지 물으면 Don't Save |
| 2 | `File > Import` | |
| 3 | 위 경로 칸에 입력 → Enter | `~/nvidia-dli-lecture/work/carter/urdf/` |
| 4 | `carter.urdf` 클릭 | 오른쪽에 옵션이 나옴 |
| 5 | Links | `Moveable Base` |
| 6 | Joint Configuration | `Natural Frequency` (기본값) |
| 7 | 관절 표의 Target | `left_wheel` · `right_wheel` = `Velocity`, `rear_axle` · `rear_pivot` = `None` |
| 8 | `Import` → 저장 위치 확인 창 | `Yes` |
| 9 | Stage 에서 `carter` → `joints` 펼치기 | 관절 6개 |
| 10 | `File > Save As` | `~/nvidia-dli-lecture/work/carter_gui.usd` |

- 가져온 결과는 `work/carter/urdf/carter/carter.usd` 로도 저장됨.

## 4. 같은 가져오기를 코드로

- Isaac Sim 창을 닫은 뒤 실행함.

```bash
cd ~/nvidia-dli-lecture
~/isaacsim/python.sh 08_urdf_import/import_carter.py
```

```text
URDF: /home/pw/nvidia-dli-lecture/work/carter/urdf/carter.urdf
로봇 이름: carter, 링크 7개, 관절 6개
링크                   질량[kg]  collision
chassis_link          45.88  상자 (.55 .40 .54 m)
left_wheel_link    4.195729  원기둥 (반지름 0.240 m, 폭 0.1 m)
right_wheel_link   4.195729  원기둥 (반지름 0.240 m, 폭 0.1 m)
rear_pivot_link    0.579519  상자 (.09 .08 .12 m)
rear_wheel_link        1.25  원기둥 (반지름 0.076 m, 폭 0.04 m)
com_offset             20.0  상자 (.25 .25 .1 m)
imu                      .1  상자 (.1 .1 .1 m)
관절           종류          부모 → 자식                              축       위치 (x y z)
com_joint    fixed       chassis_link → com_offset            0 1 0   -.3 0 0
imu_joint    fixed       chassis_link → imu                   0 1 0   0 0 0
left_wheel   continuous  chassis_link → left_wheel_link       0 1 0   0 0.31420517 0
right_wheel  continuous  chassis_link → right_wheel_link      0 1 0   0 -0.31420517 0
rear_pivot   continuous  chassis_link → rear_pivot_link       0 0 1   -0.31613607 0 -.0758
rear_axle    continuous  rear_pivot_link → rear_wheel_link    0 1 0   -.03809695 0 -.08961022
가져온 로봇: /World/carter, 링크(강체) 7개: chassis_link, com_offset, imu, left_wheel_link, rear_pivot_link, rear_wheel_link, right_wheel_link
Articulation Root: /World/carter/chassis_link
관절           USD 종류                 축   Body 0 → Body 1                      Stiffness   Damping
com_joint    PhysicsFixedJoint      -   chassis_link → com_offset                    -         -
imu_joint    PhysicsFixedJoint      -   chassis_link → imu                           -         -
left_wheel   PhysicsRevoluteJoint   Y   chassis_link → left_wheel_link             0.0     307.9
rear_pivot   PhysicsRevoluteJoint   Z   chassis_link → rear_pivot_link             0.0       0.0
rear_axle    PhysicsRevoluteJoint   Y   rear_pivot_link → rear_wheel_link          0.0       0.0
right_wheel  PhysicsRevoluteJoint   Y   chassis_link → right_wheel_link            0.0     307.9
   시간[s]  chassis 높이 z[m]
     0.0          0.300
     0.5          0.240
     1.0          0.240
     1.5          0.240
     2.0          0.240
결과: 바퀴로 바닥에 섰습니다. chassis 높이 0.24 m = 바퀴 반지름.
```

- 이 표들 앞뒤로 `[Warning]` 등 로그가 함께 나옴. 정상임.

- 바퀴 Damping 307.9 = Natural Frequency 25 의 제곱(625) × 관절이 돌리는 관성(0.493). 화면의 Property 에 보이는 값과 같음.

## 5. 바꿔 보기

```bash
~/isaacsim/python.sh 08_urdf_import/import_carter.py --fixed-base
~/isaacsim/python.sh 08_urdf_import/import_carter.py --gui
~/isaacsim/python.sh 08_urdf_import/import_carter.py --save work/carter_scene.usd
```

| 옵션 | 결과 |
|---|---|
| (없음) Moveable Base | 0.3 m 에서 떨어져 바퀴로 섬 (chassis 높이 0.24 m) |
| `--fixed-base` Static Base | chassis 가 0.30 m 에 고정됨 |
| `--gui` | 창으로 보기 (창을 닫으면 끝) |
| `--save 경로` | Play 전 장면을 USD 로 저장 |

## 막힐 때

| 증상 | 해결 |
|---|---|
| `URDF 파일이 없습니다` | 1절의 `cp -r` 명령을 먼저 실행 |
| Import 창에 `carter.urdf` 가 안 보임 | 경로 칸 끝에 `/` 까지 넣고 Enter. 오른쪽 아래 파일 종류가 All Supported Files 인지 확인 |
| 가져온 로봇이 바닥 없이 떠 있음 | 정상. 바닥은 강의 9 에서 넣음 |
| 덮어쓸지 묻는 창 (URDF Confirm Overwrite) | 이미 가져온 적이 있음 → `Yes` |

## 옵션 전체

| 옵션 | 뜻 |
|---|---|
| `--urdf 경로` | 가져올 URDF (기본: `work/carter/urdf/carter.urdf`) |
| `--read-only` | URDF 만 읽고 끝냄 |
| `--fixed-base` | Static Base 로 가져옴 |
| `--seconds S` | 시뮬레이션할 시간 (기본 2) |
| `--gui` | 창을 띄움 |
| `--save USD` | Play 전 장면을 저장 |

- 다음: [9. 가져온 로봇 몰기](../09_carter_drive/README.md)

## 코드 읽기 (8-1)

- 영상 8-1 의 내용을 글로 옮긴 것임. 주제: "설계도 파일 한 개가 **로봇** 이 되기까지"
- 읽는 파일: `work/carter/urdf/carter.urdf`, `08_urdf_import/import_carter.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### `<link>` 부품 하나: chassis

- `work/carter/urdf/carter.urdf` 2 ~ 19번 줄

```xml
 2  <robot name="carter">
 3     <link name="chassis_link">
 4        <visual>
 5           <origin rpy="0 0 0" xyz="0 0 0" />
 6           <geometry>
 7              <mesh filename="package://carter/meshes/chassis.obj" />
 8           </geometry>
 9           <material name="gray"/>
10        </visual>
11        <collision>
12           <origin rpy="0 0 0" xyz="-0.07764248 -0.000000 0.14683718" />
13           <geometry>
14              <box size=".55 .40 .54"/>
15           </geometry>
16        </collision>
17        <inertial>
18           <origin rpy="0 0 0" xyz="-0.07764248 -0.000000 0.14683718" />
19           <mass value="45.88" />
```

- 2번 줄: `<robot>` — 파일 전체가 로봇 한 대. 그 안에는 `<link>` (부품)와 `<joint>` (연결)뿐
- 3번 줄: `<link>` = 부품 하나 — 이름은 chassis_link (몸체)
    - 안에 세 가지가 들어 있음: 보이는 모양 · 부딪히는 모양 · 무게
- 4 ~ 10번 줄: `<visual>` = **보이는** 모양 — 3D 모델 파일(chassis.obj)을 불러옴
- 11 ~ 16번 줄: `<collision>` = **부딪히는** 모양 — 물리 계산은 이것으로 함
    - 복잡한 3D 모델 대신 단순한 **상자** (0.55 × 0.40 × 0.54 m)
    - `<origin xyz>` = 상자의 중심. 링크 원점에서 뒤 0.08 · 위 0.15 m
- 17 ~ 19번 줄: `<inertial>` = **무게** — 질량 45.88 kg (다음 줄에는 관성)
    - 단위는 정해져 있음. 길이 `m` · 질량 `kg` · 각도 `rad`
- 4 · 11번 줄: **주의** — 보이는 모양과 collision 은 **따로** 적음
    - 겉은 멀쩡한데 바닥에 박히거나 뜨면 → collision 부터 확인
    - 시뮬레이터가 계산하는 것은 `collision` 과 `inertial`

### `<link>` 부품 하나: 바퀴

- `work/carter/urdf/carter.urdf` 23 ~ 36번 줄

```xml
23     <link name="left_wheel_link">
24        <visual>
25           <origin rpy="1.57057 -1.57057 0" xyz="0 0 0" />
26           <geometry>
27              <mesh filename="package://carter/meshes/side_wheel.obj" />
28           </geometry>
29           <material name="black"/>
30        </visual>
31        <collision>
32           <origin rpy="1.57057 -1.57057 0" xyz="0 -0.05 0" />
33           <geometry>
34              <cylinder length = "0.1" radius = "0.240"/>
35           </geometry>
36        </collision>
```

- 31 ~ 36번 줄: 바퀴의 collision 은 **원기둥** — 반지름 0.240 m, 폭 0.1 m
- 32번 줄: **주의** — URDF 의 원기둥은 기본이 **세워진** 모양 (축이 z)
    - `rpy` 로 돌려 눕혀야 바퀴가 됨 (1.57 rad = 90도)
    - `rpy` = x · y · z 축 둘레로 돌린 각도 [rad]
- 34번 줄: 반지름 `0.24 m` — 강의 8 에서 로봇이 **높이 0.24 m** 에 선 이유
    - chassis 의 원점 = 바퀴 축의 높이 세 바퀴의 바닥 높이가 거의 같음. → 셋 다 바닥에 닿음

### `<joint>` 두 링크의 연결: 바퀴

- `work/carter/urdf/carter.urdf` 139 ~ 150번 줄

```xml
139     <joint name="left_wheel" type="continuous">
140        <origin rpy="0 0 0" xyz="0 0.31420517 0" />
141        <axis xyz="0 1 0" />
142        <parent link="chassis_link" />
143        <child link="left_wheel_link" />
144     </joint>
145     <joint name="right_wheel" type="continuous">
146        <origin rpy="0 0 0" xyz="0 -0.31420517 0" />
147        <axis xyz="0 1 0" />
148        <parent link="chassis_link" />
149        <child link="right_wheel_link" />
150     </joint>
```

- 139번 줄: `<joint>` = 두 링크를 잇는 **연결** — `type` 이 움직이는 방식
    - continuous = 끝없이 도는 관절 (바퀴)
- 142 ~ 143번 줄: `parent → child` : chassis(chassis_link)에 왼쪽 바퀴(left_wheel_link)를 붙임
- 140번 줄: `<origin xyz>` = 부모 기준으로 **어디에** 붙는지 — 왼쪽으로 0.314 m
    - 좌표 규칙: **x 앞 · y 왼쪽 · z 위** right_wheel 은 y 가 - (오른쪽)
- 141번 줄: `<axis xyz>` = **어느 축** 으로 도는지 — 0 1 0 = y 축 (좌우를 잇는 축)

### `<joint>` 캐스터와 고정 관절

- `work/carter/urdf/carter.urdf` 127 ~ 131 · 151 ~ 162번 줄

```xml
127     <joint name="com_joint" type="fixed">
128        <origin rpy="0 0 0" xyz="-.3 0 0" />
129        <axis xyz="0 1 0" />
130        <parent link="chassis_link" />
131        <child link="com_offset" />
     ⋮
151     <joint name="rear_pivot" type="continuous">
152        <origin rpy="0 0 0" xyz="-0.31613607 0 -.0758" />
153        <axis xyz="0 0 1" />
154        <parent link="chassis_link" />
155        <child link="rear_pivot_link" />
156     </joint>
157     <joint name="rear_axle" type="continuous">
158        <origin rpy="0 0 0" xyz="-.03809695 0 -.08961022" />
159        <axis xyz="0 1 0" />
160        <parent link="rear_pivot_link" />
161        <child link="rear_wheel_link" />
162     </joint>
```

- 151 ~ 156번 줄: `rear_pivot` — chassis 뒤에 붙고, 축이 `0 0 1 (z)` → 좌우로 방향을 트는 관절
- 157 ~ 162번 줄: `rear_axle` — 부모가 chassis 가 아니라 `rear_pivot_link`
    - 방향을 트는 관절 끝에 굴러가는 바퀴 = **캐스터**. 관절은 이렇게 사슬로 이어짐
- 127 ~ 131번 줄: `type="fixed"` = 움직이지 않고 붙어 있는 연결
    - com_offset 은 20 kg 덩어리 — chassis 뒤 0.3 m 에 붙어 무게중심을 뒤로 옮김
    - 보이는 모양(visual)이 없는 링크 → 화면에는 안 보임

### `read_urdf()` URDF 를 읽어 표로

- `08_urdf_import/import_carter.py` 43 ~ 47 · 50 ~ 52번 줄

```python
43      robot = ET.parse(path).getroot()
44      links = robot.findall("link")
45      joints = robot.findall("joint")
46      print(f"URDF: {path}", flush=True)
47      print(f"로봇 이름: {robot.get('name')}, 링크 {len(links)}개, 관절 {len(joints)}개", flush=True)
    ⋮
50      for link in links:
51          mass = link.find("inertial/mass")
52          shape = link.find("collision/geometry/*")
```

- 43 ~ 45번 줄: URDF 는 그냥 `XML` — 파이썬 기본 도구(ElementTree)로 읽을 수 있음
    - `findall("link")` · `findall("joint")` 로 태그를 모음
- 51 ~ 52번 줄: `inertial/mass` · `collision/geometry` — 태그가 들어 있는 순서대로 경로를 적어 찾음
    - Isaac Sim 없이도 읽힘. → --read-only 가 바로 끝난 이유

### `import_carter()` 가져오기 창을 코드로

- `08_urdf_import/import_carter.py` 113 ~ 115 · 122 ~ 131번 줄

```python
113      _, config = omni.kit.commands.execute("URDFCreateImportConfig")
114      config.fix_base = fixed_base                  # Links: Moveable Base (False) / Static Base (True)
115      config.merge_fixed_joints = False             # 고정 관절로 붙은 링크(com_offset · imu)도 따로 남긴다
     ⋮
122      for name in robot.joints:
123          drive = robot.joints[name].drive
124          if name in WHEEL_JOINTS:
125              drive.set_target_type(_urdf.UrdfJointTargetType.JOINT_DRIVE_VELOCITY)    # Target: Velocity (속도로 구동)
126              # 창의 기본값과 같게: Drive Type = Force, 세기는 Natural Frequency(25) 로 계산한다.
127              # Force 방식은 (진동수² = 625) × (관절이 돌리는 관성 0.493) = 약 308 이 된다.
128              drive.set_drive_type(_urdf.UrdfJointDriveType.JOINT_DRIVE_FORCE)
129              drive.strength = interface.compute_natural_stiffness(robot, name, drive.natural_frequency)
130          else:
131              drive.set_target_type(_urdf.UrdfJointTargetType.JOINT_DRIVE_NONE)        # Target: None (모터 없음, 캐스터)
```

- 113 ~ 114번 줄: 화면의 `Links: Moveable Base` = 코드의 `fix_base = False`
    - True 면 chassis 가 공중에 고정됨 (강의 8 의 --fixed-base)
    - `URDFCreateImportConfig` = 가져오기 옵션 묶음을 만듦
- 115번 줄: `merge_fixed_joints = False` — 고정 관절로 붙은 com_offset · imu 를 합치지 않음
    - 그래서 Stage 에 링크가 **7개** 그대로 보임
- 122 ~ 125번 줄: 관절을 하나씩 돌며 — 바퀴 두 개는 `Target = Velocity` (속도로 구동)
    - 화면의 관절 표에서 left_wheel · right_wheel 을 Velocity 로 고른 것
- 130 ~ 131번 줄: 나머지(캐스터의 두 관절)는 `None` — 모터 없이 저절로 돎
    - rear_pivot · rear_axle = None
- 126 ~ 129번 줄: **주의** — 이 URDF 에는 **모터** 가 적혀 있지 않음 (링크와 관절뿐)
    - 어느 관절을 어떻게 구동할지는 **가져올 때** 정함. 세기는 Natural Frequency 로 계산
    - 강의 8 의 Damping `307.9` = 25 × 25 (625) × 관성 0.493

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| &lt;link> | 부품 하나 = visual · collision · inertial | 물리는 collision 과 inertial 로 계산. 보이는 모양과 따로 적음 |
| 원기둥 | 기본은 세워진 모양 (축이 z) | 바퀴로 쓰려면 rpy 로 눕힘 |
| &lt;joint> | type · parent → child · origin · axis | 좌표: x 앞 · y 왼쪽 · z 위.  단위: m · kg · rad |
| 사슬 | 관절의 child 가 다음 관절의 parent | rear_pivot → rear_axle = 캐스터 |
| 가져오기 | fix_base · 관절마다 Target 을 정함 | 모터는 URDF 에 없음 → 가져올 때 정함 |
