---
name: add-ai-chat
description: AI 채팅 기능을 서비스에 연동합니다. 시스템 프롬프트 설정, API Route 생성, 스트리밍 응답, 프롬프트 튜닝까지.
disable-model-invocation: true
argument-hint: "[서비스명]"
allowed-tools: Read, Write, Edit, Bash(npx *), Bash(curl *)
---

# AI 채팅 연동

"$ARGUMENTS" 서비스에 AI 채팅 기능을 연동합니다.

## 사전 확인

다음을 확인합니다:
1. `.env.local`에 `ANTHROPIC_API_KEY`가 설정되어 있는지
2. AI 상담 페이지(채팅 UI)가 이미 존재하는지
3. CLAUDE.md에 기술 스택이 정의되어 있는지

`.env.local`이 없으면 사용자에게 API Key를 요청합니다.
채팅 UI가 없으면 먼저 채팅 UI를 생성합니다.

## Step 1: 시스템 프롬프트 설계

서비스의 시스템 프롬프트를 `src/data/system-prompt.ts`에 생성합니다.

시스템 프롬프트에 포함할 것:
- 서비스 소개와 AI 역할 정의
- 보유 데이터 기반 응답 (더미 데이터 참조)
- 응답 톤 (친근한 상담사)
- 응답 길이 제한 (3~5문장)
- 금지 사항 (경쟁사 언급, 할루시네이션 방지)
- 처리 불가 요청 시 안내 멘트

사용자에게 프롬프트 내용을 보여주고 확인을 받습니다.

## Step 2: API Route 생성

`src/app/api/chat/route.ts`에 AI API 호출 엔드포인트를 생성합니다:

- Anthropic SDK (`@anthropic-ai/sdk`) 사용
- 모델: `claude-haiku-4-5`
- max_tokens: 1024
- 스트리밍 응답 (ReadableStream)
- 시스템 프롬프트 적용
- 에러 핸들링

필요한 패키지를 설치합니다:
```bash
npm install @anthropic-ai/sdk
```

## Step 3: 채팅 UI 연동

기존 채팅 UI 페이지를 수정하여 API Route와 연결합니다:

- 메시지 전송 시 `/api/chat`으로 POST 요청
- 스트리밍 응답을 실시간으로 표시 (글자가 하나씩 나타남)
- AI 응답 중 "생각 중..." 로딩 표시
- 대화 기록 유지
- 추천 질문 버튼 동작 연결

## Step 4: 테스트

개발 서버에서 다음을 테스트합니다:
1. 기본 질문에 대한 AI 응답
2. 추천 질문 버튼 동작
3. 스트리밍 응답 표시
4. 연속 대화 기록 유지

문제 발견 시 자동으로 수정합니다.

## 완료

연동 결과를 요약하고, 프롬프트 튜닝이 필요한 부분을 안내합니다.
튜닝 방법: 시스템 프롬프트(`src/data/system-prompt.ts`)를 수정하면 AI 응답이 바뀝니다.
