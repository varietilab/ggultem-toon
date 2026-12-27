# ggultem-toon

꿀템툰 (@ggultem_toon) 회차별 생활꿀템 좌표 모음 페이지입니다.

- 공개 주소: https://varietilab.github.io/ggultem-toon/
- `index.html` — 모바일 퍼스트 검색·카테고리 필터 페이지 (GitHub Pages 정적 호스팅)
- `episodes.json` — 회차 데이터 (최신순 정렬은 페이지에서 자동 처리)

## 새 회차 추가하기

`episodes.json`의 `episodes` 배열 맨 위에 새 회차 객체를 추가하고 `updated` 날짜를 바꿉니다.

```json
{
  "ep": 23,
  "name": "상품명 (가격·용량·무게·평점 등 수치 스펙은 넣지 않음)",
  "category": "kitchen | clean | storage | beauty | digital | season",
  "emoji": "🍳",
  "date": "2026-12-28",
  "coupang": "https://link.coupang.com/a/XXXX",
  "threads": "https://www.threads.com/@ggultem_toon/post/...",
  "instagram": "https://www.instagram.com/...",
  "youtube": "https://www.youtube.com/shorts/..."
}
```

- `instagram`, `youtube`는 아직 없는 회차면 빈 문자열 `""`로 둡니다(버튼이 자동으로 숨겨짐).
- `coupang` 단축 링크는 대소문자를 정확히 보존합니다.
- 카테고리 6종: `kitchen` 주방·조리 / `clean` 청소·욕실 / `storage` 수납·정리 / `beauty` 뷰티·의류 / `digital` 디지털·책상 / `season` 계절·방한

## 지켜야 할 표기

- 페이지 상단과 푸터의 확정형 대가성 고지 문구를 바꾸지 않습니다:
  `이 페이지의 상품 링크는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`
- 외부 링크에는 `target="_blank" rel="nofollow sponsored noopener noreferrer"`를 유지합니다.
- 개인정보, 내부 파일 경로, 쿠팡 파트너스 실적 수치, 가격·정가·할인율·용량·무게·평점 표기는 넣지 않습니다.
