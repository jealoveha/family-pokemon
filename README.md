# family-pokemon

가족용 포켓몬 할일 대시보드 (GitHub Pages, 외부 파일·CDN 요청 없는 단일 HTML).

| 주소 | 가족 |
| --- | --- |
| https://jealoveha.github.io/family-pokemon/ha-ha/ | 우리 집 (아빠·엄마·하진·하늘) |
| https://jealoveha.github.io/family-pokemon/yoon-yul/ | 친구네 (아빠·엄마·윤이·율이) |
| https://jealoveha.github.io/family-pokemon/woo-ah/ | 친구네 2호 (아빠·엄마·현우·현아) |
| https://jealoveha.github.io/family-pokemon/somi/ | 친구네 3호 (아빠·엄마·소미·가주) |

- 폴더 하나가 페이지 하나입니다. 루트(`/family-pokemon/`)에는 페이지를 두지 않습니다(접속하면 404).
- 저장 데이터(`localStorage`)는 페이지마다 접두사가 달라(`fp.` / `fp_yy.` / `fp_wa.` / `fp_sm.`) 같은 기기·같은 도메인에서
  네 페이지를 모두 열어도 서로 섞이지 않습니다.
- 원본 템플릿과 빌드 스크립트는 작업 공간의 `family-pokemon-ipad/`에 있습니다
  (`python3 build.py` → `variants.json` 의 가족별로 이 저장소 폴더에 HTML을 씀).
