# 이음 · 서버

받는 사람의 직무와 선호 문체에 맞춰 업무 메시지를 다시 써 주고, 연결한 Gmail로 바로 보내는 서비스의 백엔드입니다.

- 2026.08 · 멋쟁이사자처럼 중앙 해커톤
- 화면 저장소: [keunilnatne/front_project](https://github.com/keunilnatne/front_project)
- 기술: Node.js · Express · Sequelize · MySQL · Gemini API · Gmail API(Google OAuth) · JWT

## 맡은 부분 (reangma)

- 사용자 · 수신자 · 태그 · 메시지 모델과 API
- Gemini 프롬프트 구성과 메시지 변환 (`src/services/aiService.js`)
- Gmail 토큰 암호화와 OAuth 보안 보강

## 해결한 문제

**평문과 암호문이 섞인 Gmail 토큰 정리**
초기에 저장된 토큰은 평문(JSON)이고, 이후 토큰은 AES-256-GCM 암호문이었습니다.
- 읽을 때 형식을 판별해 두 형식을 모두 처리합니다. (`src/services/tokenEncryptionService.js`)
- 서버가 시작될 때 남은 평문 토큰을 암호화 형식으로 옮깁니다. (`src/server.js`)
- 그래서 서비스를 멈추지 않고 형식을 하나로 통일했습니다.
- 운영 환경에서 암호화 키가 없으면 서버가 뜨지 않게 했습니다.

**OAuth 로그인 요청 위조 방지와 소유자 검사**
- Google 로그인의 `state`에는 사용자 ID가 그대로 들어가 있었습니다. 이를 서명한 값으로 바꾸고, 콜백에서 서명을 검증하게 했습니다. (`src/services/googleAuthService.js`)
- 수신자 · 메시지 · 팀 메모 같은 계정 데이터는 본인 것만 조회 · 수정하도록 소유자 검사를 추가했습니다.

## 구조

```
src/routes        → API 경로
src/controllers   → 요청 검증 · 응답
src/services      → AI 변환, Gmail 연동, 토큰 암호화 등 핵심 로직
src/models        → Sequelize 모델 (MySQL)
src/middlewares   → JWT 인증 · 권한 · 에러 처리
```

## 실행

```bash
npm install
cp .env.example .env   # DB, JWT, Gemini, Google OAuth, TOKEN_ENCRYPTION_KEY 입력
npm run dev            # 개발 서버 (nodemon)
npm run db:seed        # 데모 데이터 (선택)
```
