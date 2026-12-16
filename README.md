# family-pokemon

가족용 포켓몬 할일 대시보드 (GitHub Pages. 외부 CDN 요청 없이 같은 저장소의 `assets/`만 씀 — 글씨체는 여기어때 잘난체 2).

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

## assets/ — 네 페이지가 같이 쓰는 연출 재료

| 폴더·파일 | 무엇 | 크기 |
| --- | --- | --- |
| `assets/gacha-ball.mp4` | 새 친구 뽑기 앞부분 몬스터볼 영상(5.4초, 1280×720, 무음) | 약 1.0MB |
| `assets/sfx/evo-bgm.mp3` | 진화 5초 풀스크린 연출의 배경음악(1번 빵빠레). 0.0~3.4초에 재생되고 3.05초부터 잦아들어 3.3초 실제 울음소리를 덮지 않습니다 | 약 79KB |
| `assets/cries/{id}.mp3` | 403마리 실제 게임 울음소리(PokeAPI cries, 22.05kHz 모노 32k) | 합계 약 1.7MB |
| `assets/art/{id}.webp` | 무대 가운데 크게 띄우는 475px 공식 일러스트 403장 | 합계 약 7.8MB |
| `assets/fonts/Jalnan2.woff2` · `.woff` | **여기어때 잘난체 2**(`font-family:'Jalnan'`) 웹폰트 — 네 페이지 전체(본문·버튼·모달·연출)가 같이 씀. 공식 배포 OTF를 woff2/woff로 변환(출처·라이선스는 `assets/fonts/README.txt`) | 405KB / 833KB |

- 페이지는 `../assets/...` 상대경로로 이 폴더를 씁니다. **매번 받지 않고**, 그 포켓몬이 등장하는 순간에만
  일러스트 1장과 울음소리 1개를 불러옵니다(페이지 자체 로딩에는 영향 없음).
- 영상·울음소리·배경음악을 못 불러오면(오프라인, `downloads/` 의 단독 HTML 파일) 코드로 만든 몬스터볼과
  Web Audio 팡파레로 바뀌며 연출은 끝까지 진행됩니다.
- 다시 만들 때: `python3 tools/fetch_cries.py`, `python3 tools/fetch_art.py`(작업 공간 `family-pokemon-ipad/`).
