# Project Tri-Depth

> Stereo Vision 기반 물체 측정 시스템

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.0+-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📋 프로젝트 개요

**Project Tri-Depth**는 두 대의 USB 웹캠을 이용한 스테레오 비전 기술로 물체의 3차원 치수를 측정하는 Python 기반 시스템입니다.

### 주요 특징

- 🎯 **정밀 측정**: ±5mm 정밀도로 물체의 가로, 세로, 높이 측정
- 📏 **측정 범위**: 10cm ~ 50cm 이내의 물체 측정 가능
- 🎥 **실시간 처리**: 실시간 영상 처리 및 측정 결과 표시
- 💾 **데이터 저장**: CSV/JSON 형식으로 측정 결과 저장
- 🖥️ **직관적 GUI**: 사용자 친화적인 그래픽 인터페이스
- 🔧 **자동 캘리브레이션**: 체커보드 패턴 기반 자동 카메라 캘리브레이션

## 🚀 빠른 시작

### 필요 사항

- Python 3.10 이상
- USB 웹캠 2대
- 체커보드 캘리브레이션 패턴

### 설치

```bash
# 리포지토리 클론
git clone https://github.com/ArianSung/project-tri-depth.git
cd project-tri-depth

# 가상환경 생성 및 활성화
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

# 의존성 설치
pip install -r requirements.txt
```

### 사용법

```bash
# 1. 캘리브레이션 (최초 1회)
python main.py --mode calibrate

# 2. 측정 시작 (GUI)
python main.py

# 3. 명령줄 모드
python main.py --mode single
```

## 📖 문서

자세한 문서는 `docs/` 폴더를 참조하세요:

- [프로젝트 개요](docs/project_overview.md) - 시스템 아키텍처 및 로드맵
- [기술 사양](docs/technical_specifications.md) - 알고리즘 및 구현 세부사항
- [캘리브레이션 가이드](docs/calibration_guide.md) - 캘리브레이션 절차 및 팁
- [사용자 매뉴얼](docs/user_manual.md) - 설치 및 사용법

## 🏗️ 프로젝트 구조

```
Project Tri-Depth/
├── docs/                    # 문서
│   ├── project_overview.md
│   ├── technical_specifications.md
│   ├── calibration_guide.md
│   └── user_manual.md
├── src/                     # 소스 코드 (개발 예정)
│   ├── camera/
│   ├── measurement/
│   ├── gui/
│   └── utils/
├── data/                    # 데이터 저장
│   ├── calibration/
│   └── measurements/
├── tests/                   # 테스트 코드
├── requirements.txt         # Python 의존성
├── .gitignore
└── README.md
```

## 🔬 기술 스택

- **Python 3.10+**: 주 개발 언어
- **OpenCV**: 컴퓨터 비전 및 이미지 처리
- **NumPy**: 수치 연산
- **PyQt5**: GUI 프레임워크
- **pandas**: 데이터 관리

## 📊 측정 정밀도

| 거리 | 예상 정밀도 |
|------|------------|
| 20cm | ±2-3mm     |
| 30cm | ±3-4mm     |
| 40cm | ±4-5mm     |
| 50cm | ±5-8mm     |

## 🛠️ 개발 상태

현재 프로젝트는 **기획 및 문서화 단계**입니다.

### 완료된 작업
- [x] 프로젝트 기획 및 요구사항 정의
- [x] 기술 문서 작성
- [x] 프로젝트 구조 설계

### 진행 중인 작업
- [ ] 가상환경 및 의존성 설정
- [ ] 카메라 캡처 모듈 구현
- [ ] 캘리브레이션 시스템 개발

### 향후 계획
- [ ] 스테레오 비전 알고리즘 구현
- [ ] 물체 검출 및 측정 기능
- [ ] GUI 개발
- [ ] 테스트 및 최적화

자세한 로드맵은 [프로젝트 개요 문서](docs/project_overview.md#개발-로드맵)를 참조하세요.

## 💡 사용 예시

```python
# 예시 코드 (개발 예정)
from src.measurement import StereoMeasurement

# 측정 시스템 초기화
measurer = StereoMeasurement(camera_left=0, camera_right=1)

# 캘리브레이션 로드
measurer.load_calibration('data/calibration/calibration_data.pkl')

# 물체 측정
result = measurer.measure()

print(f"가로: {result['width']:.2f} mm")
print(f"세로: {result['height']:.2f} mm")
print(f"높이: {result['depth']:.2f} mm")
```

## 🤝 기여

기여를 환영합니다! 다음과 같이 기여할 수 있습니다:

1. 이 리포지토리를 Fork
2. Feature 브랜치 생성 (`git checkout -b feature/AmazingFeature`)
3. 변경사항 커밋 (`git commit -m 'Add some AmazingFeature'`)
4. 브랜치에 Push (`git push origin feature/AmazingFeature`)
5. Pull Request 생성

## 📝 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 📧 연락처

프로젝트 관리자: [@ArianSung](https://github.com/ArianSung)

프로젝트 링크: [https://github.com/ArianSung/project-tri-depth](https://github.com/ArianSung/project-tri-depth)

## 🙏 감사의 말

- OpenCV 커뮤니티
- 스테레오 비전 연구자들
- 오픈소스 기여자들

---

**Last Updated**: 2025-10-24
