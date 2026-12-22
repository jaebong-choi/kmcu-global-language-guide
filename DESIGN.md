---
project: "계명문화대학교 공인 어학시험(영어·일본어) 비교 및 독학 안내"
reference_base: "bowen31337/apple-design (Apple HIG 8pt Grid & SF Optics) + KMCU Single Brand Accent"
version: "2026.12"
tokens:
  colors:
    bg_canvas: "#FFFFFF"
    bg_grouped: "#F5F5F7"
    ink_primary: "#1D1D1F"
    ink_secondary: "#515154"
    ink_muted: "#6E6E73"
    separator: "#D2D2D7"
    separator_light: "#E8E8ED"
    accent_primary: "#C8102E"
    accent_soft: "#FDF2F4"
  typography:
    font_sans: '-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "Pretendard Variable", "Pretendard", "Apple SD Gothic Neo", "Noto Sans KR", "Noto Sans JP", "Malgun Gothic", sans-serif'
    h1_desktop: "38px"
    h1_mobile: "26px"
    h2_desktop: "22px"
    h2_mobile: "19px"
    body_size: "16px"
    line_height_body: 1.65
    word_break: "keep-all"
    numeric_variant: "tabular-nums"
  geometry:
    radius_base: "8px"
    grid_unit: "8px"
    touch_target_min: "44px"
    shadow: "none"
  motion:
    ease_apple: "cubic-bezier(0.32, 0.72, 0, 1)"
    animated_properties: ["transform", "opacity"]
  layout:
    max_width: "980px"
    breakpoint_tablet: "768px"
    breakpoint_mobile: "640px"
---

# DESIGN.md — 계명문화대학교 공인 어학시험 비교 및 독학 안내

## 프로젝트 목적 (3줄 정의)

1. **대상 독자**: 공인 영어·일본어 시험을 준비하는 계명문화대학교 재학생.
2. **핵심 행동 하나**: 목적에 맞는 시험을 표로 빠르게 비교해 고르고, 재학생 할인과 무료 독학 사이트 링크를 바로 확인하는 것.
3. **실제 자료**: 계명문화대학교 공식 워드마크·심볼마크와 2026년 각 시험 주관처(ETS, YBM, ACTFL/멀티캠퍼스, 주한영국문화원·IDP, JLPT 실시위원회) 현행 규정 기준 영어 5종·일본어 4종 정보.

> **기준 시스템 적용 메모**: `bowen31337/apple-design`의 Apple HIG 원칙(8pt 간격 그리드, SF 옵티컬 타이포그래피, `#1D1D1F` / `#F5F5F7` 중립 표면, `44px` 터치 타겟, 슬라이딩 세그먼트 컨트롤)을 출발점으로 삼고, 계명문화대학교 공식 크림슨(`#C8102E`) 단일 강조색과 `landing-design-md`의 무블러·무그림자·단일 모서리 반경(`8px`) 규칙을 결합했습니다.

---

## 1. 시각 테마 및 분위기 (Visual Theme & Atmosphere)

- **구체적 레퍼런스**: Apple 제품 사양 비교 페이지처럼 불필요한 설명과 장식을 걷어내고 표와 여백만으로 정보가 바로 읽히는 안내 문서.
- **표면 구성**: 순백 바탕(`#FFFFFF`)과 Apple 라이트 그레이 표면(`#F5F5F7`), 얇은 헤어라인(`#D2D2D7`, `#E8E8ED`)만으로 영역을 구분합니다.

---

## 2. 색상 팔레트 및 역할 (Color Palette & Roles)

| 역할 | CSS 변수 | Hex 값 | 사용처 |
|---|---|---|---|
| 기본 배경 | `--bg-canvas` | `#FFFFFF` | 페이지 바탕, 표 셀, 세그먼트 활성 카드 |
| 보조 표면 | `--bg-grouped` | `#F5F5F7` | 세그먼트 트랙, 표 헤더, 독학 요약 배경 |
| 주 잉크 | `--ink-primary` | `#1D1D1F` | 제목, 시험명, 핵심 수치 |
| 보조 잉크 | `--ink-secondary` | `#515154` | 본문, 표 내용, 학습 요령 |
| 약한 잉크 | `--ink-muted` | `#6E6E73` | 각주, 부가 정보, 완료된 항목(WCAG AA 충족) |
| 기본 구분선 | `--separator` | `#D2D2D7` | 섹션 경계, 버튼·세그먼트 테두리 |
| 옅은 구분선 | `--separator-light` | `#E8E8ED` | 표 행 구분선 |
| 단일 강조색 | `--accent-primary` | `#C8102E` | 활성 탭 하단선, 대학연합 할인 금액, 링크 호버 |
| 옅은 강조 배경 | `--accent-soft` | `#FDF2F4` | 할인 강조 뱃지(제한적 사용) |

---

## 3. 타이포그래피 규칙 (Typography Rules)

- **SF 옵티컬 스케일 + 한글 `Pretendard` + 일본어 `Noto Sans JP`**: 큰 제목일수록 자간을 좁히고(`-0.03em`), 본문과 표는 읽기 편한 간격을 유지합니다.
- **한글 조판 필수 규칙**: `word-break: keep-all`, `overflow-wrap: break-word`, 숫자·금액·기간 `font-variant-numeric: tabular-nums`, 한글 양수 자간 금지.

| 계층 | 데스크톱 | 모바일 | 굵기 | 줄간격 | 자간 |
|---|---|---|---|---|---|
| 문서 제목 (`H1`) | `38px` | `26px` | `700` | `1.22` | `-0.03em` |
| 섹션 제목 (`H2`) | `22px` | `19px` | `700` | `1.32` | `-0.02em` |
| 본문 (`body`) | `16px` | `15.5px` | `400` | `1.65` | `-0.005em` |
| 표·링크 목록 | `14.5px` | `14px` | `400` | `1.55` | `0` |
| 각주·메타 | `13px` | `12.5px` | `400` | `1.50` | `0` |

---

## 4. 컴포넌트 스타일 및 모션 (Components & Motion)

- **단일 모서리 반경**: 모든 인터랙티브 요소·표 래퍼·세그먼트 컨트롤·체크박스는 `--radius-base: 8px` 하나로 통일합니다.
- **최소 터치 타겟**: 세그먼트 버튼, 시험 탭, 체크리스트 행은 최소 `44px` 높이를 보장하고 `:focus-visible` 외곽선을 제공합니다.
- **슬라이딩 세그먼트 컨트롤**: `transform: translateX(...)`와 Apple 스프링 감쇠 곡선(`cubic-bezier(0.32, 0.72, 0, 1)`)만 사용해 레이아웃 재계산 없이 부드럽게 전환합니다. `prefers-reduced-motion: reduce`에서는 전환 시간을 `0s`로 축소합니다.

---

## 5. 레이아웃 원칙 (Layout Principles)

- **단일 중앙 컬럼(`max-width: 980px`)**: 좌측 사이드바 없이 표가 넉넉하게 펼쳐지는 단일 컬럼 구조, 본문·표 왼쪽 정렬.
- **8pt 간격 그리드**: 모든 패딩·마진·갭을 `8px` 배수(`8, 16, 24, 32, 48, 64px`, 미세 보정 `4px`)로 맞춥니다.
- **4개 핵심 블록 구성**: (1) 시험별 핵심 비교표 → (2) 목적별 빠른 선택표 → (3) 시험별 독학 사이트·공부법 3줄 → (4) 접수 전 필수 확인 5항목.

---

## 6. 깊이 및 구분선 (Depth & Elevation)

- `box-shadow: none`, `backdrop-filter` 미사용.
- 영역 구분은 `#FFFFFF` / `#F5F5F7` 배경 대비와 `1px solid #D2D2D7` / `#E8E8ED` 헤어라인으로만 처리합니다.

---

## 7. 하지 않을 것 — AI 티 금지 목록 (Don'ts)

- 보라·파랑 그라데이션, 유리 효과(`backdrop-filter`), 부드러운 카드 그림자, 이모지·반짝이 아이콘을 쓰지 않는다.
- 3열 아이콘 카드 반복, 불필요한 막대 그래프, 장문 설명 문단, 지어낸 통계·후기를 넣지 않는다.
- 금지 표현(`~의 모든 것`, `완벽한`, `혁신적인`, `새로운 여정`, `한눈에`, `손쉽게`, `지금 바로 시작하세요`, `당신의 꿈을 현실로`)과 `~할 수 있습니다` 반복, 과한 느낌표를 쓰지 않는다.

---

## 8. 반응형 및 인쇄 동작 (Responsive & Print)

- **`1440px` / `768px` / `375px`**: 모바일에서 가로 오버플로 `0px` 유지(넓은 표만 내부 `.table-scroll`에서 가로 스크롤).
- **A4 인쇄(`@media print`)**: 버튼과 탭 컨트롤을 숨기고 영어 5종·일본어 4종 비교표와 독학 목록을 모두 펼쳐 인쇄합니다.
