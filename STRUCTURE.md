# STRUCTURE · a.muse-sample (v0.1 · 웜 화이트 + 세이지 · Marcellus · 두 가지 전문 한눈형 · 모서리 2px · 배포 예정 a-muse-sample.lgt3232.workers.dev · 레포 a-muse-sample)

```
a.muse-sample/                (레포 · 워커 이름은 a-muse-sample · R-15)
├─ index.html                 단일 파일 (CSS · JS 인라인)
├─ wrangler.toml              name = a-muse-sample
├─ .assetsignore              img/ · _old/ · 문서 · index_*.html · _deploy 배포 제외
├─ am-marcellus-v01.woff2     영문 워드마크 · 라벨 (Marcellus 400 · ASCII)
├─ am-pretendard-v01.woff2    한글 · 본문 (Pretendard 300–700 · 페이지 글자만 → 문구 바꾸면 재생성 + 이름 버전 올리기 R-43)
├─ am-hero.webp               히어로 900×1200
├─ am-l1 ~ am-l7.webp         속눈썹 사진 720 정사각 (l2 = 카드 · 나머지 6장 = 사진 칸)
├─ am-skin.webp               피부 카드 720 정사각
├─ am-space.webp              소개 창가 550 정사각
├─ og-am.jpg · favicon.png    og = 글자 + 히어로 · 파비콘 = 「A」
├─ img/                       다올 제공 원본 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md  (로컬 정본 · 업로드 안 함, R-38)
```

## 섹션 순서
헤더 `.top`(sticky · PC 메뉴 4 · 예약 · 상담 / 900 미만 `.snav` · 헤더 버튼 숨김 `.top .head-cta` R-52)
→ 히어로(라벨 · h1 · 한 줄 · 칩 3 · 버튼 3 한 줄 · 사진)
→ `#care` 두 카드(속눈썹 · 피부 → `#price-lash` · `#price-face`)
→ `#lash` 사진 6
→ `#price` SIGNATURE(세이지 테두리) · EYE LASH · FACE + 안내
→ `#about` 원문 · 서명 · 심사위원 · 사진
→ `#visit` 왼쪽(영업시간 · 버튼 · 지도) · 오른쪽(주소 · 자차 · 버스 · 전화 · 네이버 지도)
→ 푸터(진한 글자색 바탕 · 포커스 링 밝게) + 900 미만 `.quick`.

## 버튼 · 링크
- 예약 · 상담 `https://link.inpock.co.kr/anothermuse`(인스타 원문 링크): 헤더 · 히어로 · 오시는 길 · 푸터 · 하단 바
- 전화 `tel:050713412073`: 히어로 · 오시는 길 · 하단 바
- 인스타 `instagram.com/a.__muse/` · 블로그 `blog.naver.com/hanbuly22` · 네이버 지도 `map.naver.com/p/entry/place/2088527986` · 플레이스(푸터)

## 모션 (강제 재생)
- `.reveal`(setInterval · 화면 90% 선 · 바닥이면 전부) · 앵커 rAF 스크롤(R-25 · 헤더 + 10px). reduced-motion 분기 없음.

## 폰트 재생성
문구 바꾸면 빠진 글자 검사(LESSONS §26). Pretendard `fonts/Pretendard-1.3.9/public/variable/PretendardVariable.ttf` → `fonttools varLib.instancer wght=300:700` → pyftsubset. Marcellus `fonts/fonts-main/ofl/marcellus/Marcellus-Regular.ttf`.
