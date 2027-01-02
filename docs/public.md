---
title: 시청자 웹 신청
---

# 시청자 웹 신청

[← 차례로](index.md)

> **선택 기능입니다.** 채팅 신청, 대기열, OBS 화면, 후원, 랜덤 돌리기, 채팅 답글은 이 PC 안에서만 동작하고 이 페이지의 준비가 필요 없습니다. 시청자가 채팅 대신 **바깥에서 웹페이지로** 신청하게 하고 싶을 때만 읽으세요.

시청자가 휴대폰이나 PC 브라우저로 **신청 페이지**를 열어 곡을 찾아 직접 신청할 수 있습니다. 신청 페이지는 방송 화면과 같은 신청곡 목록, 내 신청 순서, 남은 신청 수, 후원이나 룰렛으로 받은 신청권을 보여 줍니다.

![시청자 신청 페이지](images/public/rh-request.png){: width="360"}

- 바깥 주소로 열리는 것은 **신청 페이지(`/request`)뿐**입니다. 관리자 화면, 설정, OBS 오버레이는 이 PC에서만 열립니다. 바깥 주소의 첫 화면이 "허용되지 않은 주소입니다"인 것은 정상이고, 시청자에게는 끝에 `/request`가 붙은 주소를 알려 줍니다.
- 웹 신청도 채팅 신청과 같은 1인 제한, 중복 막기를 따르고, 들어오면 바로 대기열에 들어갑니다.
- 시청자가 신청하려면 [YouTube 로그인](#viewer-login)이 필요하므로 [OAuth 클라이언트](setup.md#oauth)가 있어야 합니다.

## 어떻게 동작하나요

Request Hub는 이 PC의 `http://localhost:8787` 에서만 열립니다. 바깥에서 들어오게 하려면 **바깥 주소를 이 PC로 이어 주는 터널**이 있어야 합니다. **신청 받기 → 웹 신청 → 1. 외부 주소 연결**에서 방법을 고릅니다.

| 방법 | 이런 분에게 | 하는 일 |
|---|---|---|
| [Cloudflare](#fixed) | 내 도메인이 있거나 살 분 (추천) | 토큰과 주소를 한 번 넣으면 Request Hub가 터널을 켜고 끕니다. 설치할 것은 없습니다 |
| [직접 등록](#manual) | 미니PC, 내 서버, 따로 설치한 터널로 이미 주소를 열어 둔 분 | 그 주소를 넣고 점검만 합니다. 터널은 직접 켭니다 |

**켤 때마다 바뀌는 임시 주소(`…trycloudflare.com`)는 쓸 수 없습니다.** 주소가 자주 바뀌어 시청자가 길을 잃기 때문입니다. 바뀌지 않는 주소를 하나 마련해 주세요.

어느 방법이든 넘겨줄 곳은 **`http://localhost:8787`** 입니다. `https`로 넣으면 502 오류가 납니다.

관리자 화면의 **신청 받기 → 웹 신청**에서 모두 설정합니다. 맨 위의 **웹페이지로도 신청 받기**를 켜면 아래에 준비할 것이 나옵니다. 이 스위치로 언제든 웹 신청을 켜고 끕니다.

![웹 신청 받기](images/public/rh-web-on.png)

## 1. 외부 주소 연결: Cloudflare {#fixed}

방송마다 같은 주소를 쓰는 방법입니다. 처음 한 번만 해 두면 그다음부터는 Request Hub만 켜면 됩니다. 1-1에서 1-3까지는 Cloudflare에서 한 번만 하고, PC를 바꿔도 다시 하지 않습니다.

### 1-1. 도메인 사기

1. [Cloudflare](https://dash.cloudflare.com/)에 가입하고 로그인합니다.
2. 왼쪽 메뉴 **도메인 → 등록**에서 **도메인 구매**를 누르고 원하는 도메인을 삽니다. 이미 다른 곳에서 산 도메인이 있으면 **도메인 → 개요**에서 Cloudflare에 연결해도 됩니다.

![Cloudflare 도메인 등록 화면](images/public/cf-domain.png)

- 산 도메인 철자를 꼭 적어 두세요. 아래에서 넣는 주소가 한 글자라도 다르면 [주소를 찾을 수 없다는 오류](#trouble)가 납니다.
- 막 산 도메인은 쓸 수 있게 되기까지 몇 분 걸릴 수 있습니다.

### 1-2. 터널 만들고 토큰 복사하기

1. 왼쪽 메뉴 **보호 및 연결 → 네트워킹 → 터널**로 갑니다. (**제로 트러스트** 메뉴가 아닙니다)
2. **터널 만들기**에서 **Cloudflared**를 고르고, 이름(예: `RequestHub`)을 넣어 저장합니다.
3. 설치 방법 화면이 나옵니다. **설치는 하지 않습니다.** 화면의 명령어 칸 오른쪽 복사 버튼으로 명령어를 복사해 둡니다. 1-4에서 그대로 붙여 넣으면 Request Hub가 `eyJ…`로 시작하는 **터널 토큰**만 꺼내 씁니다.

![명령어를 복사하는 화면](images/public/cf-token.png)

- 터널 토큰은 비밀번호와 같습니다. 다른 사람에게 보여 주거나 방송 화면에 띄우지 마세요.
- 이미 만든 터널이라면 터널을 열어 **Overview** 탭의 **Tunnel token**에서 복사합니다.

### 1-3. 경로 연결 (내 도메인 → 이 PC)

1. 터널 화면의 **Routes(경로)** 탭에서 **Add route → Published application**을 누릅니다. (터널을 처음 만들 때 이어서 나오는 화면에서 바로 넣어도 됩니다)
2. **도메인**에서 1-1에서 산 도메인을 고릅니다. 하위 도메인(예: `request`)은 비워 두어도 되고, 넣으면 `request.내도메인`이 됩니다.
3. **서비스**(Service URL)에 `http://localhost:8787` 을 넣습니다.
   - **`https`가 아니라 `http`**입니다. https로 넣으면 502 오류가 납니다.
4. 저장합니다.

![경로 화면 (틀린 예)](images/public/cf-routes.png)

위 화면은 서비스를 `https://localhost:8787`로 넣은 **틀린 예**입니다. 오른쪽 **…** 메뉴의 편집으로 `http://localhost:8787`로 고치면 됩니다.

### 1-4. Request Hub에서 연결하기

1. [cloudflared 최신 파일](https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.exe)을 받아 **RequestHub.exe와 같은 폴더**에 둡니다. 파일 이름은 바꾸지 않아도 됩니다.
2. **신청 받기 → 웹 신청**에서 **웹페이지로도 신청 받기**를 켭니다.
3. **1. 외부 주소 연결**에서 **Cloudflare**를 고릅니다. `cloudflared.exe 찾음`이 나오지 않으면 **다시 찾기**를 누릅니다.
4. **터널 토큰**에 1-2에서 복사한 것을 붙여 넣고, **외부 주소**에 1-3의 도메인(하위 도메인을 넣었다면 그것까지)을 넣습니다. 예: `https://request.example.com`
   - 도메인까지만 넣으세요. 신청 페이지 주소(`/request`)는 자동으로 만들어집니다.
5. **연결하기**를 누릅니다. 연결되면 바깥에서 열리는지 자동으로 점검합니다.
   - 바깥에서 `/request`가 열리는지
   - 관리자 화면과 오버레이가 바깥에서 막혀 있는지
   - 그 주소가 정말 이 PC의 Request Hub로 이어지는지
6. 초록 상자가 나오면 **주소 복사**로 시청자에게 알려 주거나 **채팅에 올리기**를 누릅니다. 채팅에 올리려면 방송인 Google 로그인이 필요합니다. 로그인하지 않았으면 누를 때 로그인할지 묻습니다. 신청자에게 답하는 방법은 바뀌지 않습니다.

![연결된 화면](images/public/rh-web-connected.png)

- **앱을 켤 때 자동으로 연결**을 켜 두면 다음부터는 Request Hub를 켜기만 하면 됩니다.
- Request Hub를 종료하면 터널도 꺼집니다. **로그아웃**해도 웹 신청과 터널이 꺼지고, 다시 로그인하면 로그아웃 전에 켜져 있던 것이 다시 켜집니다. 브라우저 창만 닫으면 꺼지지 않습니다.
- 토큰은 이 PC에 암호화해 저장하고 화면에 다시 보여 주지 않습니다.

### 1-5. 다른 PC에서 방송할 때 {#other-pc}

RequestHub.exe와 cloudflared 파일을 새 PC의 같은 폴더에 두고, 1-4처럼 같은 토큰과 주소를 넣습니다. 주소가 같으므로 Cloudflare와 Google 설정은 다시 하지 않아도 됩니다.

1.0.7부터는 [카드키](setup.md#cardkey)에 터널 토큰과 외부 주소를 넣어 둘 수 있습니다. 그 카드키로 로그인하면 두 칸이 채워져 있어 **연결하기**만 누르면 됩니다. 저절로 연결되지는 않습니다. cloudflared 파일은 카드키에 들어가지 않으니 PC마다 RequestHub.exe 옆에 두세요.

![카드키 생성기의 외부 주소](images/public/rh-cardkey-tunnel.png)

**두 PC에서 동시에 연결하지 마세요.** 시청자가 두 PC로 나뉘어 들어갑니다. 방송하는 PC에서만 켭니다.

### 직접 등록 {#manual}

미니PC, 내 서버의 nginx나 Caddy, Windows 서비스로 설치한 cloudflared처럼 터널을 따로 켜 두는 경우에 씁니다. **직접 등록**을 고르고 `https://` 주소를 넣은 뒤 **바깥에서 열리는지 점검**을 누릅니다. 터널은 Request Hub가 켜거나 끄지 않습니다. 로그아웃하면 웹 신청은 멈추지만 터널은 켜 둔 그대로입니다. 1.0.3까지 외부 주소를 넣어 쓰던 분은 업데이트하면 이 방법으로 그대로 이어집니다.

![직접 등록 화면](images/public/rh-web-manual.png)

## 2. 시청자 YouTube 로그인 {#viewer-login}

시청자는 신청 페이지에서 **YouTube 계정으로 로그인**한 뒤 신청합니다. 채팅 신청처럼 YouTube 채널로 확인하므로 채팅으로 신청한 것과 같은 사람으로 셉니다. 로그인은 채널 이름을 확인하는 데만 쓰고, 확인한 뒤 Google 토큰은 바로 폐기합니다.

**신청 받기 → 웹 신청 → 2. 시청자 YouTube 로그인**에 OAuth 클라이언트를 넣는 칸과 준비 방법이 실제 값과 복사 버튼으로 나옵니다. 그대로 Google Cloud 콘솔의 [OAuth 클라이언트](setup.md#oauth)에 넣으면 됩니다.

![시청자 YouTube 로그인 준비 화면](images/public/rh-login-direct.png)

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**1단계**

[Google Cloud 콘솔의 클라이언트 화면](https://console.cloud.google.com/auth/clients)을 열고, 왼쪽 위에 `requesthub` 프로젝트가 보이는지 확인합니다. 만들어 둔 클라이언트의 이름을 누릅니다. **승인된 리디렉션 URI**의 **URI 추가**를 눌러 `https://내도메인/request/auth`를 넣고 저장합니다. 방송인 로그인용 `http://localhost:8787/auth/callback`은 그대로 둡니다.

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**2단계**

**브랜딩** 메뉴의 **승인된 도메인**에 내 도메인이 있는지 확인합니다. 1단계에서 주소를 넣으면 Google이 자동으로 추가합니다. 없을 때만 관리자 화면에 나온 도메인을 직접 넣으세요. (하위 도메인을 썼어도 `example.com`처럼 뒷부분만)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**3단계**

왼쪽 메뉴에서 **데이터 액세스**를 누르고 **범위 추가 또는 삭제**를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![데이터 액세스 메뉴와 범위 추가 또는 삭제 버튼](images/public/oauth-v1-data-access.png)](images/public/oauth-v1-data-access.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**4단계**

오른쪽에 표가 열립니다. 표 아래의 **>** 를 눌러 뒤쪽으로 넘기면서 `…/auth/youtube.readonly`를 찾아 체크합니다. 설명은 "YouTube 계정 보기"입니다. 이름이 비슷한 것이 많으니 끝이 `readonly`인지 보세요.

표에 없으면 [YouTube Data API v3를 켰는지](setup.md#api-key) 확인하세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![표를 끝까지 넘겨 youtube.readonly를 체크하는 순서](images/public/oauth-v2-scope.png)](images/public/oauth-v2-scope.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**5단계**

창의 맨 아래에서 **업데이트**를 누릅니다. 데이터 액세스 화면으로 돌아오면 아래쪽의 **저장**을 한 번 더 누릅니다.

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**6단계**

**대상 → 테스트 사용자**에 로그인할 시청자의 Google 계정을 추가합니다. 방법은 [OAuth 클라이언트](setup.md#oauth)의 12~13단계와 같습니다.

</div>
</div>

### 시청자가 로그인하는 순서 {#viewer-steps}

방송에서 시청자에게 미리 알려 주면 좋습니다. 신청 페이지의 **⚠ 주의사항(필독)** 버튼에도 같은 안내가 있습니다.

1. 신청 페이지에서 **YouTube 계정으로 로그인**을 누릅니다.
2. **계정을 선택하세요** 화면에서 **내 계정 이름**을 누릅니다.

    > **주의:** 위쪽의 **파란 글씨**(주소나 앱 이름)는 **누르지 마세요.** 로그인이 아니라 메일 쓰기나 앱을 고르는 창이 열립니다. 이미 열렸다면 뒤로 가서 닫고, 내 계정 이름을 누르면 됩니다.

3. **Google에서 인증하지 않은 앱** 화면이 나오면 주황색 테두리로 표시한 **…(안전하지 않음) 앱으로 이동**을 누릅니다. PC에서는 **고급**을 먼저 눌러야 보입니다. 앞부분의 주소는 방송인마다 다릅니다.

    ![Google에서 인증하지 않은 앱 화면에서 누를 곳](images/public/viewer-google-warning.jpg){: width="300"}

4. 다음 화면에서 **계속**을 누르면 신청 페이지로 돌아옵니다.

이 경고는 방송인의 앱이 아직 Google 검수를 받지 않아서 나옵니다. 방송인이 직접 알려 준 신청 주소로 들어왔을 때만 계속 진행하세요.

### 테스트 상태의 제한

- YouTube 채널 확인은 Google이 민감한 권한으로 봅니다. Google 검수를 받기 전(테스트 상태)에는 **테스트 사용자로 등록한 계정만, 최대 100명**까지 로그인할 수 있고, 로그인할 때 "확인되지 않은 앱" 경고 화면을 한 번 거칩니다.
- 이 제한은 방송인마다 자기 OAuth 클라이언트에 따로 걸립니다. 누구나 로그인하게 하려면 Google의 앱 검수를 받아야 합니다.
- 검수에 필요한 개인정보처리방침은 [개인정보처리방침](privacy.md) 페이지 주소(`https://woongdev.github.io/requesthub/privacy`)를 쓸 수 있습니다.

## 예전 버전에서 올라온 분 {#legacy}

- **임시 주소를 쓰던 경우**: 저장된 `trycloudflare.com` 주소는 지워집니다. 위의 1번처럼 고정 주소를 마련해 새로 넣어 주세요. 예전에 등록한 `https://woongdev.github.io/requesthub/relay/` 리디렉션 URI는 더 쓰지 않습니다. 대신 `https://내주소/request/auth`를 등록합니다.
- **터널 토큰을 Request Hub에 넣어 쓰던 경우**: 1.0.4부터 다시 그렇게 쓸 수 있습니다. 저장해 둔 주소가 있으면 **직접 등록**으로 시작하므로 **Cloudflare**를 고르고 **연결하기**를 한 번 누르세요. 같은 PC라면 저장해 둔 토큰을 그대로 씁니다.
- **cloudflared를 Windows 서비스로 설치해 쓰던 경우**: **직접 등록**으로 두면 지금처럼 씁니다. Request Hub가 켜고 끄게 하려면 관리자 권한 명령 프롬프트에서 `cloudflared.exe service uninstall`로 서비스를 지운 뒤 **Cloudflare**로 연결하세요. 서비스를 남겨 두면 Request Hub를 꺼도 터널이 켜져 있습니다.
- Cloudflare로 옮기면 연결된 뒤 바깥에서 열리는지 자동으로 점검합니다. 직접 등록으로 두었다면 **바깥에서 열리는지 점검**을 눌러 확인합니다.

## 3. 문제가 생기면 {#trouble}

먼저 점검을 해 보세요. Cloudflare로 연결했다면 **다시 점검**, 직접 등록이라면 **바깥에서 열리는지 점검**을 누릅니다. (Cloudflare를 쓰는 중에 직접 등록의 점검 버튼을 누르면 직접 등록으로 바뀌고 터널이 꺼집니다) ✕가 나온 줄에 무엇을 확인할지 적혀 있습니다.

| 증상 | 확인할 것 |
|---|---|
| 바깥 주소 첫 화면이 "허용되지 않은 주소입니다" | 정상입니다. 끝에 `/request`를 붙인 주소를 쓰세요. |
| `DNS_PROBE_FINISHED_NXDOMAIN` (사이트에 연결할 수 없음) | 주소 철자가 산 도메인과 다르거나, 도메인이 아직 활성화되지 않았습니다. Cloudflare의 도메인 이름, 경로의 도메인, Request Hub의 외부 주소가 모두 같은지 한 글자씩 비교하세요. |
| 502 Bad Gateway | Request Hub가 꺼져 있거나, 경로의 서비스가 `https://`로 되어 있습니다. `http://localhost:8787`로 고치세요. |
| 530 오류, "cloudflared.exe가 꺼졌습니다" | 터널이 꺼져 있습니다. **1. 외부 주소 연결**에서 **다시 연결**을 누르세요. 직접 등록이라면 따로 켜 둔 터널 프로그램을 확인하세요. |
| "토큰을 확인해 주세요" | **바꾸기**를 눌러 1-2의 명령어나 토큰을 처음부터 끝까지 다시 복사해 넣으세요. |
| 점검에서 "관리자 화면이 바깥에서 열립니다" | 중계 프로그램이 주소 이름을 localhost로 바꾸고 있습니다. 고치기 전에는 웹 신청을 켜지 마세요. |
| "trycloudflare.com 임시 주소는 쓸 수 없습니다"라고 나옴 | 켤 때마다 바뀌는 주소입니다. 바뀌지 않는 고정 주소를 넣어 주세요. |
| 신청 페이지의 로그인 버튼이 눌리지 않음 | OAuth 클라이언트를 등록하지 않았습니다. **신청 받기 → 웹 신청 → 2. 시청자 YouTube 로그인**의 **OAuth 클라이언트**에서 등록하세요. |
| Google에서 "액세스 차단됨" 또는 `redirect_uri_mismatch` | 그 시청자가 테스트 사용자에 없거나, 리디렉션 URI가 빠졌습니다. [2번](#viewer-login) 화면의 값을 다시 복사해 넣으세요. 방금 고쳤다면 적용까지 5분에서 몇 시간이 걸릴 수 있습니다. |
| 신청 페이지가 "웹 신청 꺼짐" | **신청 받기 → 웹 신청**의 스위치가 꺼져 있습니다. |

![주소를 찾을 수 없음 오류](images/public/cf-nxdomain.png){: width="420"}

[다음: 보안과 자주 묻는 질문 →](security.md)
