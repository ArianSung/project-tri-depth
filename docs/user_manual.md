# User Manual

## 목차
1. [시작하기](#시작하기)
2. [설치 가이드](#설치-가이드)
3. [프로그램 사용법](#프로그램-사용법)
4. [측정 가이드](#측정-가이드)
5. [데이터 관리](#데이터-관리)
6. [문제 해결](#문제-해결)
7. [FAQ](#faq)

---

## 시작하기

### Project Tri-Depth란?

Project Tri-Depth는 두 대의 웹캠을 이용하여 물체의 3차원 크기를 측정하는 프로그램입니다.

### 시스템 요구사항

#### 최소 사양
- **운영체제**: Windows 10/11, macOS 10.15+, Ubuntu 20.04+
- **프로세서**: Intel Core i5 또는 동급
- **메모리**: 4GB RAM
- **USB 포트**: USB 2.0 포트 2개 이상
- **Python**: 3.10 이상

#### 권장 사양
- **프로세서**: Intel Core i7 또는 동급
- **메모리**: 8GB RAM
- **USB 포트**: USB 3.0 포트 2개
- **그래픽**: GPU 가속 지원 (선택 사항)

#### 하드웨어
- USB 웹캠 2대
- 카메라 마운트 또는 삼각대
- 체커보드 캘리브레이션 패턴

---

## 설치 가이드

### Step 1: Python 설치 확인

터미널(또는 명령 프롬프트)에서 Python 버전 확인:

```bash
python --version
# 또는
python3 --version
```

출력 예시: `Python 3.10.0`

> Python이 설치되어 있지 않다면 [python.org](https://www.python.org/downloads/)에서 다운로드하세요.

### Step 2: 프로젝트 다운로드

```bash
# Git을 사용하는 경우
git clone https://github.com/your-repo/project-tri-depth.git
cd project-tri-depth

# 또는 ZIP 파일로 다운로드 후 압축 해제
```

### Step 3: 가상환경 생성

#### Windows

```bash
# 가상환경 생성
python -m venv venv

# 가상환경 활성화
venv\Scripts\activate
```

#### macOS / Linux

```bash
# 가상환경 생성
python3 -m venv venv

# 가상환경 활성화
source venv/bin/activate
```

가상환경이 활성화되면 터미널 프롬프트 앞에 `(venv)`가 표시됩니다.

### Step 4: 의존성 설치

```bash
# 필수 라이브러리 설치
pip install -r requirements.txt
```

주요 설치 패키지:
- OpenCV (opencv-python)
- NumPy
- PyQt5 (또는 Tkinter)
- pandas

### Step 5: 카메라 연결 확인

두 대의 USB 웹캠을 컴퓨터에 연결하고 인식되는지 확인:

```bash
python -c "import cv2; print('Camera 0:', cv2.VideoCapture(0).isOpened()); print('Camera 1:', cv2.VideoCapture(1).isOpened())"
```

출력 예시:
```
Camera 0: True
Camera 1: True
```

### Step 6: 설치 확인

```bash
python main.py --help
```

도움말이 표시되면 설치 완료!

---

## 프로그램 사용법

### 1. 캘리브레이션 (최초 1회 필수)

처음 시스템을 사용하기 전에 반드시 캘리브레이션을 수행해야 합니다.

자세한 절차는 [Calibration Guide](calibration_guide.md)를 참조하세요.

#### 빠른 캘리브레이션

```bash
# 1. 이미지 수집 모드
python main.py --mode calibrate

# 화면 지시에 따라:
# - 체커보드를 다양한 각도에서 촬영
# - [SPACE] 키로 이미지 캡처
# - 25-30장 수집
# - [Q] 키로 종료

# 2. 캘리브레이션 자동 계산
# (이미지 수집 완료 후 자동 실행됨)
```

### 2. 프로그램 실행

#### GUI 모드 (권장)

```bash
python main.py
```

GUI 창이 열리며 다음 화면이 표시됩니다:

```
┌─────────────────────────────────────────────────────┐
│  Project Tri-Depth                           [_][□][X]│
├─────────────────────────────────────────────────────┤
│  [Calibrate] [Start] [Stop] [Save] [Settings]       │
├──────────────────┬──────────────────────────────────┤
│                  │                                  │
│   Left Camera    │    Right Camera                  │
│                  │                                  │
│                  │                                  │
├──────────────────┴──────────────────────────────────┤
│  측정 결과:                                          │
│  ┌────────────────────────────────────────────────┐ │
│  │ 가로 (Width):  150.5 mm                        │ │
│  │ 세로 (Height): 200.3 mm                        │ │
│  │ 높이 (Depth):  50.1 mm                         │ │
│  │ 거리 (Distance): 300.0 mm                      │ │
│  │ 신뢰도 (Confidence): 95%                       │ │
│  └────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

#### 명령줄 모드

```bash
# 단일 측정
python main.py --mode single

# 연속 측정
python main.py --mode continuous

# 특정 카메라 지정
python main.py --camera-left 0 --camera-right 1
```

### 3. GUI 인터페이스 사용

#### 버튼 설명

- **[Calibrate]**: 캘리브레이션 모드 시작
- **[Start]**: 측정 시작
- **[Stop]**: 측정 중지
- **[Save]**: 현재 측정 결과 저장
- **[Settings]**: 설정 패널 열기

#### 설정 패널

```
Settings
├── Camera
│   ├── Resolution: 1280x720 ▼
│   ├── FPS: 30 ▼
│   └── Exposure: Auto ☑
├── Measurement
│   ├── Min Area: [1000] pixels²
│   ├── Confidence Threshold: [0.8]
│   └── Filter: Median ☑
└── Display
    ├── Show Depth Map ☑
    ├── Show Contours ☑
    └── Overlay Dimensions ☑
```

---

## 측정 가이드

### 측정 준비

1. **카메라 위치 확인**
   - 두 카메라가 단단히 고정되어 있는지 확인
   - 캘리브레이션 후 카메라 위치를 변경하지 않았는지 확인

2. **조명 설정**
   - 균일하고 밝은 조명
   - 그림자 최소화
   - 물체에 반사가 없도록 주의

3. **배경 설정**
   - 단순한 배경 (단색 권장)
   - 물체가 배경과 명확히 구분되도록

4. **물체 배치**
   - 카메라로부터 10-50cm 거리
   - 물체가 화면 중앙에 위치
   - 물체 전체가 두 카메라에 모두 보이도록

### 측정 절차

#### 방법 1: 자동 측정 (권장)

1. **[Start] 버튼 클릭**
2. **물체를 카메라 앞에 배치**
3. **프로그램이 자동으로 직사각형 검출 및 측정**
4. **결과가 화면에 실시간 표시**
5. **[Save] 버튼으로 결과 저장**

#### 방법 2: 수동 측정

1. **[Start] 버튼 클릭**
2. **측정할 물체의 모서리를 마우스로 클릭** (4개 꼭지점)
3. **프로그램이 치수 계산**
4. **[Save] 버튼으로 결과 저장**

### 측정 결과 해석

#### 출력 정보

```
측정 결과:
├── 가로 (Width): 150.5 ± 2.0 mm
├── 세로 (Height): 200.3 ± 2.5 mm
├── 높이 (Depth): 50.1 ± 1.5 mm
├── 거리 (Distance): 300.0 mm
└── 신뢰도 (Confidence): 95%
```

- **가로/세로/높이**: 물체의 3차원 치수 (±오차 범위)
- **거리**: 카메라로부터 물체까지의 거리
- **신뢰도**: 측정의 신뢰도 (0-100%)

#### 신뢰도 해석

- **90% 이상**: 매우 정확한 측정
- **80-90%**: 양호한 측정
- **70-80%**: 허용 가능 (재측정 권장)
- **70% 미만**: 부정확 (재측정 필요)

> **팁**: 신뢰도가 낮으면 조명, 물체 위치, 배경을 조정하세요.

### 측정 팁

#### 정밀도 향상 방법

1. **최적 거리**: 20-40cm 거리에서 측정
2. **물체 정렬**: 물체를 카메라와 평행하게 배치
3. **다중 측정**: 여러 번 측정 후 평균값 사용
4. **조명 최적화**: 균일한 조명, 그림자 제거

#### 피해야 할 상황

- ❌ 물체가 너무 가까움 (< 10cm)
- ❌ 물체가 너무 멀리 있음 (> 50cm)
- ❌ 물체의 일부가 가려짐
- ❌ 불균일한 조명 (강한 그림자)
- ❌ 반사가 심한 표면
- ❌ 투명 또는 반투명 물체

---

## 데이터 관리

### 측정 데이터 저장

#### 자동 저장

설정에서 자동 저장 활성화:

```
Settings > Measurement > Auto-save: ☑
```

측정 완료 시 자동으로 `data/measurements/` 폴더에 저장됩니다.

#### 수동 저장

1. 측정 완료 후 **[Save] 버튼** 클릭
2. 파일명 입력 (선택 사항)
3. **[OK]** 클릭

### 저장 형식

#### CSV 형식 (기본)

```csv
timestamp,object_id,width_mm,height_mm,depth_mm,distance_mm,confidence
2025-10-24T10:30:00,OBJ_001,150.5,200.3,50.1,300.0,0.95
2025-10-24T10:35:12,OBJ_002,180.2,220.5,60.3,320.0,0.92
```

#### JSON 형식

```json
{
  "timestamp": "2025-10-24T10:30:00",
  "object_id": "OBJ_001",
  "dimensions": {
    "width": 150.5,
    "height": 200.3,
    "depth": 50.1
  },
  "position": {
    "distance": 300.0
  },
  "confidence": 0.95,
  "corners_3d": [...]
}
```

### 데이터 불러오기

```bash
# CSV 파일 불러오기
python main.py --load data/measurements/results.csv

# 데이터 시각화
python main.py --visualize data/measurements/results.csv
```

### 데이터 내보내기

#### Excel로 내보내기

```python
import pandas as pd

df = pd.read_csv('data/measurements/results.csv')
df.to_excel('data/measurements/results.xlsx', index=False)
```

#### 통계 분석

```python
import pandas as pd

df = pd.read_csv('data/measurements/results.csv')

# 기본 통계
print(df.describe())

# 평균 치수
print(f"평균 가로: {df['width_mm'].mean():.2f} mm")
print(f"평균 세로: {df['height_mm'].mean():.2f} mm")
print(f"표준편차: {df['width_mm'].std():.2f} mm")
```

---

## 문제 해결

### 일반적인 문제

#### 문제 1: 카메라가 인식되지 않음

**증상**: "Camera not found" 오류

**해결 방법**:
1. USB 케이블 연결 확인
2. 다른 USB 포트 시도
3. 카메라 드라이버 업데이트
4. 다른 프로그램에서 카메라를 사용 중인지 확인
5. 시스템 재부팅

```bash
# 카메라 연결 확인
python -c "import cv2; print(cv2.VideoCapture(0).isOpened())"
```

#### 문제 2: 물체 검출 실패

**증상**: "No object detected" 메시지

**해결 방법**:
1. 조명 개선 (밝고 균일한 조명)
2. 물체를 화면 중앙에 배치
3. 배경을 단순하게 변경
4. 물체와 배경의 대비 증가
5. 검출 임계값 조정 (Settings > Min Area 감소)

#### 문제 3: 측정값이 부정확함

**증상**: 실제 크기와 측정값이 크게 다름

**해결 방법**:
1. **재캘리브레이션** (가장 중요!)
2. 카메라 위치 고정 확인
3. 측정 거리 확인 (10-50cm 범위)
4. 물체가 카메라와 평행한지 확인
5. 다중 측정 후 평균값 사용

```bash
# 재캘리브레이션
python main.py --mode calibrate
```

#### 문제 4: 프로그램이 느림 또는 멈춤

**증상**: 낮은 FPS, 프로그램 응답 없음

**해결 방법**:
1. 해상도 낮추기 (Settings > Resolution > 640x480)
2. 다른 프로그램 종료
3. GPU 가속 활성화 (가능한 경우)
4. Python 버전 확인 (3.10+)
5. OpenCV 재설치

```bash
# OpenCV 재설치
pip uninstall opencv-python
pip install opencv-python
```

#### 문제 5: 두 이미지가 동기화되지 않음

**증상**: 좌우 이미지가 시간차를 보임

**해결 방법**:
1. USB 대역폭 확인 (USB 3.0 권장)
2. 해상도 또는 FPS 낮추기
3. 별도의 USB 컨트롤러 사용
4. 멀티스레딩 설정 확인

### 오류 메시지

| 오류 메시지 | 원인 | 해결 방법 |
|------------|------|----------|
| `CameraNotFoundError` | 카메라 미연결 | USB 연결 확인 |
| `CalibrationNotFoundError` | 캘리브레이션 미수행 | 캘리브레이션 실행 |
| `InvalidImageError` | 이미지 읽기 실패 | 카메라 재시작 |
| `LowConfidenceWarning` | 낮은 신뢰도 | 조명/배경 조정 |
| `OutOfRangeError` | 측정 범위 초과 | 물체 거리 조정 |

---

## FAQ

### Q1: 캘리브레이션은 얼마나 자주 해야 하나요?

**A**:
- 처음 설정 시: 필수
- 카메라 위치 변경 시: 즉시
- 정기적: 1-2개월마다

### Q2: 어떤 물체를 측정할 수 있나요?

**A**:
- ✅ 직사각형 물체 (박스, 책 등)
- ✅ 명확한 모서리가 있는 물체
- ⚠️ 불규칙한 형상 (제한적)
- ❌ 투명 물체
- ❌ 반사가 심한 물체

### Q3: 측정 정밀도는 얼마나 되나요?

**A**:
- 일반적: ±5mm
- 최적 조건 (20-30cm): ±2-3mm
- 원거리 (40-50cm): ±5-8mm

### Q4: 카메라 해상도를 높이면 더 정확해지나요?

**A**:
- 네, 일반적으로 해상도가 높을수록 정밀도 향상
- 하지만 처리 속도 감소
- 권장: 1280x720 (FHD도 가능하지만 느림)

### Q5: 다른 카메라를 사용해도 되나요?

**A**:
- 네, 대부분의 USB 웹캠 사용 가능
- 두 카메라가 동일 모델이면 최적
- 다른 모델 사용 시 개별 캘리브레이션 필요

### Q6: Mac/Linux에서도 작동하나요?

**A**:
- 네, Windows, macOS, Linux 모두 지원
- Python과 OpenCV만 설치되면 작동

### Q7: 측정 결과를 자동으로 Excel에 저장할 수 있나요?

**A**:
- CSV 형식으로 자동 저장 후 Excel에서 열기
- 또는 pandas로 직접 Excel 파일 생성 가능

### Q8: 여러 물체를 동시에 측정할 수 있나요?

**A**:
- 현재 버전: 단일 물체만 지원
- 향후 업데이트에서 다중 물체 지원 예정

### Q9: 원형이나 구형 물체도 측정 가능한가요?

**A**:
- 현재는 직사각형 물체에 최적화
- 원형 물체는 제한적 지원 (직경 측정 가능)
- 향후 업데이트 예정

### Q10: GPU 가속을 사용하려면 어떻게 하나요?

**A**:
```bash
# OpenCV CUDA 버전 설치 (NVIDIA GPU 필요)
pip uninstall opencv-python
pip install opencv-contrib-python
```

---

## 바로가기 키

### GUI 모드

| 키 | 기능 |
|----|------|
| `Space` | 측정 시작/중지 |
| `S` | 현재 결과 저장 |
| `C` | 캘리브레이션 모드 |
| `D` | 깊이 맵 토글 |
| `H` | 도움말 표시 |
| `Q` | 종료 |
| `F11` | 전체 화면 |
| `Esc` | 전체 화면 해제 |

---

## 업데이트 및 지원

### 프로그램 업데이트

```bash
# Git으로 업데이트
git pull origin main

# 의존성 업데이트
pip install -r requirements.txt --upgrade
```

### 지원 및 문의

- **문서**: [GitHub Wiki](https://github.com/your-repo/project-tri-depth/wiki)
- **이슈 리포트**: [GitHub Issues](https://github.com/your-repo/project-tri-depth/issues)
- **이메일**: support@example.com

---

## 부록

### A. 명령줄 옵션

```bash
python main.py [OPTIONS]

Options:
  --mode MODE              동작 모드 (gui, calibrate, single, continuous)
  --camera-left ID         좌측 카메라 ID (기본: 0)
  --camera-right ID        우측 카메라 ID (기본: 1)
  --resolution WxH         해상도 (기본: 1280x720)
  --fps FPS                프레임레이트 (기본: 30)
  --output PATH            출력 경로 (기본: data/measurements/)
  --load PATH              측정 데이터 불러오기
  --visualize PATH         데이터 시각화
  --help                   도움말 표시
```

**예시**:

```bash
# 특정 카메라로 GUI 실행
python main.py --camera-left 1 --camera-right 2

# 낮은 해상도로 실행
python main.py --resolution 640x480

# 단일 측정 모드
python main.py --mode single --output results.csv
```

### B. 설정 파일

설정 파일: `config/settings.json`

```json
{
  "camera": {
    "left_id": 0,
    "right_id": 1,
    "resolution": [1280, 720],
    "fps": 30
  },
  "measurement": {
    "min_area": 1000,
    "confidence_threshold": 0.8,
    "max_distance": 500
  },
  "display": {
    "show_depth_map": true,
    "show_contours": true,
    "overlay_dimensions": true
  },
  "data": {
    "auto_save": false,
    "output_format": "csv",
    "output_directory": "data/measurements"
  }
}
```

---

**Last Updated**: 2025-10-24
