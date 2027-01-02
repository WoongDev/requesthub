---
title: 준비하기
---

# 준비하기

[← 차례로](index.md)

설정을 시작하기 전에, 내가 쓸 기능에 무엇이 필요한지 먼저 확인하세요. **필요 없는 것은 만들지 않아도 됩니다.** (1.0.3부터입니다. 1.0.2 이하는 API 키가 있어야 열립니다.)

## 무엇이 필요한가요 {#need}

| 쓰고 싶은 기능 | API 키 | OAuth 클라이언트 |
|---|---|---|
| 곡을 직접 검색해 대기열에 넣기, 완료 목록, 숙제곡 | 필요 없음 | 필요 없음 |
| 방송 화면(OBS)과 꾸미기, 화면 알림 | 필요 없음 | 필요 없음 |
| 랜덤 돌리기 | 필요 없음 | 필요 없음 |
| 투네이션 후원 ([위젯 주소](donations.md)만 필요) | 필요 없음 | 필요 없음 |
| YouTube 채팅으로 신청받기 | **필요** | 필요 없음 |
| YouTube 슈퍼챗 | **필요** | 필요 없음 |
| 신청 결과를 채팅 답글로 보내기 | **필요** | **필요** |
| [시청자 웹 신청](public.md) (바뀌지 않는 바깥 주소도 필요) | 필요 없음 | **필요** |
| 후원 직접 등록, 후원자가 직접 곡 고르기 | **필요** (시청자 웹 신청을 쓰면 없어도 됨) | 웹 신청을 쓸 때만 필요 |

- **둘 다 필요 없다면** 이 장은 건너뛰고 [API 키 없이 시작](broadcast.md#keyless)하세요. `RequestHub.exe`만 받으면 되고, 카드키 생성기(`CardKeyMaker.exe`)는 받지 않아도 됩니다. 나중에 필요해지면 그때 돌아와서 하면 됩니다.
- **API 키만 필요하다면** [1번](#api-key)과 [2번](#cardkey)만 합니다. 2번은 키를 안전하게 보관하는 방법이라 함께 하기를 권합니다.
- **OAuth도 필요하다면** [3번](#oauth)까지 합니다.
- **시청자 웹 신청만 쓴다면** 1번에서 프로젝트를 만들고 YouTube 기능을 켜는 데까지(14단계의 **Disable API** 확인까지) 한 다음 3번을 합니다. 카드키는 API 키가 있어야 만들 수 있으므로, 3번의 값은 관리자 화면에 바로 넣습니다.

모두 처음 한 번만 하면 됩니다.

## 1. YouTube API 키 발급 {#api-key}

### API 키가 필요한 이유

시청자가 채팅에 `/신청`을 쓰면 Request Hub가 YouTube에서 그 채팅을 읽어 와야 합니다. YouTube는 채팅을 공식으로 내어 주는 창구(YouTube Data API)를 열어 두고, 누가 읽어 가는지 구분하려고 **API 키**를 요구합니다. API 키는 이 창구의 출입증입니다.

- **각자 발급합니다.** 하루에 쓸 수 있는 양이 키를 만든 프로젝트마다 정해져 있습니다. 하나를 여럿이 나눠 쓰면 다른 사람의 방송 때문에 내 채팅이 멈출 수 있습니다.
- **무료입니다.** 한도를 넘으면 요금이 나오는 것이 아니라, 초기화될 때까지 읽기가 멈춥니다.
- **읽기만 합니다.** API 키로는 공개된 정보만 읽습니다. 내 계정으로 글을 쓰거나 채널을 바꿀 수 없습니다. 채팅에 답글을 달려면 [Google 로그인](#oauth)이 따로 필요합니다.

하루에 얼마나 쓸 수 있는지는 아래 [하루 한도와 방송 시간](#quota)에 있습니다.

### 발급 순서

왼쪽 그림을 보면서 한 단계씩 따라 하세요. 휴대폰에서는 설명 아래에 그림이 나옵니다. 화면이 바뀌는 단계에서는 그림 위쪽에 전체 화면이, 아래쪽에 누를 곳을 크게 본 모습이 나옵니다. 그림을 누르면 더 크게 볼 수 있습니다. 빨간 네모가 누르거나 적을 곳입니다. 그림은 영어 화면이고, 한국어로 쓰는 분은 괄호 안의 이름을 찾으세요. 한국어 이름은 조금 다를 수 있으니 버튼의 위치도 함께 보세요. 사람마다 다른 이름이나 ID는 회색으로 가렸습니다.

#### 가. Google Cloud에 들어가기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**1단계**

Google에서 `gcp console`을 검색하고 **Google Cloud Console**을 누릅니다. 제목 위의 주소가 `cloud.google.com`인지 꼭 확인하세요. 검색이 어려우면 [이 링크](https://console.cloud.google.com/)를 누르고 3단계로 가도 됩니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![검색 결과에서 Google Cloud Console을 누르는 위치](images/public/key-01-search.png)](images/public/key-01-search.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**2단계**

파란 **Go to my console** 버튼을 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![Go to my console 버튼](images/public/key-02-go-console.png)](images/public/key-02-go-console.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**3단계**

Google 로그인 화면이 나오면 **방송에 쓰는 Google 계정**으로 로그인합니다. 이미 로그인되어 있으면 나오지 않습니다. 처음 쓰는 계정이면 나라를 고르고 약관에 동의하는 창이 나올 수 있습니다. 나라를 고르고, 약관에 체크한 뒤 동의 버튼을 누르세요.

무료 체험이나 카드 등록을 권하는 안내가 보여도 누르지 마세요. API 키를 만드는 데는 필요 없습니다.

</div>
</div>

#### 나. 프로젝트 만들기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**4단계**

프로젝트는 API 키를 담아 두는 상자라고 생각하면 됩니다. 왼쪽 위, **Google Cloud** 글자 옆의 버튼을 누릅니다. 그림에는 `My Project`라고 되어 있지만 사람마다 다릅니다. 처음이면 **Select a project (프로젝트 선택)** 라고 나옵니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![왼쪽 위의 프로젝트 버튼](images/public/key-03-project-menu.png)](images/public/key-03-project-menu.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**5단계**

열린 창의 오른쪽 위에서 **New project (새 프로젝트)** 를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![New project 버튼](images/public/key-04-new-project.png)](images/public/key-04-new-project.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**6단계**

**Project name (프로젝트 이름)** 칸에 `requesthub`라고 적고 **Create (만들기)** 를 누릅니다. 다른 칸은 그대로 둡니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![프로젝트 이름을 적고 Create를 누르는 순서](images/public/key-05-name.png)](images/public/key-05-name.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**7단계**

잠시 기다리면 오른쪽 위에 알림이 나옵니다. **Select Project (프로젝트 선택)** 를 누릅니다. 알림이 안 보이면 오른쪽 위의 종 모양을 누르세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![알림의 Select Project 버튼](images/public/key-06-select-project.png)](images/public/key-06-select-project.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**8단계**

왼쪽 위 버튼에 `requesthub`가 보이는지 확인합니다. 다른 이름이 보이면 그 버튼을 누르고 목록에서 `requesthub`를 고르세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![왼쪽 위에 새 프로젝트 이름이 나온 모습](images/public/key-07-check-project.png)](images/public/key-07-check-project.png)

</div>
</div>

#### 다. YouTube 기능 켜기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**9단계**

같은 화면을 아래로 조금 내려 **APIs & Services (API 및 서비스)** 를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![APIs & Services 버튼](images/public/key-08-apis-services.png)](images/public/key-08-apis-services.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**10단계**

왼쪽 메뉴에서 **Library (라이브러리)** 를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![왼쪽 메뉴의 Library](images/public/key-09-library.png)](images/public/key-09-library.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**11단계**

가운데 검색칸에 `youtube`라고 적습니다. 아래에 나오는 목록에서 **youtube data api v3**를 누릅니다. 비슷한 이름이 많으니 `data`와 `v3`가 있는지 보세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![youtube를 적고 youtube data api v3를 누르는 순서](images/public/key-10-search-api.png)](images/public/key-10-search-api.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**12단계**

검색 결과에서 빨간 YouTube 그림이 있는 **YouTube Data API v3**를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![검색 결과의 YouTube Data API v3](images/public/key-11-result.png)](images/public/key-11-result.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**13단계**

파란 **Enable (사용)** 버튼을 누르고 화면이 바뀔 때까지 기다립니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![Enable 버튼](images/public/key-12-enable.png)](images/public/key-12-enable.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**14단계**

위쪽에 **Disable API (API 사용 중지)** 버튼이 보이면 잘 켜진 것입니다. 이 버튼은 누르지 마세요. 이어서 왼쪽 메뉴의 **Credentials (사용자 인증 정보)** 를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![Disable API가 보이는지 확인하고 Credentials를 누르는 순서](images/public/key-13-credentials.png)](images/public/key-13-credentials.png)

</div>
</div>

#### 라. API 키 만들기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**15단계**

위쪽의 **Create credentials (사용자 인증 정보 만들기)** 를 누릅니다. 노란색 안내는 무시해도 됩니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![Create credentials 버튼](images/public/key-14-create-credentials.png)](images/public/key-14-create-credentials.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**16단계**

펼쳐진 목록에서 맨 위의 **API key (API 키)** 를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![목록의 API key](images/public/key-15-api-key.png)](images/public/key-15-api-key.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**17단계**

오른쪽에 창이 열립니다. **Name (이름)** 칸에 `requesthub`라고 적습니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![API 키 이름을 적는 칸](images/public/key-16-key-name.png)](images/public/key-16-key-name.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**18단계**

이 키로 YouTube만 쓸 수 있게 정합니다. **Select API restrictions (API 제한사항)** 칸을 눌러 목록을 열고, 맨 아래까지 내려 `YouTube Data API v3` 하나만 체크한 뒤 **OK (확인)** 를 누릅니다.

목록에 `YouTube Data API v3`가 없으면 13단계의 **Enable (사용)** 이 안 된 것입니다. 9단계부터 다시 해 주세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![목록에서 YouTube Data API v3 하나만 체크하고 OK를 누르는 순서](images/public/key-17-choose-api.png)](images/public/key-17-choose-api.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**19단계**

창을 아래로 내려 **Application restrictions (애플리케이션 제한사항)** 가 **None (없음)** 인지 확인하고 **Create (만들기)** 를 누릅니다. **Websites** 같은 다른 것은 고르지 마세요. Request Hub에서 키가 막힐 수 있습니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![None을 고르고 Create를 누르는 순서](images/public/key-18-none-create.png)](images/public/key-18-none-create.png)

</div>
</div>

#### 마. 키 복사하기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**20단계**

**API key created (API 키 생성 완료)** 창이 나오면 다 된 것입니다. 네모 두 개가 겹친 모양의 버튼을 눌러 키를 복사하고, 바로 아래 [카드키 만들기](#cardkey)로 가서 붙여 넣습니다. (키보드의 `Ctrl`을 누른 채 `V`)

</div>
<div style="flex:2 1 340px" markdown="1">

[![API 키를 복사하는 버튼](images/public/key-19-copy.png)](images/public/key-19-copy.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**창을 이미 닫았다면** 왼쪽 메뉴의 **Credentials (사용자 인증 정보)** 에서 방금 만든 키의 오른쪽 끝에 있는 **Show key (키 표시)** 를 누르세요. 키를 다시 볼 수 있습니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![키 목록의 Show key 버튼](images/public/key-20-show-key.png)](images/public/key-20-show-key.png)

</div>
</div>

**제한 없이 만든 키가 이미 있다면** **Credentials (사용자 인증 정보)** 에서 키 이름을 누르고, API 제한사항을 **Restrict key (키 제한)** 로 바꿔 `YouTube Data API v3`만 고른 뒤 **Save (저장)** 를 누릅니다.

> API 키는 비밀번호와 같습니다. 화면 공유, 방송 화면, 메신저, GitHub 어디에도 그대로 올리지 마세요.

### 하루 한도와 방송 시간 {#quota}

Google은 사용량을 **유닛**으로 셉니다. 기본 한도는 **하루 10,000 유닛**이고, 채팅을 자동(스트리밍)으로 받으면 **1시간에 약 1,200 유닛**을 씁니다. 답글 없이 채팅만 받으면 하루에 약 8시간까지 방송할 수 있는 양입니다.

| 채팅을 받은 시간 | 예상 사용량 | 남는 양 |
|---|---|---|
| 2시간 | 약 2,400 유닛 | 약 7,600 유닛 |
| 4시간 | 약 4,800 유닛 | 약 5,200 유닛 |
| 6시간 | 약 7,200 유닛 | 약 2,800 유닛 |
| 8시간 | 약 9,600 유닛 | 약 400 유닛 |

YouTube가 채팅 연결을 약 10초마다 닫으면, Request Hub가 5초 쉬었다가 다시 연결(1회 5 유닛)하는 것으로 계산한 값입니다. 쉬는 동안 올라온 신청도 빠지지 않고, 최대 5초쯤 늦게 들어옵니다. 연결이 유지되는 시간에 따라 실제 사용량은 다를 수 있습니다. 채팅이 많고 적은 것은 거의 영향을 주지 않습니다.

> 1.0.0은 쉬지 않고 바로 다시 연결해 1시간에 약 1,800 유닛, 하루 약 5시간 30분입니다. 오래 방송한다면 1.0.1 이상을 쓰세요.

**무엇이 유닛을 쓰나요**

| 하는 일 | 사용량 |
|---|---|
| 채팅 받기: 스트리밍 | 연결 1회에 5 유닛 |
| 채팅 받기: 폴링 | 확인 1회에 5 유닛. YouTube가 정해 준 간격마다 확인하며, 간격이 5초라면 1시간에 약 3,600 유닛입니다. |
| 채팅 답글 | 1회에 20 유닛 |
| 로그인할 때 키 확인, 라이브 연결 | 각각 1 유닛 |
| 대기열, 곡 검색, 방송 화면, 투네이션 후원 | 쓰지 않음 |

**한도를 다 쓰면**

- 채팅 신청, 슈퍼챗, 채팅 답글이 멈춥니다. 같은 프로젝트를 쓰는 시청자 웹 로그인도 안 될 수 있습니다.
- 대기열 관리, 곡을 직접 추가하기, 방송 화면, 투네이션 후원은 계속 쓸 수 있습니다.
- 한도는 미국 태평양 시간 자정에 초기화됩니다. 한국 시간으로 **오후 5시**, 미국 서머타임(3월~11월)에는 **오후 4시**입니다. 그 뒤에는 Request Hub가 저절로 다시 연결합니다.

**아껴 쓰려면**

- 수신 방식은 **자동**으로 둡니다. **폴링만**은 더 많이 쓸 수 있습니다.
- 알림은 채팅 답글 대신 방송 화면에 띄웁니다. 답글 100번이면 2,000 유닛입니다.
- 방송이 끝나면 라이브 연결을 끊거나 Request Hub를 종료합니다.
- 다른 프로그램에는 같은 프로젝트의 키를 쓰지 않습니다. API 키를 여러 개 만들어도 같은 프로젝트라면 한도를 나눠 씁니다.

사용량은 관리자 화면의 **연결·설정 → YouTube**에 추정치로 나옵니다. 답글 사용량은 옆에 따로 표시되며, 둘을 합쳐 하루 한도로 보면 됩니다. 1.0.0은 답글을 1회 50 유닛으로 계산해 실제보다 많게 보였고, 1.0.1부터 20 유닛으로 계산합니다. 정확한 값은 Google Cloud 콘솔의 YouTube Data API v3 화면에 있는 **Quotas & System Limits (할당량 및 시스템 한도)** 탭에서 확인하세요.

한도와 유닛은 Google이 바꿀 수 있습니다. 위 숫자는 2026년 12월 [Google의 사용량 표](https://developers.google.com/youtube/v3/determine_quota_cost)를 기준으로 했습니다.

## 2. 카드키 만들기 {#cardkey}

카드키는 API 키를 내가 정한 비밀번호로 잠근 파일(`.piukey`)입니다. 로그인할 때마다 키를 붙여 넣지 않아도 되고, 키가 화면이나 클립보드에 드러나지 않습니다. API 키 없이 쓴다면 필요 없으니 건너뛰세요.

1. `CardKeyMaker.exe`를 실행합니다. 인터넷에 연결하지 않고, 입력한 값은 PC 밖으로 나가지 않습니다.
2. 왼쪽의 **기본 정보**를 채웁니다.

   ![카드키 생성기](images/public/rh-cardkey.png)

   | 칸 | 내용 |
   |---|---|
   | YouTube API 키 | 1번에서 만든 키 |
   | 비밀번호 / 비밀번호 확인 | 10자 이상. 길고 다른 곳에서 쓰지 않는 문장을 권장합니다. |
   | 카드키 이름 | 비워 둬도 됩니다. 파일 이름과 구분용이고, 암호화되지 않으니 비밀을 적지 마세요. |

3. 오른쪽의 **추가 정보**는 없어도 됩니다. 쓰는 기능이 있으면 **+ 넣기**를 눌러 적고 **카드키에 넣기**를 누릅니다. 넣어 두면 다른 PC에서 다시 입력하지 않아도 됩니다.

   | 추가 정보 | 언제 넣나요 |
   |---|---|
   | Google 로그인 정보 | 채팅 답글이나 웹 신청을 쓸 때. `client_secret.json`을 불러오거나 클라이언트 ID와 보안 비밀번호를 직접 넣습니다. ([3번](#oauth)) |
   | 투네이션 | 투네이션 후원으로 곡을 받을 때. 알림창 위젯 주소를 넣어 두면 로그인할 때 함께 연결됩니다. |
   | 외부 주소 (Cloudflare) | 시청자 웹 신청을 여러 PC에서 쓸 때. 터널 토큰과 외부 주소를 넣습니다. (1.0.7부터, [다른 PC에서 방송할 때](public.md#other-pc)) |

4. **카드키 파일 만들기**를 누르고 저장할 곳을 고릅니다. 저장이 끝나면 화면의 입력값은 모두 지워집니다.

이미 만든 카드키에 추가 정보만 넣으려면 위쪽의 **기존 카드키 수정**을 누르고, 카드키 파일을 골라 지금 비밀번호로 엽니다. 고친 뒤 **수정해서 저장**을 누릅니다.

**꼭 알아 둘 것**

- 비밀번호는 어디에도 저장되지 않습니다. 잊으면 되찾을 수 없으니 [카드키를 새로 만드세요](#cardkey-lost).
- 카드키 파일과 비밀번호를 같은 곳(같은 폴더, 같은 메모)에 두지 마세요.
- 파일이 1바이트라도 바뀌면 열리지 않습니다. 백업은 복사본으로 하세요.
- 암호화 방식: PBKDF2-HMAC-SHA256(60만 회)로 비밀번호에서 키를 만들고 AES-256-GCM으로 암호화합니다. 프로그램 안에 숨겨 둔 키가 없어서 비밀번호 없이는 열 수 없습니다. 그만큼 안전성은 비밀번호의 길이에 달려 있습니다.

### 카드키를 다른 PC로 가져가기 {#cardkey-carry}

여러 PC에서 방송한다면 **USB나 클라우드 드라이브(Google 드라이브 등)로 카드키를 가지고 다니는 것을 권장합니다.** PC마다 새로 만들 필요 없이 같은 파일과 비밀번호로 로그인하면 됩니다.

| 방법 | 하는 법 | 주의할 점 |
|---|---|---|
| USB | `.piukey` 파일을 복사해 두고, 로그인할 때 USB에 있는 파일을 바로 고릅니다. | USB는 잃어버리기 쉬우니 복사본을 한 곳 더 둡니다. |
| 클라우드 드라이브 | `.piukey` 파일을 올려 두고, 방송할 PC에서 내려받아 고릅니다. | 공유 링크를 만들지 않습니다. 함께 쓰는 PC라면 쓴 뒤 내려받은 파일을 지우고 드라이브에서 로그아웃합니다. |

- **비밀번호는 카드키와 같은 곳에 두지 마세요.** 같은 USB나 드라이브에 적어 두면 잠근 의미가 없습니다. 외우거나 비밀번호 관리 앱에 따로 보관하세요.
- 카드키에는 API 키와, 만들 때 함께 넣은 추가 정보(Google 로그인 정보, 투네이션 주소, 터널 토큰과 외부 주소)만 들어 있습니다. 설정과 프리셋은 [따로 내보내 옮깁니다](security.md#faq). `cloudflared.exe`도 [따로 가져갑니다](public.md#other-pc).

### 카드키를 잃어버렸거나 비밀번호를 잊었을 때 {#cardkey-lost}

카드키가 없어져도 Google Cloud의 API 키는 그대로 있습니다. 상황에 맞게 하세요.

| 상황 | 할 일 |
|---|---|
| 지금 로그인되어 있음 | 로그아웃하거나 프로그램을 끄지 마세요. 끌 때까지 그대로 쓸 수 있습니다. |
| 다른 곳에 복사본이 있음 | 복사본으로 로그인합니다. |
| 복사본이 없거나 비밀번호를 잊음 | 아래 순서대로 **같은 API 키**로 카드키를 다시 만듭니다. |
| 다른 사람이 가져갔을 수 있음 | [새 API 키](#api-key)를 발급해 카드키를 만들고, Google Cloud에서 예전 키를 지웁니다. |

**같은 API 키로 다시 만들기**

1. Google Cloud 콘솔의 **Credentials (사용자 인증 정보)** 에서 내 키 오른쪽 끝의 **Show key (키 표시)** 를 눌러 복사합니다.
2. `CardKeyMaker.exe`를 열어 키를 붙여 넣고 새 비밀번호를 정합니다.
3. OAuth 클라이언트를 함께 넣어 두었다면 클라이언트 화면에서 새 보안 비밀번호를 추가해 넣습니다. 예전 것은 다시 볼 수 없습니다.
4. 투네이션 주소나 터널 토큰을 함께 넣어 두었다면 투네이션과 Cloudflare에서 다시 복사해 넣습니다.
5. **카드키 파일 만들기**를 누르고, 이번에는 복사본도 만들어 둡니다.

다른 사람이 가져갔을 수 있고 카드키에 OAuth 클라이언트도 들어 있었다면, 새 보안 비밀번호를 추가한 뒤 예전 것을 사용 중지하세요. 터널 토큰이 들어 있었다면 Cloudflare에서 토큰을 새로 발급하세요.

**당장 방송해야 한다면** 시작 화면에서 **API 키 없이 시작**을 누르세요.

- 되는 것: **곡 직접 등록**, 방송 화면, 랜덤 돌리기, 투네이션 후원. 이 PC에 OAuth 클라이언트와 바뀌지 않는 바깥 주소가 준비되어 있으면 시청자 웹 신청도 됩니다.
- 안 되는 것: 채팅의 `/신청`, 슈퍼챗, 채팅 답글. API 키가 있어야 합니다.
- 카드키를 다시 만든 뒤 **연결·설정 → YouTube → API 키 넣기**로 넣으면 대기열을 그대로 이어서 쓸 수 있습니다.

## 3. OAuth 클라이언트 (선택) {#oauth}

OAuth 클라이언트가 없어도 채팅 신청, 대기열, 방송 화면, 후원은 모두 됩니다. 아래 두 가지를 쓸 때만 필요합니다.

- 신청 결과나 레벨 조회를 **채팅 답글**로 보내기 (방송인의 Google 로그인)
- 시청자가 [신청 페이지](public.md)에서 YouTube 계정으로 로그인해 직접 신청하기, 신청 페이지 주소를 채팅에 올리기

왼쪽 그림을 보면서 한 단계씩 따라 하세요. 화면이 바뀌는 단계에서는 그림 위쪽에 전체 화면이, 아래쪽에 누를 곳을 크게 본 모습이 나옵니다. 그림을 누르면 더 크게 볼 수 있습니다. [API 키](#api-key)를 만든 것과 **같은 프로젝트**에서 합니다. (API 키 없이 시청자 웹 신청만 쓴다면 1번 14단계까지 하면서 만든 프로젝트) 이메일과 비밀번호 같은 개인 정보는 회색으로 가렸습니다.

#### 가. Google Cloud에 들어가기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**1단계**

Google에서 `gcp console`을 검색하고 **Google Cloud Console**을 누릅니다. 제목 위의 주소가 `cloud.google.com`인지 꼭 확인하세요. 검색이 어려우면 [이 링크](https://console.cloud.google.com/)를 누르고 3단계로 가도 됩니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![검색 결과에서 Google Cloud Console을 누르는 위치](images/public/key-01-search.png)](images/public/key-01-search.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**2단계**

파란 **Go to my console** 버튼을 누릅니다. 로그인 화면이 나오면 API 키를 만들 때 쓴 **같은 Google 계정**으로 로그인합니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![Go to my console 버튼](images/public/key-02-go-console.png)](images/public/key-02-go-console.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**3단계**

왼쪽 위 버튼에 API 키를 만든 프로젝트(`requesthub`)가 보이는지 확인합니다. 다른 이름이 보이면 그 버튼을 누르고 목록에서 `requesthub`를 고르세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![왼쪽 위에 requesthub 프로젝트가 나온 모습](images/public/key-07-check-project.png)](images/public/key-07-check-project.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**4단계**

같은 화면을 아래로 조금 내려 **API 및 서비스 (APIs & Services)** 를 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![API 및 서비스 버튼](images/public/key-08-apis-services.png)](images/public/key-08-apis-services.png)

</div>
</div>

#### 나. 동의 화면 만들기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**5단계**

**API 및 서비스** 화면의 왼쪽 메뉴에서 **OAuth 동의 화면 (OAuth consent screen)** 을 누릅니다.

찾기 어려우면 [이 링크](https://console.cloud.google.com/auth/overview)를 누르세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![왼쪽 메뉴의 OAuth 동의 화면](images/public/oauth-01-menu.png)](images/public/oauth-01-menu.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**6단계**

**시작하기**를 누릅니다. 이 버튼이 없으면 이미 만들어 둔 것이니 12단계로 갑니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![시작하기 버튼](images/public/oauth-02-start.png)](images/public/oauth-02-start.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**7단계**

앱 이름에 `requesthub`라고 적습니다. Google이나 YouTube라는 말은 넣지 마세요. **사용자 지원 이메일** 칸을 눌러 목록에서 내 이메일을 고르고 **다음**을 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![앱 이름과 이메일을 넣고 다음을 누르는 순서](images/public/oauth-03-app-info.png)](images/public/oauth-03-app-info.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**8단계**

**외부**를 고르고 **다음**을 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![외부를 고르고 다음을 누르는 순서](images/public/oauth-04-external.png)](images/public/oauth-04-external.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**9단계**

Google이 알림을 보낼 내 이메일 주소를 적고 **다음**을 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![연락처 이메일을 적고 다음을 누르는 순서](images/public/oauth-05-contact.png)](images/public/oauth-05-contact.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**10단계**

정책에 동의하는 칸을 체크하고 **계속**을 누릅니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![동의 칸을 체크하고 계속을 누르는 순서](images/public/oauth-06-agree.png)](images/public/oauth-06-agree.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**11단계**

네 가지에 모두 체크 표시가 있으면 **만들기**를 누르고 잠시 기다립니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![만들기 버튼](images/public/oauth-07-create.png)](images/public/oauth-07-create.png)

</div>
</div>

#### 다. 로그인할 계정 허락하기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**12단계**

왼쪽 메뉴에서 **대상**을 누릅니다. 아래로 내려 **테스트 사용자**에서 **Add users (사용자 추가)** 를 누릅니다. 한국어 화면에서도 이 버튼은 영어로 나올 수 있습니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![대상 메뉴와 Add users 버튼](images/public/oauth-08-audience.png)](images/public/oauth-08-audience.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**13단계**

오른쪽에 열린 **사용자 추가** 창에 방송 계정의 이메일을 적고 **저장**을 누릅니다. 여기에 넣지 않은 계정은 로그인할 수 없습니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![이메일을 적고 저장을 누르는 순서](images/public/oauth-10-test-email.png)](images/public/oauth-10-test-email.png)

</div>
</div>

#### 라. 클라이언트 만들기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**14단계**

왼쪽 메뉴에서 **클라이언트**를 누르고, 위쪽의 **클라이언트 만들기**를 누릅니다. 처음이면 목록은 비어 있습니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![클라이언트 메뉴와 클라이언트 만들기 버튼](images/public/oauth-11-clients.png)](images/public/oauth-11-clients.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**15단계**

**애플리케이션 유형** 칸을 눌러 **웹 애플리케이션**을 고릅니다. 다른 유형은 쓸 수 없습니다. 이름에는 `requesthub`라고 적습니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![웹 애플리케이션을 고르고 이름을 적는 순서](images/public/oauth-12-type.png)](images/public/oauth-12-type.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**16단계**

아래로 내려 **승인된 리디렉션 URI**의 **URI 추가**를 누르고, 이 주소를 복사해 붙여 넣습니다. 한 글자도 다르면 안 됩니다.

`http://localhost:8787/auth/callback`

바로 위의 **승인된 JavaScript 원본**에도 똑같은 버튼이 있습니다. 그쪽은 비워 둡니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![승인된 리디렉션 URI에 주소를 넣는 순서](images/public/oauth-13-redirect.png)](images/public/oauth-13-redirect.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**17단계**

맨 아래까지 내려 **만들기**를 누릅니다. 다른 칸은 그대로 둡니다.

</div>
<div style="flex:2 1 340px" markdown="1">

[![맨 아래의 만들기 버튼](images/public/oauth-14-create-client.png)](images/public/oauth-14-create-client.png)

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**18단계**

**OAuth 클라이언트 생성됨** 창이 나옵니다. 네모 두 개가 겹친 모양의 버튼으로 **클라이언트 ID**와 **클라이언트 보안 비밀번호**를 하나씩 복사해 19단계의 칸에 붙여 넣습니다.

비밀번호는 **이 창에서만** 전부 보입니다. 두 개를 모두 붙여 넣기 전에는 창을 닫지 마세요. 비밀번호 칸이 아직 없으면 잠시 기다려 보세요.

</div>
<div style="flex:2 1 340px" markdown="1">

[![클라이언트 ID와 보안 비밀번호를 복사하는 버튼](images/public/oauth-15-copy.png)](images/public/oauth-15-copy.png)

</div>
</div>

#### 마. Request Hub에 넣기

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**19단계**

복사한 값을 다음 중 한 곳에 붙여 넣습니다.

- **카드키 생성기** (권장): **OAuth 클라이언트도 함께 넣기**를 체크하고 넣습니다. 카드키 비밀번호로 암호화됩니다. 이미 만든 카드키는 **기존 카드키 수정**으로 열어 덧붙입니다.
- **관리자 화면**: **OAuth 클라이언트**에 넣고 **등록**을 누릅니다. 두 곳에 나오지만 같은 설정이라 한 번만 넣으면 됩니다.
  - 채팅 답글을 쓸 때: **신청 받기 → 채팅 → 신청자에게 답하기**에서 **채팅 답글**을 고르면 아래에 나옵니다.
  - 시청자 웹 신청을 쓸 때 (API 키 없이 쓴다면 이쪽): **신청 받기 → 웹 신청**에서 **웹페이지로도 신청 받기**를 켜면 **2. 시청자 YouTube 로그인**에 나옵니다.

</div>
</div>

<div style="display:flex;flex-flow:row-reverse wrap;align-items:center;gap:0 24px;max-width:780px;margin:0 0 8px;padding:0 0 8px;border-bottom:1px solid rgba(128,128,128,.35)" markdown="1">
<div style="flex:1 1 230px" markdown="1">

**20단계**

채팅 답글을 쓸 때만 합니다. 관리자 화면 **신청 받기 → 채팅 → 신청자에게 답하기**에서 **채팅 답글**을 고르고, 아래에 나오는 **Google 계정으로 로그인**을 눌러 방송 계정을 고릅니다. 로그인을 마치면 채팅 답글이 켜지고, 그 전까지는 쓰던 방법이 그대로 이어집니다. "확인되지 않은 앱" 경고가 나오면 내가 만든 앱이 맞는지 보고 계속 진행합니다.

`redirect_uri_mismatch` 오류가 나오면 16단계의 주소를 다시 확인하세요. 방금 넣었다면 적용까지 5분에서 몇 시간이 걸릴 수 있습니다.

</div>
</div>

**알아 둘 것**

- 방송인 로그인이 요청하는 권한은 `youtube.force-ssl` 하나이고, 채팅에 답글을 쓰거나 신청 페이지 주소를 올리는 데만 씁니다.
- 답글 한 번에 20 유닛을 씁니다. 신청이 많은 방송이라면 [하루 한도](#quota)를 넘지 않도록 알림을 방송 화면 위주로 쓰세요.
- 로그인 정보는 암호화해 최대 24시간만 보관하고, 지나면 Google에 폐기를 요청한 뒤 지웁니다. 다음 날에는 다시 로그인하면 됩니다. 로그인이 풀려 있는 동안에는 방송 화면 알림으로 답합니다.
- 6개월 동안 쓰지 않은 OAuth 클라이언트는 Google이 자동으로 지웁니다. 지우기 30일 전에 이메일로 알려 줍니다.
- 보안 비밀번호가 새어 나갔다고 생각되면 클라이언트 화면에서 새 비밀번호를 추가하고 옛 것을 사용 중지한 뒤, 카드키를 **기존 카드키 수정**으로 고쳐 주세요.
- 시청자 신청 페이지를 쓸 때만 16단계에 주소를 하나 더 넣습니다. `https://내주소/request/auth` 모양이고, 실제 값은 관리자 화면 **신청 받기 → 웹 신청 → 2. 시청자 YouTube 로그인**에 나옵니다.
- 보안 비밀번호를 복사하지 못하고 창을 닫았다면 클라이언트 화면에서 새 비밀번호를 추가하세요.
- **JSON 다운로드**로 파일을 받는 것은 권장하지 않습니다. 비밀번호가 그대로 적힌 파일이 PC에 남기 때문입니다. 이미 받았다면 Request Hub에 불러온 뒤 파일을 지우고 휴지통도 비워 주세요.
- 시청자 로그인을 쓰려면 [시청자 웹 신청](public.md#viewer-login)의 권한·테스트 사용자 설정도 해야 합니다.

## 체험 모드

YouTube에 연결하지 않고 화면과 기능만 둘러보려면 명령 프롬프트에서 `RequestHub.exe --demo`로 실행합니다. 아무 값으로나 로그인할 수 있고, 데이터 폴더도 따로(`RequestHub-demo`) 씁니다.

[다음: 방송 진행 →](broadcast.md)
