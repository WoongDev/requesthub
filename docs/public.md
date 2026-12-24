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

Request Hub는 이 PC의 `http://localhost:8787` 에서만 열립니다. 바깥에서 들어오게 하려면 **바깥 주소를 이 PC로 넘겨주는 중계 프로그램**이 따로 있어야 합니다. 중계 프로그램은 Request Hub 밖에서 직접 마련하고, Request Hub에는 그 주소를 알려 주기만 합니다.

| 방법 | 주소 | 하는 일 |
|---|---|---|
| [Cloudflare 터널 (내 도메인)](#fixed) | 매번 같음 (`https://내도메인`) | 도메인을 사고, 이 PC에 cloudflared를 서비스로 설치 |
| ngrok 고정 도메인, Tailscale Funnel 등 | 매번 같음 | 그 프로그램이 주는 https 주소를 그대로 넣기 |
| 미니PC나 VPS의 nginx, Caddy | 매번 같음 | 내 서버가 이 PC로 넘겨주게 설정 |

**켤 때마다 바뀌는 임시 주소(`…trycloudflare.com`)는 쓸 수 없습니다.** 주소가 자주 바뀌어 시청자가 길을 잃기 때문입니다. 바뀌지 않는 주소를 하나 마련해 주세요.

어느 방법이든 넘겨줄 곳은 **`http://localhost:8787`** 입니다. `https`로 넣으면 502 오류가 납니다.

관리자 화면의 **신청 받기 → 웹 신청**에서 모두 설정합니다. 맨 위의 **웹페이지로도 신청 받기**를 켜면 아래에 준비할 것이 나옵니다. 이 스위치로 언제든 웹 신청을 켜고 끕니다.

![웹 신청 받기](images/public/rh-web-on.png)

## 1. 고정 주소 만들기 (Cloudflare 터널, 내 도메인) {#fixed}

방송마다 같은 주소를 쓰는 방법입니다. 처음 한 번만 해 두면 그다음부터는 Request Hub만 켜면 됩니다.

### 1-1. 도메인 사기

1. [Cloudflare](https://dash.cloudflare.com/)에 가입하고 로그인합니다.
2. 왼쪽 메뉴 **도메인 → 등록**에서 **도메인 구매**를 누르고 원하는 도메인을 삽니다. 이미 다른 곳에서 산 도메인이 있으면 **도메인 → 개요**에서 Cloudflare에 연결해도 됩니다.

![Cloudflare 도메인 등록 화면](images/public/cf-domain.png)

- 산 도메인 철자를 꼭 적어 두세요. 아래에서 넣는 주소가 한 글자라도 다르면 [주소를 찾을 수 없다는 오류](#trouble)가 납니다.
- 막 산 도메인은 쓸 수 있게 되기까지 몇 분 걸릴 수 있습니다.

### 1-2. 터널 만들고 이 PC에 cloudflared 설치하기

1. 왼쪽 메뉴 **보호 및 연결 → 네트워킹 → 터널**로 갑니다. (**제로 트러스트** 메뉴가 아닙니다)
2. **터널 만들기**에서 **Cloudflared**를 고르고, 이름(예: `RequestHub`)을 넣어 저장합니다.
3. 운영 체제 **윈도우**, **64비트**를 고르면 설치 방법이 나옵니다. 그대로 따라 합니다.
   1. `cloudflared-windows-amd64.msi`를 내려받아 설치합니다.
   2. 시작 메뉴에서 **명령 프롬프트**를 오른쪽 클릭해 **관리자 권한으로 실행**합니다.
   3. 화면의 명령어 칸 오른쪽 복사 버튼으로 명령어 **전체**를 복사해 붙여 넣고 Enter를 누릅니다. `cloudflared.exe service install eyJ…` 모양입니다.
   - 한국어 화면에서는 명령어가 `서비스 설치`처럼 번역되어 보일 수 있습니다. 붙여 넣은 글자에 한글이 있으면 그 부분을 `service install`로 고쳐서 실행하세요.
   - `eyJ…`로 시작하는 긴 글자는 터널 토큰입니다. 비밀번호와 같으니 다른 사람에게 보여 주거나 방송 화면에 띄우지 마세요.

![터널 설치 화면](images/public/cf-token.png)

4. cloudflared가 Windows 서비스로 설치되어 PC를 켜면 저절로 켜집니다. Request Hub가 꺼져 있는 동안 바깥에서 들어오면 502 오류가 보이는 것이 정상입니다.
5. Cloudflare 화면 아래 **연결 상태**가 "연결을 기다리는 중"에서 연결됨으로 바뀌고 **계속** 버튼이 열리면 누릅니다.

![연결을 기다리는 중](images/public/cf-waiting.png){: width="520"}

### 1-3. 경로 연결 (내 도메인 → 이 PC)

1. 터널 화면의 **Routes(경로)** 탭에서 **Add route → Published application**을 누릅니다. (터널을 처음 만들 때 이어서 나오는 화면에서 바로 넣어도 됩니다)
2. **도메인**에서 1-1에서 산 도메인을 고릅니다. 하위 도메인(예: `request`)은 비워 두어도 되고, 넣으면 `request.내도메인`이 됩니다.
3. **서비스**(Service URL)에 `http://localhost:8787` 을 넣습니다.
   - **`https`가 아니라 `http`**입니다. https로 넣으면 502 오류가 납니다.
4. 저장합니다.

![경로 화면 (틀린 예)](images/public/cf-routes.png)

위 화면은 서비스를 `https://localhost:8787`로 넣은 **틀린 예**입니다. 오른쪽 **…** 메뉴의 편집으로 `http://localhost:8787`로 고치면 됩니다.

5. **Overview** 탭의 **Status**가 **Healthy**이면 터널이 연결된 것입니다.

![터널 연결됨](images/public/cf-overview.png)

### 1-4. Request Hub에 주소 넣고 점검하기

1. **신청 받기 → 웹 신청**에서 **웹페이지로도 신청 받기**를 켭니다.
2. **1. 고정 외부 주소**에 `https://` 뒤에 1-3의 도메인(하위 도메인을 넣었다면 그것까지)을 **그대로** 넣습니다. 예: `https://request.example.com`
   - 뒤에 `/request`는 붙이지 않습니다. 프로그램이 붙입니다.
3. **바깥에서 열리는지 점검**을 누릅니다. Request Hub가 바깥에서 그 주소로 들어와 보고 세 가지를 확인합니다.
   - 바깥에서 `/request`가 열리는지
   - 관리자 화면과 오버레이가 바깥에서 막혀 있는지
   - 그 주소가 정말 이 PC의 Request Hub로 이어지는지
4. 모두 ✓이면 **시청자에게 알려 줄 주소**를 **주소 복사**로 알려 주거나 **채팅에 올리기**를 누릅니다. 채팅에 올리려면 방송인이 Google 로그인을 해 두어야 합니다.

![고정 외부 주소를 넣은 화면 (점검 전)](images/public/rh-web-fixed.png)

임시 주소나 `http://localhost:8787`처럼 쓸 수 없는 주소를 넣으면 저장하지 않고 안내가 나옵니다.

![임시 주소를 넣었을 때](images/public/rh-web-warn.png)

## 2. 시청자 YouTube 로그인 {#viewer-login}

시청자는 신청 페이지에서 **YouTube 계정으로 로그인**한 뒤 신청합니다. 채팅 신청처럼 YouTube 채널로 확인하므로 채팅으로 신청한 것과 같은 사람으로 셉니다. 로그인은 채널 이름을 확인하는 데만 쓰고, 확인한 뒤 Google 토큰은 바로 폐기합니다.

**신청 받기 → 웹 신청 → 2. 시청자 YouTube 로그인**에 준비 방법이 실제 값과 복사 버튼으로 나옵니다. 그대로 Google Cloud 콘솔의 [OAuth 클라이언트](setup.md#oauth)에 넣으면 됩니다.

![고정 주소의 로그인 준비](images/public/rh-login-direct.png)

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

### 테스트 상태의 제한

- YouTube 채널 확인은 Google이 민감한 권한으로 봅니다. Google 검수를 받기 전(테스트 상태)에는 **테스트 사용자로 등록한 계정만, 최대 100명**까지 로그인할 수 있고, 로그인할 때 "확인되지 않은 앱" 경고 화면을 한 번 거칩니다.
- 이 제한은 방송인마다 자기 OAuth 클라이언트에 따로 걸립니다. 누구나 로그인하게 하려면 Google의 앱 검수를 받아야 합니다.
- 검수에 필요한 개인정보처리방침은 [개인정보처리방침](privacy.md) 페이지 주소(`https://woongdev.github.io/requesthub/privacy`)를 쓸 수 있습니다.

## 0.8.0에서 올라온 분 {#legacy}

- **임시 주소를 쓰던 경우**: 저장된 `trycloudflare.com` 주소는 지워집니다. 위의 1번처럼 고정 주소를 마련해 새로 넣어 주세요. 예전에 등록한 `https://woongdev.github.io/requesthub/relay/` 리디렉션 URI는 더 쓰지 않습니다. 대신 `https://내주소/request/auth`를 등록합니다.
- **터널 토큰을 Request Hub에 넣어 쓰던 경우**: 이제 Request Hub가 cloudflared를 대신 켜 주지 않습니다. [1-2](#fixed)의 3번처럼 cloudflared를 Windows 서비스로 설치하세요. Cloudflare 터널 화면에서 같은 터널을 열면 설치 명령어를 다시 볼 수 있습니다. 저장해 둔 고정 주소는 그대로 남아 있습니다.
- 옮긴 뒤 **신청 받기 → 웹 신청**에서 **바깥에서 열리는지 점검**을 눌러 확인합니다.

## 3. 문제가 생기면 {#trouble}

먼저 **바깥에서 열리는지 점검**을 눌러 보세요. ✕가 나온 줄에 무엇을 확인할지 적혀 있습니다.

| 증상 | 확인할 것 |
|---|---|
| 바깥 주소 첫 화면이 "허용되지 않은 주소입니다" | 정상입니다. 끝에 `/request`를 붙인 주소를 쓰세요. |
| `DNS_PROBE_FINISHED_NXDOMAIN` (사이트에 연결할 수 없음) | 주소 철자가 산 도메인과 다르거나, 도메인이 아직 활성화되지 않았습니다. Cloudflare의 도메인 이름, 경로의 도메인, Request Hub의 외부 주소가 모두 같은지 한 글자씩 비교하세요. |
| 502 Bad Gateway | Request Hub가 꺼져 있거나, 경로의 서비스가 `https://`로 되어 있습니다. `http://localhost:8787`로 고치세요. |
| Cloudflare에서 연결을 계속 기다림 | cloudflared 설치 명령을 관리자 명령 프롬프트에서 실행했는지, 명령어에 한글(`서비스 설치`)이 섞이지 않았는지 확인하세요. |
| 점검에서 "관리자 화면이 바깥에서 열립니다" | 중계 프로그램이 주소 이름을 localhost로 바꾸고 있습니다. 고치기 전에는 웹 신청을 켜지 마세요. |
| "trycloudflare.com 임시 주소는 쓸 수 없습니다"라고 나옴 | 켤 때마다 바뀌는 주소입니다. 바뀌지 않는 고정 주소를 넣어 주세요. |
| 신청 페이지의 로그인 버튼이 눌리지 않음 | OAuth 클라이언트를 등록하지 않았습니다. **연결·설정 → YouTube·Google → 방송인 Google 로그인**에서 등록하세요. |
| Google에서 "액세스 차단됨" 또는 `redirect_uri_mismatch` | 그 시청자가 테스트 사용자에 없거나, 리디렉션 URI가 빠졌습니다. [2번](#viewer-login) 화면의 값을 다시 복사해 넣으세요. 방금 고쳤다면 적용까지 5분에서 몇 시간이 걸릴 수 있습니다. |
| 신청 페이지가 "웹 신청 꺼짐" | **신청 받기 → 웹 신청**의 스위치가 꺼져 있습니다. |

![주소를 찾을 수 없음 오류](images/public/cf-nxdomain.png){: width="420"}

[다음: 보안과 자주 묻는 질문 →](security.md)
