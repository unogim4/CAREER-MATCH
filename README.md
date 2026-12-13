# CAREER-MATCH

> 개발자 맞춤형 취업 추천 서비스
> Personalized job recommendation service for developers

**🔗 Demo:** https://career-match-rho.vercel.app

## 소개 / Overview

개발자 유형(프론트엔드/백엔드)과 보유 기술을 입력하면 OpenAI API가 그에 맞는 채용공고를 추천해 주는 웹 서비스입니다.
Pick your developer type and skills, and the service uses the OpenAI API to recommend matching job postings.

## 주요 기능 / Features

- 개발자 유형·기술 스택 선택 폼 (진행률 표시) / Developer-type and skill selection form with progress bar
- OpenAI 기반 채용공고 추천 (`GET /api/jobs/recommendations`) / AI-powered job recommendations
- 프로필 저장·조회 (`POST /api/profile/save`, `GET /api/profile/:id`) / Save and load profiles
- Firebase 기반 회원가입·로그인, 보호된 라우트 / Firebase auth with protected routes

## 기술 스택 / Tech Stack

| 구분 | 사용 기술 |
|---|---|
| Frontend | React 18, Axios, Firebase |
| Backend | Node.js, Express, OpenAI SDK |
| Deploy | Vercel |

## 폴더 구조 / Structure

```
client/   React 앱 (CRA) / React app
routes/   Express 라우트 (jobs, profile) / API routes
data/     더미 채용공고 데이터 / Dummy job data
server.js Express 서버 진입점 / Server entry
```

## 실행 방법 / Getting Started

```bash
npm install
cd client && npm install && cd ..
echo "OPENAI_API_KEY=your_key" > .env
npm run dev        # 서버 + 클라이언트 동시 실행 / run server and client together
```

프로덕션 빌드는 `npm run build` 후 `npm start`입니다. / For production: `npm run build`, then `npm start`.

## License

ISC
