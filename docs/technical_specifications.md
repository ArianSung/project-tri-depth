# Technical Specifications

## 목차
1. [스테레오 비전 원리](#스테레오-비전-원리)
2. [카메라 캘리브레이션](#카메라-캘리브레이션)
3. [삼각측량 알고리즘](#삼각측량-알고리즘)
4. [물체 검출 및 측정](#물체-검출-및-측정)
5. [정밀도 분석](#정밀도-분석)
6. [구현 세부사항](#구현-세부사항)

---

## 스테레오 비전 원리

### 기본 개념

스테레오 비전은 인간의 양안 시각과 유사한 원리로, 두 개의 카메라가 서로 다른 위치에서 동일한 장면을 촬영하여 깊이 정보를 추출합니다.

### 핵심 구성 요소

```
Left Camera          Right Camera
     │                    │
     │                    │
     └────── Baseline ────┘
              (b)

            ↓  ↓
         Target Object
              │
         Distance (Z)
```

**파라미터**:
- `b`: 베이스라인 (두 카메라 사이의 거리)
- `f`: 초점 거리 (focal length)
- `Z`: 물체까지의 거리
- `d`: Disparity (시차)

---

## 카메라 캘리브레이션

### 목적

카메라 캘리브레이션은 다음을 위해 필요합니다:
1. 카메라 내부 파라미터 (intrinsic parameters) 계산
2. 렌즈 왜곡 보정
3. 스테레오 카메라의 상대적 위치 관계 파악

### 내부 파라미터 (Intrinsic Parameters)

카메라 행렬 K:

```
    ┌            ┐
    │ fx  0  cx  │
K = │ 0   fy cy  │
    │ 0   0  1   │
    └            ┘
```

- `fx, fy`: 픽셀 단위의 초점 거리
- `cx, cy`: 주점 (principal point) 좌표

### 왜곡 계수 (Distortion Coefficients)

```
D = [k1, k2, p1, p2, k3]
```

- `k1, k2, k3`: 방사 왜곡 계수 (radial distortion)
- `p1, p2`: 접선 왜곡 계수 (tangential distortion)

### 외부 파라미터 (Extrinsic Parameters)

스테레오 카메라의 상대적 위치:

```
[R | t]
```

- `R`: 3x3 회전 행렬 (Rotation matrix)
- `t`: 3x1 이동 벡터 (Translation vector)

### 캘리브레이션 절차

1. **체커보드 패턴 준비**
   - 권장 크기: 9x6 또는 8x6
   - 사각형 크기: 20-30mm

2. **이미지 수집**
   - 최소 20-30장의 이미지 쌍
   - 다양한 각도와 위치에서 촬영

3. **코너 검출**
   ```python
   ret, corners = cv2.findChessboardCorners(gray, (9, 6), None)
   ```

4. **파라미터 계산**
   ```python
   # 단일 카메라 캘리브레이션
   ret, mtx, dist, rvecs, tvecs = cv2.calibrateCamera(
       objpoints, imgpoints, gray.shape[::-1], None, None
   )

   # 스테레오 캘리브레이션
   ret, K1, D1, K2, D2, R, T, E, F = cv2.stereoCalibrate(
       objpoints, imgpoints_left, imgpoints_right,
       K1, D1, K2, D2, gray.shape[::-1]
   )
   ```

---

## 삼각측량 알고리즘

### Disparity Map

Disparity는 동일한 점이 좌우 이미지에서 나타나는 수평 위치 차이입니다.

```
disparity (d) = x_left - x_right
```

### 깊이 계산 공식

기본 삼각측량 공식:

```
Z = (f × b) / d
```

여기서:
- `Z`: 물체까지의 거리 (mm)
- `f`: 초점 거리 (픽셀)
- `b`: 베이스라인 (mm)
- `d`: Disparity (픽셀)

### 3D 좌표 재구성

픽셀 좌표 (u, v)를 3D 좌표 (X, Y, Z)로 변환:

```
X = (u - cx) × Z / fx
Y = (v - cy) × Z / fy
Z = (f × b) / d
```

### Stereo Rectification

이미지 정렬을 통해 대응점 탐색을 수평선상으로 제한:

```python
R1, R2, P1, P2, Q, roi1, roi2 = cv2.stereoRectify(
    K1, D1, K2, D2, img_shape, R, T,
    alpha=0, newImageSize=img_shape
)

# 정렬 맵 생성
map1_left, map2_left = cv2.initUndistortRectifyMap(
    K1, D1, R1, P1, img_shape, cv2.CV_16SC2
)
map1_right, map2_right = cv2.initUndistortRectifyMap(
    K2, D2, R2, P2, img_shape, cv2.CV_16SC2
)

# 이미지 정렬 적용
rectified_left = cv2.remap(img_left, map1_left, map2_left, cv2.INTER_LINEAR)
rectified_right = cv2.remap(img_right, map1_right, map2_right, cv2.INTER_LINEAR)
```

### Disparity 계산

Semi-Global Block Matching (SGBM) 알고리즘 사용:

```python
stereo = cv2.StereoSGBM_create(
    minDisparity=0,
    numDisparities=16*10,  # 16의 배수여야 함
    blockSize=5,
    P1=8 * 3 * blockSize**2,
    P2=32 * 3 * blockSize**2,
    disp12MaxDiff=1,
    uniquenessRatio=10,
    speckleWindowSize=100,
    speckleRange=32
)

disparity = stereo.compute(left_gray, right_gray).astype(np.float32) / 16.0
```

---

## 물체 검출 및 측정

### 직사각형 물체 검출

#### 1. 전처리

```python
# 그레이스케일 변환
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# 가우시안 블러로 노이즈 제거
blurred = cv2.GaussianBlur(gray, (5, 5), 0)

# Canny 엣지 검출
edges = cv2.Canny(blurred, 50, 150)
```

#### 2. 윤곽선 검출

```python
contours, hierarchy = cv2.findContours(
    edges, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE
)
```

#### 3. 직사각형 필터링

```python
rectangles = []
for contour in contours:
    # 윤곽선 근사화
    epsilon = 0.02 * cv2.arcLength(contour, True)
    approx = cv2.approxPolyDP(contour, epsilon, True)

    # 4개 꼭지점을 가진 윤곽선만 선택
    if len(approx) == 4:
        area = cv2.contourArea(contour)
        if area > min_area:  # 최소 면적 필터
            rectangles.append(approx)
```

#### 4. 모서리 정렬

```python
# 꼭지점을 시계방향으로 정렬
def order_points(pts):
    rect = np.zeros((4, 2), dtype="float32")

    s = pts.sum(axis=1)
    rect[0] = pts[np.argmin(s)]  # 좌상단
    rect[2] = pts[np.argmax(s)]  # 우하단

    diff = np.diff(pts, axis=1)
    rect[1] = pts[np.argmin(diff)]  # 우상단
    rect[3] = pts[np.argmax(diff)]  # 좌하단

    return rect
```

### 치수 계산

#### 1. 3D 좌표 추출

각 꼭지점의 픽셀 좌표를 disparity map을 이용하여 3D 좌표로 변환:

```python
def pixel_to_3d(u, v, disparity, Q):
    """
    픽셀 좌표를 3D 좌표로 변환
    Q: 4x4 재투영 행렬
    """
    point_3d = cv2.perspectiveTransform(
        np.array([[[u, v, disparity]]], dtype=np.float32), Q
    )
    return point_3d[0][0]  # [X, Y, Z, W]
```

#### 2. 유클리드 거리 계산

```python
def calculate_distance(point1, point2):
    """
    두 3D 점 사이의 거리 계산 (mm 단위)
    """
    return np.sqrt(
        (point1[0] - point2[0])**2 +
        (point1[1] - point2[1])**2 +
        (point1[2] - point2[2])**2
    )
```

#### 3. 직사각형 치수

```python
# 4개 꼭지점의 3D 좌표를 이용하여 치수 계산
def measure_rectangle(corners_3d):
    """
    corners_3d: 4개 꼭지점의 3D 좌표 [TL, TR, BR, BL]
    """
    # 가로 (상단, 하단의 평균)
    width_top = calculate_distance(corners_3d[0], corners_3d[1])
    width_bottom = calculate_distance(corners_3d[3], corners_3d[2])
    width = (width_top + width_bottom) / 2

    # 세로 (좌측, 우측의 평균)
    height_left = calculate_distance(corners_3d[0], corners_3d[3])
    height_right = calculate_distance(corners_3d[1], corners_3d[2])
    height = (height_left + height_right) / 2

    # 깊이 (Z축 방향)
    depth = np.mean([p[2] for p in corners_3d])

    return {
        'width': width,
        'height': height,
        'depth': depth
    }
```

---

## 정밀도 분석

### 오차 요인

1. **카메라 해상도**
   - 높은 해상도 → 높은 정밀도
   - 권장: 최소 720p (1280x720)

2. **베이스라인**
   - 짧은 베이스라인: 근거리 측정에 유리
   - 긴 베이스라인: 원거리 측정에 유리
   - 권장 범위: 10-30cm (50cm 이내 측정)

3. **Disparity 해상도**
   - Sub-pixel 정밀도 필요
   - SGBM 알고리즘으로 1/16 픽셀 정밀도 달성

4. **조명 조건**
   - 균일한 조명 필요
   - 그림자 및 반사 최소화

### 정밀도 추정 공식

깊이 측정의 불확실성:

```
ΔZ = (Z² / (f × b)) × Δd
```

여기서:
- `ΔZ`: 깊이 오차
- `Z`: 측정 거리
- `f`: 초점 거리
- `b`: 베이스라인
- `Δd`: Disparity 오차 (일반적으로 0.5-1 픽셀)

### 예상 정밀도 (±5mm 목표)

**가정**:
- 베이스라인 (b) = 200mm
- 초점 거리 (f) = 500 픽셀
- Disparity 오차 (Δd) = 0.5 픽셀

| 거리 (Z) | 깊이 오차 (ΔZ) | 측면 오차 |
|----------|----------------|----------|
| 200mm    | ±0.4mm         | ±0.5mm   |
| 300mm    | ±0.9mm         | ±1.1mm   |
| 400mm    | ±1.6mm         | ±2.0mm   |
| 500mm    | ±2.5mm         | ±3.1mm   |

**결론**: ±5mm 정밀도 달성 가능 (50cm 이내)

---

## 구현 세부사항

### 시스템 파라미터

```python
# config.py
CAMERA_CONFIG = {
    'resolution': (1280, 720),  # 해상도
    'fps': 30,                  # 프레임레이트
    'baseline': 200,            # 베이스라인 (mm)
    'max_distance': 500,        # 최대 측정 거리 (mm)
    'min_distance': 100,        # 최소 측정 거리 (mm)
}

STEREO_CONFIG = {
    'min_disparity': 0,
    'num_disparities': 160,     # 16의 배수
    'block_size': 5,
    'uniqueness_ratio': 10,
    'speckle_window_size': 100,
    'speckle_range': 32,
}

DETECTION_CONFIG = {
    'min_area': 1000,           # 최소 검출 면적 (픽셀²)
    'canny_threshold1': 50,
    'canny_threshold2': 150,
    'gaussian_kernel': (5, 5),
}
```

### 데이터 구조

#### 캘리브레이션 데이터

```python
calibration_data = {
    'left_camera': {
        'camera_matrix': K1,     # 3x3
        'distortion': D1,        # 5x1
    },
    'right_camera': {
        'camera_matrix': K2,
        'distortion': D2,
    },
    'stereo': {
        'rotation': R,           # 3x3
        'translation': T,        # 3x1
        'essential': E,          # 3x3
        'fundamental': F,        # 3x3
        'Q': Q,                  # 4x4 재투영 행렬
    },
    'metadata': {
        'date': '2025-10-24',
        'baseline': 200,         # mm
        'reprojection_error': 0.5,
    }
}
```

#### 측정 결과

```python
measurement_result = {
    'timestamp': '2025-10-24T10:30:00',
    'object_id': 'OBJ_001',
    'dimensions': {
        'width': 150.5,      # mm
        'height': 200.3,     # mm
        'depth': 50.1,       # mm
    },
    'position': {
        'x': 0.0,
        'y': 0.0,
        'z': 300.0,          # mm
    },
    'confidence': 0.95,
    'corners_3d': [...],     # 4개 꼭지점 좌표
}
```

---

## 성능 최적화

### 1. 멀티스레딩

```python
import threading
from queue import Queue

# 카메라 캡처를 별도 스레드에서 실행
class CameraThread(threading.Thread):
    def __init__(self, camera_id):
        threading.Thread.__init__(self)
        self.camera = cv2.VideoCapture(camera_id)
        self.frame_queue = Queue(maxsize=2)
        self.stopped = False

    def run(self):
        while not self.stopped:
            ret, frame = self.camera.read()
            if ret:
                if self.frame_queue.full():
                    self.frame_queue.get()
                self.frame_queue.put(frame)
```

### 2. GPU 가속 (선택 사항)

OpenCV CUDA 모듈 사용:

```python
# GPU로 Stereo Matching 가속
stereo_gpu = cv2.cuda.createStereoSGM(...)
disparity_gpu = stereo_gpu.compute(left_gpu, right_gpu)
```

### 3. ROI (Region of Interest) 설정

관심 영역만 처리하여 성능 향상:

```python
# 중앙 영역만 처理
h, w = image.shape[:2]
roi = image[h//4:3*h//4, w//4:3*w//4]
```

---

## 참고 문헌

1. Hartley, R., & Zisserman, A. (2003). *Multiple View Geometry in Computer Vision*. Cambridge University Press.

2. Bradski, G., & Kaehler, A. (2008). *Learning OpenCV: Computer Vision with the OpenCV Library*. O'Reilly Media.

3. OpenCV Documentation: https://docs.opencv.org/

4. Zhang, Z. (2000). "A flexible new technique for camera calibration." *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 22(11), 1330-1334.

---

**Last Updated**: 2025-10-24
