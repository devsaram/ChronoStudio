<div align="center">
  <img src="./public/chrono.svg" alt="Chrono Studio Logo" width="88" height="88" />
  <h1>Chrono Studio</h1>
  <p><strong>올인원 인터랙티브 다중 트랙 역사 연표 스튜디오 (Interactive Multi-Track History Timeline)</strong></p>
  <p>
    국가·지역별 트랙으로 동시대 사건을 나란히 비교하고, 지도와 양방향으로 연동해 시공간 맥락을 파악하며, 제작한 연표를 바탕으로 암기 학습과 자동 퀴즈 복습까지 한 번에 진행할 수 있는 웹 애플리케이션입니다.
  </p>
  <p>
    <a href="https://chronostudio.vercel.app/" target="_blank"><strong>https://chronostudio.vercel.app/</strong></a>
  </p>
</div>

---

## 주요 기능

### 1. 시작화면 & 프로젝트 관리
* **시작화면 대시보드:** 서비스 안내와 함께 **새 프로젝트 생성**, **저장된 프로젝트 목록**, **`.chronostudio.json` 불러오기**, **예시 연표 체험하기(`동아시아 근세~근현대사 1500~1900`)** 제공
* **로컬 자동 저장 & 프로젝트 파일 검증:** 모든 프로젝트와 사용자 저장 위치·커스텀 태그를 `localStorage`에 자동 저장하며, 백업 파일은 `*.chronostudio.json` 형식으로 내보내고 불러올 때 파일명과 스키마 유효성을 검증
* **라이트 / 다크 테마:** `#38bdf8` · `#34d399` 포인트 테마 및 테마 전환 시 브랜드 로고(`chrono.svg` / `chrono_dark.svg`) 자동 전환

### 2. 다중 트랙 인터랙티브 연표 (가로 · 세로 뷰)
* **국가·지역별 트랙 관리:** 트랙 추가/삭제, 인라인 이름·색상(프리셋 및 컬러 팔레트) 편집, 보이기/숨기기, 드래그 앤 드롭 순서 변경
* **시맨틱 줌 (10% ~ 250%):** 초광역 축소(500년 단위)부터 연도 상세 뷰까지 자동 눈금·정보량 조절 (`Cmd/Ctrl + 마우스 휠` 지원)
* **동시대 가이드라인 & 빈 연도 압축:** 마우스 커서 위치의 연도를 모든 트랙에 관통 표시하며, 사건이 없는 긴 공백 구간은 물결선(`≈`)으로 압축(ON/OFF)
* **기간 사건 · 추상적 시기 · 복수 국가 지원:** 기간 사건(`startYear ~ endYear`)은 길이에 비례해 카드 자동 확장, 연도가 불분명한 시기(`16세기 후반`, `1650년경` 등)는 점선 테두리로 구분, 2개 이상 국가 연관 사건은 다색 포인트 바와 함께 겹침 없이 배치
* **인과 관계 포물선 화살표:** 사건 간 원인 → 결과 관계를 트랙 톤의 포물선 화살표로 연결하고 **드래그 핸들**로 곡률 자유 조절(카드 펼침/접힘 시 위치 실시간 추적)

### 3. 마크다운 사건 카드 & 편집 드로어
* **경량 마크다운 상세 설명:** `-` 말머리 기호(들여쓰기 포함), `1.` 번호 목록, `**굵게**`, `*기울임*`, `==형광펜==`(트랙 색상 자동 차용), `` `키워드` ``, `> 인용` 지원
* **빠른 편집 워크플로우:** 개별 카드 제목 클릭 또는 일괄 버튼으로 내용 펼치기/접기, 트랙 빈 공간 더블 클릭 시 해당 연도·국가가 자동 채워진 편집 드로어 오픈
* **재사용 가능한 커스텀 태그 & 저장 위치:** 직접 추가한 태그와 위치(지명 + 위도/경도 좌표 입력 또는 미니 지도 클릭)를 저장해 다른 사건에서도 재사용

### 4. 시공간 양방향 지도 연동
* **OpenStreetMap + Leaflet 기반:** 별도 API 키 없이 분할 뷰(35%) 및 전체 화면 확장 지원
* **연표 ↔ 지도 양방향 동기화:** 사건 클릭 시 해당 좌표로 부드럽게 이동(`flyTo`) 및 팝업 표시, 지도 마커 클릭 시 연표 해당 사건으로 자동 스크롤·하이라이트
* **시간 동기화 필터:** 현재 연표 뷰포트에 보이는 연도 범위의 마커만 선명하게 표시

### 5. 탐색 · 암기 학습 & 자동 퀴즈 모드
* **암기 가리기 & 복습 필터:** `연도 가리기` / `사건명 가리기` / `내용 가리기` 블러 처리(클릭 또는 `Space` 키로 정답 공개) 및 별표(`★`) 복습 대상 필터링
* **3종 자동 퀴즈 출제:** 현재 연표 데이터를 기반으로 **순서 맞추기**(드래그 앤 드롭/정렬), **동시대 사건 매칭**(4지선다), **지도 위치 퀴즈**(지도 핀 + 연도 힌트 4지선다) 자동 생성
* **오답 즉시 복습:** 채점 후 오답 항목마다 **`연표에서 위치 확인하기`** 버튼으로 탐색 모드의 해당 사건으로 바로 이동

### 6. 고해상도 내보내기
* **PNG / PDF 내보내기:** 카드 겹침과 텍스트 잘림이 없는 출력 전용 CSS Grid 연표로 고해상도(2x) 렌더링
* **프로젝트 백업:** `*.chronostudio.json` 포맷으로 전체 프로젝트 데이터 내보내기 및 불러오기

---

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| **프레임워크** | React 18, TypeScript 5, Vite 6, Tailwind CSS v4 |
| **아이콘** | Lucide React |
| **상태 관리 & 저장** | Zustand (`persist` 미들웨어 + `localStorage`) |
| **지도 엔진** | Leaflet, React-Leaflet (OpenStreetMap 타일) |
| **내보내기 & 포맷** | `html-to-image` (PNG), `jsPDF` (PDF), `*.chronostudio.json` |
| **호스팅** | Vercel (`vercel.json`) |

---

## 디렉토리 구조

```text
ChronoStudio/
├── index.html
├── vercel.json                   # Vercel Vite SPA 리라이트 및 정적 자산 캐시 헤더 설정
├── public/                       # 파비콘, webmanifest, 라이트/다크 브랜드 로고 (chrono.svg, chrono_dark.svg)
└── src/
    ├── App.tsx                   # 시작화면 및 모드 전환형 메인 워크스페이스
    ├── types/
    │   └── timeline.ts           # Project, CountryTrack, HistoryEvent, EventRelation, Quiz 타입
    ├── store/
    │   └── useTimelineStore.ts   # Zustand 전역 상태 및 localStorage 영속화
    ├── data/
    │   └── sampleProjects.ts     # 동아시아사 예시 템플릿, 빈 프로젝트 팩토리, 색상/태그 프리셋
    ├── utils/
    │   ├── exportTimeline.ts     # 겹침 없는 PNG/PDF 출력 및 *.chronostudio.json 내보내기·검증
    │   ├── quizGenerator.ts      # 3종 퀴즈 자동 생성기
    │   ├── simpleMarkdown.tsx    # 말머리·형광펜 등 경량 마크다운 렌더러
    │   ├── timelineScale.ts      # 빈 연도 공백 압축(물결선) 스케일 계산
    │   └── yearFormat.ts         # 기원전(BC)/기간/추정(~년경) 연도 포맷터
    └── components/
        ├── home/                 # HomeScreen (시작화면, 서비스 안내, 저장된 프로젝트 목록, JSON 불러오기)
        ├── layout/               # Header, Sidebar
        ├── timeline/             # TimelineCanvas, EventCard
        ├── editor/               # EventDrawer
        ├── map/                  # MapPanel
        └── quiz/                 # QuizWorkspace
```

---

## 주요 단축키 & 조작

| 단축키 / 조작 | 동작 |
| --- | --- |
| `Space` | (탐색·학습 모드) 선택한 사건 정답 공개 토글 (미선택 시 전체 정답 공개) |
| `Cmd/Ctrl + 마우스 휠` | 연표 시맨틱 줌 확대 / 축소 (10% ~ 250%) |
| `트랙 빈 공간 더블 클릭` | 해당 연도·국가가 자동 입력된 새 사건 편집 드로어 열기 |
| `Enter` / `Esc` | 프로젝트 제목 인라인 편집 저장 / 취소 |

---

### Vercel 배포
* **서비스 URL:** https://chronostudio.vercel.app/
* 프로젝트 루트에 [vercel.json](./vercel.json)이 구성되어 있어 Vercel에서 Vite SPA 빌드 및 정적 자산 캐싱으로 배포됩니다.
