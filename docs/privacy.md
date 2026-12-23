---
title: 개인정보처리방침 (Privacy Policy)
---

# 개인정보처리방침

[← 차례로](index.md) · [English](#english)

시행일: 2026년 12월 11일

Request Hub는 펌프 방송인이 자기 Windows PC에서 실행하는 신청곡 관리 프로그램입니다. Request Hub를 만든 사람은 별도의 서버를 운영하지 않으며, 방송인과 시청자의 정보를 받거나 모으지 않습니다. 아래 정보는 모두 **방송인의 PC 안에서만** 처리됩니다.

## 시청자 YouTube 로그인으로 받는 정보

시청자가 방송인의 신청 페이지에서 YouTube 계정으로 로그인하면, Request Hub는 `youtube.readonly` 권한으로 **그 시청자의 YouTube 채널 ID와 채널 이름만** 한 번 확인합니다.

- **쓰는 곳**: 웹으로 들어온 신청을 채팅 신청과 같은 사람으로 세고(1인 신청 제한, 중복 막기), 대기열과 방송 화면에 신청자 이름을 보여 주는 데만 씁니다.
- **토큰**: 채널을 확인한 뒤 Google 접근 토큰은 바로 폐기합니다. 다시 쓰거나 저장하지 않습니다.
- **보관**: 채널 ID와 이름은 방송인 PC의 대기열 파일(`%LOCALAPPDATA%\RequestHub\queue.json`)에 신청 기록으로 남고, 방송인이 대기열을 지우면 함께 지워집니다.
- **공유**: 누구에게도 팔거나 넘기지 않습니다. 광고, 분석, 인공지능 학습에 쓰지 않습니다. 신청자 이름은 방송인이 켠 방송 화면에만 보입니다.
- 이메일 주소, 구독 목록, 시청 기록, 동영상 등 다른 정보는 읽지 않습니다.

## 방송인 Google 로그인

방송인이 채팅 답글을 쓰려고 로그인하면, 그 로그인 정보는 방송인 PC에 Windows DPAPI로 암호화되어 최대 24시간 보관되고, 지나면 Google에 폐기를 요청한 뒤 지워집니다. 자세한 내용은 [보안과 자주 묻는 질문](security.md)에 있습니다.

## 로그인 중계 페이지

`https://woongdev.github.io/requesthub/relay/` 는 Google이 돌려준 일회용 로그인 코드를 방송인의 신청 페이지 주소로 넘겨주기만 합니다. 아무것도 저장하거나 다른 곳으로 보내지 않습니다.

## YouTube API 서비스

Request Hub는 YouTube API 서비스를 사용합니다. 로그인하면 [YouTube 서비스 약관](https://www.youtube.com/t/terms)과 [Google 개인정보처리방침](https://policies.google.com/privacy)에도 동의하게 됩니다. 언제든지 [Google 계정 보안 설정](https://myaccount.google.com/permissions)에서 Request Hub(방송인이 등록한 앱 이름)의 접근 권한을 해제할 수 있습니다.

Request Hub의 Google 사용자 데이터 사용은 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)의 제한적 사용(Limited Use) 요구사항을 따릅니다.

## 문의

[GitHub 이슈](https://github.com/WoongDev/requesthub/issues)로 연락해 주세요. 방송 중 신청 기록 삭제는 해당 방송인에게 요청하면 됩니다.

---

## English {#english}

Effective date: December 11, 2026

Request Hub is a song request manager that a streamer runs on their own Windows PC. The developer runs no server and does not receive or collect any streamer or viewer data. Everything below is processed **only on the streamer's PC**.

**Viewer YouTube sign-in.** When a viewer signs in with YouTube on the streamer's request page, Request Hub uses the `youtube.readonly` scope once to read **only the viewer's YouTube channel ID and channel name**.

- **Use**: to treat a web request as coming from the same person as their live chat requests (per-viewer request limits, duplicate prevention) and to show the requester's name in the queue and on the stream overlay. Nothing else.
- **Tokens**: the Google access token is revoked right after the channel is identified. It is never stored or reused.
- **Storage**: the channel ID and name are kept as part of the request record in the queue file on the streamer's PC (`%LOCALAPPDATA%\RequestHub\queue.json`) and are deleted when the streamer clears the queue.
- **Sharing**: never sold or transferred to anyone, never used for advertising, analytics or AI training. The requester name is shown only on the streamer's own stream overlay.
- No other data (email, subscriptions, watch history, videos) is read.

**Streamer sign-in.** A streamer's Google sign-in for chat replies is encrypted with Windows DPAPI on their PC, kept for at most 24 hours, then revoked with Google and deleted.

**Sign-in relay page.** `https://woongdev.github.io/requesthub/relay/` only forwards the one-time authorization code to the streamer's request page. It stores and sends nothing elsewhere.

**YouTube API Services.** Request Hub uses YouTube API Services. By signing in you also agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the [Google Privacy Policy](https://policies.google.com/privacy). You can revoke access at any time from [Google Account permissions](https://myaccount.google.com/permissions).

Request Hub's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Contact.** Please open a [GitHub issue](https://github.com/WoongDev/requesthub/issues).

[← 차례로](index.md)
