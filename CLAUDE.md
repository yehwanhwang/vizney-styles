# Vizney Styles 저장소 지침

Vizney Styles는 2027-01-01에 중단했다(사용자 결정). 새 스타일을 만들지 않고, styles.vizney.com 사이트도 닫았다. 이 저장소에는 이미 공개한 12개 스타일의 명세와 설치 명령에 필요한 파일만 남긴다.


## 지금 어디에 무엇이 있나

- **화면:** 저장소 `yehwanhwang/vizney`의 `gallery/<이름>/`. 공개 주소는 `https://git.vizney.com/gallery/<이름>/`이다. 화면과 커버를 고칠 때는 그 저장소에서 고친다.
- **포스트:** 블로그 갤러리(kr.vizney.com/gallery/ · www.vizney.com/gallery/)의 `style-<이름>`. 태그는 `gallery`(대표)와 `styles`다. `styles` 태그는 목록 카드의 테두리 CSS가 쓰므로 지우지 않는다.
- **명세와 도구 파일:** 이 저장소의 `<이름>/`. 공개된 01~12만 있다. 그 뒤에 만든 화면(Nintendo, IKEA, McDonald's, Toyota, 뉴욕, 고속도로 표지판)은 명세 없이 화면만 만들었다.
- **예전 주소:** styles.vizney.com에는 넘김 페이지(`index.html` = `404.html`)만 남아, 스타일 주소는 새 화면으로, 나머지는 갤러리로 보낸다. 링크드인과 Behance에 올린 예전 링크 때문이다. 주소까지 없앨 때는 Cloudflare의 `styles` DNS 레코드를 먼저 지우고 나서 `CNAME`을 지운다(순서를 바꾸면 빈 주소를 남이 가져갈 수 있다).
- **예전 제작 지침:** 제작 순서, 해석과 매력의 규칙, 화면 규칙, 검증 방법, 캡처 도구(`tools/shots.py`)는 커밋 `15aadda`에 있다(`git show 15aadda:CLAUDE.md`). 갤러리에 비슷한 화면을 새로 만들 때 참고한다.


## 지킬 것

- **설치 경로를 바꾸지 않는다:** npm 패키지 `@vizney/styles`와 `install.sh`가 `main` 브랜치의 `catalog.json`과 `<이름>/` 파일을 직접 읽는다. 폴더와 파일 이름을 바꾸거나 지우면 이미 안내한 설치 명령이 깨진다.
- **생성 파일은 손으로 고치지 않는다:** `tokens.css`, `.tps`, `powerbi-theme.json`, DASHBOARD.md 머리, `skill/SKILL.md`, zip은 `tokens.json`(스킬은 `tools/skill.md`)을 고친 뒤 `python3 tools/package.py <이름>`으로 다시 만든다. DASHBOARD.md 본문이나 `prompt.md`를 고쳐도 다시 돌린다(zip이 그 파일을 담는다).
- **고지를 줄이지 않는다:** 화면, 명세, 포스트에 공식 디자인이 아니며 제휴·승인 관계가 없다는 고지를 그대로 둔다. F1, LEGO®처럼 권리자가 정한 문구는 원문 그대로 둔다.
- **권리자가 요청하면 함께 내린다:** 이 저장소의 폴더, `catalog.json`의 항목, `vizney` 저장소의 화면, 두 언어 포스트를 함께 바꾸거나 내린다. 링크드인과 Behance의 글도 확인한다.
- **Tableau·Power BI:** 포스트와 화면에는 적지 않는다. Tableau를 대체하는 이야기로 읽힐 표현도 쓰지 않는다.
