# 바이브코딩 항해일지 — 책 소개 랜딩 페이지

『**바이브코딩 항해일지 – AI와 함께한 30일간의 프로젝트**』(동준상 저, 에이콘출판)를 소개하는 정적 웹페이지입니다. 바이브코딩 입문자가 책의 구성과 학습 방향을 한눈에 파악할 수 있도록 만들었습니다.

## 미리보기

브라우저에서 [`index.html`](index.html)을 열면 바로 확인할 수 있습니다.

```bash
cd /Users/doyichoi/Desktop/BB
open index.html
```

로컬 서버로 열기:

```bash
python3 -m http.server 8080
# http://localhost:8080
```

## 프로젝트 구조

```
BB/
├── index.html          # 메인 페이지
├── css/
│   └── style.css       # 스타일 (항해/바다 테마, 반응형)
├── assets/
│   └── hero.jpg        # 히어로 배너 이미지
├── Image 9.jpg         # 원본 이미지 (보관용)
└── README.md
```

## 페이지 구성

| 섹션 | 설명 |
|------|------|
| Hero | 책 배너 이미지, 제목·부제, 구매 CTA |
| 책 소개 | 입문자용 실습 중심 학습서 소개 |
| 추천 독자 | 중고생 / 대학생·비전공 / 실무자·교사 |
| 5부 로드맵 | 30개 예제의 5단계 항해 구성 |
| 학습 특징 | 30제 바이브 & 리듬, GitHub 소스 등 |
| 구매 CTA | 교보문고 · 예스24 링크 |

## 구매 링크

- [교보문고](https://product.kyobobook.co.kr/detail/S000219726261)
- [예스24](https://www.yes24.com/product/goods/186936120)

## 관련 링크

- [공식 책 소개 (NextPlatform)](https://nextplatform.net/book-the-vibe-coding-log-a-30-day-voyage/)
- [깃허브 소스코드 및 완성 앱 모음](https://nextplatform.net/book-the-vibe-coding-log-a-30-day-voyage-github-repos/)

## 기술 스택

- HTML5 (시맨틱 마크업)
- CSS3 (CSS 변수, 반응형, `prefers-reduced-motion`)
- 빌드 도구 없음 — 정적 파일만으로 동작

## GitHub Pages 배포 (선택)

1. 이 폴더를 GitHub 저장소 루트에 push
2. 저장소 **Settings → Pages**에서 Source를 `main` 브랜치, `/ (root)`로 설정
3. 배포 후 `index.html`의 `og:image`를 절대 URL로 갱신 (예: `https://<user>.github.io/<repo>/assets/hero.jpg`)

## 라이선스

책 콘텐츠 및 이미지 저작권은 저자·출판사에 있습니다. 이 저장소의 HTML/CSS는 학습·소개 목적으로 사용합니다.
