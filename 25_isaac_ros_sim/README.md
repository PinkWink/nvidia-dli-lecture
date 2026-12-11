# 25. Isaac Sim 카메라로 Isaac ROS 사람 분할: SIL — 명령 모음

- 영상에서 입력하는 터미널 명령과 기대 출력을 순서대로 모았음. [24. Isaac ROS 준비](../24_isaac_ros/README.md) 다음 내용임.

| 파일 | 내용 |
|---|---|
| [person_watch.py](person_watch.py) | 분할 결과(`/unet/raw_segmentation_mask`)를 읽어 사람 화소의 비율 · 가로 범위 · 1초당 처리 수를 출력하는 ROS 2 노드. 컨테이너 안에서 실행 |

## 1. 준비

### 컨테이너 (터미널 1)

```bash
isaac-ros activate
```

- 강의 24 뒤에 컨테이너를 닫았다면 패키지를 다시 설치함 (강의 24 의 6절). `model.plan` 은 남아 있음.

```bash
sudo apt-get update
sudo apt-get install -y ros-jazzy-isaac-ros-unet ros-jazzy-isaac-ros-peoplesemseg-models-install \
                        ros-jazzy-isaac-ros-examples ros-jazzy-rqt-image-view
```

### Isaac Sim (터미널 2, 컨테이너 밖)

```bash
source /opt/ros/jazzy/setup.bash
cd ~/isaacsim
./isaac-sim.sh
```

- 강의 7 과 같은 방법임. ROS 2 를 먼저 `source` 하고 켜야 Isaac Sim 이 토픽을 내보냄.

## 2. 예제 장면 열기

### Window > Examples > Robotics Examples

### 아래 창에서 ROS2 왼쪽의 + 를 눌러 펼치기

### ISAAC ROS

### Sample Scene

### Load Sample Scene

- 처음에는 창고 자료를 인터넷에서 받느라 오래 걸림. 아래 상태 줄의 진행이 멈출 때까지 기다림.

### 창고, 지게차, 작업자 두 명, 로봇

- Stage 에 `Worker`, `Worker_2` (사람)와 `Nova_Carter_ROS` (로봇)가 있음.
- 이 로봇에는 카메라 · 라이다 · IMU 를 ROS 2 로 내보내는 그래프가 이미 들어 있음. 강의 15 에서 Pinky Pro 에 손으로 만든 것과 같은 종류임.

## 3. Play 와 토픽 확인

### Play 전 (터미널 1, 컨테이너 안)

```bash
ros2 topic list
```

```text
/parameter_events
/rosout
```

### Play

### Play 후

```bash
ros2 topic list
```

```text
/back_stereo_imu/imu
/chassis/imu
/chassis/odom
/clock
/cmd_vel
/front_3d_lidar/lidar_points
/front_stereo_camera/left/camera_info
/front_stereo_camera/left/image_rect_color
/front_stereo_camera/right/camera_info
/front_stereo_camera/right/image_rect_color
/front_stereo_imu/imu
/left_stereo_imu/imu
/parameter_events
/right_stereo_imu/imu
/rosout
/tf
```

- 컨테이너 안에서 Isaac Sim 의 토픽이 보임. 컨테이너가 내 PC 의 네트워크를 그대로 쓰기 때문임.
- 영상 분할에 넣을 토픽은 `/front_stereo_camera/left/image_rect_color` 임. 앞 카메라의 왼쪽 영상이고 크기는 1920 × 1200 임.

## 4. 영상 분할 실행 (터미널 1)

```bash
ros2 launch isaac_ros_unet isaac_ros_unet_tensor_rt_isaac_sim.launch.py \
    engine_file_path:=${ISAAC_ROS_WS}/isaac_ros_assets/models/peoplesemsegnet/deployable_quantized_vanilla_unet_onnx_v2.0/1/model.plan \
    input_binding_names:=['input_1:0']
```

- 강의 24 와 같은 `model.plan` 임. 이 launch 파일은 위의 카메라 토픽을 받도록 정해져 있음.

### 떠 있는 노드 (새 터미널에서 isaac-ros activate 뒤)

```bash
ros2 node list
```

```text
/dnn_image_encoder/crop_node
/dnn_image_encoder/image_format_converter_node
/dnn_image_encoder/image_to_tensor
/dnn_image_encoder/interleaved_to_planar_node
/dnn_image_encoder/normalize_node
/dnn_image_encoder/resize_node
/launch_ros_2714
/unet_container
/unet_decoder_node
/unet_inference
```

- 강의 24 의 그림 그대로 인코더, 추론, 디코더임.

## 5. 결과 보기 (터미널 3, 컨테이너 안)

```bash
isaac-ros activate
ros2 run rqt_image_view rqt_image_view /front_stereo_camera/left/image_rect_color
```

### 로봇 카메라 영상

- 두 작업자가 겹쳐 서 있음.

### 왼쪽 위 칸을 /unet/colored_segmentation_mask 로

- 목록에 토픽이 보이지 않으면 칸 오른쪽의 새로 고침 단추(화살표 두 개)를 먼저 누름.
- 빨강이 사람임. 두 사람이 겹쳐 한 덩어리로 나옴. 지게차와 상자는 칠해지지 않았음.

## 6. 결과를 읽는 노드 돌리기

### 노드를 작업 폴더에 복사 (컨테이너 밖)

```bash
cp ~/nvidia-dli-lecture/25_isaac_ros_sim/person_watch.py ~/isaac_ros-dev/
```

### 실행 (컨테이너 안)

```bash
python3 person_watch.py
```

```text
[INFO] [1796047482.955331307] [person_watch]: 사람   1.6 %  (가로 548 ~ 608 화소, 영상 960 x 544)  1초 동안 22장
[INFO] [1796047483.955149484] [person_watch]: 사람   1.7 %  (가로 548 ~ 608 화소, 영상 960 x 544)  1초 동안 22장
[INFO] [1796047484.954947670] [person_watch]: 사람   1.7 %  (가로 545 ~ 608 화소, 영상 960 x 544)  1초 동안 23장
```

- 두 번째 대괄호의 긴 숫자는 시각임. 줄이 길어 터미널에서는 끝의 `1초 동안 22장` 이 다음 줄로 넘어가 보임.

- `/unet/raw_segmentation_mask` 를 읽음. 화소마다 class 번호(0 = 그 밖, 1 = 사람)가 든 영상임.
- 사람이 화면의 1.6 ~ 1.7 % 이고, 가로 545 ~ 608 화소 사이에 있음. 위 그림의 빨간 덩어리 자리임.
- **1초에 22 ~ 23장**이 처리됨 (강의 PC, RTX 5060 Ti. Isaac Sim 과 같은 GPU 를 나눠 씀).
- 로봇이라면 이 숫자로 판단함. 예: 사람이 화면 가운데에 일정 비율 이상이면 멈춤.

### person_watch.py 의 핵심

```python
PERSON = 1          # PeopleSemSegNet 의 사람 class 번호

mask = np.frombuffer(msg.data, dtype=np.uint8).reshape(msg.height, msg.step)[:, :msg.width]
person = mask == PERSON
ratio = 100.0 * person.mean()
columns = np.flatnonzero(person.any(axis=0))
```

- 강의 21 의 `lane_follow.py` 와 같은 방식으로, 영상 메시지를 numpy 배열로 바꿔 셈.

## 7. 사람을 옮겨 보기

### Stage 에서 Worker 클릭, 뷰포트에서 W (이동 도구)

### 초록(Y) 화살표를 끌어 옆으로 약 1.1 m

- Play 중에 옮김.
- 영상에서는 화살표를 오른쪽으로 끌어 Y 가 0.82 → 1.96 이 되었음 (Property 의 Transform 맨 아래 줄 둘째 칸).

### 카메라 영상: 두 사람이 떨어짐

### 분할 결과: 두 덩어리

### person_watch 의 출력도 바뀜

```text
[INFO] [1796047585.955332519] [person_watch]: 사람   1.9 %  (가로 560 ~ 680 화소, 영상 960 x 544)  1초 동안 20장
```

| | 옮기기 전 | 옮긴 뒤 |
|---|---|---|
| 사람 비율 | 1.6 ~ 1.7 % | 1.9 % |
| 가로 범위 | 545 ~ 608 화소 | 558 ~ 681 화소 |

- 가로 범위가 오른쪽으로 넓어졌음. 옮긴 사람이 680 쪽에 있음.
- 겹쳐서 가려졌던 사람이 다 보이게 되어 비율도 늘었음.

### Stop 을 누르면

- 카메라 토픽이 더 나오지 않아 분할도 멈춤. 강의 PC 에서 Stop 뒤에는 `person_watch.py` 의 출력 끝이 `1초 동안 0장` 으로 바뀌었음 (앞의 숫자는 마지막으로 받은 결과). 다시 Play 하면 이어짐.

## 코드 읽기 (25-1)

- 영상 25-1 의 내용을 글로 옮긴 것임. 주제: "ROS 2 노드의 뼈대 — **구독 · 타이머 · 발행**"
- 읽는 파일: `25_isaac_ros_sim/person_watch.py`, `26_hil/computer_monitor.py`.
- 코드 왼쪽의 숫자는 그 파일의 줄 번호임. 영상의 화면과 같음. 줄이 건너뛰는 곳은 `⋮` 로 표시했음.

### `PersonWatch` 받아서 세기

- `25_isaac_ros_sim/person_watch.py` 18 ~ 28번 줄

```python
18  class PersonWatch(Node):
19      def __init__(self):
20          super().__init__("person_watch")
21          self.count = 0
22          self.last = None
23          self.create_subscription(Image, "/unet/raw_segmentation_mask", self.on_mask, 10)
24          self.create_timer(1.0, self.report)
25
26      def on_mask(self, msg):
27          self.count += 1
28          self.last = msg
```

- 18 ~ 20번 줄: ROS 2 노드 = `Node` 를 물려받은 클래스 하나. 이 노드의 이름은 person_watch
- 23번 줄: `create_subscription` — 토픽이 올 때마다 `on_mask` 를 불러 달라고 등록
    - 토픽은 /unet/raw_segmentation_mask : 화소마다 class 번호 (0 그 밖 · 1 사람)
- 24번 줄: `create_timer(1.0, …)` — 1초마다 `report` 를 불러 달라고 등록
- 26 ~ 28번 줄: **주의** — 영상이 올 때마다 하는 일은 **세기와 기억** 뿐
    - 계산과 출력은 1초에 한 번 → '1초 동안 N장' 이 곧 처리 속도가 됨
    - 자주 불리는 함수는 가볍게, 무거운 일은 타이머 쪽에서

### `report()` 1초에 한 번 계산

- `25_isaac_ros_sim/person_watch.py` 30 ~ 41번 줄

```python
30      def report(self):
31          if self.last is None:
32              self.get_logger().info("분할 결과를 기다리는 중...")
33              return
34          msg = self.last
35          mask = np.frombuffer(msg.data, dtype=np.uint8).reshape(msg.height, msg.step)[:, :msg.width]
36          person = mask == PERSON
37          ratio = 100.0 * person.mean()
38          columns = np.flatnonzero(person.any(axis=0))
39          where = f"가로 {columns[0]} ~ {columns[-1]} 화소" if len(columns) else "없음"
40          self.get_logger().info(f"사람 {ratio:5.1f} %  ({where}, 영상 {msg.width} x {msg.height})  1초 동안 {self.count}장")
41          self.count = 0
```

- 35번 줄: **주의** — 한 줄의 바이트 수(`step`)가 화소 수(`width`)보다 클 수 있음
    - `step` 으로 모양을 잡은 다음, `width` 만큼만 잘라 씀
- 36 ~ 37번 줄: 사람(class 1)인 화소를 골라 — 그 **비율** 이 '사람 몇 %'
    - 강의 25 의 값: `1.6 ~ 1.7 %`
- 38 ~ 39번 줄: 사람이 한 화소라도 있는 **열** 을 찾아 — 가장 왼쪽과 오른쪽이 '가로 몇 ~ 몇 화소'
    - 강의 25 의 값: `545 ~ 608` (영상 960 × 544)
- 40 ~ 41번 줄: 그동안 받은 장수를 찍고 0 으로 되돌림 — 다음 1초를 다시 셈
    - 강의 25 의 값: **22 ~ 23장**

### `main()` 기다리기

- `25_isaac_ros_sim/person_watch.py` 44 ~ 50번 줄

```python
44  def main():
45      rclpy.init()
46      node = PersonWatch()
47      try:
48          rclpy.spin(node)
49      except (KeyboardInterrupt, rclpy.executors.ExternalShutdownException):
50          pass
```

- 45 ~ 48번 줄: `rclpy.spin` — 등록해 둔 구독과 타이머가 불릴 때를 기다리며 계속 돎
- 49 ~ 50번 줄: Ctrl + C 로 끝낼 때는 조용히 끝냄
    - 21-1 과 다른 점: 로봇을 움직이지 않는 노드라 정지 명령을 보낼 일이 없음

### CPU 를 얼마나 썼나 — 파일에서 읽기

- `26_hil/computer_monitor.py` 30 ~ 41번 줄

```python
30  def cpu_limit():
31      """허용된 코어 수. 제한이 없으면 PC 의 코어 수."""
32      quota, period = open(f"{CGROUP}/cpu.max").read().split()
33      return os.cpu_count() if quota == "max" else float(quota) / float(period)
34
35
36  def cpu_used_seconds():
37      """이 컨테이너가 지금까지 쓴 CPU 시간 [s]."""
38      for line in open(f"{CGROUP}/cpu.stat"):
39          if line.startswith("usage_usec"):
40              return float(line.split()[1]) / 1e6
41      return 0.0
```

- 36 ~ 40번 줄: `usage_usec` — 이 컨테이너가 지금까지 쓴 CPU 시간
    - 리눅스가 파일로 알려 줌 (/sys/fs/cgroup/cpu.stat)
- 32 ~ 33번 줄: `cpu.max` — 허용된 양. 'max' 면 제한 없음, 숫자 둘이면 앞 ÷ 뒤 = 코어 수
    - 강의 26 의 `docker update --cpus 0.5` → 이 파일이 50000 100000 이 됨
- 33번 줄: **주의** — 컨테이너 안의 `os.cpu_count()` 는 제한을 걸어도 PC 전체의 코어 수
    - 그래서 허용량은 cpu.max 에서 읽어야 함
    - 강의 26: 제한이 없을 때 'CPU 0.50 / `16` 코어' 로 나옴

### `report()` 1초에 한 번 재기

- `26_hil/computer_monitor.py` 51 ~ 61번 줄

```python
51      def report(self):
52          now = (time.monotonic(), cpu_used_seconds())
53          cores = (now[1] - self.before[1]) / (now[0] - self.before[0])     # 1초 동안 쓴 코어 수
54          self.before = now
55          limit = cpu_limit()
56          name, util, used, total, temp = read_gpu()
57
58          status = DiagnosticStatus(name="computer_monitor", hardware_id=name)
59          busy = cores > 0.9 * limit or util > 90.0
60          status.level = DiagnosticStatus.WARN if busy else DiagnosticStatus.OK
61          status.message = "busy" if busy else "ok"
```

- 52 ~ 54번 줄: 1초 전과 지금의 차이 — (늘어난 CPU 시간) ÷ (지난 시간) = **그 1초 동안 쓴 코어 수**
- 55 ~ 56번 줄: GPU 는 `nvidia-smi` 명령의 출력을 읽어 옴 — 사용률 · 메모리 · 온도
- 59 ~ 61번 줄: CPU 가 허용량의 90 % 를 넘거나 GPU 가 90 % 를 넘으면 `busy` (경고)
    - 강의 26 에서는 GPU 가 97 ~ 99 % → 처음부터 [busy] 로 나왔음

### `/diagnostics` 표준 진단 토픽으로 보내기

- `26_hil/computer_monitor.py` 58 ~ 68번 줄

```python
58          status = DiagnosticStatus(name="computer_monitor", hardware_id=name)
59          busy = cores > 0.9 * limit or util > 90.0
60          status.level = DiagnosticStatus.WARN if busy else DiagnosticStatus.OK
61          status.message = "busy" if busy else "ok"
62          values = {"gpu_util_percent": util, "gpu_memory_used_mb": used, "gpu_memory_total_mb": total,
63                    "gpu_temperature_c": temp, "cpu_cores_used": round(cores, 2), "cpu_cores_allowed": limit}
64          status.values = [KeyValue(key=k, value=str(v)) for k, v in values.items()]
65          msg = DiagnosticArray()
66          msg.header.stamp = self.get_clock().now().to_msg()
67          msg.status = [status]
68          self.pub.publish(msg)
```

- 58 · 62 ~ 64번 줄: 같은 값을 `/diagnostics` 로도 보냄 — 상태(OK · WARN) · 메시지 · 이름과 값의 목록
- 65 ~ 68번 줄: `/diagnostics` 는 ROS 2 의 **표준 진단 토픽**
    - 형식만 맞추면 직접 창을 만들지 않아도 기존 도구(rqt_runtime_monitor)가 보여 줌
    - 실물 로봇의 배터리 · 온도 · 모터 상태도 이 토픽으로 알리는 것이 보통

### 정리

| 항목 | 내용 | 주의할 점 |
|---|---|---|
| 뼈대 | Node 클래스 + 구독 · 타이머 · 발행 + spin | 두 노드가 같은 모양 |
| 받을 때 | 세고 기억만 함 | 계산 · 출력은 1초에 한 번 — 받은 장수가 곧 처리 속도 |
| 영상 읽기 | step 으로 모양을 잡고 width 만큼 자름 | step 이 width 보다 클 수 있음 |
| CPU 재기 | cgroup 파일의 사용 시간 · 허용량 | os.cpu_count() 는 컨테이너 제한을 모름 |
| /diagnostics | 표준 진단 토픽 | 형식만 맞추면 기존 도구가 보여 줌 |
