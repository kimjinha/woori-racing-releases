# 우리 레이싱 — 받는 곳

친구들과 같이 하는 레이싱 게임 **우리 레이싱**의 게임 파일만 올리는 곳입니다. (코드는 따로 보관합니다)

## 받기
오른쪽 **Releases → 최신 버전**(Latest)에서 내 컴퓨터에 맞는 파일 하나를 받습니다.

| 내 컴퓨터 | 받을 파일 | 설치 |
|---|---|---|
| **윈도우** | `WooriRacing-Windows-v버전.zip` | 압축 풀기 → `WooriRacing.exe` 실행. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행** |
| **맥** (M1~M4, 인텔) | `WooriRacing-Mac-v버전.zip` | 압축 풀기 → `우리 레이싱` 앱을 **응용 프로그램** 폴더로 끌어 넣기 → 처음 한 번 앱 **우클릭 → 열기 → 열기** |

맥에서 그래도 안 열리면 터미널에서 `xattr -cr "/Applications/우리 레이싱.app"` 실행 후 다시 열기.
`.sig` 파일은 받지 않아도 됩니다 (게임이 업데이트할 때 쓰는 서명).

## 업데이트
**v0.7.0부터는 게임 안에서 바로 업데이트됩니다.**
새 버전이 나오면 시작 화면 왼쪽 아래에 **[새 버전 v… 받기]** 버튼이 생깁니다.
누르면 받아서 서명을 확인한 뒤, 게임이 잠깐 꺼졌다가 새 버전으로 다시 켜집니다.
설정·핸들 설정·튜닝·고스트 기록은 그대로 남습니다.

- **v0.6.0 이하를 쓰고 있다면** v0.7.0만 한 번 직접 받아 덮어쓰세요. 그다음부터는 버튼으로 됩니다.
- **맥**: 앱이 **응용 프로그램** 폴더 안에 있어야 합니다. 다운로드 폴더에서 바로 연 앱은 macOS가 임시 위치에서 돌려서 바꿀 수 없습니다.
- **윈도우**: `WooriRacing.exe`를 바탕화면·문서처럼 내가 쓸 수 있는 폴더에 두세요. `Program Files` 안에 두면 직접 받아야 합니다.
- 업데이트가 실패하면 버튼이 **[업데이트 실패 — 직접 받기]**로 바뀝니다. 누르면 이 페이지가 열립니다.

## 안전
각 zip 옆의 `.sig`는 만든 사람의 비밀 열쇠로 찍은 서명입니다.
게임은 서명이 게임 안에 든 공개 열쇠와 맞을 때만 설치하므로, 중간에 바뀐 파일은 설치하지 않습니다.

## 사용한 오픈소스
- Godot Engine (MIT), Godot 공식 예제 Truck Town (MIT) — godotengine/godot-demo-projects
- GEVP — Godot Easy Vehicle Physics (MIT)
- 실제 차 모델 (Sketchfab, 모두 CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/ · 방향·크기 맞춤, 바퀴 떼어 냄, 일부 재질 손봄):
  "Free Lamborghini Revuelto" by ALIEEEN · "2018 BMW M4 F82 GT4" by Ddiaz Design · "2008 | Mazda furai" by kevin (ケビン) (sohyalebret) ·
  "Nissan Skyline R34 GT-R" by Lexyc16 · "2019 Honda Civic Type R (FK8)" by DisneyCars (supercarmodels) · "Kia Carnival 2011" by Doz3 ·
  "2011 Ssangyong Korando", "2022 Hyundai Elantra N" by tonielpro520 ·
  "LCT 3000 '95 - Low poly model", "Lightbody '90 MD Tow Truck - Low poly model" by Daniel Zhabotinsky.
  차 이름·엠블럼 상표는 각 회사의 것입니다(친구끼리 하는 비영리 게임).
- Kenney Car Kit, City Kit Commercial (CC0), Kenney Starter Kit Racing 소리 (MIT)
- 인제 스피디움 지도: © OpenStreetMap 기여자 (ODbL). 고도: AWS Terrain Tiles (SRTM 등 공개 데이터)
- 강원 동해안 지도: © OpenStreetMap 기여자 (ODbL). 고도: Copernicus GLO-30 DEM © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA
- 아스팔트·자갈·콘크리트 질감, 하늘 사진(HDRI), 전나무: Poly Haven (CC0)
- 나무 모델: tree low-poly (Ricardo Sanchez, Sketchfab)
