---
name: deploy
description: GitHub 업로드 + Vercel 배포 가이드. 코드를 GitHub에 올리고 Vercel 배포 절차를 안내합니다.
disable-model-invocation: true
argument-hint: "[저장소명]"
allowed-tools: Read, Bash(git *), Bash(gh *), Bash(npx *)
---

# 서비스 배포

프로젝트를 GitHub에 업로드하고 Vercel 배포를 안내합니다.
저장소명: $ARGUMENTS

## 사전 확인

다음을 확인합니다:
1. `git --version` — Git 설치 여부
2. `gh auth status` — GitHub CLI 로그인 여부
3. `.gitignore`에 `.env.local`이 포함되어 있는지
4. 빌드 에러가 없는지 (`npm run build`)

문제가 있으면 하나씩 해결합니다.

## Step 1: 빌드 확인

배포 전 빌드가 성공하는지 확인합니다:

```bash
npm run build
```

빌드 에러가 있으면 수정합니다.

## Step 2: GitHub 업로드

### .gitignore 확인

다음 파일이 반드시 `.gitignore`에 포함되어야 합니다:
- `.env.local` (API Key 보호)
- `node_modules/`
- `.next/`

### Git 초기화 및 커밋

```bash
git init
git add .
git commit -m "Initial commit: 서비스 MVP"
```

### GitHub 저장소 생성 및 푸시

```bash
gh repo create $ARGUMENTS --public --source=. --push
```

완료 후 GitHub URL을 사용자에게 알려줍니다.

## Step 3: Vercel 배포 안내

Vercel은 웹 UI에서 진행합니다. 다음 절차를 안내합니다:

### 1. Vercel 가입
- [vercel.com](https://vercel.com) 접속
- **"Continue with GitHub"** 클릭
- GitHub 계정으로 로그인

### 2. 프로젝트 가져오기
- **"Add New..." → "Project"** 클릭
- **"Import Git Repository"**에서 `$ARGUMENTS` 선택
- Framework Preset이 "Next.js"로 감지되는지 확인

### 3. 환경 변수 설정
- **"Environment Variables"** 섹션 펼치기
- Key: `ANTHROPIC_API_KEY`
- Value: (강사가 제공한 API Key)

### 4. 배포
- **"Deploy"** 클릭
- 1~3분 대기
- 완료 시 URL 제공됨 (예: `https://$ARGUMENTS.vercel.app`)

## Step 4: 배포 후 안내

사용자에게 다음을 안내합니다:

### 업데이트 방법
코드 수정 후 GitHub에 푸시하면 Vercel이 자동 재배포합니다:
```bash
git add .
git commit -m "업데이트: [변경 내용]"
git push
```

### 비용
- Vercel 호스팅: 무료 (Hobby 플랜)
- Claude API (Haiku): 사용량 기반, 월 $3~5 수준

### API Key 관리
- API Key는 Vercel 환경 변수에만 저장
- 코드에 직접 쓰면 안 됨
- Key가 노출되면 즉시 재발급
