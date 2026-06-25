# ⏳ 크로노스 (Chronos) — 프리미엄 D-Day 카운터

구글 **Material Design 3 (M3)** 가이드라인을 준수하여 제작된 반응형 프리미엄 D-Day 카운터 웹 애플리케이션입니다.

> 중요한 순간까지 남은 시간을 아름다운 UI와 정밀한 실시간 카운터로 확인하세요.

---

## ✨ 주요 기능 (Key Features)

- **🎨 Google Material Design 3 스타일링**
  - M3 컬러 시스템을 기반으로 한 감각적인 테마 및 색상 매핑
  - 시스템 설정 및 사용자 선택에 대응하는 부드러운 다크/라이트 모드 지원 (테마 전환 애니메이션 및 설정 유지)
  - 모바일 퍼스트 대응 및 세련된 바텀 네비게이션, 모달 시트 UI 제공

- **⏱️ 초 단위 실시간 카운터 (Dynamic Ticker)**
  - 타이머를 매초마다 갱신하여 목표 시간까지 남은 날짜, 시간, 분, 초를 실시간으로 정확하게 표시

- **📅 당일 포함 옵션 제공**
  - D-Day 당일부터 1일로 계산하는 옵션(당일 포함)을 켜고 끌 수 있어 시험, 기념일 등 다양한 목적에 맞춘 계산 가능

- **🏷️ 카테고리별 분류 및 검색**
  - 개인, 학업, 업무, 여행, 기타 등 5가지 카테고리 태그 및 맞춤형 아이콘 매핑
  - 검색창을 통해 등록한 일정의 제목으로 실시간 검색 가능

- **📊 진행 상태 바 (Progress Bar)**
  - 일정 생성 시점부터 목표 시점까지의 전체 기간 대비 현재 진행률을 백분율 상태 바로 시각화

- **💾 데이터 자동 저장 (LocalStorage)**
  - 등록한 일정 목록 및 사용자가 설정한 다크/라이트 테마 상태를 브라우저 내 로컬 스토리지에 영구 보존

---

## 🛠️ 기술 스택 (Tech Stack)

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla JS)
- **Styling**: [Tailwind CSS](https://tailwindcss.com) (CDN)
- **Fonts & Icons**:
  - Fonts: Google Fonts (Roboto Flex, Noto Sans KR)
  - Icons: Material Symbols Outlined

---

## 🚀 시작하기 (Getting Started)

본 프로젝트는 추가적인 서버 구성이나 빌드 과정 없이, 웹 브라우저에서 즉시 실행이 가능한 단일 페이지 웹 애플리케이션(SPA)입니다.

### 1. 로컬에서 실행하기
프로젝트 폴더 내의 `index.html` 파일을 웹 브라우저(Chrome, Safari, Edge 등)로 직접 열어 실행할 수 있습니다.

```bash
# 저장소 복사
git clone https://github.com/sshong-bit/ddayApplicationTest.git

# 폴더 이동
cd ddayApplicationTest

# index.html 실행 (더블 클릭 혹은 VS Code Live Server 이용 권장)
```

---

## 📂 파일 구조 (File Structure)

```text
calAPP/
├── index.html        # 메인 어플리케이션 소스 코드 (HTML/CSS/JS 통합)
└── README.md         # 프로젝트 소개 및 안내 문서
```

---

## 📝 라이선스 (License)

Copyright © 2026 크로노스. Google Material Design 3 Spec.
Licensed under the [MIT License](LICENSE).
