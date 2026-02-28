# KOSTA 생성형 AI 비즈니스 서비스 개발 — 스타터 템플릿

Claude Code로 비즈니스 서비스 MVP를 만들기 위한 스타터 템플릿입니다.

## 사전 준비

### 1. Claude Code 설치

**macOS/Linux:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell 관리자):**
```powershell
irm https://claude.ai/install.ps1 | iex
```

### 2. Node.js 설치

[Node.js 22+](https://nodejs.org) 설치 (LTS 권장)

### 3. API Key 설정

강사가 제공한 Anthropic API Key를 Claude Code에 등록합니다:

```bash
claude config set --global apiKey "sk-ant-..."
```

## 사용 방법

### 프로젝트 시작

```bash
# 이 템플릿을 클론합니다
git clone https://github.com/frentis-ai-study/kosta-genai-starter.git [프로젝트명]
cd [프로젝트명]

# Claude Code 시작
claude
```

### 스킬 (슬래시 커맨드)

이 템플릿에는 3개의 스킬이 포함되어 있습니다:

| 커맨드 | 용도 | 사용 시점 |
|--------|------|----------|
| `/design-system [서비스명] [설명]` | 디자인 시스템 구축 | 화면 만들기 전 |
| `/add-ai-chat [서비스명]` | AI 채팅 연동 | UI 완성 후 |
| `/deploy [저장소명]` | GitHub + Vercel 배포 | 서비스 완성 후 |

### 워크플로우

```
1. Claude Code 시작
2. /design-system 으로 디자인 시스템 구축
3. Claude Code에 서비스 화면 생성 요청
4. /add-ai-chat 으로 AI 채팅 연동
5. /deploy 로 배포
```

## 기술 스택

| 기술 | 용도 |
|------|------|
| Next.js + TypeScript | 풀스택 프레임워크 |
| Tailwind CSS | 스타일링 |
| Claude API (Haiku) | AI 기능 |
| Vercel | 배포 |

## 포함된 규칙 (CLAUDE.md)

- 기술 스택 고정 (변경 불가)
- 디자인 토큰 시스템 강제 (하드코딩 색상 금지)
- API Key 보안 (환경변수만 사용)
- 한국어 UI
- 비개발자 대응 (에러 자동 수정, 단계적 진행)

## 문의

강사에게 문의하세요.
