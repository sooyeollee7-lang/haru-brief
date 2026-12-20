# haru-brief

하루 시스템 앱의 데일리 브리프 데이터입니다. 매일 아침 자동 수집 작업이 `issues.json`을 갱신합니다.

- `issues.json`: 호 목록 배열(최신 호가 앞). 각 호는 `{date, headline, note?, items:[{id, topic, title, lead, gain, limit, body, min, src, pub, url}]}`
- topic: `geoai` | `genai` | `climate`
- 요약은 직접 쓴 한국어 요약이며, 원문은 각 항목의 url에 있습니다.
