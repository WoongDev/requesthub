# Request Hub

펌프 방송용 신청곡 매니저입니다. 유튜브 라이브 채팅의 신청을 받아 곡 목록과 대조하고, 대기열을 관리자 화면과 OBS 오버레이에 실시간으로 보여 줍니다. PC 안의 작은 서버로 동작하며 설치가 필요 없습니다.

> 비공식 팬 제작 도구입니다. 펌프 잇 업 및 관련 상표는 각 권리자의 것입니다.

- **사용 설명서**: https://woongdev.github.io/requesthub/
- **내려받기**: 오른쪽 [Releases](../../releases)에서 최신 버전의 `RequestHub.exe`. YouTube API 키를 쓴다면 `CardKeyMaker.exe`도 받으세요.

## 들어 있는 프로그램

| 파일 | 하는 일 |
|---|---|
| `RequestHub.exe` | 본 프로그램. 실행하면 트레이에 아이콘이 생기고 브라우저로 관리자 화면(`http://localhost:8787/`)이 열립니다. |
| `CardKeyMaker.exe` | 카드키 생성기. YouTube API 키를 비밀번호로 암호화해 `.piukey` 파일로 만듭니다. 인터넷에 연결하지 않습니다. API 키 없이 쓴다면 받지 않아도 됩니다. |

Windows 10/11 64비트에서 설치 없이 실행됩니다.

## 내려받은 파일 확인하기

릴리스 설명에 적힌 SHA-256 값과 내려받은 파일의 값이 같은지 확인하세요. 다르면 실행하지 마세요.

```powershell
Get-FileHash .\RequestHub.exe -Algorithm SHA256
Get-FileHash .\CardKeyMaker.exe -Algorithm SHA256
```

서명되지 않은 프로그램이라 처음 실행할 때 Windows SmartScreen이 경고할 수 있습니다. 값을 확인한 뒤 **추가 정보 → 실행**을 누르면 됩니다.

Windows 11의 **스마트 앱 컨트롤**이 켜진 PC에서는 실행이 아예 막힐 수 있습니다. 이때는 [스마트 앱 컨트롤이 막을 때](https://woongdev.github.io/requesthub/security.html#smart-app-control)를 보세요.

## 업데이트

1.0.2부터는 프로그램을 켜면 새 버전을 알려 주고, 그 자리에서 업데이트할 수 있습니다. ([업데이트](docs/settings.md#update)) 1.0.1 이하에서는 새 버전을 한 번 직접 받아 주세요.

## 빠른 시작

**API 키 없이 바로 쓰기** (1.0.3부터): `RequestHub.exe`를 켜고 **API 키 없이 시작**을 누른 뒤, **방송 → 대기열**의 **곡 직접 등록**에서 곡을 검색해 넣습니다. 방송 화면, 랜덤 돌리기, 투네이션 후원도 됩니다.

**YouTube 채팅으로 신청받기**: API 키가 필요합니다.

1. Google Cloud에서 YouTube Data API v3 키를 만듭니다. ([준비하기](docs/setup.md))
2. `CardKeyMaker.exe`로 카드키를 만듭니다.
3. `RequestHub.exe`를 켜고 카드키와 비밀번호로 로그인합니다.
4. **연결·설정 → YouTube**에 라이브 주소를 넣습니다.
5. **방송 화면 → 화면 배치**에서 [OBS에 바로 적용](docs/overlay.md#layout)합니다. (1.0.7부터, OBS 28 이상) 직접 넣으려면 OBS 브라우저 소스에 `http://127.0.0.1:8787/overlay`를 넣습니다. 랜덤 돌리기 추첨 화면은 `http://127.0.0.1:8787/overlay/random`(1920×1080)입니다.

화면마다 있는 **이 화면 도움말**(F1)과 카드의 **?**를 누르면 쓰는 방법이 나옵니다.

여기까지가 이 PC 안에서 동작하는 기본 기능입니다. 시청자가 바깥에서 웹으로 신청하게 하려면 고정 주소가 필요하고, 준비 방법은 [시청자 웹 신청](docs/public.md)에 있습니다.

자세한 내용은 [사용 설명서](docs/index.md)를 보세요.

## 소스 코드

이 저장소에는 설명서와 배포 파일만 있고 소스 코드는 올리지 않습니다. `version.json`은 프로그램이 새 버전을 확인할 때 읽는 배포 정보입니다.

## 제3자 고지

[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
