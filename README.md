# TrendMuse

글로벌 패션 뉴스를 자동 수집하고 AI로 분석해 한국의 20대를 위해 매일 아침 5분에 트렌드를 전달하는 서비스

**한 문장 설명:**
세계의 패션을 한국의 언어로, 매일 자동으로 큐레이션된 트렌드를 제공합니다.

---

## 프로젝트 개요

### 목표
- 6개월 내 완성도 높은 AI 기반 패션 트렌드 서비스 구축
- 월 $0~15의 저비용으로 운영하는 실제 서비스 (프로토타입 아님)
- 글로벌 패션 트렌드를 자동으로 학습하면서 포트폴리오 구축

### 핵심 가치
- **자동화**: 매일 오전 8시, 오후 4시 자동으로 크롤링 + 분석
- **AI 분석**: Gemini API로 한국어 요약 + 키워드 추출
- **저비용**: 무료 서비스들만 조합 (Vercel, Railway, MongoDB Atlas)
- **실용성**: 직접 글로벌 패션 트렌드를 학습하는 도구

---

## 기술 스택

| 계층 | 기술 | 월 비용 |
|------|------|--------|
| **Frontend** | Next.js 14 + Vercel | $0 |
| **Backend** | FastAPI + Railway | $0~5 |
| **Database** | MongoDB Atlas Free | $0 |
| **AI/LLM** | Google Gemini API | $0~10 |
| **Crawler** | Playwright + GitHub Actions | $0 |
| **Images** | Cloudinary Free | $0 |
| **합계** | - | **$0~15/월** |

---

## 프로젝트 구조

```
trendmuse-crawler/
├── src/
│   ├── crawler/          # 웹 크롤링
│   │   └── vogue.py
│   ├── db/              # MongoDB 연결 + CRUD
│   │   └── mongodb.py
│   ├── config/          # 설정 + 프롬프트
│   │   ├── settings.py
│   │   └── prompts.py
│   ├── ai/              # Gemini API 분석
│   │   └── gemini_analyzer.py
│   ├── pipeline/        # 전체 파이프라인
│   │   └── analyze_pipeline.py
│   ├── monitoring/      # API 비용 추적
│   │   └── tracker.py
│   ├── api/             # FastAPI 백엔드
│   │   └── main.py
│   └── main.py          # 진입점
├── logs/                # 실행 로그
├── .github/
│   └── workflows/       # GitHub Actions
│       └── crawler.yml
├── requirements.txt
├── .env.example
└── README.md

trendmuse-web/          # Next.js 프론트엔드
├── app/
│   ├── page.tsx         # 홈 (TOP 3 카드)
│   ├── trends/[id]/page.tsx  # 상세 페이지
│   └── layout.tsx
├── components/
│   ├── TrendCard.tsx
│   └── TrendDetail.tsx
├── lib/
│   ├── api.ts           # 백엔드 API 호출
│   └── types/index.ts
└── ...
```

---

##  설치 및 실행

### 사전 요구사항
- Python 3.11+
- Node.js 16+
- Git

### 백엔드 설정 (trendmuse-crawler)

```bash
# 프로젝트 폴더로 이동
cd trendmuse-crawler

# 필수 라이브러리 설치
pip install -r requirements.txt

# .env 파일 생성 및 설정
cp .env.example .env
# .env에 다음 값 입력:
# - MONGODB_URL: MongoDB Atlas Connection String
# - GOOGLE_API_KEY: Google Gemini API Key
```

### 크롤러 + 분석 파이프라인 실행

```bash
# 전체 파이프라인 (크롤링 → 분석 → 저장)
python src/main.py

# 출력 예시:
# [Step 1] Crawled 5 articles
# [Step 2] Saved: 5, Duplicated: 0
# [Step 3] Processed: 5, Successful: 5
# ✓ Full Pipeline Completed
```

### FastAPI 백엔드 실행

```bash
# API 서버 시작
python src/api/main.py

# 브라우저에서 확인
# http://localhost:8000/api/trends/today
# http://localhost:8000/docs (API 문서)
```

### 프론트엔드 설정 (trendmuse-web)

```bash
# 프로젝트 폴더로 이동
cd trendmuse-web

# 필수 라이브러리 설치
npm install

# 개발 서버 실행
npm run dev

# 브라우저에서 접속
# http://localhost:3000
```

---

## 기능

### Phase 1: 크롤러 MVP 
- Vogue Runway 등 패션 뉴스 자동 크롤링
- MongoDB에 기사 저장 + 중복 체크
- 부분 실패 처리 (안정성)

### Phase 2: AI 분석
- Gemini API로 한국어 요약 (3문장)
- 키워드 자동 추출 (5개)
- 트렌드 맥락 설명 (2문장)
- 배치 처리 (10개씩)

### Phase 3: 웹 서비스
- Next.js 홈 페이지 (TOP 3 트렌드 카드)
- 상세 페이지 (이미지 슬라이더 + 정보)
- 반응형 디자인 (모바일 우선)
- FastAPI 백엔드 (데이터 API)
- Vercel + Railway 배포

### Phase 4: 자동화
- GitHub Actions 자동 크롤링 (매일 2회)
- API 비용 모니터링
- 웹사이트 변경 감지

### Phase 5: 고도화
- 사용자 인증 (Google OAuth)
- 찜하기 / 개인 피드
- 월간 트렌드 리포트

---

## 데이터 흐름

```
Vogue, Hypebeast 등
    ↓
[Playwright 크롤링]
    ↓
제목, URL, 이미지, 발행일
    ↓
[MongoDB 저장]
    ↓
중복 체크 + 로깅
    ↓
[Gemini API 분석]
    ↓
요약 + 키워드 + 맥락 (한국어)
    ↓
[MongoDB 업데이트]
    ↓
[Next.js 웹 표시]
    ↓
사용자 (TOP 3 트렌드 카드)
```

---

## 주요 설정

### .env 예시

```env
# MongoDB Atlas
MONGODB_URL=mongodb+srv://username:password@cluster.mongodb.net/trendmuse

# Google Gemini API
GOOGLE_API_KEY=AIzaSy...

# Crawler 설정
CRAWLER_TIMEOUT=30
CRAWLER_HEADLESS=True
CRAWLER_USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64)
```

### GitHub Actions 자동 실행

매일 오전 8시, 오후 4시 자동으로:
1. 최신 뉴스 크롤링 (5~10개)
2. AI 분석 (요약 + 키워드)
3. MongoDB 저장
4. 실패 시 로깅

---

## 월 비용 분석

| 항목 | 월 비용 | 비고 |
|------|--------|------|
| MongoDB | $0 | Atlas Free (512MB) |
| Gemini API | $0~10 | 1,500회/월 무료 (월 150~500회 예상) |
| Vercel | $0 | 무료 호스팅 |
| Railway | $0~5 | $5 credit/월 |
| GitHub Actions | $0 | 완전 무료 |
| **합계** | **$0~15** | **비용 최적화** ✓ |

---

## 학습 가치

### 기술 경험
- **백엔드**: Python, FastAPI, 웹 크롤링, MongoDB, 비동기 처리
- **프론트엔드**: React, Next.js 14, TypeScript, TailwindCSS, 반응형 디자인
- **AI/ML**: LLM API 통합, 프롬프트 엔지니어링, 배치 처리
- **DevOps**: GitHub Actions, 자동화, CI/CD, Vercel/Railway 배포
- **비용 최적화**: 무료 서비스 활용, 리소스 효율화

### 포트폴리오 강점
✓ "돈을 많이 쓰는 것이 아니라 기술로 문제를 푸는 능력"
✓ 실제 운영되는 서비스 (프로토타입 아님)
✓ 자동으로 매일 업데이트되는 라이브 데이터
✓ AI 시대에 필요한 LLM 활용 능력
✓ 구조적인 개발 프로세스 (명확한 마일스톤)

---

## 트러블슈팅

### MongoDB 연결 실패
```bash
# .env에 MONGODB_URL 확인
# MongoDB Atlas에서 IP whitelist 확인
# Connection string에 패스워드 특수문자 URL 인코딩 확인
```

### Gemini API 에러
```bash
# GOOGLE_API_KEY 확인
# API 할당량 확인: https://ai.google.dev
# 무료 티어: 1,500회/월
```

### 크롤러 오류
```bash
# robots.txt 확인 (웹사이트의 크롤링 정책)
# Playwright 업데이트: pip install --upgrade playwright
# 웹사이트 HTML 구조 변경 (CSS selector 수정 필요)
```

### 프론트 + 백 연결 실패
```bash
# FastAPI 실행 중인지 확인: python src/api/main.py
# CORS 설정 확인 (localhost:3000 허용되었는지)
# .env의 NEXT_PUBLIC_API_URL 확인
```

---

## 참고 문서

- [MongoDB Atlas Free Tier](https://www.mongodb.com/cloud/atlas)
- [Google Gemini API](https://ai.google.dev)
- [Playwright 가이드](https://playwright.dev/python/)
- [FastAPI 문서](https://fastapi.tiangolo.com)
- [Next.js 14 가이드](https://nextjs.org/docs)

---

## 개발 로드맵

| 단계 | 기간 | 상태 | 주요 작업 |
|------|------|----|---------|
| **Phase 1** | Week 1-4 | 예정 | 크롤러 MVP + MongoDB |
| **Phase 2** | Week 5-8 | 예정 | Gemini AI + 배치 처리 |
| **Phase 3** | Week 9-14 | 예정 | 웹 UI + 배포 |
| **Phase 4** | Week 15-20 | 예정 | 자동화 + 모니터링 |
| **Phase 5** | Month 5-6 | 선택 | 고도화 기능 |

---

## ‍개발자

이 프로젝트는 Claude Code의 도움으로 구조적으로 개발되었습니다.
- 명확한 Phase별 마일스톤
- 각 단계별 완료 조건 정의
- 점진적 난이도 상승

---

## 라이선스

이 프로젝트는 개인 학습 및 포트폴리오 용도입니다.
