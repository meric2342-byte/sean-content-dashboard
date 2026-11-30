# 션의 4사 AI 오피스 (Sean Content Dashboard)

션(이훈성)의 스레드·블로그 연재 진행 상황을 보는 공개 대시보드입니다. 2026-11-30부터 Three.js 기반 **3D 4사 오피스** 화면으로 바뀌었습니다.

- 화면: https://meric2342-byte.github.io/sean-content-dashboard/
- 3D 장면: AI 비서 윤윤(라일락 'ㅇ')이 지휘석에서 클로드·제미나이·챗GPT 책상 사이를 돌며 지시 패킷을 보냅니다. 책상·캐릭터를 누르면 역할과 최근 작업, 하단 '현황' 칩을 누르면 콘텐츠 현황 패널이 열립니다.
- 담는 것: 스레드 팔로워·30일 조회수, `[AI 시대, 일터 이야기]` 연재 현황, 네이버 블로그 7편 발행 일정, 매일 자동 루틴, 최근 작업
- 숫자는 실제 인사이트 화면에서 확인한 값만 적고, 확인 시각을 함께 표시합니다.
- 개인 연락처·주소·회사 내부 수치·가족 관련 내용은 이 화면에 담지 않습니다.
- WebGL을 쓸 수 없거나 CDN을 못 불러오면 같은 데이터를 2D 카드로 보여 줍니다.

## 업데이트 방법

`index.html` 한 파일입니다(빌드 없음, Three.js는 jsdelivr CDN). 고친 뒤 `main` 브랜치에 커밋·푸시하면 GitHub Pages에 1분 안에 반영됩니다.

```bash
git add index.html
git commit -m "대시보드 갱신"
git push
```

- 스레드: https://www.threads.com/@hoonsung_lee
- 블로그: https://blog.naver.com/meric23
