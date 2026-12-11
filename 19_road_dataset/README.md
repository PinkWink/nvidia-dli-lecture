# 19. 도로 인식 데이터 모으기: 카메라 영상과 label 마스크 — 명령 모음

- Pinky Pro 가 카메라로 도로를 알아보게 하려면 먼저 학습 데이터가 필요함. 핑크시티 곳곳에서 카메라 영상과 "어디가 도로인지" label 을 함께 자동으로 모음. [18. 핑크시티 자율주행](../18_pinky_nav2/README.md) 다음 내용임.

## 1. 준비

- 강의 11 의 준비(`bash 11_pinky_import/prepare_pinky.sh`)가 되어 있어야 함. ROS 2 는 쓰지 않음.

```bash
cd ~/nvidia-dli-lecture
git pull
```

## 2. 시험 삼아 20장

```bash
~/isaacsim/python.sh 19_road_dataset/collect_dataset.py --count 20 --out work/road_dataset_test
```

- `work/road_dataset_test/preview/` 의 그림을 열어 영상과 label 이 맞는지 봄.

## 3. 400장 모으기

```bash
~/isaacsim/python.sh 19_road_dataset/collect_dataset.py
```

```text
핑크시티에서 400장을 모읍니다 → /home/사용자/nvidia-dli-lecture/work/road_dataset
  50 / 400
  ...
  400 / 400
저장: 영상 400장, 학습용 360 · 검증용 40
class 별 픽셀 비율:
  0 그 밖 (건물 · 벽 · 하늘)       41.1 %
  1 보도 · 공원                 13.9 %
  2 도로                      42.8 %
  3 중앙선                      0.9 %
  4 횡단보도 · 정지선               1.3 %
```

- 강의 PC(RTX 5060 Ti)에서 약 1분, 폴더 크기 약 51 MB.

## 만들어지는 것 (`work/road_dataset`)

| 파일 | 내용 |
|---|---|
| `images/000000.png` … | 카메라 영상 (640 × 360, Pinky Pro 카메라와 같은 자리 · 같은 화각) |
| `masks/000000.png` … | label 마스크: 픽셀 값이 class 번호 0 ~ 4 (그냥 열면 거의 검게 보임) |
| `preview/000000.jpg` … | 확인용: 영상, label 을 색으로, 둘을 겹친 것 (처음 24장) |
| `poses.csv` | 장마다 로봇을 둔 위치 · 방향 · 상황(lane / edge / any) |
| `train.txt` · `val.txt` | 학습용 360장 · 검증용 40장의 번호 |

## class 번호

| 번호 | class | 미리보기의 색 |
|---|---|---|
| 0 | 그 밖 (건물 · 벽 · 나무 · 하늘) | 검정 |
| 1 | 보도 · 공원 | 분홍 |
| 2 | 도로 | 회색 |
| 3 | 중앙선 | 노랑 |
| 4 | 횡단보도 · 정지선 | 흰색 |

## 카메라를 두는 자리

| 상황 | 비율 | 위치 | 방향 |
|---|---|---|---|
| lane (정상 주행) | 약 60 % | 도로 중심선에서 좌우 0.15 m 안 | 도로 방향 ± 15° 안팎 |
| edge (벗어나려는 중) | 약 25 % | 좌우 0.26 m 까지 (보도 위 포함) | 도로 방향 ± 45° |
| any (아무 데나 보기) | 약 15 % | 좌우 0.26 m 까지 | 아무 방향 |

- 해의 방향과 밝기도 장마다 바뀜.

## 옵션

| 옵션 | 뜻 |
|---|---|
| `--count N` | 모을 장수 (기본 400) |
| `--out 폴더` | 저장할 폴더 (기본 `work/road_dataset`) |
| `--seed N` | 난수 seed. 같은 값이면 같은 자리들이 뽑힘 (기본 0) |
| `--gui` | 창을 띄워 모으는 모습을 봄 (느려짐) |

## 막힐 때

| 증상 | 해결 |
|---|---|
| URDF 가 없다고 나옴 | `bash 11_pinky_import/prepare_pinky.sh` 를 먼저 실행 |
| masks 의 그림이 까맣게만 보임 | 정상. 픽셀 값이 0 ~ 4 라서 그러함. `preview/` 의 그림으로 확인 |
| 더 많이 모으고 싶음 | `--count 1000`. 다른 자리들을 원하면 `--seed 1` |

## 코드 읽기 (19-1)

- 영상 19-1 의 내용을 글로 옮긴 것임. 주제: "label 은 **사람이 칠하지 않는다**"
- 읽는 파일: `19_road_dataset/collect_dataset.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### `sample_pose()` 로봇을 둘 자리 하나

- `19_road_dataset/collect_dataset.py` 83 ~ 93번 줄

```python
83      x, y, heading = lines[rng.integers(len(lines))]
84      if rng.random() < 0.5:
85          heading += math.pi                                   # 반대 방향으로도 달린다
86      kind = rng.random()
87      if kind < 0.6:           # 차로 안에서 정상 주행: 중심선에서 좌우 0.15 m 안, 방향 오차 ±15°
88          offset, yaw, name = rng.uniform(-0.15, 0.15), heading + math.radians(rng.normal(0.0, 15.0)), "lane"
89      elif kind < 0.85:        # 길을 벗어나려는 상황: 좌우 0.26 m 까지(보도 위 포함), 방향 오차 ±45°
90          offset, yaw, name = rng.uniform(-0.26, 0.26), heading + math.radians(rng.uniform(-45.0, 45.0)), "edge"
91      else:                    # 아무 방향이나 보기
92          offset, yaw, name = rng.uniform(-0.26, 0.26), rng.uniform(-math.pi, math.pi), "any"
93      return x - offset * math.sin(heading), y + offset * math.cos(heading), yaw, name
```

- 83 ~ 85번 줄: 도로 **중심선** 위의 한 점을 뽑고, 절반은 반대 방향을 보게 함
- 87 ~ 88번 줄: `60 %` 는 정상 주행 — 중심선에서 좌우 0.15 m 안, 방향은 길 방향에서 조금만 틀어짐
    - 하늘색 **253장**
- 89 ~ 92번 줄: `25 %` 는 길을 벗어나려는 상황 (보도 위 포함, ±45도), `15 %` 는 아무 방향
    - 노랑 **84장** · 흰색 **63장**
- 86 ~ 92번 줄: **주의** — 잘 달릴 때의 영상만 모으면 안 됨
    - 길에서 벗어났을 때의 모습을 본 적이 없으면, 정작 그때 도로를 못 알아봄
    - 일부러 틀어진 자리 · 방향을 섞어 넣는 이유

### `camera_mount()` 로봇 카메라와 같은 카메라

- `19_road_dataset/collect_dataset.py` 98 ~ 108번 줄

```python
 98      import_pinky(stage, find_urdf(DEFAULT_URDF), height=0.0)
 99      robot_camera = UsdGeom.Camera(add_camera(stage))
100      for _ in range(5):
101          app.update()
102      robot_to_world = omni.usd.get_world_transform_matrix(stage.GetPrimAtPath(ROBOT))
103      mount = omni.usd.get_world_transform_matrix(robot_camera.GetPrim()) * robot_to_world.GetInverse()
104      camera = UsdGeom.Camera.Define(stage, FREE_CAMERA)
105      for name in ("HorizontalAperture", "VerticalAperture", "FocalLength", "ClippingRange"):
106          getattr(camera, f"Create{name}Attr")(getattr(robot_camera, f"Get{name}Attr")().Get())
107      op = camera.AddTransformOp()
108      stage.RemovePrim(ROBOT)                                  # 로봇은 치운다 (카메라만 순간 이동시키며 찍는다)
```

- 98 ~ 103번 줄: Pinky Pro 를 잠깐 올려 — **로봇 기준의 카메라 자리** 를 읽어 둠 (mount)
- 104 ~ 106번 줄: 같은 camera intrinsics(화각)로 **자유 카메라** 를 하나 만들고
- 108번 줄: 로봇은 치움 — 카메라만 여기저기 옮겨 가며 찍기 위해서
- 103 ~ 106번 줄: **주의** — 학습 영상은 실제 로봇이 보는 영상과 **같은 자리 · 같은 화각 · 같은 크기** 여야 함
    - 달라지면 학습할 때와 달릴 때 도로가 다르게 보임
    - 크기 640 × 360 도 14-1 의 /camera/image_raw 와 같음

### 한 장 찍기

- `19_road_dataset/collect_dataset.py` 167 ~ 176번 줄

```python
167          x, y, yaw, kind = sample_pose(rng, lines)
168          robot = Gf.Matrix4d().SetRotate(Gf.Rotation(Gf.Vec3d(0, 0, 1), math.degrees(yaw))) * Gf.Matrix4d().SetTranslate(Gf.Vec3d(x, y, 0.0))
169          camera_to_world = mount * robot
170          camera_op.Set(camera_to_world)
171          sun = (rng.uniform(15.0, 60.0), rng.uniform(-40.0, 40.0), rng.uniform(0.0, 360.0))     # 해의 방향 · 밝기를 장마다 바꾼다
172          light_rotate.Set(Gf.Vec3f(sun[0], sun[1], 0.0))
173          light.GetIntensityAttr().Set(float(rng.uniform(900.0, 2200.0)))
174          for _ in range(12):                                  # 새 자리의 그림이 또렷해질 때까지 몇 프레임 기다린다
175              app.update()
176          image, depth = np.asarray(rgb.get_data()), np.asarray(distance.get_data())
```

- 167 ~ 170번 줄: 뽑은 자리로 카메라를 **순간 이동** — 로봇을 몰고 가지 않으므로 400장이 약 1분
- 171 ~ 173번 줄: 장마다 **해의 방향과 밝기** 를 바꿈
    - 그림자와 밝기가 달라져도 도로를 알아보게 하려는 것
- 174 ~ 175번 줄: **주의** — 카메라를 옮긴 뒤 **몇 프레임 기다렸다가** 받음
    - 옮긴 직후의 그림은 아직 덜 rendering 된 상태일 수 있음
- 176번 줄: 받는 것은 둘 — `image` (영상)와 `depth` (픽셀마다 카메라 앞쪽으로의 거리)

### `make_mask()` 거리 → label

- `19_road_dataset/collect_dataset.py` 122 ~ 130번 줄

```python
122      d = np.where(np.isfinite(depth), depth, 0.0)
123      points = np.stack([rays[0] * d, rays[1] * d, -d, np.ones_like(d)], axis=-1)       # 카메라 좌표의 점
124      world = points @ np.array(camera_to_world)                                       # 월드 좌표 (USD 는 행 벡터 × 행렬)
125      x, y, z = world[..., 0], world[..., 1], world[..., 2]
126      n = labels.shape[0]
127      col = np.clip(((x + pink_city.HALF) * pink_city.PX_PER_M).astype(int), 0, n - 1)
128      row = np.clip(((pink_city.HALF - y) * pink_city.PX_PER_M).astype(int), 0, n - 1)
129      ground = np.isfinite(depth) & (np.abs(z) < 0.01) & (np.abs(x) < pink_city.HALF) & (np.abs(y) < pink_city.HALF)
130      return np.where(ground, labels[row, col], pink_city.LABEL_OTHER).astype(np.uint8)
```

- 123 ~ 124번 줄: 픽셀마다 **보는 방향 × 거리** = 그 픽셀이 본 점. 카메라 위치를 곱해 **도시 좌표** 로 바꿈
- 127 ~ 128번 줄: 그 점의 (x, y) 를 바닥 label 마스크의 **열 · 행** 으로 — 16-1 의 px() 와 같은 식
    - (HALF - y) 로 y 를 뒤집는 것도 똑같음
- 129번 줄: **바닥인지** 판정 — 높이 z 가 0.01 m 안이고, 도시 안쪽일 때만
    - 건물 · 벽 · 나무 · 하늘은 z 가 0 이 아니라 걸러짐
- 130번 줄: 바닥이면 지도에서 class 를 읽고, 아니면 **0 (그 밖)** → label 한 장 완성
- 127 ~ 130번 줄: **주의** — 이 방법은 **시뮬레이터라서** 가능함: 거리와 카메라 위치를 정확히 알기 때문
    - 실물 카메라 영상에는 이런 label 이 없어 사람이 칠해야 함

### 저장 — 학습용 · 검증용

- `19_road_dataset/collect_dataset.py` 196 ~ 200번 줄

```python
196      order = rng.permutation(saved)
197      n_val = max(1, saved // 10)
198      for filename, indices in (("val.txt", order[:n_val]), ("train.txt", order[n_val:])):
199          with open(os.path.join(out, filename), "w") as f:
200              f.write("\n".join(f"{i:06d}" for i in sorted(indices)) + "\n")
```

- 196 ~ 200번 줄: 다 모으면 순서를 섞어 `9 : 1` 로 나눔 — 학습용 360장 · 검증용 40장
    - 검증용은 학습에 쓰지 않고, 모델이 처음 보는 장면에서도 맞는지 확인하는 데 씀
- **주의** — class 가 고르지 않음: 중앙선 `0.9 %` · 횡단보도 `1.3 %`
    - 그대로 학습하면 적은 class 를 무시하기 쉬움 → 강의 20 의 train.py 가 가중치로 바로잡음

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 자리 뽑기 | 정상 60 % · 벗어나려는 25 % · 아무 방향 15 % | 잘 달릴 때의 영상만 모으면 안 됨 |
| 카메라 | 로봇 카메라와 같은 자리 · 화각 · 크기 | 순간 이동하며 찍음.  빛도 장마다 바꿈 |
| 기다리기 | 옮긴 뒤 몇 프레임 뒤에 받음 | 직후의 그림은 덜 rendering 되어 있을 수 있음 |
| label | 거리 → 바닥 좌표 → 바닥 label 마스크 | 시뮬레이터라서 가능.  16-1 의 px() 와 같은 식 |
| 나누기 | 학습 9 : 검증 1 | 중앙선 · 횡단보도는 1 % 안팎 → 20-1 의 가중치 |
