# 28. 합성 데이터로 YOLO 학습: 실제 창고 사진에서 팔레트잭 찾기 — 명령 모음

- 영상에서 입력하는 터미널 명령과 기대 출력을 순서대로 모았음. [27. 합성 데이터 만들기](../27_palletjack_sdg/README.md) 다음 내용임.

| 파일 |
|---|
| [to_yolo.py](to_yolo.py) |

## 1. 준비: YOLO 를 설치할 가상환경

### 가상환경 만들기 (한 번)

```bash
sudo apt install python3-venv
python3 -m venv ~/yolo_venv
~/yolo_venv/bin/pip install ultralytics
~/yolo_venv/bin/python \
    -c "import torch, ultralytics; print(torch.__version__, torch.cuda.is_available(), ultralytics.__version__)"
```

```text
2.15.0+cu132 True 8.4.225
```

- `python3-venv` 는 파이썬이 가상환경을 만들 수 있게 해 주는 우분투 패키지임. 한 번만 필요함(이미 설치되어 있으면 건너뜀).
- **가상환경**은 파이썬 패키지를 따로 담아 두는 폴더임. YOLO(ultralytics)는 자기 버전의 PyTorch 를 설치하므로, Isaac Sim 의 파이썬과 섞이지 않게 따로 둠.
- 가운데의 `True` 가 GPU 를 쓸 수 있다는 뜻임.
- ROS 2 가 설치되어 있으면 `pip` 끝에 ROS 패키지 이름이 적힌 빨간 `ERROR: pip's dependency resolver ...` 줄이 나올 수 있음. 가상환경 밖의 패키지에 대한 내용이므로 무시해도 됨.
- 내려받는 양이 수 GB 임(강의 PC 에서 폴더 크기 6.0 GB). 위 출력은 이 강의에서 설치된 버전임. 나중에 설치하면 더 새 버전이 깔림.

### NVIDIA 예제와의 차이

| | NVIDIA 예제 | 이 강의 |
|---|---|---|
| 모델 | DetectNet_v2 | YOLO11n |
| 도구 | TAO Toolkit (Docker) | 파이썬 패키지 `ultralytics` |
| 데이터 | 5,000장 | 600장 |
| 실제 사진 시험 | LOCO 의 팔레트잭 사진 | 같음 |

- "미리 학습된 모델을 내 데이터로 다시 학습 → 점수 확인 → 실제 사진으로 시험"의 흐름은 같음. 도구만 설치가 쉬운 것으로 바꿨음.

## 2. 데이터를 YOLO 형식으로

### 600장 모두

```bash
cd ~/nvidia-dli-lecture
git pull
~/yolo_venv/bin/python 28_palletjack_detect/to_yolo.py \
    work/palletjack_dataset/warehouse work/palletjack_dataset/plain
```

```text
영상 600장 (학습 540, 검증 60), 팔레트잭 bounding box 1746개, 팔레트잭이 없는 영상 52장
저장: /home/내이름/nvidia-dli-lecture/work/palletjack_yolo/data.yaml
```

- 10 % 인 60장은 **검증용**으로 떼어 둠. 학습에는 쓰지 않고 점수를 매길 때만 씀.
- 강의 27 에서 센 bounding box 는 1,753개(1,463 + 290)였음. 가로나 세로가 8픽셀보다 작은 bounding box 7개를 버려 1,746개가 되었음. 가진 bounding box 가 모두 버려진 영상은 팔레트잭이 없는 영상으로 세어짐.

### distractor 없는 100장만 (비교용)

```bash
~/yolo_venv/bin/python 28_palletjack_detect/to_yolo.py \
    work/palletjack_dataset/plain --out work/palletjack_yolo_plain
```

```text
영상 100장 (학습 90, 검증 10), 팔레트잭 bounding box 290개, 팔레트잭이 없는 영상 7장
저장: /home/내이름/nvidia-dli-lecture/work/palletjack_yolo_plain/data.yaml
```

### 무엇이 바뀌나

| | KITTI (강의 27 의 결과) | YOLO |
|---|---|---|
| 한 줄 | `palletjack 0.00 0 0.00 x1 y1 x2 y2 ...` | `0 x중심 y중심 너비 높이` |
| 단위 | 픽셀 | 영상 크기로 나눈 0 ~ 1 |
| 물체 이름 | 글자 | 번호 (0 = palletjack) |

```text
0 0.049479 0.222426 0.098958 0.327206
```

- `pillar`, `wall` 같은 다른 이름의 줄은 버림.

### data.yaml

```bash
cat work/palletjack_yolo/data.yaml
```

```text
path: /home/내이름/nvidia-dli-lecture/work/palletjack_yolo
train: images/train
val: images/val
names:
  0: palletjack
```

- YOLO 에게 데이터가 어디 있고 물체 class 가 무엇인지 알려 주는 파일임.

## 3. 학습

### 600장 모델

```bash
cd ~/nvidia-dli-lecture/work
~/yolo_venv/bin/yolo detect train model=yolo11n.pt data=$PWD/palletjack_yolo/data.yaml epochs=40 imgsz=640 \
    batch=16 project=$PWD/palletjack_runs name=all
```

```text
YOLO11n summary (fused): 101 layers, 2,597,051 parameters, 0 gradients, 6.4 GFLOPs
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95)
                   all         60        153      0.923      0.882       0.93      0.812
Speed: 0.1ms preprocess, 2.7ms inference, 0.0ms loss, 0.2ms postprocess per image
Results saved to /home/내이름/nvidia-dli-lecture/work/palletjack_runs/all
```

- `yolo11n.pt` 는 일상 물체 80종으로 미리 학습된 가장 작은 YOLO 임. 처음 실행할 때 저절로 받음. 이것을 팔레트잭 class 하나로 다시 학습시킴(미세 조정).
- `epochs=40` 은 540장을 40번 되풀이해 본다는 뜻임.
- `project` 는 `$PWD` 를 붙여 전체 경로로 줌. 그래야 결과가 `work/palletjack_runs` 에 저장됨.
- 강의 PC: 1분 27초. 결과 모델은 `palletjack_runs/all/weights/best.pt` (5.5 MB).

### 100장 모델

```bash
~/yolo_venv/bin/yolo detect train model=yolo11n.pt data=$PWD/palletjack_yolo_plain/data.yaml epochs=40 imgsz=640 batch=16 project=$PWD/palletjack_runs name=plain
```

- 강의 PC: 28초. 결과 모델은 `palletjack_runs/plain/weights/best.pt`.

### 학습 곡선 (600장 모델)

- `palletjack_runs/all/results.png` 임. 위 줄이 학습용, 아래 줄이 검증용의 오차이고, 오른쪽 네 칸이 점수임. 오차는 내려가고 점수는 올라감.

## 4. 점수: 같은 검증 영상으로 두 모델 비교

### 검증 명령

```bash
~/yolo_venv/bin/yolo detect val model=palletjack_runs/plain/weights/best.pt \
    data=$PWD/palletjack_yolo/data.yaml project=$PWD/palletjack_runs name=val_plain
~/yolo_venv/bin/yolo detect val model=palletjack_runs/all/weights/best.pt \
    data=$PWD/palletjack_yolo/data.yaml project=$PWD/palletjack_runs name=val_all
```

```text
                   all         60        153      0.626      0.556       0.64      0.461
```

```text
                   all         60        153      0.924      0.882      0.932      0.814
```

- 두 모델 모두 **600장 쪽의 검증 영상 60장**(팔레트잭 153대)으로 점수를 매김. distractor 가 있는 장면이 섞여 있음.

### 점수 읽기

| 학습 데이터 | P (정밀도) | R (재현율) | mAP50 | mAP50-95 |
|---|---|---|---|---|
| distractor 없는 100장 | 0.626 | 0.556 | 0.640 | 0.461 |
| 600장 모두 | 0.924 | 0.882 | 0.932 | 0.814 |

- **P (정밀도)**: 팔레트잭이라고 답한 것 중 진짜 팔레트잭인 비율.
- **R (재현율)**: 진짜 팔레트잭 중 찾아낸 비율.
- **mAP50**: bounding box 가 label 과 절반 이상 겹치면 맞은 것으로 칠 때의 종합 점수. **mAP50-95** 는 더 정확히 겹쳐야 맞은 것으로 침.
- 100장 모델은 팔레트잭의 절반 남짓만 찾음(R 0.556). 두 모델은 장수(100 / 600)와 distractor 유무가 함께 다름. 그래서 이 차이가 distractor 때문인지 장수 때문인지는 이 실험만으로 가를 수 없음.

### 검증 영상에 그린 예측 (600장 모델)

- `palletjack_runs/all/val_batch0_pred.jpg` 임. bounding box 옆의 숫자는 confidence(0 ~ 1)임.

## 5. 실제 창고 사진으로 시험

### 사진 받기

```bash
git clone --depth 1 https://github.com/NVIDIA-AI-IOT/synthetic_data_generation_training_workflow.git sdg_workflow
ls sdg_workflow/images/loco_palletjacks | wc -l
```

```text
42
```

- NVIDIA 예제 저장소에 실제 물류 창고 사진 42장이 들어 있음. 공개 데이터셋 LOCO 에서 팔레트잭이 찍힌 사진을 고른 것임. 받는 양은 46 MB 임.

### 두 모델로 찾기

```bash
~/yolo_venv/bin/yolo detect predict model=palletjack_runs/plain/weights/best.pt \
    source=sdg_workflow/images/loco_palletjacks conf=0.4 project=$PWD/palletjack_runs name=loco_plain
~/yolo_venv/bin/yolo detect predict model=palletjack_runs/all/weights/best.pt \
    source=sdg_workflow/images/loco_palletjacks conf=0.4 project=$PWD/palletjack_runs name=loco_all
```

- `conf=0.4` 는 confidence 가 0.4 이상인 bounding box 만 그린다는 뜻임.
- bounding box 가 그려진 사진이 `palletjack_runs/loco_plain`, `palletjack_runs/loco_all` 에 저장됨.

### 결과

| 학습 데이터 | 42장 중 bounding box 가 하나라도 나온 사진 |
|---|---|
| distractor 없는 100장 | 29장 |
| 600장 모두 | 35장 |

- 이 사진들에는 bounding box label 이 없음. 그래서 점수를 낼 수 없고 눈으로 확인함. **bounding box 가 나온 사진이 많다고 좋은 것이 아님.** 틀린 bounding box 도 세어지기 때문임.

### 잘 찾은 예

- 위 줄이 100장 모델, 아래 줄이 600장 모델임. 600장 모델이 더 잘 찾은 사진 세 장을 고른 것임.
- 600장 모델은 세 사진의 팔레트잭을 0.94 · 0.76 · 0.68 로 찾음. 합성 영상만 보고 학습한 모델이 실제 사진에서도 동작함.
- 100장 모델은 첫 사진에서 팔레트잭(0.83) 말고도 틀린 bounding box 를 둘 더 그림. 둘째 사진에서는 지게차(0.70)를 팔레트잭(0.40)보다 높게 잡고, 셋째 사진에서는 영상 가장자리의 다른 물체에 bounding box 를 그림(0.68).
- 이 42장에서 bounding box 를 그린 사진은 100장 모델 29장, 600장 모델 35장임. 100장 모델만 팔레트잭을 찾은 사진도 있고, 600장 모델은 틀린 bounding box 도 더 많이 그림.

### 틀린 예 (600장 모델)

- 사람이 탄 지게차를 큰 bounding box 하나(0.62)로 그림. 의자가 있는 사무실 구석(0.54)과 사람의 다리(0.67)를 팔레트잭이라고 함.
- 합성 장면에는 지게차도, 의자도, 사람도 없었음. 본 적 없는 물체를 가장 비슷한 것으로 답한 것임. 시뮬레이션과 현실의 이런 차이를 **domain gap**이라 함.

### 더 좋게 하려면

- 데이터를 늘림. NVIDIA 예제는 5,000장임.
- 틀리게 잡은 물체(지게차, 의자, 사람)를 distractor 로 넣음.
- 바닥과 벽의 재질도 장마다 바꿈.
- 위 세 가지는 이 강의에서 해 보지 않았음. 다시 만들고 → 학습하고 → 실제 사진으로 보는 일을 되풀이하며 확인해야 함.

## 6. 정리

- **미세 조정**: 미리 학습된 YOLO 를 합성 데이터 540장으로 1분 27초 다시 학습했음.
- **합성 검증 점수**: 600장 모델 mAP50 0.932, distractor 없는 100장 모델 0.640.
- **실제 사진**: 실제 사진을 한 장도 쓰지 않고 학습한 모델이 실제 팔레트잭을 찾음. 동시에 지게차 · 의자 · 사람을 팔레트잭으로 잘못 잡기도 함.
- 합성 데이터의 점수가 높아도 실제 사진으로 따로 확인해야 함.

### 다음 강의

- 로봇 학습 도구 **Isaac Lab** 을 설치하고 강화학습을 시작함.
