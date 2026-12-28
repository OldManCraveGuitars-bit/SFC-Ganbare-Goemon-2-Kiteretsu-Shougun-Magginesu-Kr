<p align="center">
  <a href="https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/download/v0.81/Goemon2-KR-v0.81.zip"><img src="docs/screenshots/title.png" width="512" alt="힘내라 고에몽 2 한글판 타이틀 화면"></a>
</p>

<h1 align="center">힘내라 고에몽 2 비공식 한글판 v0.81</h1>
<p align="center"><strong>기상천외 장군 마기네스</strong><br>슈퍼 패미컴 · 일본판 전용</p>
<p align="center">
  <a href="https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/download/v0.81/Goemon2-KR-v0.81.zip"><strong>오프라인 패처 ZIP 받기</strong></a>　·　
  <a href="https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/download/v0.81/Goemon2-KR-v0.81.ips">IPS만 받기</a>　·　
  <a href="https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/download/v0.81/SHA256SUMS.txt">SHA-256 목록</a>
</p>
<p align="center">한글화　<strong>기타 깎는 노인</strong></p>

류큐 리조트에서 휴가를 보내던 고에몽 일행에게 사스케가 찾아옵니다. 오에도성이 통째로 하늘로 떠올랐다는 소식입니다. 고에몽, 에비스마루, 사스케와 함께 여섯 에어리어를 누비고 거대 로봇 고에몽 임팩트에 올라타 보세요.

[패치 방법](#패치-방법) · [패치 전후 해시](#패치-전후-파일-확인) · [게임 화면](#게임-화면) · [검수 범위와 제보](#검수-범위와-제보)

## v0.81 변경 사항

코나미 마을 잡화점의 진열대와 일시정지 화면 왼쪽 아래의 작은 나무패에 **‘통행’** 두 글자를 넣었습니다. 두 곳 모두 갈무리7 글꼴을 한 글자당 7×7픽셀로 표시합니다. 상점 가격표와 대사에는 **‘통행증’**을 그대로 표시합니다.

구입 전에는 소지품 칸이 비어 있습니다. 잡화점에서 480냥을 내고 통행증을 산 뒤 마을에서 START를 누르면 ‘통행’이 적힌 나무패를 확인할 수 있습니다.

**v0.8을 사용 중이라면** 기존 저장 파일을 백업하고 일본판 원본에 v0.81을 한 번 적용하세요. [이전 버전 v0.8](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/tag/v0.8)도 계속 받을 수 있습니다.

| 코나미 마을 잡화점에 걸린 통행증 | 구매 후 일시정지 화면의 통행증 |
| :---: | :---: |
| <img src="docs/screenshots/pass-shop.png" width="384" alt="코나미 마을 잡화점에 걸린 통행증"> | <img src="docs/screenshots/pass-pause.png" width="384" alt="구매 후 일시정지 화면의 통행증"> |

## 패치 방법

**일본판 원본이 필요합니다.** 배포 파일에는 게임 ROM이 들어 있지 않습니다. 원본과 기존 저장 파일은 먼저 백업해 주세요.

1. [패처 ZIP](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/download/v0.81/Goemon2-KR-v0.81.zip)을 내려받아 폴더에 풉니다.
2. `Goemon2-KR-v0.81.html`을 Chrome 또는 Edge에서 열고 **원본 ROM 선택**을 누릅니다.
3. 복사기 헤더가 없는 일본판 `Ganbare Goemon 2 - Kiteretsu Shougun Magginesu (Japan)`을 고릅니다. 패처가 원본과 IPS, 적용 결과의 SHA-256을 차례로 확인합니다.
4. **한글판 저장**을 누른 뒤 새로 저장한 `Goemon2-KR-v0.81.sfc`를 에뮬레이터에서 엽니다.

파일은 브라우저 안에서 처리되며 인터넷 연결 없이 사용할 수 있습니다. 원본 파일은 그대로 남습니다.

**IPS 패처를 따로 쓰는 경우** [IPS 파일](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/download/v0.81/Goemon2-KR-v0.81.ips)을 원본 복사본에 한 번 적용하세요. HTML 패처로 만든 한글판에 IPS를 다시 적용할 필요가 없습니다.

원본 크기가 2,097,664바이트라면 512바이트 복사기 헤더가 붙었을 수 있습니다. 헤더가 없는 2,097,152바이트 파일을 준비하고 아래 해시와 비교하세요.

## 패치 전후 파일 확인

| 구분 | 일본판 원본 | 한글판 v0.81 |
| --- | ---: | ---: |
| 파일 크기 | 2,097,152바이트 (2 MiB) | 4,194,304바이트 (4 MiB) |
| CRC32 | `CA4C0219` | `C55043C1` |
| 내부 체크섬 | `AFCB` | `8350` |

**패치 전 · 일본판 원본**

```text
MD5      afd06ade29b5270a79199a531b0c7964
SHA-1    adcc959f26bed5f53ec4539813224f7ffeea4b9a
SHA-256  e4bd981225f85628e9db118e6c6591beef6d31eee6389ea37674c455c39f9dfe
```

**패치 후 · Goemon2-KR-v0.81.sfc**

```text
MD5      0c743cd1985e200f2d39b57089c11ce2
SHA-1    d2030491d78f50882814a062141e2b66f08726dd
SHA-256  3114697114d21844f53d076a63f212ab3502b84978d9ae42fa20c485356be8a5
```

**패치 파일 · Goemon2-KR-v0.81.ips**

```text
SHA-256  753e0be072e8e0d21696b4d64e123f4216f8310ed0471b1aa05bc4a7d658eed2
```

[ZIP과 IPS의 SHA-256 목록](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/download/v0.81/SHA256SUMS.txt) · [릴리스 페이지](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/releases/tag/v0.81)

## 한글화 내용

- **타이틀과 일기**　타이틀 로고와 부제, 일기 선택·복사·삭제, 캐릭터 선택 화면을 한글로 바꿨습니다.
- **오프닝과 장면 자막**　오프닝 43줄, 에어리어 사이의 장면 자막 54줄, 에어리어 제목 6개에 둥근 주아체를 적용했습니다.
- **대사와 상점**　말풍선의 한글 크기를 12×12픽셀로 통일했습니다. 여관 인사는 위아래 줄의 단어 간격을 맞추고, 여행사에서는 지명에 이어지는 말에 맞춰 띄어쓰기를 조정했습니다.
- **지도와 미니게임**　지도 지명과 주요 간판, 그림 맞추기의 남은 시간, 주사위 놀이의 대소 판정을 한글로 표시합니다.
- **임팩트와 2인 플레이**　조종석에 ‘적·돈·유’를 표시합니다. ‘유’는 연료입니다. 2인 플레이에서는 상점 창을 따로 쓰고, 목숨을 건네는 쪽이 1P인지 2P인지 안내합니다.

## 게임 화면

### 일기 선택부터 첫 마을까지

| 일기 선택과 복사·삭제 | 에비스마루·고에몽·사스케 |
| :---: | :---: |
| <img src="docs/screenshots/diary.png" width="384" alt="일기 선택과 복사·삭제"> | <img src="docs/screenshots/heroes.png" width="384" alt="에비스마루·고에몽·사스케"> |

| 오프닝에서 소식을 전하는 사스케 | 류큐 리조트에서 출발 |
| :---: | :---: |
| <img src="docs/screenshots/opening.png" width="384" alt="오프닝에서 소식을 전하는 사스케"> | <img src="docs/screenshots/coast.png" width="384" alt="류큐 리조트에서 출발"> |

| 에어리어 1 사쓰마 마을 | 마을에서 만난 할아버지 |
| :---: | :---: |
| <img src="docs/screenshots/map.png" width="384" alt="에어리어 1 사쓰마 마을"> | <img src="docs/screenshots/village.png" width="384" alt="마을에서 만난 할아버지"> |

### 상점과 마을 사람들

| 두 사람이 동시에 물건 고르기 | 차로쿠 여관의 인사 |
| :---: | :---: |
| <img src="docs/screenshots/shop.png" width="384" alt="두 사람이 동시에 물건 고르기"> | <img src="docs/screenshots/inn.png" width="384" alt="차로쿠 여관의 인사"> |

| 오에도 여행사 사쓰마 지점 | 점집에서 운세 보기 |
| :---: | :---: |
| <img src="docs/screenshots/travel.png" width="384" alt="오에도 여행사 사쓰마 지점"> | <img src="docs/screenshots/fortune.png" width="384" alt="점집에서 운세 보기"> |

| 스모성에서 벌어진 소동 | 대숲에서 만난 야에 |
| :---: | :---: |
| <img src="docs/screenshots/sumo.png" width="384" alt="스모성에서 벌어진 소동"> | <img src="docs/screenshots/bamboo.png" width="384" alt="대숲에서 만난 야에"> |

### 미니게임과 모험

| 그림 맞추기와 남은 시간 | 주사위 놀이의 대소 판정 |
| :---: | :---: |
| <img src="docs/screenshots/match.png" width="384" alt="그림 맞추기와 남은 시간"> | <img src="docs/screenshots/dice.png" width="384" alt="주사위 놀이의 대소 판정"> |

| 에어리어 3 용신 호수 | 눈 덮인 산에서 눈사태를 타고 |
| :---: | :---: |
| <img src="docs/screenshots/lake.png" width="384" alt="에어리어 3 용신 호수"> | <img src="docs/screenshots/snow.png" width="384" alt="눈 덮인 산에서 눈사태를 타고"> |

### 고에몽 임팩트와 장면 자막

| 임팩트 조종석의 적·돈·유 표시 | 임팩트의 총알 박치기 |
| :---: | :---: |
| <img src="docs/screenshots/cockpit.png" width="384" alt="임팩트 조종석의 적·돈·유 표시"> | <img src="docs/screenshots/attack.png" width="384" alt="임팩트의 총알 박치기"> |

| 하늘에 떠 있는 오에도성 | 고에몽 임팩트의 하이 점프 |
| :---: | :---: |
| <img src="docs/screenshots/flight.png" width="384" alt="하늘에 떠 있는 오에도성"> | <img src="docs/screenshots/jump.png" width="384" alt="고에몽 임팩트의 하이 점프"> |

## 검수 범위와 제보

대사, 지명, 화면 안내, 간판, 제작진 표기 등 632건을 원문과 대조했습니다. Snes9x 1.63에서 오프닝부터 엔딩까지 241개 경로를 재생해 3,059장의 화면을 확인했습니다. 천수각의 구조 대사 3건과 기비 고개 후반, 일부 상점은 원고와 글자 배치까지 확인했으며 실제 플레이 확인이 남아 있습니다.

오역이나 화면 이상을 발견하시면 [이슈에 제보해 주세요](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-2-Kiteretsu-Shougun-Magginesu-Kr/issues/new). 에어리어와 장소, 직전 행동, 1인 또는 2인 플레이 여부, 에뮬레이터 이름과 버전, 화면 사진이 있으면 재현에 도움이 됩니다. ROM 파일은 첨부하지 말아 주세요.

## 제작 정보

- 원작　KONAMI · 1993 · Super Famicom
- 일본판　がんばれゴエモン2 奇天烈将軍マッギネス
- 한글화　**기타 깎는 노인**
- 글꼴　[MaruMinya Hangul](licenses/MaruMinya-OFL.txt) · [갈무리](licenses/Galmuri-OFL.txt) · [배민 주아체](licenses/Jua-OFL.txt) · [배민 연성체](licenses/YeonSung-OFL.txt) · [나눔손글씨 붓](licenses/NanumBrushScript-OFL.txt)

팬이 제작한 비공식 한글패치입니다. 원작 게임과 이미지의 권리는 각 권리자에게 있습니다.
