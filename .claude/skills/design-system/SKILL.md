---
name: design-system
description: 디자인 시스템 구축 워크플로우. 컬러 팔레트 3안 비교 → 토큰 생성 → 프리뷰 → CLAUDE.md 등록까지 전 과정을 안내합니다.
disable-model-invocation: true
argument-hint: "[서비스명] [서비스 설명]"
allowed-tools: Read, Write, Edit, Bash(npx *), Bash(open *)
---

# 디자인 시스템 구축

서비스 "$0"의 디자인 시스템을 구축합니다.
서비스 설명: $1

## 전체 워크플로우

아래 3단계를 순서대로 진행합니다. 각 단계마다 사용자 확인을 받습니다.

---

## Step 1: 컬러 팔레트 3안 비교

서비스 특성에 맞는 **3가지 컬러 팔레트**를 제안합니다.

생성할 것:
- `public/design-preview/color-palettes.html` — 3안을 나란히 비교하는 HTML

각 안에 포함할 것:
- Primary, Secondary, Background, Surface, Text, Accent 색상
- 성공/경고/에러 상태 색상
- 각 안에 카드 UI 샘플과 버튼 샘플

HTML을 생성한 뒤 브라우저에서 열어서 사용자에게 보여줍니다.
사용자가 안을 선택할 때까지 기다립니다.

---

## Step 2: 디자인 시스템 파일 생성

선택된 팔레트를 기반으로 3개 파일을 생성합니다:

### 1. `src/app/globals.css`
CSS 변수로 디자인 토큰 정의:
- **Primitive 토큰**: 순수 색상값 (예: `--brown-600: #6B4226`)
- **Semantic 토큰**: 의미 부여 (예: `--color-primary: var(--brown-600)`)
- **Component 토큰**: 용도별 (예: `--btn-primary-bg: var(--color-primary)`)

### 2. `tailwind.config.ts`
CSS 변수를 Tailwind에 연결하여 `bg-primary`, `text-secondary` 등으로 사용 가능하게 합니다.

### 3. `DESIGN_SYSTEM.md`
AI가 참조할 디자인 규칙 문서. 다음을 포함:
- 컬러 팔레트 (Primitive → Semantic 매핑 표)
- 타이포그래피 (h1~h4, 본문, 캡션의 크기/굵기/행간)
- 간격 체계 (4px 기반: xs=4, sm=8, md=12, lg=16, xl=24, xxl=32)
- 카드 스타일 (그림자, 모서리, 패딩)
- 버튼 스타일 (Primary, Secondary, Ghost — 기본/호버/비활성)
- 입력 필드 스타일 (기본/포커스/에러)
- 금지 사항 (하드코딩 색상 금지, 인라인 스타일 금지, 시맨틱 토큰만 사용)

파일 생성 후 프리뷰 HTML을 생성합니다:
- `public/design-preview/design-system.html` — 전체 컴포넌트 프리뷰
- 버튼 3종, 카드, 입력 필드, 색상 팔레트, 타이포그래피 스케일 포함

브라우저에서 열어서 사용자에게 보여줍니다.

---

## Step 3: 조정 및 등록

사용자 피드백에 따라 토큰 값을 수정합니다.
수정할 때마다 프리뷰 HTML도 함께 업데이트합니다.

사용자가 만족하면, CLAUDE.md에 디자인 규칙을 추가합니다:

```
## 디자인 시스템
- UI 구현 시 반드시 DESIGN_SYSTEM.md의 디자인 토큰 사용
- 하드코딩 색상 금지 — 반드시 시맨틱 토큰(--color-primary 등) 사용
- 인라인 스타일 금지 — Tailwind 유틸리티 클래스 사용
- 간격은 4px 기반 스케일(xs/sm/md/lg/xl/xxl) 준수
- 새 컴포넌트 추가 시 DESIGN_SYSTEM.md의 스타일 패턴 따르기
```

완료 후 사용자에게 결과를 요약합니다.
