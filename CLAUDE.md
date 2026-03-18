# Jootopia - 개인 부업 자동화 프로젝트

## 프로젝트 개요
네이버 블로그, 유튜브, 인스타그램 콘텐츠 관리 및 부업 자동화를 위한 Claude 기반 프로젝트.

---

## 보안 정책 (Security Policy)

### 자격증명 관리
- **절대 금지**: 소스코드 또는 CLAUDE.md에 API 키, 토큰, 비밀번호 직접 입력
- 모든 민감한 정보는 환경변수(`.env`) 또는 시스템 환경변수로 관리
- `.env` 파일은 `.gitignore`에 반드시 포함

### 필수 환경변수 (`.env` 파일 구성)
```
# 네이버 API
NAVER_CLIENT_ID=
NAVER_CLIENT_SECRET=
NAVER_ACCESS_TOKEN=
NAVER_REFRESH_TOKEN=

# 인스타그램 (Meta Graph API)
INSTAGRAM_APP_ID=
INSTAGRAM_APP_SECRET=
INSTAGRAM_ACCESS_TOKEN=
INSTAGRAM_BUSINESS_ACCOUNT_ID=

# 유튜브 (Google API)
YOUTUBE_API_KEY=
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
YOUTUBE_REFRESH_TOKEN=
YOUTUBE_CHANNEL_ID=
```

### 토큰 보안 원칙
- Access Token은 메모리에서만 사용, 로그에 절대 출력하지 않음
- Refresh Token을 통한 자동 갱신 구현 권장
- 토큰 만료 시 자동 재발급 로직 필수
- API 응답 로그에서 토큰 필드 마스킹 처리

---

## 토큰 최소화 전략 (Token Optimization)

### Claude API 토큰 절감 원칙
- 콘텐츠 생성 요청 시 구체적인 포맷/길이 지정 (예: "500자 이내")
- 반복 작업은 템플릿 프롬프트 재사용
- 불필요한 컨텍스트 제거 후 요청
- 콘텐츠 초안 생성 후 수정은 최소 범위만 재요청

### 외부 API 호출 최소화
- 플랫폼 API 응답은 로컬 캐시(TTL 설정) 활용
- 배치 처리 우선: 단건 반복 호출 지양
- 콘텐츠 업로드는 검토 후 일괄 처리

---

## 플랫폼별 가이드

### 네이버 블로그
- API: https://developers.naver.com/docs/blog
- 인증 방식: OAuth 2.0
- 주요 기능: 포스팅 작성/수정, 이미지 업로드
- Rate Limit: 일 25,000건 주의

### 인스타그램 (Meta Graph API)
- API: https://developers.facebook.com/docs/instagram-api
- 인증 방식: OAuth 2.0 (Long-lived Token 사용 권장)
- 주요 기능: 피드 게시, 릴스 업로드, 인사이트 조회
- Long-lived Token 유효기간: 60일 (주기적 갱신 필요)

### 유튜브 (YouTube Data API v3)
- API: https://developers.google.com/youtube/v3
- 인증 방식: OAuth 2.0
- 주요 기능: 영상 업로드, 썸네일 설정, 메타데이터 관리
- Quota: 일 10,000 units (영상 업로드 = 1,600 units)

---

## 개발 원칙

### 코드 스타일
- 언어: Python 우선 (필요 시 Node.js)
- 에러 처리: 모든 API 호출에 예외 처리 및 재시도 로직
- 로깅: 민감정보 제외한 작업 로그 유지

### 파일 구조 권장
```
Jootopia/
├── .env                  # 환경변수 (gitignore)
├── .gitignore
├── CLAUDE.md
├── platforms/
│   ├── naver.py
│   ├── instagram.py
│   └── youtube.py
├── content/
│   ├── templates/        # 콘텐츠 템플릿
│   └── drafts/           # 작성 중인 콘텐츠
└── utils/
    ├── auth.py           # 토큰 관리
    └── cache.py          # 캐시 유틸리티
```

### .gitignore 필수 항목
```
.env
*.token
credentials.json
token.json
__pycache__/
*.pyc
.DS_Store
```

---

## 작업 수행 시 주의사항

1. **플랫폼 정책 준수**: 각 플랫폼의 이용약관 및 API 정책 위반 금지
2. **콘텐츠 저작권**: 이미지/영상 소재는 직접 제작 또는 라이선스 확인 후 사용
3. **스팸 방지**: 자동화 게시 빈도는 플랫폼 가이드라인 준수
4. **2FA 계정 보호**: 모든 플랫폼 계정에 2단계 인증 설정 권장
5. **API 키 노출 시**: 즉시 해당 플랫폼에서 키 폐기 후 재발급
