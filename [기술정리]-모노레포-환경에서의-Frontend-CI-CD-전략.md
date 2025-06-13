> 작성자: 고민지(20210579)
> <br/>딸깍 클라이언트의 CI/CD 전략 및 구현 과정에 대한 아티클입니다.

<br/>

# 1️⃣ 모노레포에서의 husky CI 세팅 전략

### ✅ 개요
모노레포 환경에서 **프론트엔드 전용 CI (lint-staged + husky)**를 설정하기 위해, `frontend` 디렉토리를 기준으로 Husky를 분리 세팅하였습니다.

기본적으로 Husky는 `.git` 디렉토리를 기준으로 동작하기 때문에, **모노레포**에서는 다음과 같은 구조 선택이 필요합니다:

### ⚖️ 선택지 비교

| 방식 | 장점 | 단점 |
|------|------|------|
| 1. 루트 디렉토리에 .husky 설치 | 기존 방식과 호환됨, 여러 디렉토리에서 공용 사용 가능 | 프론트엔드만의 lint 규칙을 백엔드와 공유해야 함, 독립성 낮음 |
| 2. `frontend/.husky` 디렉토리에 별도로 설치 | 프론트 전용 룰과 툴을 독립적으로 관리 가능, 백엔드와 무관하게 유지 가능 | 스크립트 경로를 수정해야 함, 기존 Husky 방식 그대로는 동작하지 않음 |

✅ 우리는 **2번 방식**을 선택하여, 프론트엔드의 독립성과 관리 편의성을 확보하였습니다.

<br/>

## 🛠 설정 방법

### `frontend/package.json` 설정

```json
{
  "scripts": {
    "prepare": "cd .. && husky frontend/.husky"
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "next lint --fix",
      "prettier --write"
    ],
    "*.{css,md,json,yaml}": "prettier --write"
  }
}
```

- `prepare` 스크립트를 통해 husky를 **루트 경로에서** 실행하되, `frontend/.husky` 경로를 사용
- `lint-staged`는 프론트엔드에 맞는 룰만 포함

### 커밋 전 lint 자동 실행

```bash
cd frontend && npx lint-staged
```

> ✅ 정상적으로 커밋 시 lint 검사 진행 성공!
<img width="600" alt="개인 레포" src="https://github.com/user-attachments/assets/d5c0c211-0ce3-4fe6-8035-0b553232be4e" />

<br/>

## 🔍 정리

- 백엔드와 프론트엔드가 **독립적으로 lint 및 CI 설정**을 가질 수 있음
- 프로젝트 루트를 더럽히지 않고, **`frontend` 디렉토리 하위만을 위한 husky 구성 가능**
- CI 설정이 다르거나 분리된 브랜치 전략을 사용할 때 특히 유용

<br/>
<br/>

# 2️⃣ 비용 절감을 위한 Vercel 우회 배포 전략

## ✅ 개요
Vercel은 **개인 계정**에서는 무료로 프론트엔드를 배포할 수 있지만, **Organization 단위에서는 유료 요금제가 필요**합니다. 우리는 이 점을 활용하여, 팀 저장소에서 직접 배포하지 않고, **개인 저장소로 복제하여 배포하는 방식**을 통해 비용을 절감하고 있습니다.

<br/>

## 💡 전략 요약
- **메인 레포지토리**: 팀의 공식 저장소 (예: `organization/project`)
- **포크 레포지토리**: 팀원이 개인 계정에 포크한 저장소 (예: `gominzip/DDALKKAK`)
- **배포 브랜치**: `release-fe`
- **워크플로 동작**:
  - `release-fe` 브랜치에 푸시될 경우,
    - `output` 폴더를 빌드한 뒤
    - 개인 저장소(`gominzip/DDALKKAK`)의 `main` 브랜치로 push
    - Vercel은 개인 저장소를 감지하여 자동으로 배포

<br/>

## 🚀 배포용 워크플로 설정 (`.github/workflows/deploy.yml`)

```yaml
name: Deploy frontend to Vercel via separate repo

on:
  push:
    branches: [release-fe]

jobs:
  build:
    runs-on: ubuntu-latest
    container: pandoc/latex

    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v2

      - name: Install mustache (for build tools)
        run: apk add ruby && gem install mustache

      - name: Create output directory from frontend
        run: sh ./build.sh

      - name: Push to deploy repository
        uses: cpina/github-action-push-to-another-repository@main
        env:
          API_TOKEN_GITHUB: ${{ secrets.FE_AUTO_ACTIONS }}
        with:
          source-directory: "output"
          destination-github-username: gominzip
          destination-repository-name: DDALKKAK
          user-email: ${{ secrets.FE_EMAIL }}
          commit-message: ${{ github.event.commits[0].message }}
          target-branch: main
```

<br/>

## 👀 Preview 환경 확인용 워크플로 (`.github/workflows/preview.yml`)

```yaml
name: Preview

on:
  pull_request:
    branches: ["release-fe"]

jobs:
  vercel-preview:
    runs-on: ubuntu-latest

    env:
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}

    steps:
      - uses: actions/checkout@v4
      - run: npm install --global vercel@latest && npm install --global pnpm
      - run: vercel pull --yes --environment=preview --token=${{ secrets.VERCEL_TOKEN }}
      - run: vercel build --token=${{ secrets.VERCEL_TOKEN }}
      - id: deploy
        run: |
          vercel deploy --prebuilt --token=${{ secrets.VERCEL_TOKEN }} > vercel-output.txt
          echo "preview_url=$(cat vercel-output.txt)" >> $GITHUB_OUTPUT
      - uses: thollander/actions-comment-pull-request@v2
        with:
          message: |
            ✅ **Vercel Preview**  
            🔗 ${{ steps.deploy.outputs.preview_url }}
```

<br/>

### 팀 레포지토리에서의 워크플로 실행
<img width="600" alt="스크린샷 2025-06-13 오후 12 35 13" src="https://github.com/user-attachments/assets/086a4695-a5ad-43ce-afe6-22f684ba94dc" />
<img width="600" alt="워크플로" src="https://github.com/user-attachments/assets/9e83025c-89c0-4f2a-b3c6-cb56c35ce9fa" />

### 개인 레포지토리에서의 배포
<img width="600" alt="개인 레포" src="https://github.com/user-attachments/assets/e0db5600-b477-4736-b179-fa1e9eaf2fa2" />

### PR preview comment
<img width="600" alt="프리뷰" src="https://github.com/user-attachments/assets/263d25b2-49b1-4ad1-9308-9e32c9fdffa5" />

## 💰 효과
- `Vercel Organization` 요금제 불필요
- `Preview`/`Production` 환경 모두 개인 계정 내에서 무료로 운영 가능
- 팀원 전체의 배포 실험과 작업 흐름 유지

<br/>

## 📌 참고
- `build.sh`는 프론트엔드 번들링 결과를 `output` 폴더에 생성하는 스크립트입니다.
- 개인 저장소를 Vercel 프로젝트와 연결해두어야 자동 배포가 정상 작동합니다.
- `FE_AUTO_ACTIONS`, `FE_EMAIL` 등은 GitHub Secrets로 사전에 등록 필요