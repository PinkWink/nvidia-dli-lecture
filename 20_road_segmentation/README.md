# 20. 도로를 알아보는 모델 학습: 세그먼테이션 — 명령 모음

- 강의 19 에서 모은 영상 400장으로, 카메라 영상의 픽셀마다 "도로 · 중앙선 · 보도 …" 를 맞히는 모델을 학습함. PyTorch 는 Isaac Sim 에 들어 있는 것을 쓰고, 모델 저장에 쓰는 `onnx` 패키지만 한 번 설치함. [19. 도로 인식 데이터 모으기](../19_road_dataset/README.md) 다음 내용임.

## 1. 준비

- `work/road_dataset` 이 있어야 함 (강의 19).

```bash
cd ~/nvidia-dli-lecture
git pull
ls work/road_dataset
```

```text
images  masks  poses.csv  preview  train.txt  val.txt
```

## 2. Isaac Sim 의 PyTorch 확인 · onnx 설치

```bash
~/isaacsim/python.sh -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

```text
2.7.0+cu128 True
```

- `True` = GPU 로 학습할 수 있음. `False` 여도 CPU 로 학습은 되지만 훨씬 오래 걸림.

- 학습한 모델을 ONNX 형식으로 저장할 때 `onnx` 패키지를 씀. 한 번만 설치함.

```bash
~/isaacsim/python.sh -m pip install --user onnx
```

- 이미 있는 것은 `Requirement already satisfied` 로 건너뜀. 빠뜨리면 학습은 끝까지 되지만 마지막 저장에서 `Module onnx is not installed!` 오류가 남.

## 3. 학습

```bash
~/isaacsim/python.sh 20_road_segmentation/train.py
```

```text
장치 cuda (NVIDIA GeForce RTX 5060 Ti), PyTorch 2.7.0+cu128
학습 360장 · 검증 40장, 입력 320 × 180, 모델 파라미터 488,069개
class 별 픽셀 비율 → 가중치: 그 밖 41.0% → 0.31, 보도 · 공원 14.0% → 0.53, 도로 42.9% → 0.30, 중앙선 0.9% → 2.12, 횡단보도 · 정지선 1.3% → 1.74
  에포크     학습 손실     검증 손실   평균 IoU   그 밖  보도 · 공원  도로  중앙선  횡단보도 · 정지선
    1    1.2458    1.3894    0.132   0.176  0.000  0.484  0.000  0.000 ← 저장
    5    0.7430    0.6036    0.659   0.803  0.566  0.935  0.779  0.214 ← 저장
   10    0.3258    0.2689    0.795   0.897  0.627  0.981  0.870  0.601 ← 저장
   20    0.1443    0.0977    0.877   0.947  0.820  0.990  0.896  0.734
   30    0.0721    0.0584    0.905   0.976  0.904  0.989  0.873  0.782
   36    0.0592    0.0525    0.927   0.976  0.914  0.991  0.881  0.873 ← 저장
   40    0.0592    0.0513    0.922   0.976  0.914  0.991  0.878  0.854
학습 시간 56초. 가장 좋은 평균 IoU 0.927
저장한 모델의 class 별 IoU (검증):
  그 밖          0.976
  보도 · 공원      0.914
  도로           0.991
  중앙선          0.881
  횡단보도 · 정지선   0.873
저장: .../work/road_model/road_seg.pt, road_seg.onnx (2.0 MB), training.png, predictions.png
```

- 강의 PC(RTX 5060 Ti)에서 약 1분. 시뮬레이터 창은 뜨지 않음 (`python.sh` 를 파이썬 실행기로만 씀). 숫자는 PC 마다 조금씩 다를 수 있음.

## 4. ONNX 모델을 Isaac Sim 밖에서 돌려 보기

```bash
python3 20_road_segmentation/check_onnx.py
```

```text
OpenCV 4.6.0 로 40장 추론: 한 장에 14 ms (CPU)
  그 밖          IoU 0.977
  보도 · 공원      IoU 0.915
  도로           IoU 0.991
  중앙선          IoU 0.880
  횡단보도 · 정지선   IoU 0.872
평균 IoU 0.927
비교 그림 저장: .../work/road_model/onnx_check.png
```

- 시스템 파이썬(ROS 2 가 쓰는 파이썬)과 OpenCV 만으로 같은 정확도가 나오면, 다음 강의의 ROS 2 노드에서 쓸 준비가 된 것임.

## 만들어지는 것 (`work/road_model`)

| 파일 | 내용 |
|---|---|
| `road_seg.pt` | 가장 잘 맞힌 시점의 모델 (PyTorch) |
| `road_seg.onnx` | 같은 모델을 다른 프로그램에서 쓰는 형식 (2.0 MB). 다음 강의의 ROS 2 노드가 읽음 |
| `history.csv` · `training.png` | 에포크마다의 손실 · IoU |
| `predictions.png` | 검증 영상 6장: 영상, label, 모델의 답 |
| `onnx_check.png` | `check_onnx.py` 가 만드는 비교 그림 |

## 옵션 (`train.py`)

| 옵션 | 뜻 |
|---|---|
| `--epochs N` | 데이터 전체를 몇 번 볼지 (기본 40) |
| `--batch N` | 한 번에 넣는 장수 (기본 16) |
| `--lr X` | 학습률 (기본 0.002) |
| `--data 폴더` · `--out 폴더` | 데이터 · 저장 폴더 |

## 막힐 때

| 증상 | 해결 |
|---|---|
| 학습 끝에 `Module onnx is not installed!` | 2절의 `~/isaacsim/python.sh -m pip install --user onnx` 를 실행하고 다시 학습 |
| "데이터가 없음" | 강의 19 의 `collect_dataset.py` 를 먼저 실행 |
| `CUDA out of memory` | `--batch 8` |
| 중앙선 IoU 가 0.5 아래 | `--epochs 60`, 또는 데이터를 1000장으로 (`collect_dataset.py --count 1000`) |
| `check_onnx.py` 에서 `No module named 'cv2'` | `sudo apt install python3-opencv` |

## 코드 읽기 (20-1)

- 영상 20-1 의 내용을 글로 옮긴 것임. 주제: "영상과 label 로 **도로를 알아보는 모델** 을 만들기"
- 읽는 파일: `20_road_segmentation/train.py`, `20_road_segmentation/check_onnx.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### `load_split()` 데이터 읽기

- `20_road_segmentation/train.py` 30 ~ 31 · 39 ~ 41번 줄

```python
30  WIDTH, HEIGHT = 320, 180              # 모델에 넣는 크기 (원본 640 × 360 의 절반). 작을수록 빠르다
31  MEAN, STD = 0.5, 0.25                 # 입력 정규화: (픽셀 / 255 − MEAN) / STD
    ⋮
39      images = np.stack([np.asarray(Image.open(os.path.join(data, "images", i + ".png")).convert("RGB").resize((WIDTH, HEIGHT), Image.BILINEAR)) for i in ids])
40      masks = np.stack([np.asarray(Image.open(os.path.join(data, "masks", i + ".png")).resize((WIDTH, HEIGHT), Image.NEAREST)) for i in ids])
41      return torch.from_numpy(images).permute(0, 3, 1, 2).contiguous(), torch.from_numpy(masks).long()       # (N, 3, H, W) uint8, (N, H, W)
```

- 30 · 39번 줄: 영상을 `320 × 180` 으로 줄여 읽음 — 원본의 절반. 작을수록 학습도 추론도 빠름
- 40번 줄: **주의** — label 을 줄일 때는 `NEAREST` (가장 가까운 값)
    - 섞어서 줄이면 class 번호가 섞임 — 예: 도로(2)와 그 밖(0) 사이에 없던 1(보도)이 생김
    - class 번호는 숫자가 아니라 **이름**. → 평균을 내면 안 됨
- 31번 줄: `MEAN · STD` — 21-1 에서 본 정규화 값이 여기서 정해짐

### `augment()` 학습할 때마다 조금씩 바꾸기

- `20_road_segmentation/train.py` 50 ~ 60번 줄

```python
50      flip = torch.rand(images.shape[0], device=images.device) < 0.5
51      images = torch.where(flip[:, None, None, None], images.flip(-1), images)
52      masks = torch.where(flip[:, None, None], masks.flip(-1), masks)
53      x = images.float() / 255.0
54      n = x.shape[0]
55      x = x * torch.empty(n, 1, 1, 1, device=x.device).uniform_(0.7, 1.3)                    # 밝기
56      mean = x.mean(dim=(1, 2, 3), keepdim=True)
57      x = (x - mean) * torch.empty(n, 1, 1, 1, device=x.device).uniform_(0.75, 1.25) + mean  # 대비
58      x = x * torch.empty(n, 3, 1, 1, device=x.device).uniform_(0.9, 1.1)                    # 색 (채널별)
59      x = x + torch.randn_like(x) * 0.02                                                      # 잡음
60      return (x.clamp(0.0, 1.0) - MEAN) / STD, masks
```

- 53 ~ 59번 줄: 같은 영상을 볼 때마다 **밝기 · 대비 · 색** 을 조금씩 바꾸고 잡음을 더함
    - 400장을 여러 모습으로 보여 줘, 빛이 달라져도 흔들리지 않게 함
- 50 ~ 52번 줄: **주의** — 좌우로 뒤집을 때는 **영상과 label 을 함께** 뒤집음
    - 영상만 뒤집으면 label 이 엉뚱한 자리를 가리키게 됨
    - 밝기 · 색은 영상만 바꿈. (label 은 그대로)
- 60번 줄: 바꾸는 것은 **학습할 때만** — 평가할 때는 정규화만 해서 그대로 넣음

### `RoadNet` 작은 U-Net

- `20_road_segmentation/train.py` 79 ~ 87번 줄

```python
79      def forward(self, x):
80          e1 = self.enc1(x)                                    # 1/1 크기
81          e2 = self.enc2(F.max_pool2d(e1, 2))                  # 1/2
82          e3 = self.enc3(F.max_pool2d(e2, 2))                  # 1/4
83          e4 = self.enc4(F.max_pool2d(e3, 2))                  # 1/8
84          d3 = self.dec3(torch.cat([F.interpolate(e4, size=e3.shape[-2:], mode="bilinear", align_corners=False), e3], dim=1))
85          d2 = self.dec2(torch.cat([F.interpolate(d3, size=e2.shape[-2:], mode="bilinear", align_corners=False), e2], dim=1))
86          d1 = self.dec1(torch.cat([F.interpolate(d2, size=e1.shape[-2:], mode="bilinear", align_corners=False), e1], dim=1))
87          return self.head(d1)                                 # (N, class 수, H, W): 픽셀마다 class 별 점수
```

- 80 ~ 83번 줄: 앞쪽 절반 — 영상을 **절반씩 줄여 가며** 특징을 뽑음 (1/1 → 1/8)
    - 줄일수록 넓은 범위를 한눈에 봄: '이 근처가 도로다'
- 84 ~ 86번 줄: 뒤쪽 절반 — 다시 **키워 가며** 픽셀마다 class 를 정함
    - 이때 줄이기 전의 특징(e3 · e2 · e1)을 **skip connection 으로 이어** 경계를 또렷하게 함
    - skip connection 이 없으면 가는 중앙선이 뭉개지기 쉬움
- 87번 줄: 마지막 결과 — 픽셀마다 class 5개의 **점수**. 21-1 에서 argmax 로 고르던 그것

### 손실과 step 하나

- `20_road_segmentation/train.py` 152 ~ 155 · 172 ~ 177번 줄

```python
152      # 픽셀이 적은 class(중앙선 · 횡단보도)를 놓치지 않도록, 적을수록 큰 가중치를 준다
153      share = torch.bincount(train_y.flatten(), minlength=len(NAMES)).float() / train_y.numel()
154      weight = (1.0 / share.clamp(min=1e-4)).sqrt()
155      weight = (weight / weight.mean()).to(device)
     ⋮
172              x, y = augment(train_x[index], train_y[index])
173              loss = F.cross_entropy(model(x), y, weight=weight)
174              optimizer.zero_grad()
175              loss.backward()
176              optimizer.step()
177              scheduler.step()
```

- 153 ~ 155번 줄: **주의** — 19-1 에서 본 대로 중앙선 · 횡단보도는 1 % 안팎
    - 그래서 **적은 class 에 큰 가중치** 를 줌: 1 ÷ √(비율), 평균이 1 이 되게
    - 중앙선 `2.12` · 도로 `0.30` → 중앙선 한 픽셀을 틀리면 약 7배 아픔
- 172 ~ 173번 줄: step 하나 — 영상 16장을 바꿔서 모델에 넣고, label 과 얼마나 다른지(**손실**)를 잼
- 174 ~ 177번 줄: 손실을 줄이는 쪽으로 모델의 숫자들을 조금 고침 — 이것을 계속 되풀이하는 것이 학습
    - 학습 손실 · 검증 손실이 함께 내려가면 잘 되고 있는 것

### 평가와 저장

- `20_road_segmentation/train.py` 101 ~ 106 · 184 ~ 186번 줄

```python
101              p = out.argmax(1)
102              predictions.append(p.cpu())
103              for c in range(len(NAMES)):
104                  inter[c] += ((p == c) & (y == c)).sum().item()
105                  union[c] += ((p == c) | (y == c)).sum().item()
106      return loss_sum / len(images), (inter / union.clamp(min=1)).numpy(), torch.cat(predictions)
     ⋮
184          if row["miou"] > best:
185              best, mark = row["miou"], " ← 저장"
186              torch.save({"model": model.state_dict(), "width": WIDTH, "height": HEIGHT, "mean": MEAN, "std": STD, "names": NAMES}, os.path.join(out, "road_seg.pt"))
```

- 103 ~ 106번 줄: `IoU` = label 과 모델의 답이 **겹친 넓이** ÷ **합친 넓이**. 1 이면 완전히 같음
    - class 마다 따로 재고, 평균을 냄
- 103 ~ 106번 줄: 에포크마다 검증용 40장으로 잼 — 도로가 가장 먼저, 중앙선 · 횡단보도가 늦게 오름
    - 마지막: 도로 0.991 · 중앙선 0.878
- 184 ~ 186번 줄: **주의** — 저장하는 것은 마지막 모델이 아니라 **검증 IoU 가 가장 좋았던** 모델
    - 저장된 기록에서는 에포크 36 (0.927) 가 가장 좋았고, 마지막 에포크는 0.922
    - 표의 **← 저장** 이 이 순간 크기 · 정규화 값도 함께 저장함

### ONNX 로 내보내기

- `20_road_segmentation/train.py` 199 ~ 202번 줄

```python
199      model.load_state_dict(torch.load(os.path.join(out, "road_seg.pt"), map_location=device)["model"])
200      model.eval()
201      onnx_path = os.path.join(out, "road_seg.onnx")
202      torch.onnx.export(model, torch.zeros(1, 3, HEIGHT, WIDTH, device=device), onnx_path, input_names=["image"], output_names=["scores"], opset_version=13)
```

- 199 ~ 202번 줄: 가장 좋았던 모델을 다시 읽어 `ONNX` 파일로 내보냄
    - PyTorch 없이도 돌릴 수 있는 형식 — road_seg.onnx (2.0 MB)
- 202번 줄: **주의** — 입력의 모양이 `(1, 3, 180, 320)` 으로 굳어짐
    - 쓰는 쪽도 영상을 320 × 180 으로 줄여 같은 순서(RGB)로 넣어야 함
    - 21-1 의 segment() 가 딱 이 모양으로 넣었음

### `check_onnx.py` Isaac Sim 밖에서 확인

- `20_road_segmentation/check_onnx.py` 19 · 24 ~ 27 · 36번 줄

```python
19  WIDTH, HEIGHT, MEAN, STD = 320, 180, 0.5, 0.25           # train.py 와 같은 값이어야 한다
    ⋮
24      rgb = cv2.cvtColor(cv2.resize(bgr, (WIDTH, HEIGHT), interpolation=cv2.INTER_AREA), cv2.COLOR_BGR2RGB)
25      x = ((rgb.astype(np.float32) / 255.0 - MEAN) / STD).transpose(2, 0, 1)[None]      # (1, 3, H, W)
26      net.setInput(x)
27      return net.forward()[0].argmax(0).astype(np.uint8)
    ⋮
36      net = cv2.dnn.readNetFromONNX(args.model)
```

- 36번 줄: `cv2.dnn.readNetFromONNX` — OpenCV 만으로 모델을 읽음 (PyTorch · Isaac Sim 없이)
    - ROS 2 노드는 시스템 파이썬으로 돌므로 이 방식이 필요함
- 19 · 24 ~ 25번 줄: **주의** — 크기 · 정규화 · 색 순서를 **train.py 와 똑같이**
    - OpenCV 는 BGR 로 읽으므로 RGB 로 바꾼 다음 넣음
    - 어긋나도 오류는 안 남. → 21-1 에서 본 그 문제

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 데이터 | 320 × 180 으로 줄여 읽음 | label 은 NEAREST 로 — class 번호는 섞으면 안 됨 |
| 바꾸기 | 밝기 · 대비 · 색 · 좌우 뒤집기 | 뒤집을 때는 영상과 label 을 함께.  학습할 때만 |
| 손실 | 적은 class 에 큰 가중치 | 안 그러면 중앙선 · 횡단보도를 무시하기 쉬움 |
| 저장 | 검증 IoU 가 가장 좋았던 모델 | 마지막 에포크가 가장 좋다는 보장은 없음 |
| ONNX | OpenCV 만으로 돌림 | 크기 · 정규화 · 색 순서를 학습 때와 똑같이 |
