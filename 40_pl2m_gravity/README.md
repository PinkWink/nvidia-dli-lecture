# 40. PL-2M 팔의 중력: 영향과 보상 — 명령 모음

- 영상에서 입력하는 터미널 명령과 기대 출력을 순서대로 모았음. [39. PL-2M 움직이기](../39_pl2m_drive/README.md) 다음 내용임.

| 파일 |
|---|
| [pl2m_gravity.py](pl2m_gravity.py) |

## 1. 강의 39 에서 미뤄 둔 것

### 이번 강의의 결과

- 왼팔에만 중력 보상을 넣고, 두 팔을 같은 자세로 움직임. 잘 보이도록 팔의 게인을 1/10 로 낮춘 시연임.
- 보상이 없는 오른팔은 13.5° 처지고, 보상을 넣은 왼팔은 0.4° 안에 있음.

### 강의 39 에서 한 것

- 강의 39 는 팔의 동작만 확인하려고 팔 링크의 중력을 꺼 두었음.
- 원본 MuJoCo 설정은 중력을 그대로 두고, 관절이 팔 무게만큼의 토크를 더 내게 함 (`bias_compensation: true`).
- 이번 강의는 중력을 다시 켜고, 수식으로 중력이 만드는 토크를 구한 다음, 한쪽 팔에만 보상을 넣어 다른 팔과 비교함.

### 세 가지 처리

- drive 만: 팔이 처져야 drive 가 힘을 냄. 처짐이 남음.
- drive + 중력 보상: 필요한 힘을 미리 더함. 처지지 않고, 팔의 무게는 베이스에 그대로 실림.
- 팔 링크의 중력 끔: 처지지 않지만 팔의 무게가 없어짐. 바닥이 받치는 힘이 894 N 에서 776 N 으로 줄어듦.

### 다루는 순서

| 절 | 질문 |
|---|---|
| 2 · 3 | 중력이 관절에 만드는 토크는 얼마인가 (수식, 읽기) |
| 4 · 5 | drive 만으로는 왜 처지고, 보상은 어떻게 넣나 (수식, 코드) |
| 6 | 한쪽 팔에만 보상을 넣으면 두 팔이 어떻게 다른가 (위치, 토크) |
| 7 ~ 9 | 다른 방법과의 비교, 솔버 반복 횟수, 틀리기 쉬운 것 |
| 10 ~ 12 | 베이스에 실리는 무게, 움직이는 동안, 약한 팔 시연 |
| 13 | 배경: 상용 로봇팔은 중력을 어떻게 처리하나 |

## 2. 수식: 중력이 관절에 만드는 토크

### 링크 하나

- 무게 m·g 가 무게중심에서 아래로 당김. 관절이 버텨야 하는 토크는 무게 × 관절에서 본 수평 거리임.
- 팔을 수평으로 뻗으면 가장 크고, 아래로 내리거나 위로 세우면 0 임.

### 링크 여러 개

- 관절 하나는 자기 뒤에 달린 링크를 모두 받침. 링크마다 무게 × 수평 거리를 구해 더함.
- 수평 거리는 관절 축에서 링크의 무게중심까지를, 축에 수직인 방향으로 잰 것임. 부호가 있음.
- 자세가 바뀌면 무게중심의 위치가 바뀌므로, 이 값은 자세의 함수임. 이것을 g(q) 라고 씀.

### 터미널: 수식으로 계산해 보기

```bash
cd ~/nvidia-dli-lecture
git pull
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test formula
```

- 팔을 앞으로 뻗고, 왼팔 1번 관절 뒤에 달린 링크마다 질량과 수평 거리를 뽑아 위 수식대로 더함.

### 실행 결과: 1번 관절

```text
팔을 앞으로 뻗은 자세, 왼팔 1번 관절
링크                           질량[kg]     축에서 수평 거리[m]   m·g·거리 [N·m]
openarm_left_link1            1.142            0.000           0.00
openarm_left_link2            0.278           -0.033          -0.09
openarm_left_link3            1.074           -0.157          -1.65
openarm_left_link4            0.635           -0.283          -1.76
openarm_left_link5            0.616           -0.359          -2.17
openarm_left_link6            0.475           -0.436          -2.03
openarm_left_link7            0.466           -0.506          -2.31
openarm_left_right_finger     0.036           -0.560          -0.20
openarm_left_left_finger      0.036           -0.560          -0.20
openarm_left_hand             0.127           -0.538          -0.67
합                             4.884                          -11.08     PhysX 의 값 -11.08
```

- 1번 관절 뒤에는 4.88 kg 이 달려 있음. end effector 쪽 링크는 가볍지만 멀리 있어서 몫이 큼.
- 더한 값 −11.08 N·m 가 PhysX 가 계산한 값과 같음.

### 실행 결과: 세 자세, 관절 일곱 개

```text
앞으로 뻗기: 왼팔 관절 1 ~ 7 [N·m]
  수식     -11.08   -0.00    0.05    4.18    0.06   -0.00   -0.53
  PhysX    -11.08   -0.00    0.05    4.18    0.06   -0.00   -0.53
옆으로 뻗기: 왼팔 관절 1 ~ 7 [N·m]
  수식       0.10  -11.08    0.05   -0.00    0.01    0.53    0.00
  PhysX      0.10  -11.08    0.05   -0.00    0.01    0.53    0.00
운반: 왼팔 관절 1 ~ 7 [N·m]
  수식      -4.95   -1.29   -2.22    0.01    0.38    0.06    0.53
  PhysX     -4.95   -1.29   -2.22    0.01    0.38    0.06    0.53
```

- 세 자세의 관절 21개 값이 소수 둘째 자리까지 같음. PhysX 가 돌려주는 값이 이 수식의 값임을 확인했음.

### 코드: 수식 그대로

```python
for name in after:
    index = names.index(name)
    center = world(stage, name).Transform(Gf.Vec3d(*[float(v) for v in centers[index][:3]]))
    arm = Gf.Dot(axis, Gf.Cross(center - point, up))          # 축에서 본 수평 거리 (부호 있음)
    rows.append((name, float(masses[index]), arm, float(masses[index]) * GRAVITY * arm))
```

- `after` 는 관절 뒤에 달린 링크들, `axis` 와 `point` 는 관절의 축과 축 위의 한 점임. 관절 Prim 의 `physics:body1` · `physics:localPos1` · `physics:axis` 에서 읽음.
- 질량과 무게중심은 `get_masses()` 와 `get_coms()` 로 읽음. 함수 이름은 `gravity_torque` 임.

## 3. PhysX 에서 읽기

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test read
```

- 매번 수식으로 더할 필요는 없음. PhysX 가 같은 값을 계산해 줌. 자세 여섯 가지에서 읽어 봄.

### 실행 결과

```text
값의 개수 26 = root 6 + 관절 20
자세         root 위쪽 힘[N]     root 앞뒤 모멘트[N·m]   왼팔 관절 1 ~ 7 [N·m]
내림              894.2              -0.19      0.11   -0.06   -0.00   -0.04   -0.00    0.06   -0.00
주행              894.2              -8.02     -3.81   -0.06   -0.00    3.88    0.06    0.02   -0.50
운반              894.2             -10.33     -4.95   -1.29   -2.22    0.01    0.38    0.06    0.53
앞으로 뻗기          894.2             -22.57    -11.08   -0.00    0.05    4.18    0.06   -0.00   -0.53
뒤로 뻗기           894.2              20.32     10.36   -0.02   -0.05   -3.91   -0.06    0.02    0.49
옆으로 뻗기          894.2              -0.21      0.10  -11.08    0.05   -0.00    0.01    0.53    0.00
```

- 팔을 내리면 관절에 드는 힘이 거의 0 임. 앞으로 뻗으면 1번 관절에, 옆으로 뻗으면 2번 관절에 11.08 N·m 가 걸림.

### 값의 구조

| 칸 | 뜻 |
|---|---|
| 0 ~ 2 | root 가 받는 힘 (x, y, z) |
| 3 ~ 5 | root 가 받는 모멘트 (x, y, z 축 둘레) |
| 6 ~ 25 | 관절 20개 (바퀴 2 · 팔 14 · 손가락 4) |

- PL-2M 은 바닥에 고정되지 않은 로봇이라 앞에 root 6칸이 붙음. 바닥에 고정된 로봇팔은 관절 값만 나옴.
- root 위쪽 힘 894.2 N 은 로봇 전체의 무게임 (91.15 kg × 9.81).
- root 에는 모터가 없음. root 6칸은 보상할 수 없고, 바퀴와 캐스터를 거쳐 바닥이 받침 (10절).

### 코드: 값 읽기

```python
self.physics = omni.physics.tensors.create_simulation_view("numpy")
self.robot = self.physics.create_articulation_view(ROOT)
self.names = list(self.robot.shared_metatype.dof_names)
self.dofs = np.array([self.names.index(name) for name in joints])
# 바닥에 고정되지 않은 로봇은 앞 6칸이 root(힘 3 + 모멘트 3)이고, 관절은 그 뒤에 온다
self.shift = (0 if self.robot.shared_metatype.fixed_base else 6) if shift is None else shift
```

- `ROOT` 는 articulation 의 root `/World/pl2m/base_footprint` 임. Play 뒤에 만들어야 함.
- 값은 `self.robot.get_gravity_compensation_forces()` 로 읽음. 관절의 순서는 `dof_names` 로 확인함. 왼팔과 오른팔이 번갈아 나옴.

### 로봇의 무게가 91.15 kg 인 이유

- URDF 에 적힌 질량을 모두 더하면 90.15 kg 임. PhysX 의 값은 그보다 1.00 kg 많음.
- URDF 에서 질량이 없는 `base_footprint` 링크에 1.0 kg 이 들어가 있었음.

## 4. 수식: drive 만으로는 왜 처지나

### position drive 는 용수철

- position drive 가 내는 토크는 목표와의 차이에 비례함. 차이가 0 이면 토크도 0 임.
- 무게를 버티는 토크를 내려면 그만큼 처져 있어야 함. 처짐 = 중력 토크 ÷ kp.
- 앞으로 뻗은 자세의 1번 관절은 1.27° 로 어림됨. 6절에서 재 봄.

## 5. 수식과 코드: 중력 보상

### drive 에 g(q) 를 더함

- 처지기를 기다리지 않고, 2절에서 구한 g(q) 를 관절에 미리 더함.
- 운동 방정식의 중력 항이 지워짐. drive 는 무게를 버티지 않아도 되고, 멈추는 곳이 목표와 같아짐.
- 원본 MuJoCo 설정은 C 항까지 함께 넣음 (`qfrc_bias`). C 항은 움직일 때만 생김. 11절에서 재 봄.

### 코드: 물리 스텝마다 더하기

```python
def _on_step(self, dt):
    efforts = np.zeros((self.robot.count, self.robot.max_dofs), dtype=np.float32)
    if self.enabled:
        needed = self.robot.get_gravity_compensation_forces()
        if self.coriolis:                                     # 움직일 때 생기는 힘(코리올리 · 원심력)까지
            needed = needed + self.robot.get_coriolis_and_centrifugal_compensation_forces()
        efforts[:, self.dofs] = needed[:, self.shift + self.dofs]
    self.robot.set_dof_actuation_forces(efforts, self._every)
```

- g(q) 는 자세의 함수이므로 물리 스텝마다 다시 읽어 넣음.
- `set_dof_actuation_forces` 로 넣는 토크는 position drive 가 내는 토크와 따로이고, 둘이 더해짐. 수식의 τ 가 됨.
- `joints` 로 정한 관절에만 넣음. 기본은 팔 관절 14개임. 원본도 손가락을 뺀 팔 관절에만 보상함.

### 코드: 스텝마다 부르게 하기

```python
self.enabled, self.coriolis = True, coriolis
self._every = np.arange(self.robot.count)
self._sub = omni.physx.get_physx_interface().subscribe_physics_step_events(self._on_step)
```

- 물리 스텝마다 불리는 이벤트임. 강의 3 의 떨어지는 상자와 `common/sim.py` 의 `Sim` 이 쓰는 것과 같음.

### 쓰는 법

```python
prepare_pl2m(stage)                      # 강의 39 의 tune_pl2m 과 같되 팔 링크의 중력을 켜 둠
sim = Sim(app)
sim.play()
sim.run(1.0)
compensation = GravityCompensation()     # Play 뒤에 만든다
```

- 끝낼 때는 `compensation.stop()` 을 부른 뒤 `sim.stop()` 을 부름.
- `GravityCompensation(joints=LEFT_ARM)` 처럼 관절을 골라 넣을 수 있음. 다음 절이 이렇게 함.

## 6. 한쪽 팔에만 보상을 넣어 비교

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test compare --out work/pl2m/gravity_compare.json
```

- 왼팔 7개 관절에만 보상을 넣음. 오른팔은 drive 만으로 버팀. 게인은 두 팔이 같음 (kp 500 · kv 35).
- 두 팔을 같은 자세로 앞으로 뻗기 → 옆으로 뻗기 → 운반 → 내림 순서로 움직이고, 위치와 토크를 물리 스텝마다 적음.

### 실행 결과

```text
                  왼팔 (drive + 보상)                  오른팔 (drive 만)                오른손이
자세         관절    오차[°]  drive[N·m]   보상[N·m]      오차[°]  drive[N·m]     더 낮음[mm]
앞으로 뻗기      1     0.08      0.00    -11.08       1.66    -11.08         15.4
옆으로 뻗기      2     0.06     -0.00    -11.08       1.27    -11.08         11.5
운반          1     0.09     -0.00     -4.95       0.73     -4.96          4.5
내림          1    -0.00      0.01      0.09      -0.01      0.09          0.0
```

- 자세마다 힘이 가장 많이 드는 관절 하나를 골라 적은 것임. 오른팔의 값은 부호를 왼팔에 맞춰 두었음.
- 같은 자세에서 오른손이 왼손보다 4.5 ~ 15.4 mm 낮음.

### 위치 비교

- 움직이는 동안의 오차는 두 팔이 비슷함. 차이는 멈춘 뒤에 남는 값임.
- 오른팔(drive 만)은 1.66° 와 1.27° 에서 멈춤. 왼팔(보상)은 0.08° 와 0.06° 로 돌아옴.

### 토크 비교

- 멈춰 있을 때 버티는 토크는 두 팔이 같음 (11.08 N·m). 누가 내느냐가 다름.
- 오른팔은 drive 가 11.08 N·m 를 냄. 그 토크를 내느라 1.66° 처져 있음.
- 왼팔은 보상이 11.08 N·m 를 내고, drive 가 낸 토크는 0.00 N·m 임. drive 는 움직일 때만 일함.

### 읽기

- 4절의 어림값은 1.27° 였고 잰 값은 1.66° 임. 더 처지는 이유는 8절에서 봄.
- drive 가 낸 토크는 관절이 받치는 전체 토크에서 보상으로 넣은 토크를 빼서 구했음. `get_dof_projected_joint_forces()` 와 `get_dof_actuation_forces()` 임.
- 한 로봇 안에서 한 번에 잰 비교임. 베이스의 움직임, 물리 설정이 두 팔에 똑같이 들어감.

## 7. 다른 방법과 비교

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test sag --out work/pl2m/gravity_sag.json
```

- 이번에는 두 팔을 같은 방법으로 두고, 방법 네 가지를 차례로 돌림. 게인만 올리는 방법과 강의 39 의 방법을 함께 봄.

### 실행 결과: 관절 오차

```text
관절 오차가 가장 큰 것 [°]
                       내림       주행       운반   앞으로 뻗기    뒤로 뻗기   옆으로 뻗기
중력 끔 (강의 39)          0.12      0.11      0.28      0.10      0.11      0.06
중력 켬, drive 만         0.15      0.62      0.75      1.69      1.55      1.31
중력 켬, kp 4배           0.06      0.19      0.28      0.51      0.47      0.32
중력 켬 + 보상             0.14      0.12      0.28      0.11      0.11      0.06
```

- 보상을 넣으면 중력을 끈 경우와 0.02° 안에서 같음.
- 운반 자세의 0.28° 는 강의 39 에서 본 6번 관절의 한계 때문임. 중력과 상관없음.

### 실행 결과: 손이 내려간 거리

```text
손이 내려간 거리 [mm] (중력을 끈 경우와의 차이)
                       내림       주행       운반   앞으로 뻗기    뒤로 뻗기   옆으로 뻗기
중력 끔 (강의 39)           0.0       0.0       0.0       0.0       0.0       0.0
중력 켬, drive 만         -0.0       5.4       4.7      15.8      15.8      12.0
중력 켬, kp 4배            0.0       1.4       1.3       4.7       4.4       2.6
중력 켬 + 보상             -0.0       0.0       0.1       0.1       0.0       0.1
```

### 그림으로

- drive 만으로는 손이 5 ~ 16 mm 처짐. 팔을 멀리 뻗을수록 큼.
- 게인을 4배로 올리면 1.3 ~ 4.7 mm 로 줄지만 0 이 되지는 않음. 처짐 = 중력 토크 ÷ kp 이기 때문임.
- 보상을 넣으면 0.1 mm 이하임.

### 게인만 올리는 방법

- kp 를 4배(2000)로 올리면 처짐이 1/3 ~ 1/5 로 줄어듦. 없어지지는 않음.
- kv 도 2배(70)로 같이 올렸음. 게인을 어디까지 올릴 수 있는지, 올리면 무엇이 나빠지는지는 재지 않았음.

## 8. 처짐이 어림값보다 큰 이유

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test solver
```

- 팔을 앞으로 뻗고, articulation 의 솔버 반복 횟수를 4 · 32 · 64 · 255 로 바꿔 가며 1번 관절의 오차를 잼.

### 실행 결과

```text
경우              반복 횟수     왼팔 1번 관절 오차[°]   버티는 힘 / kp [°]
중력 켬, drive 만       4               4.99             1.26
중력 켬, drive 만      32               1.69             1.27
중력 켬, drive 만      64               1.46             1.27
중력 켬, drive 만     255               1.29             1.27
중력 켬 + 보상           4               0.69             0.00
중력 켬 + 보상          32               0.08             0.00
중력 켬 + 보상          64               0.04             0.00
중력 켬 + 보상         255               0.01             0.00
```

### 읽기

- 반복 횟수를 늘리면 오차가 어림값 1.27° 에 가까워짐 (255회에서 1.29°).
- 가져온 로봇의 값은 32회이고, 이때는 1.69° 임. 반복이 모자라면 drive 가 설정한 kp 보다 무르게 움직임.
- 보상을 넣으면 32회에서도 0.08° 임. drive 가 버틸 힘이 거의 남지 않아서, drive 가 무른 것이 드러나지 않음.

### 코드: 반복 횟수

```python
PhysxSchema.PhysxArticulationAPI.Apply(stage.GetPrimAtPath(ROOT)).CreateSolverPositionIterationCountAttr(iterations)
```

- 속성 이름은 `physxArticulation:solverPositionIterationCount` 임. articulation 의 root Prim 에 있음.
- 반복 횟수를 늘리면 계산 시간이 늘어남. 얼마나 느려지는지는 재지 않았음. 이 강의는 32회 그대로 둠.

## 9. 틀리기 쉬운 것 둘

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test wrong
```

- 팔을 앞으로 뻗는 자세에서, 바르게 넣은 경우와 두 가지 실수를 비교함.

### 실행 결과

```text
경우                          가장 큰 관절 오차[°]     왼팔 1번 관절 오차[°]    손 높이[m]
바르게: 중력 켬 + 보상                       0.11               0.08      0.828
실수 1: root 6칸을 건너뛰지 않음             169.84             169.84      0.716
실수 2: 중력을 끈 채 보상                     1.57              -1.54      0.847
```

### 실수 1: root 6칸을 건너뛰지 않음

- 26개 값의 앞 20개를 관절 값으로 쓰면, 로봇의 무게 894.2 N 이 관절 하나의 토크로 들어감.
- 1번 관절이 169.84° 벗어났음. 팔이 목표와 전혀 다른 곳으로 감.
- `isaacsim.core.prims` 의 `Articulation.get_generalized_gravity_forces()` 는 5.1 에서 값을 20개만 돌려줬고, 그 셋째 값이 894.2 였음. root 6칸이 섞인 값임. 그래서 이 강의는 `omni.physics.tensors` 를 직접 씀.

### 실수 2: 중력을 끈 채 보상

- g(q) 의 계산은 링크의 Disable Gravity 를 반영하지 않음. 강의 39 처럼 중력을 꺼도 같은 값이 나옴.
- 중력이 없는데 보상을 넣으면 팔이 위로 밀림. 1번 관절이 1.54° 올라가고 손이 19 mm 높아졌음.
- 둘 중 하나만 써야 함. 중력을 끄거나, 켜고 보상하거나.

## 10. 중력의 영향: 베이스에 실리는 무게

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test load --out work/pl2m/gravity_load.json
```

- 바퀴 2개와 캐스터 4개가 바닥에서 받는 힘을 자세마다 잼. 팔의 중력을 끈 경우와 켜고 보상한 경우를 비교함.

### 실행 결과

```text
중력 끔 (강의 39)
자세           합[N]  → 무게[kg]     바퀴 둘    앞 캐스터 둘    뒤 캐스터 둘   기운 각도[°]
내림          776.0     79.10    775.1        0.9        0.0     -0.070
주행          776.0     79.10    775.1        0.9        0.0     -0.070
운반          776.0     79.10    775.0        0.9        0.0     -0.070
앞으로 뻗기      776.0     79.10    775.1        0.9        0.0     -0.070
뒤로 뻗기       776.0     79.10    775.1        0.9        0.0     -0.070
옆으로 뻗기      776.0     79.10    775.1        0.9        0.0     -0.070
중력 켬 + 보상
자세           합[N]  → 무게[kg]     바퀴 둘    앞 캐스터 둘    뒤 캐스터 둘   기운 각도[°]
내림          894.2     91.15    893.6        0.0        0.6      0.066
주행          894.2     91.15    861.7       32.5        0.0     -0.070
운반          894.2     91.15    852.2       42.0        0.0     -0.070
앞으로 뻗기      894.2     91.15    802.1       92.1        0.0     -0.070
뒤로 뻗기       894.2     91.15    809.5        0.0       84.7      0.070
옆으로 뻗기      894.2     91.15    893.7        0.5        0.0     -0.070
```

### 그림으로

- 중력을 끄면 바닥이 받치는 힘이 776.0 N 임. 팔 링크의 질량 12.05 kg 만큼(118 N)이 빠짐.
- 중력을 끄면 팔을 어디로 뻗어도 캐스터가 받는 힘이 0.9 N 그대로임.
- 중력을 켜면 팔을 앞으로 뻗을 때 앞 캐스터가 92 N, 뒤로 뻗을 때 뒤 캐스터가 85 N 을 받음.

### root 모멘트와 맞춰 보기

| 자세 | root 앞뒤 모멘트 (3절) | 캐스터가 받는 힘 × 0.244 m |
|---|---|---|
| 주행 | 8.02 N·m | 32.5 × 0.244 = 7.93 |
| 운반 | 10.33 N·m | 42.0 × 0.244 = 10.25 |
| 앞으로 뻗기 | 22.57 N·m | 92.1 × 0.244 = 22.47 |
| 뒤로 뻗기 | 20.32 N·m | 84.7 × 0.244 = 20.67 |

- 캐스터는 바퀴 축에서 앞뒤로 0.244 m 떨어져 있음 (URDF 의 값).
- 3절에서 읽은 root 모멘트를 캐스터가 받치고 있음. 따로 잰 두 값이 2 % 안에서 맞음.

### PL-2M 은 무게중심이 바퀴 축 위에 있음

- 팔을 내리면 무게 894.2 N 가운데 893.6 N 이 바퀴 둘에 실림. 캐스터는 거의 받치지 않음.
- 팔을 뻗어 무게중심이 옮겨져야 캐스터가 받침. 앞으로 뻗으면 무게중심이 앞으로 25 mm 나감 (22.57 ÷ 894.2).
- 중력을 끄면 이 변화가 없음. 팔을 어디로 뻗어도 베이스는 모름.

### 코드: 저울

```python
@staticmethod
def prepare(stage):
    for link in GROUND_LINKS:                                 # 접촉을 보고하게 한다
        PhysxSchema.PhysxContactReportAPI.Apply(stage.GetPrimAtPath(f"{ROBOT}/{link}")).CreateThresholdAttr(0.0)
    # 가만히 서 있는 로봇은 곧 잠들고(sleep), 잠든 동안에는 접촉 힘이 0 으로 읽힌다. 잠들지 않게 한다
    PhysxSchema.PhysxArticulationAPI.Apply(stage.GetPrimAtPath(ROOT)).CreateSleepThresholdAttr(0.0)
```

- 접촉 힘은 `create_rigid_contact_view` 로 만든 뷰의 `get_net_contact_forces(dt)` 로 읽음.
- 처음에는 값이 0 으로만 나왔음. 가만히 서 있는 로봇이 잠들어 있었기 때문임. `physxArticulation:sleepThreshold` 를 0 으로 두어 깨워 둠.
- 읽은 값의 합이 무게와 맞는지로 확인했음 (776.0 N, 894.2 N).

## 11. 움직이는 동안

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --test motion
```

- 내린 자세에서 앞으로 뻗기까지 1.5초에 옮기는 동안, 목표와 가장 크게 벌어진 각도를 잼.

### 실행 결과

```text
경우                      움직이는 동안 최대[°]     멈춘 뒤 2초[°]
중력 끔 (강의 39)                     7.10           0.10
중력 켬, drive 만                    8.10           1.69
중력 켬 + 보상                        7.09           0.11
중력 켬 + 보상(움직임 포함)                7.09           0.11
```

### 읽기

- 움직이는 동안의 7° 는 중력 때문이 아님. 중력을 꺼도 같음. drive 의 −kv·q̇ 항이 속도에 비례해 붙잡기 때문으로 보임 (kv ÷ kp = 0.07초, 최고 속도 90 °/s 로 어림하면 6.3°).
- 중력이 더하는 것은 1.0° 이고, 보상을 넣으면 없어짐.
- 5절 수식의 C 항(코리올리 · 원심력)까지 넣어도 달라지지 않았음. 이 속도에서는 g(q) 만으로 충분함.

## 12. 시연: 약한 팔

### 터미널

```bash
~/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --gui
```

- 팔의 게인을 kp 50 · kv 11 로 낮추고, 왼팔에만 보상을 넣은 채 두 팔을 같은 자세로 움직임.
- `--gui` 를 빼면 창 없이 숫자만 나옴.

### 실행 결과

```text
자세           왼팔(보상) 오차[°]   오른팔(drive 만) 오차[°]    왼손 높이[m]    오른손 높이[m]
앞으로 뻗기               0.36              13.54       0.827        0.701
옆으로 뻗기               0.20              12.50       0.827        0.711
앞으로 뻗기               0.36              13.54       0.827        0.701
내림                   0.47               0.29       0.290        0.290
```

### 화면

- 오른팔은 13.54° 처지고 손이 126 mm 낮음. 4절 수식의 어림값은 11.08 ÷ 50 = 0.22 rad = 12.7° 임.
- 왼팔은 kp 가 1/10 인데도 0.36° 임.

### 읽기

- 보상이 있으면 drive 는 무게를 버티지 않아도 됨. 그래서 게인을 낮춰도 자세를 지킴.
- 게인을 낮출 수 있다는 것은 팔을 부드럽게 만들 수 있다는 뜻임. 이 강의에서 부드러운 팔을 시험하지는 않았음.

## 13. 배경: 상용 로봇팔은 중력을 어떻게 처리하나

### 사용자가 중력을 신경 쓰지 않는 이유

- 산업용 로봇팔과 협동로봇의 사용자는 위치와 경로만 지시함. 관절 토크를 직접 다루지 않음.
- 중력을 버티는 일은 제조사가 만든 제어기 안에서 처리됨. 아래 제조사 문서에서 확인한 내용임.
- 대신 사용자가 넣어 줘야 하는 값이 둘 있음. 로봇을 설치한 방향과 end effector 에 단 부하임.

### 제조사 문서에서 확인한 것

| 로봇 | 문서에 적힌 것 |
|---|---|
| Universal Robots (협동로봇) | 부하의 질량 · 무게중심 설정을 Freedrive · 조그 · 프로그램 실행 중 관절 모터를 제어하는 데 씀. 설치 방향 설정으로 중력의 방향을 앎 |
| Franka (연구용 협동로봇) | 제어 인터페이스에 "중력과 마찰이 보상된 관절 토크 명령" 이 있음 |
| ABB (산업용) | LoadIdentify 가 툴과 집은 물체의 질량 · 무게중심 · 관성 모멘트를 찾아 줌 |
| FANUC (산업용) | Payload Identification 이 로봇을 움직여 부하를 추정함. 정확한 부하가 충돌 감지 · 속도 · 위치 결정을 개선한다고 적음 |
| KUKA (대형 산업용, 특허) | 가장 큰 토크가 걸릴 수 있는 2축에 가스식 · 유공압식 무게 균형 장치를 다는 구성 |

- 방법은 둘로 나뉨. 제어기가 계산해서 보상하는 것과, 기계 장치로 무게를 받치는 것임.

### 넣어야 하는 값 1: 설치 방향

- UR 은 로봇을 바닥 · 벽 · 천장 가운데 어떻게 달았는지를 설정에 넣음 (바닥 0°, 벽 90°, 천장 180°). 이 값으로 로봇이 중력의 방향을 앎.
- 바닥에 세운 로봇에는 내부적으로 `set_gravity(0.0, 0.0, 9.82)` 가 들어감.
- 이 강의 수식의 ẑ(위쪽)와 g 에 해당하는 값임.

### 넣어야 하는 값 2: end effector 의 부하

- UR 문서는 부하의 질량과 무게중심을 항상 정확히 넣고, 물체를 집거나 내려놓을 때마다 바꾸라고 함. 틀리면 잘못된 움직임과 보호 정지로 이어질 수 있다고 적혀 있음.
- ABB 의 LoadIdentify 와 FANUC 의 Payload Identification 은 이 값을 사용자가 재지 않아도 로봇이 찾게 해 주는 기능임.
- 이 강의 수식의 mᵢ 와 cᵢ 에 손에 든 물체가 하나 더 붙는 것임. 이 강의의 한계(손에 든 물체는 보상에 없음)와 같은 문제임.

### 기계로 받치는 방법

- KUKA 의 특허 문서는 로커(2축)에 가스식이나 유공압식 무게 균형 장치를 다는 산업용 로봇을 설명함. 코일 스프링을 쓰는 장치도 언급함.
- 장치가 무게의 일부를 받치면 모터가 내야 하는 토크가 그만큼 줄어듦.
- 특허 한 건에 적힌 구성임. 요즘 제품들이 어떻게 되어 있는지는 조사하지 않았음.

### 이 강의와 견주어 보면

| | 상용 로봇팔 | 이 강의의 PL-2M |
|---|---|---|
| 중력을 처리하는 곳 | 제조사의 제어기 안 | `GravityCompensation` (직접 넣음) |
| 사용자가 주는 정보 | 설치 방향, end effector 의 부하 | 장면의 중력, URDF 의 질량 · 무게중심 |
| 사용자가 보내는 명령 | 위치와 경로 | 위치와 경로 (다음 강의의 ROS 2 · MoveIt) |

- 사용자가 신경 쓰지 않아도 되는 것은 중력이 없어서가 아니라, 제어기가 대신 처리하기 때문임.
- 시뮬레이터에 로봇을 직접 올리는 쪽은 그 제어기의 일을 직접 넣어야 함. 이 강의의 `GravityCompensation` 이 그 일임.
- 제조사 제어기 안의 계산이 이 강의의 수식과 같은지는 확인하지 못했음. 문서에 적힌 범위만 옮겼음.

### 출처

| 내용 | 문서 |
|---|---|
| UR: 부하 설정이 쓰이는 곳, 틀렸을 때 | [How to change payload and center of gravity settings using URScript](https://www.universal-robots.com/articles/ur/programming/how-to-change-payload-and-center-of-gravity-settings-using-urscript/) |
| UR: 집고 놓을 때마다 부하 갱신 | [Important Deployment Points](https://universal-robots.com/articles/ur/robot-care-maintenance/important-deployment-points) |
| UR: 설치 방향과 중력의 방향 | [Power Up the Robot](https://www.universal-robots.com/manuals/EN/HTML/SW10_15/Content/guide-inst_man_g-series/first_boot.htm), [7th axis gravity settings](https://universal-robots.com/articles/ur/programming/7th-axis-gravity-settings) |
| Franka: 중력 · 마찰이 보상된 토크 명령 | [Franka Control Interface Overview](https://frankarobotics.github.io/docs/overview.html) |
| ABB: LoadIdentify | [OmniCore 운영 설명서 6.9.6 (ManualsLib 사본)](https://www.manualslib.com/manual/2131954/Abb-Omnicore.html?page=153) |
| FANUC: Payload Identification | [Payload Identification](https://www.fanucamerica.com/products/software/robot/payload-identification) |
| KUKA: 무게 균형 장치 | [US20110072930A1 Industrial Robot With A Weight Counterbalance System](https://patents.google.com/patent/US20110072930A1/en) |

- 2026년 11월에 열어 본 문서임. 문장을 직접 대조한 것만 적었음.

## 14. 뒤 강의에서 쓰는 방법

### 달라지는 것

| | 강의 39 (`tune_pl2m`) | 이 강의 (`prepare_pl2m` + `GravityCompensation`) |
|---|---|---|
| 팔 링크의 중력 | 끔 | 켬 |
| 손의 처짐 | 없음 | 0.1 mm 이하 |
| 바닥이 받치는 힘 | 776 N | 894 N |
| 물리 스텝마다 하는 일 | 없음 | g(q) 를 읽어 관절에 더함 |

- 뒤 강의는 이 강의의 방법을 씀. 원본과 같은 방법이고, 팔의 무게가 베이스에 실림.

### 코드

```python
from pl2m_gravity import GravityCompensation, prepare_pl2m

robot = import_pl2m(stage, find_urdf(DEFAULT_URDF))
prepare_pl2m(stage)
sim = Sim(app)
sim.play()
sim.run(1.0)
compensation = GravityCompensation()
```

- ROS 2 로 관절을 움직이는 그래프와 함께 써도 되는지는 아직 확인하지 않았음. 다음 강의에서 확인함.

## 15. 해 볼 것

### 직접 바꿔 보기

- `REACH` 에 자세를 하나 더 넣고 `--test formula` 로 수식의 값과 PhysX 의 값이 맞는지 보기.
- `test_compare` 에서 보상을 넣는 팔을 `RIGHT_ARM` 으로 바꿔, 두 그래프의 선이 서로 바뀌는지 보기.
- `STIFF_KP` 를 5000 으로 올리고 `--test sag` 의 셋째 줄이 어떻게 바뀌는지 보기.
- `SOFT_KP` 를 20 으로 낮추고 시연을 돌려, 보상이 없는 팔이 어디까지 내려가는지 보기.

## 16. 정리

### 기억할 것

- 중력이 관절에 만드는 토크 = 뒤에 달린 링크마다 무게 × 수평 거리를 더한 것. 자세의 함수 g(q) 임.
- position drive 만으로 버티면 중력 토크 ÷ kp 만큼 처짐. 솔버 반복이 모자라면 더 처짐.
- 중력 보상 = drive 에 g(q) 를 더하는 것. 버티는 토크는 그대로이고, drive 대신 보상이 냄. 손의 처짐이 15.8 mm 에서 0.1 mm 가 됨.
- 바닥에 고정되지 않은 로봇은 값의 앞 6칸이 root 임. 관절 값은 그 뒤에 있음.
- 중력을 끄는 것은 보상이 아님. 팔의 무게 118 N 이 없어지고, 팔을 뻗어도 베이스가 모름.

### 한계

- 보상은 모델의 질량으로 계산함. 손에 든 물체의 무게는 들어 있지 않음. 물체를 든 채의 처짐은 뒤 강의에서 봄.
- 중력을 끈 경우에도 0.1° 안팎의 오차가 남음. 반복 횟수를 늘리면 줄어드는 것은 보았지만 원인을 따로 가려내지는 않았음.
- 한 가지 속도(1.5초에 90°)로만 움직여 봤음. 더 빠른 동작에서 C 항이 필요한지는 재지 않았음.
- 평평한 바닥에서, 물리 솔버 기본값(TGS) · 물리 주기 기본값(60 Hz)으로 잰 결과임. 실물 로봇의 값과 비교하지 않았음.
- 강의 PC 한 대(Isaac Sim 5.1)에서 확인한 결과임.
