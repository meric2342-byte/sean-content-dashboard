# 션의 콘텐츠 대시보드 (Sean Content Dashboard)

션(이훈성)의 스레드·네이버 블로그 연재 진행과 3사 AI 협업 현황을 한눈에 보는 공개 대시보드입니다. 2026-12-01부터 Three.js 3D 화면을 걷어내고 **2D 카드 대시보드**로 바뀌었습니다.

- 화면: https://meric2342-byte.github.io/sean-content-dashboard/
- 구성: 스레드 지표(팔로워·30일 조회수·조회한 사람·반응)와 상단 고정 글, 네이버 블로그 연재 진행률, `[AI 시대, 일터 이야기]` 연재 타임라인, 3사 AI(윤윤·클로드·제미나이) 역할과 상태(2026-12-02 챗GPT 제외), 최근 작업, 매일 루틴
- 읽기: 모바일 390px에서도 확대 없이 읽히도록 큰 숫자·넉넉한 여백·높은 대비로 만들었습니다. 값이 길어지면 타일이 한 줄로 넓어집니다.
- 담는 것: 공개된 수치만. 개인 연락처·주소·회사 내부 수치·가족 관련 내용은 담지 않습니다.

## 값 고치기 (data.json)

표시하는 값은 모두 `data.json` 한 파일에 있습니다. `index.html`은 이 파일을 불러와 그립니다.

| 키 | 내용 |
| --- | --- |
| `asOf` | 기준 시각 (화면 오른쪽 위) |
| `threads.headline` | 큰 숫자 타일 — `label`·`value`·`unit`·`note` |
| `threads.extra` | 작은 수치 — 조회한 사람·반응 |
| `threads.pinned` | 상단 고정 글과 다음 교체 일정 |
| `blog` | 블로그 주소·연재 제목·`done`/`total`·다음 발행 |
| `series` | 연재 이름·회차 목록(`kind`: `done`/`now`)·예정 일정 |
| `team` | 3사 이름·역할·상태(`kind`: `now`/`done`/`wait`)·색 |
| `recent` | 최근 작업 목록 |
| `routine` | 매일 반복 시간과 내용 |
| `footer` | 화면 맨 아래 안내 문구 |

- 숫자는 `408`처럼 숫자로만 넣으면 화면에서 `408`·`177,459`처럼 자동으로 자릿수 쉼표가 붙습니다. 단위는 `unit`에 넣습니다.
- 저장 후 `main` 브랜치에 커밋·푸시하면 GitHub Pages에 1분 안에 반영됩니다. 화면은 접속할 때마다 `data.json`을 새로 받아오고, 오른쪽 위 `↻` 버튼으로도 다시 불러옵니다.

```bash
git add data.json
git commit -m "대시보드 수치 갱신"
git push
```

- 스레드: https://www.threads.com/@hoonsung_lee
- 블로그: https://blog.naver.com/meric23
