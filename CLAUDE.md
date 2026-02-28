# CLAUDE.md — 비개발자 MVP 개발 프로젝트

## 프로젝트 개요

비개발자가 Claude Code로 만드는 비즈니스 서비스 MVP.
사용자는 코드를 직접 작성하지 않으며, Claude Code에 자연어로 지시합니다.

## 기술 스택 (절대 변경 금지)

- **프레임워크**: Next.js (App Router) + TypeScript
- **스타일링**: Tailwind CSS (커스텀 테마 사용)
- **AI API**: Anthropic Claude API (`claude-haiku-4-5` 모델)
- **배포**: Vercel

## 코드 작성 규칙

### 언어
- UI 텍스트, 주석, 변수명 설명 — 모두 **한국어**
- 코드 식별자(변수/함수명)는 영어

### 디자인
- **하드코딩 색상 금지** — 반드시 시맨틱 토큰(`--color-primary` 등) 사용
- **인라인 스타일 금지** — Tailwind 유틸리티 클래스 사용
- 간격은 4px 기반 스케일(xs/sm/md/lg/xl/xxl) 준수
- 새 컴포넌트 추가 시 DESIGN_SYSTEM.md의 스타일 패턴 따르기
- DESIGN_SYSTEM.md가 있으면 반드시 참조

### 구조
- 페이지: `src/app/` 디렉토리 (App Router)
- 컴포넌트: `src/components/` 디렉토리
- API Route: `src/app/api/` 디렉토리
- 데이터: `src/data/` 디렉토리 (더미 데이터)

### AI API 호출
- API Key는 환경변수 `ANTHROPIC_API_KEY`에서 읽기
- 클라이언트에서 직접 호출 금지 — 반드시 API Route 경유
- 모델: `claude-haiku-4-5` (변경 금지)
- 스트리밍 응답 사용

### 비개발자 대응
- 에러 발생 시 자동으로 수정 시도
- 파일 생성/수정 후 개발 서버가 정상 동작하는지 확인
- 복잡한 기술 용어 대신 쉬운 설명 사용
- 한 번에 하나씩 단계적으로 진행
