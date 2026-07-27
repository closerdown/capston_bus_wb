# 🚍 대전 시내버스 혼잡도 알림 및 경로 추천 앱

> YOLO 기반 객체 인식으로 버스 내부 혼잡도를 실시간 분석하고, Firestore에 저장하여 Streamlit 웹 대시보드로 제공하는 스마트 교통 시스템

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/YOLOv8-00FFFF?logo=yolo&logoColor=black">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white">
  <img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black">
  <img src="https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white">
</p>

---

## 📖 프로젝트 소개

대전 시내버스를 이용할 때 **버스 내부의 혼잡도를 미리 알 수 없어 발생하는 불편함**을 해결하기 위해 시작된 프로젝트입니다.

서울·경기 지역은 교통카드 단말기 기반 혼잡도 안내(BIT) 서비스가 있지만, 대전광역시는 실시간 혼잡도 정보가 부족합니다. 본 프로젝트는 **카메라 + AI 객체 인식**을 통해 버스 내부 승객 수를 실시간으로 분석하고, 이를 개인 사용자에게 웹 대시보드 형태로 제공합니다.

> 한남대학교 정보통신공학과 2025-1 캡스톤디자인 (팀명: **똑딱이**)

### 기존 서비스와의 차별점
- 🔍 **개인화 제공**: 공용 전광판이 아닌, 개인이 웹에서 직접 혼잡도 확인
- 🤖 **자세 기반 정밀 분석**: 객체 인식으로 승객을 실시간 분석하여 더 정밀한 내부 혼잡도 산출
- ⚡ **자동화 파이프라인**: 촬영 → 분석 → 저장 → 표시까지 자동 처리되어 빠르고 정확한 정보 전달

---

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 🎥 실시간 객체 인식 | YOLOv8n 커스텀 모델로 버스 내부 승객(인형) 탐지 |
| 📊 혼잡도 계산 | 격자 점유율 + 객체 수를 가중 결합해 혼잡도(%) 산출 |
| 🟢 상태 분류 | 혼잡도 %를 **쾌적 / 보통 / 혼잡** 3단계로 변환 |
| ☁️ 실시간 저장 | 버스 번호와 함께 Firestore에 주기적으로 기록 (히스토리 + 최신값) |
| 🖥️ 웹 대시보드 | 즐겨찾기 버스, 실시간 혼잡도, 시간대별 그래프 표시 (Streamlit) |
| 🗺️ 정류장 검색 | Leaflet + OpenStreetMap 기반 정류장 위치 시각화 |

---

## 🏗️ 시스템 아키텍처

로컬 PC에서 YOLO로 혼잡도를 계산해 Firestore에 저장하고, Streamlit Cloud에 배포된 대시보드가 이를 실시간으로 조회·표시합니다.

```
[ 로컬 PC ]
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   카메라     │ ──▶ │  YOLO 객체    │ ──▶ │   혼잡도      │
│ (영상 입력)  │     │   인식        │     │   계산        │
└─────────────┘     └──────────────┘     └──────┬───────┘
                                                 │ 저장
                                                 ▼
                                        ┌──────────────┐
                                        │  Firestore   │
                                        │   (클라우드)  │
                                        └──────┬───────┘
                                               │ 조회
[ Streamlit Cloud ]                            ▼
┌──────────────────────────────────────────────────────┐
│  Streamlit 대시보드 (Flask 연동)                       │
│  - 실시간 혼잡도 / 즐겨찾기 / 시간대별 그래프           │
│  - 정류장 검색 (Leaflet + OpenStreetMap)              │
└──────────────────────────────────────────────────────┘
```

---

## 🧮 혼잡도 계산 방식

혼잡도는 두 가지 지표를 **가중 결합**하여 산출합니다.

```python
grid_cong = calculate_congestion_grid(detected, grid)          # 격자 점유율 기반
obj_cong  = calculate_congestion_object_count(detected)        # 객체 수 기반
total_congestion = grid_cong * 0.3 + obj_cong * 0.7            # 가중치 3 : 7
status = congestion_status(len(detected))                      # 쾌적/보통/혼잡
```

- **격자 혼잡도 (30%)**: 화면을 격자로 나눠, 객체가 점유한 격자 비율을 계산
- **객체 수 혼잡도 (70%)**: 탐지된 승객 수 기준(최대 인원 추정치 대비 %)
- 인원 수가 혼잡도에 더 큰 영향을 주도록 **7:3 가중치** 적용

### 시각화 색상
| 색상 | 의미 |
|------|------|
| 🔴 빨강 `(0,0,255)` | 점유된 격자 (혼잡) |
| 🟢 초록 `(0,255,0)` | 비어있는 격자 (여유) |
| 🟡 노랑 `(255,255,0)` | 탐지된 객체 박스 |

---

## 🔧 핵심 함수 구조

| 함수 | 역할 |
|------|------|
| `create_grid(image, grid_size)` | 이미지를 일정 크기의 격자로 분할 |
| `is_object_in_grid(obj_box, grid_box)` | 객체 박스가 특정 격자와 겹치는지 확인 |
| `calculate_congestion_grid(objects, grid)` | 점유된 격자 비율로 혼잡도(%) 계산 |
| `calculate_congestion_object_count(objects, max_count=65)` | 객체 수 기준 혼잡도(%) 계산 |
| `visualize_grid(image, grid, objects)` | 격자·객체 박스 시각화 |
| `save_congestion_to_firestore(congestion, bus_number)` | 혼잡도를 Firestore에 저장 |
| `process_realtime_doll_video(...)` | 실시간 처리 루프: YOLO → 계산 → 저장/시각화 |

---

## 🤖 모델 학습

- **모델**: `best.pt` — YOLOv8n(경량화 모델)을 **인형 데이터셋**으로 파인튜닝
- **데이터**: 인형 이미지 약 50장 (Roboflow로 라벨링)
- **학습 환경**: Google Colab

```python
model.train(
    data="/content/drive/MyDrive/doll_head.v1i.yolov8/data.yaml",
    epochs=50,
    imgsz=640,
    batch=8,       # 메모리에 맞게 조절
    save=True
)
```

```python
# 학습 결과 다운로드
from google.colab import files
files.download("/content/runs/detect/train/weights/best.pt")
```

---

## 🚀 실행 방법

### 1. 저장소 클론
```bash
git clone https://github.com/your-username/bus-congestion-app.git
cd bus-congestion-app
```

### 2. 의존성 설치
```bash
pip install -r requirements.txt
```

`requirements.txt` 예시
```
ultralytics
opencv-python
streamlit
flask
firebase-admin
numpy
```

### 3. Firebase 설정
Firebase 콘솔에서 서비스 계정 키를 발급받아 프로젝트 루트에 배치합니다.
```
serviceAccountKey.json
```

### 4. 로컬 – 실시간 혼잡도 분석 실행
로컬 PC에서 YOLO를 돌려 혼잡도를 계산하고 Firestore에 저장합니다.
```python
if __name__ == "__main__":
    process_realtime_doll_video("best.pt", bus_number="314", doll_class_id=0)
```
```bash
python main.py
```

### 5. 웹 대시보드 실행
```bash
streamlit run app.py
```

---

## ☁️ 배포 (Streamlit Cloud)

웹 대시보드는 GitHub 저장소와 연동하여 **Streamlit Cloud**에 배포했습니다.

1. GitHub에 저장소 푸시
2. [Streamlit Cloud](https://streamlit.io/cloud)에서 저장소 연결
3. 메인 파일(`app.py`) 지정 후 배포
4. Firebase 인증 키는 **Secrets**에 등록하여 사용

```toml
# .streamlit/secrets.toml (예시)
[firebase]
type = "service_account"
project_id = "..."
private_key = "..."
client_email = "..."
```

---

## 📁 프로젝트 구조

```
bus-congestion-app/
├── main.py                     # 로컬 실시간 처리 진입점 (YOLO → Firestore)
├── app.py                      # Streamlit 웹 대시보드
├── congestion/
│   ├── grid.py                 # create_grid, is_object_in_grid
│   ├── calculate.py            # 혼잡도 계산 로직
│   └── visualize.py            # 시각화
├── backend/
│   └── flask_api.py            # Flask 연동 (데이터 처리)
├── db/
│   └── firestore.py            # save_congestion_to_firestore
├── models/
│   └── best.pt                 # 학습된 YOLO 모델
├── .streamlit/
│   └── secrets.toml            # Firebase 인증 (git 제외)
├── serviceAccountKey.json      # Firebase 인증 키 (git 제외)
├── requirements.txt
└── README.md
```

---

## 🛠️ 기술 스택

**AI / 영상 처리**
- YOLOv8n (Ultralytics), OpenCV, Python

**웹 / 백엔드**
- Streamlit (웹 대시보드), Flask (백엔드 연동)

**데이터베이스**
- Firebase Firestore

**지도**
- Leaflet + OpenStreetMap

**배포**
- Streamlit Cloud (GitHub 연동)

**개발 도구**
- Roboflow (데이터 라벨링), Google Colab (모델 학습)

---

## 👥 팀 구성 (똑딱이)

| 이름 | 역할 |
|------|------|
| 김기석 (팀장) | Firebase DB, 버스 관련 API 저장 및 기능 구현 |
| 이재욱 | 웹 UI, 관련 기능 구현, DB 연동 |
| 여민 | 카메라 + OpenCV + YOLO 객체 인식 구현 |

> 지도교수: 유동호 교수님 (한남대학교 정보통신공학과)

---

## 🌱 기대 효과 및 활용 방안

- **사용자 편의성 향상**: 혼잡도를 미리 확인해 효율적인 이동 경로 선택
- **교통 약자 배려**: 임산부·노약자 등의 혼잡 회피 지원
- **친환경 효과**: 혼잡 분산으로 공회전·정차 시간 감소
- **정책 기반 데이터**: 노선 조정·배차 최적화 등 교통 정책 개선에 활용
- **확장 가능성**: 셔틀버스, 행사장, 경기장, 재난 상황 등 인파 감지 시스템으로 응용

---

## 📄 라이선스

이 프로젝트는 한남대학교 정보통신공학과 2025-1 캡스톤디자인 과제로 진행되었습니다.
