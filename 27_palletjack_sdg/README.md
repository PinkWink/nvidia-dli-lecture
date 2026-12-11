# 27. 합성 데이터 만들기: Replicator 로 창고의 팔레트잭 데이터셋 — 명령 모음

- 영상에서 입력하는 터미널 명령과 기대 출력을 순서대로 모았음. [26. HIL 흉내 내기](../26_hil/README.md) 다음 내용임.

| 파일 |
|---|
| [make_dataset.py](make_dataset.py) |

## 1. 합성 데이터 (SDG)

### 왜 만드나

- 물체 탐지 모델을 학습하려면 "영상 + 물체를 둘러싼 bounding box"가 수백 ~ 수천 장 필요함. 실제 창고에서 사진을 찍고 사람이 bounding box 를 그리는 일은 오래 걸림.
- 시뮬레이터는 어느 픽셀이 어느 물체인지 이미 앎. 그래서 영상과 label 을 함께 내놓을 수 있음. 이것이 합성 데이터 생성(Synthetic Data Generation)임.
- 어두운 조명이나 물건에 가려진 장면처럼, 실제로는 모으기 어려운 상황도 원하는 만큼 만들 수 있음.

### 네 단계

### Domain Randomization

- 장마다 조건을 바꾸는 것을 **Domain Randomization**이라 함.
- 조명과 자리가 늘 같으면 모델은 "그 조명의 그 자리"를 외움. 조건을 계속 바꾸면 팔레트잭의 모양 자체를 배움.
- 이 강의에서 바꾸는 것: 카메라 자리, 팔레트잭의 자리 · 방향 · 색, distractor, 천장 조명.

### 강의 19 와의 차이

| | 강의 19 (도로 마스크) | 강의 27 (팔레트잭 bounding box) |
|---|---|---|
| label | 픽셀마다 도로 class | 팔레트잭마다 bounding box 하나 |
| label 을 만든 방법 | 거리 영상과 바닥 지도로 직접 계산 | Replicator 가 label 을 보고 만듦 |
| 장마다 바꾼 것 | 카메라 자리, 해 | 카메라, 팔레트잭, distractor, 조명 |
| 저장 | 직접 PNG 로 | Replicator 의 Writer (KITTI 형식) |

### NVIDIA 예제와의 관계

- 이 강의의 구성은 NVIDIA 가 공개한 예제 [synthetic_data_generation_training_workflow](https://github.com/NVIDIA-AI-IOT/synthetic_data_generation_training_workflow) 를 따름. 창고, 팔레트잭 3종, distractor, KITTI 형식이 같음.
- 그 예제의 코드는 Isaac Sim 4.x 의 이름을 씀. 이 강의의 `make_dataset.py` 는 같은 구성을 Isaac Sim 5.1 의 이름으로 짧게 다시 쓴 것임.
- 예제는 5,000장을 만듦. 이 강의는 600장으로 줄였음.

## 2. 실행

### distractor 가 있는 창고 500장

```bash
cd ~/nvidia-dli-lecture
git pull
~/isaacsim/python.sh 27_palletjack_sdg/make_dataset.py
```

```text
창고에서 500장을 만듭니다 → /home/내이름/nvidia-dli-lecture/work/palletjack_dataset/warehouse
저장: 영상 500장, 팔레트잭 bounding box 1476개, 52초
  팔레트잭이 0대 보이는 영상: 57장
  팔레트잭이 1대 보이는 영상: 61장
  팔레트잭이 2대 보이는 영상: 82장
  팔레트잭이 3대 보이는 영상: 99장
  팔레트잭이 4대 보이는 영상: 86장
  팔레트잭이 5대 보이는 영상: 80장
  팔레트잭이 6대 보이는 영상: 35장
```

- 강의 PC(RTX 5060 Ti): Isaac Sim 이 켜지는 시간을 포함해 1분, 폴더 크기 345 MB.
- bounding box 수와 장수는 같은 seed 여도 강의 PC 에서 실행할 때마다 조금씩 달랐음 (세 번 실행: 1,411 · 1,430 · 1,476개). 아래 100장은 두 번 모두 290개였음.
- 처음 실행은 준비 시간이 더 걸림 (강의 PC 에서 156초).
- 창고와 팔레트잭 모델은 NVIDIA 서버에서 받아 옴. 처음 실행할 때는 내려받는 시간이 더 걸림. 강의 PC 는 이미 받아 둔 상태에서 잰 시간임.
- 팔레트잭이 한 대도 없는 영상 57장도 필요함. "없을 때는 없다고 답하기"를 배움.

### distractor 가 없는 창고 100장

```bash
~/isaacsim/python.sh 27_palletjack_sdg/make_dataset.py --count 100 --plain --seed 1 \
    --out work/palletjack_dataset/plain
```

```text
창고에서 100장을 만듭니다 → /home/내이름/nvidia-dli-lecture/work/palletjack_dataset/plain
저장: 영상 100장, 팔레트잭 bounding box 290개, 18초
```

- `--plain` 은 distractor 를 놓지 않음. `--seed 1` 은 무작위 seed 를 바꿔 500장과 다른 장면이 나오게 함.
- 다음 강의에서 이 100장만으로 학습한 모델과 600장 모두로 학습한 모델을 비교함.

### 창을 띄워 보기

```bash
~/isaacsim/python.sh 27_palletjack_sdg/make_dataset.py --count 120 --gui --out work/palletjack_dataset/test
```

- 화면이 빠르게 바뀜. 장마다 카메라 · 팔레트잭 · distractor · 조명을 새로 뽑는 모습임. 다 만들면 창이 저절로 닫힘.
- 흰색 · 파란색 수레가 팔레트잭이고, 통 · 상자 · 고깔 · 표지판이 distractor 임.
- 확인용이므로 끝나면 `work/palletjack_dataset/test` 폴더는 지워도 됨.

## 3. 결과 보기

### 폴더

```bash
ls work/palletjack_dataset/warehouse work/palletjack_dataset/warehouse/Camera
```

```text
work/palletjack_dataset/warehouse:
Camera  metadata.txt

work/palletjack_dataset/warehouse/Camera:
depth  instance_segmentation  object_detection  rgb  semantic  semantic_segmentation
```

| 폴더 | 내용 |
|---|---|
| `rgb/N.png` | 학습에 쓸 영상 (960 × 544) |
| `object_detection/N.txt` | bounding box label. 영상 한 장에 파일 하나 |
| 나머지 | KittiWriter 가 함께 저장하는 것. 이 강의에서는 쓰지 않음 |

### label 파일 한 개

```bash
grep palletjack work/palletjack_dataset/warehouse/Camera/object_detection/3.txt
```

```text
palletjack 0.00 1 0.00 378 80 540 243 0.00 0.00 0.00 0.00 0.00 0.00 0.00
palletjack 0.00 0 0.00 156 450 253 543 0.00 0.00 0.00 0.00 0.00 0.00 0.00
palletjack 0.00 0 0.00 474 48 613 163 0.00 0.00 0.00 0.00 0.00 0.00 0.00
```

- KITTI 형식임. 맨 앞이 이름, 다섯 번째부터 네 숫자가 bounding box 의 왼쪽 위 (x1, y1) 와 오른쪽 아래 (x2, y2) 픽셀임. 나머지는 이 강의에서 쓰지 않음.
- `grep` 을 빼고 파일을 열면 `pillar`, `wall`, `floor` 같은 줄도 있음. 창고 모델에 원래 붙어 있던 label 임. 다음 강의에서 `palletjack` 만 남김.

### bounding box 를 그려 본 그림

- 위 파일의 bounding box 세 개를 3번 영상에 그린 것임.

### 여덟 장

- 밝은 장면, 어두운 장면, 색이 낀 조명이 섞여 있음. 팔레트잭의 색도 장마다 다름.
- 일부만 보이는 팔레트잭에도 bounding box 가 있음.

## 4. 코드 읽기

- `27_palletjack_sdg/make_dataset.py` 의 중요한 부분임.

### ① 장면과 label

```python
omni.usd.get_context().open_stage(WAREHOUSE)

jacks = rep.create.group([rep.create.from_usd(path, semantics=[("class", "palletjack")], count=2) for path in PALLETJACKS])
props = None if args.plain else rep.create.group([rep.create.from_usd(path, count=2) for path in DISTRACTORS])
camera = rep.create.camera(clipping_range=(0.1, 1000000))
```

- 창고를 열고, 팔레트잭 3종을 2대씩 놓음. `semantics=[("class", "palletjack")]` 이 **label**임. label 파일의 `palletjack` 이 여기서 옴.
- distractor 10종은 label 없이 2개씩 놓음. 모델은 이것들을 "팔레트잭이 아닌 것"으로 배움.

### ② 장마다 바꿀 것

```python
with rep.trigger.on_frame(num_frames=args.count):
    with camera:
        rep.modify.pose(position=rep.distribution.uniform((-9.0, -11.0, 0.5), (7.0, 15.0, 4.0)), look_at=(0, 0, 0))
    with jacks:
        rep.modify.pose(position=rep.distribution.uniform(AREA_LOW, AREA_HIGH),
                        rotation=rep.distribution.uniform((0, 0, 0), (0, 0, 360)), scale=0.01)
    with rep.get.prims(path_pattern="SteerAxles"):
        rep.randomizer.color(colors=rep.distribution.uniform((0, 0, 0), (1, 1, 1)))
    with rep.get.prims(path_pattern="RectLight"):
        rep.modify.attribute("color", rep.distribution.uniform((0.3, 0.3, 0.3), (1, 1, 1)))
        rep.modify.attribute("intensity", rep.distribution.uniform(3000.0, 25000.0))
        rep.modify.visibility(rep.distribution.choice([True, True, False]))
```

- `rep.trigger.on_frame` 안에 적은 것은 **장마다** 새로 뽑힘.
- `rep.distribution.uniform(낮은 값, 높은 값)` 은 그 사이에서 고르게 뽑음.
- 카메라는 창고 안 아무 곳에나 놓이고 늘 가운데 `(0, 0, 0)` 를 봄. 높이는 0.5 ~ 4 m 임.
- 팔레트잭 모델은 cm 단위로 만들어져 있어 `scale=0.01` 로 줄임.
- 천장 조명은 색과 밝기를 바꾸고, 셋 중 하나꼴로 끔.

### ③ 저장과 실행

```python
writer = rep.WriterRegistry.get("KittiWriter")
writer.initialize(output_dir=str(OUT), omit_semantic_type=True)
writer.attach(rep.create.render_product(camera, (args.width, args.height)))
rep.orchestrator.run_until_complete(num_frames=args.count)
```

- `KittiWriter` 가 영상과 bounding box label 을 저장함. `render_product` 는 "이 카메라를 이 크기로 rendering 한 결과"임.
- `run_until_complete` 가 정한 장수만큼 "바꾸기 → rendering → 저장"을 되풀이함.

## 5. 정리

- **합성 데이터**: 시뮬레이터가 영상과 label 을 함께 만듦. 사람이 bounding box 를 그리지 않음.
- **Replicator**: label 을 붙이고, 장마다 바꿀 것을 정하고, Writer 를 붙여 실행함.
- **Domain Randomization**: 카메라 · 물체 · distractor · 조명을 장마다 바꿔, 모델이 한 가지 조건만 외우지 않게 함.
- 만든 것: distractor 가 있는 500장(bounding box 1,476개)과 없는 100장(bounding box 290개).

### 한계

- 600장은 적은 양임. NVIDIA 예제는 5,000장을 만들고, 바닥과 벽의 재질도 바꿈. 이 강의는 재질을 바꾸지 않음.
- 조명 밝기의 범위(3,000 ~ 25,000)는 결과 그림을 보며 정한 값임. 너무 높이면 영상이 하얗게 날아감.

### 다음 강의

- 이 데이터로 YOLO 를 학습하고, 실제 창고 사진으로 시험함.

## 코드 읽기 (27-1)

- 영상 27-1 의 내용을 글로 옮긴 것임. 주제: "**무엇을 바꿀지** 만 적으면 장마다 새로 뽑힌다"
- 읽는 파일: `27_palletjack_sdg/make_dataset.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### 1. 장면 — 창고 열기

- `27_palletjack_sdg/make_dataset.py` 56 ~ 57 · 60 ~ 64번 줄

```python
56  rep.set_global_seed(args.seed)
57  rep.settings.carb_settings("/omni/replicator/RTSubframes", 4)      # 물체를 옮긴 뒤 남는 잔상을 줄인다
    ⋮
60  omni.usd.get_context().open_stage(WAREHOUSE)
61  while omni.usd.get_context().get_stage_loading_status()[2] > 0:
62      app.update()
63  for _ in range(50):
64      app.update()
```

- 56번 줄: `set_global_seed` — 무작위의 seed. 같은 값이면 같은 순서로 뽑힘 (--seed 로 바꿈)
- 60 ~ 64번 줄: **주의** — 창고를 연 뒤 **다 불러올 때까지** 기다림 (get_stage_loading_status)
    - 큰 장면은 열자마자 쓰면 아직 덜 들어온 상태일 수 있음
- 57번 줄: `RTSubframes 4` — 한 장을 저장하기 전에 네 번 더 rendering 함
    - 물체를 순간 이동시킨 직후의 잔상을 줄임 (19-1 의 '몇 프레임 기다리기' 와 같은 이유)

### 2. 물체 — label 붙이기

- `27_palletjack_sdg/make_dataset.py` 66 ~ 69번 줄

```python
66  # 2. 물체: 팔레트잭 3종 x 2대 (label 이름 palletjack), distractor 10종 x 2개 (label 없음), 카메라
67  jacks = rep.create.group([rep.create.from_usd(path, semantics=[("class", "palletjack")], count=2) for path in PALLETJACKS])
68  props = None if args.plain else rep.create.group([rep.create.from_usd(path, count=2) for path in DISTRACTORS])
69  camera = rep.create.camera(clipping_range=(0.1, 1000000))
```

- 67번 줄: 팔레트잭 3종을 2대씩 = 6대. `semantics=[("class", "palletjack")]` 이 **label**
    - 이 label 이 붙은 물체만 label 파일에 palletjack 으로 적힘
- 68번 줄: distractor 10종을 2개씩 = 20개. 여기서는 label 을 붙이지 않음 (--plain 이면 아예 안 놓음)
- 67 ~ 68번 줄: **주의** — distractor 를 넣는 이유: 팔레트잭 **아닌 것** 도 함께 보여 줘야 구별을 배움
    - 팔레트잭만 있는 영상으로 배우면 비슷한 물체를 모두 팔레트잭이라고 답하기 쉬움

### 3. 장마다 무작위로 바꿀 것

- `27_palletjack_sdg/make_dataset.py` 72 ~ 79번 줄

```python
72  with rep.trigger.on_frame(num_frames=args.count):
73      with camera:                                        # 카메라 위치. 항상 창고 가운데를 본다
74          rep.modify.pose(position=rep.distribution.uniform((-9.0, -11.0, 0.5), (7.0, 15.0, 4.0)), look_at=(0, 0, 0))
75      with jacks:                                         # 팔레트잭 위치와 방향. 모델이 cm 단위라 0.01 배
76          rep.modify.pose(position=rep.distribution.uniform(AREA_LOW, AREA_HIGH),
77                          rotation=rep.distribution.uniform((0, 0, 0), (0, 0, 360)), scale=0.01)
78      with rep.get.prims(path_pattern="SteerAxles"):      # 팔레트잭 몸통 색
79          rep.randomizer.color(colors=rep.distribution.uniform((0, 0, 0), (1, 1, 1)))
```

- 72번 줄: `rep.trigger.on_frame` — 이 안에 적은 것은 **장마다 새로** 뽑힘. 반복문이 아니라 규칙을 적음
- 73 ~ 74번 줄: 카메라 — 위치는 정한 범위에서 고르게 뽑고(`uniform`), 항상 창고 가운데를 봄(`look_at`)
- 75 ~ 77번 줄: 팔레트잭 — 바닥 범위 안의 위치, 0 ~ 360도의 방향
    - **주의** — `scale=0.01` : 이 모델은 cm 단위로 만들어져 있어 100분의 1 로 줄여야 제 크기
    - 빼먹으면 팔레트잭이 100배 크기로 놓임
- 78 ~ 79번 줄: 팔레트잭 몸통의 색도 장마다 바꿈 — 색에 기대지 않고 **모양** 으로 알아보게

### 3. distractor 와 조명

- `27_palletjack_sdg/make_dataset.py` 80 ~ 88번 줄

```python
80      if props is not None:
81          with props:                                     # distractor 위치 · 방향 · 크기
82              rep.modify.pose(position=rep.distribution.uniform(AREA_LOW, AREA_HIGH),
83                              rotation=rep.distribution.uniform((0, 0, 0), (0, 0, 360)),
84                              scale=rep.distribution.uniform(1.0, 1.5))
85      with rep.get.prims(path_pattern="RectLight"):       # 천장 조명의 색 · 밝기. 셋 중 하나는 끈다
86          rep.modify.attribute("color", rep.distribution.uniform((0.3, 0.3, 0.3), (1, 1, 1)))
87          rep.modify.attribute("intensity", rep.distribution.uniform(3000.0, 25000.0))
88          rep.modify.visibility(rep.distribution.choice([True, True, False]))
```

- 80 ~ 84번 줄: distractor 도 같은 방식 — 위치 · 방향, 그리고 크기 1 ~ 1.5배
- 85 ~ 88번 줄: 천장 조명 — 색 · 밝기를 바꾸고, 셋 중 하나는 끔 (`choice([True, True, False])`)
    - 밝은 곳 · 어두운 곳 어디서나 알아보게 하려는 것
- 85 ~ 88번 줄: **주의** — 바꾸는 범위가 곧 모델이 겪어 본 세상
    - 실제로 만날 조건(거리 · 각도 · 밝기)이 이 범위 안에 들어 있어야 함

### 4. 저장 — 영상과 bounding box label

- `27_palletjack_sdg/make_dataset.py` 91 ~ 96번 줄

```python
91  writer = rep.WriterRegistry.get("KittiWriter")
92  writer.initialize(output_dir=str(OUT), omit_semantic_type=True)
93  writer.attach(rep.create.render_product(camera, (args.width, args.height)))
94  print(f"창고에서 {args.count}장을 만듭니다 → {OUT}", flush=True)
95  rep.orchestrator.run_until_complete(num_frames=args.count)
96  rep.BackendDispatch.wait_until_done()
```

- 91 ~ 92번 줄: `KittiWriter` — 영상(rgb)과 bounding box label(object_detection)을 KITTI 형식으로 저장
    - label 한 줄 = 이름 + bounding box 의 네 모서리 예: `palletjack 523 133 619 218`
- 93번 줄: `render_product` — 이 카메라를 960 × 544 로 rendering 해서 writer 에 연결
- 95 ~ 96번 줄: `run_until_complete` — 정한 장수만큼 '바꾸기 → rendering → 저장' 을 되풀이
    - `wait_until_done` — 파일이 다 써질 때까지 기다린 다음에야 끝냄
    - 저장은 뒤에서 따로 돌기 때문에 기다리지 않으면 마지막 몇 장이 빠짐

### 5. 만든 것 세기

- `27_palletjack_sdg/make_dataset.py` 99 ~ 106번 줄

```python
 99  labels = sorted((OUT / "Camera" / "object_detection").glob("*.txt"))
100  per_image = Counter()
101  for label in labels:
102      per_image[sum(line.startswith("palletjack ") for line in label.read_text().splitlines())] += 1
103  boxes = sum(count * images for count, images in per_image.items())
104  print(f"저장: 영상 {len(labels)}장, 팔레트잭 bounding box {boxes}개, {time.time() - started:.0f}초", flush=True)
105  for count in sorted(per_image):
106      print(f"  팔레트잭이 {count}대 보이는 영상: {per_image[count]}장", flush=True)
```

- 102번 줄: **주의** — label 파일에는 palletjack 말고 **다른 이름** 도 들어 있음 (floor · wall · box · cart …)
    - 창고와 distractor 모델에 원래 붙어 있던 label → 쓸 때 **palletjack 줄만** 골라야 함
    - 지금 데이터의 줄 수: palletjack 1,411 floor 3,762 · wall 3,186 · rack 1,377 …
- 100 ~ 103번 줄: 영상마다 palletjack 줄을 세어 — 몇 대 보이는 영상이 몇 장인지 표로 냄
    - bounding box 모두 **1,411개** (실행마다 조금씩 달라짐 — 강의 27)
- 105 ~ 106번 줄: **주의** — 팔레트잭이 **0대** 인 영상도 있음 (54장) : 카메라가 다른 곳을 봤거나 가려진 것
    - 버리지 않음 — '없다' 고 답해야 하는 영상도 학습에 필요함

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| label | semantics 의 class = palletjack | label 파일에는 다른 이름도 섞여 있음 → palletjack 만 골라 씀 |
| distractor | 팔레트잭 아닌 것도 함께 놓음 | 구별을 배우려면 '아닌 것' 이 필요함 |
| 무작위 | on_frame 안에 규칙을 적음 | 바꾸는 범위 = 모델이 겪어 본 세상 |
| 크기 | scale=0.01 (cm 단위 모델) | 가져온 모델의 단위를 확인 |
| 기다리기 | 장면 불러오기 · 잔상 · 저장 | 덜 된 상태에서 넘어가지 않게 |
