# MuseSori

Android에서 내 Muse와 한국어로 대화하고 음성으로 휴대전화를 조작할 수 있습니다. 화면 가장자리의 아바타를 한 번 누르면 전용 대화방에서 대화가 이어집니다. 답변 도중에 말을 걸거나, 설정에서 이름 호출을 켜고 내 Muse의 이름을 불러도 됩니다.

**notef**의 [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0)을 바탕으로 **mraz125**가 수정한 무료 비공식 커뮤니티판입니다. 기본 언어는 한국어입니다. Meta와 원작자는 이 버전을 배포하거나 보증하지 않습니다.

<details>
<summary>English</summary>

### MuseSori for Android

Talk to your Muse in Korean and control your phone by voice. Tap the avatar at the edge of the screen to start a conversation in a dedicated side chat. You can interrupt an answer, adjust speech speed from 1.0× to 1.5× or enable on-device wake by name. Korean is the default language. You can select English during setup.

This free, unofficial community edition by **mraz125** is based on **notef**’s [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0). Neither Meta nor the original authors distribute or endorse this edition.

**Getting started**

1. You need Android 8 or later, your own Muse account and a [personal SDK token for noncommercial use](https://gadgets.muse.ai/sdk-terms). For first-time pairing on the same phone, use a USB data cable and a computer that supports Bluetooth Low Energy peripheral mode.
2. Open [release v0.1.0](https://github.com/mraz125/MuseSori/releases/tag/v0.1.0). Download the full **MuseSori-0.1.0.zip** and **SHA256SUMS.txt**. Verify the checksum before extracting. The ZIP includes the APK and the Korean setup guide, **시작하기.html**. GitHub’s automatic source archives contain only documentation and notices.
3. Use **연결하기.sh** for Ubuntu or Omarchy, **연결하기.command** for macOS, or **연결하기.exe** for Windows 10 or 11 x64. The Windows program is unsigned and the Mac script is not notarized. Stop if your system blocks them. Keep security protections enabled.
4. Follow the numbered PC menu in Korean. Choose **1** to prepare the tools, **2** to check the connection, **3** to install, **4** to pair and optionally **5** to silence Muse conversation alerts while connected. Enter your token only on your phone. Trust only your own computer and turn off USB debugging when done.

**Privacy and controls**

Read the [Muse Gadget SDK token terms](https://gadgets.muse.ai/sdk-terms) before pairing. This download contains no account, SDK token or pairing credentials. The Apache license for the SDK code grants no token rights. Use your own token only for personal, noncommercial use with your own account.

A single token may be linked to at most 50 devices in total. That limit does not allow public distribution of devices with an embedded token. Do not embed a token in devices offered publicly, listed in a marketplace or app store, sold for consideration, or supplied as a promotion, incentive or reward. Other distribution of a token requires Meta’s prior written permission. Share only the original, credential-free release files and explain the data handling below before anyone pairs.

Accessibility lets the app read and operate the screen. Call audio and screen information, including screenshots and text you enter, may be sent to Meta. A screenshot may remain with your Muse until replaced. Block sensitive apps and pause access when private information is visible. Never share your token, pairing data or logs.

The app sends one short setup message when creating the side chat. If it cannot verify the chat, voice calls stop. Wake by name is off by default. When enabled, the phone listens locally between calls while unlocked. Similar sounds can start a call. Silencing Muse conversation alerts also silences ordinary messages on that channel. Turn this option off before removing permissions or uninstalling.

See the checksums below and the [license](LICENSE), [original notice and changes](NOTICE), [app and speech credits](THIRD_PARTY_NOTICES.md) and [Windows notices](WINDOWS-NOTICE.txt). On your phone, open **Details → Credits**.

This repository distributes releases and documentation. The modified app's build sources are private. Paths such as `core/`, `avatar/` and `tools/fetch-wake.py` in the credits refer to that build tree. GitHub's automatic source archives contain the distribution documents only.

</details>

## 내려받기

| 필요한 작업 | 받을 파일 |
|---|---|
| 처음 설치하거나 PC로 연결하기 | [전체 ZIP · 52.4 MB](https://github.com/mraz125/MuseSori/releases/download/v0.1.0/MuseSori-0.1.0.zip) |
| 휴대전화용 설치 파일만 받기 | [Android APK · 51.2 MB](https://github.com/mraz125/MuseSori/releases/download/v0.1.0/MuseSori-0.1.0.apk) |
| 받은 파일 확인하기 | [SHA256SUMS.txt](https://github.com/mraz125/MuseSori/releases/download/v0.1.0/SHA256SUMS.txt) |

MuseSori의 첫 공개 버전은 **0.1.0**입니다. [릴리스의 첨부 파일](https://github.com/mraz125/MuseSori/releases/tag/v0.1.0)에서 이름이 `MuseSori-`로 시작하는 파일을 선택하세요. GitHub에서 자동으로 만드는 **Source code** 압축 파일은 이 배포 저장소의 안내와 고지만 담고 있습니다.

## 설치와 연결

Android 8 이상과 본인의 Muse 계정이 필요합니다. 같은 폰에서 처음 연결할 때는 USB 데이터 케이블과 저전력 블루투스 주변 기기 모드를 지원하는 PC도 필요합니다.

1. 먼저 아래 개인정보 안내를 읽고 파일의 SHA-256을 확인하세요. 전체 ZIP을 새 폴더에 풀고 **시작하기.html**을 여세요.
2. Ubuntu·Omarchy는 **연결하기.sh**, macOS는 **연결하기.command**, Windows 10·11 x64는 **연결하기.exe**를 실행하세요. Windows 실행 파일에는 게시자 서명이 없고 Mac 스크립트에는 Apple 공증이 없습니다. 보안 경고가 뜨거나 실행이 차단되면 중단하세요. 보호 설정을 해제하지 마세요.
3. PC 메뉴에서 **1 도구 준비 → 2 연결 점검 → 3 앱 설치** 순서로 진행하세요. USB 디버깅은 신뢰하는 PC에서만 허용하세요.
4. 폰에서 **MuseSori**를 열고 데이터 처리 안내와 권한을 확인하세요. 페어링 단계에서 PC 메뉴 **4**를 선택하고 폰의 안내를 따르세요. **5**는 연결 중에만 공식 Muse 대화 알림을 무음으로 바꾸기 위한 선택 단계입니다. PC 작업을 마치면 메뉴를 종료하고 USB 디버깅을 끄세요.
5. 폰의 마지막 설정 단계에서 **차단할 앱**을 눌러 은행이나 비밀번호 관리 앱을 선택한 뒤 시작하세요. 아바타를 누르면 대화를 시작합니다. **상세 설정 → 호출과 화면 표시**에서 이름 호출과 표시 방식을 선택할 수 있습니다.

앱 목록에는 **MuseSori**로 표시됩니다. 앱 ID는 `io.github.mraz125.musesori`입니다. 전체 ZIP에는 위와 같은 APK가 들어 있으므로 두 파일을 모두 받을 필요는 없습니다.

## 대화와 연결

**상세 설정 → Muse 말하기 속도**에서 1.0~1.5배를 선택하세요. 기본은 1.2배입니다. 음성이 늦게 도착하면 끊김을 줄이기 위해 재생 속도를 잠시 낮춥니다. 답변 도중에 말해도 됩니다.

통화 준비 중 일시적인 연결 오류가 생기면 한 번까지 다시 시도합니다. 이미 보낸 음성이나 명령은 자동으로 다시 보내지 않습니다. Muse 업데이트 후에 인증 오류가 반복되면 공식 앱에서 연결된 기기와 음성 통화 지원 여부를 확인하세요. 앱이나 페어링을 먼저 지우지 마세요.

## 연결 전에 꼭 확인하세요

**페어링하기 전에** [Muse Gadget SDK 토큰 약관](https://gadgets.muse.ai/sdk-terms)과 아래 정보 처리 안내를 읽으세요. SDK 코드의 Apache 라이선스는 토큰 사용권을 부여하지 않습니다. 배포 파일에는 계정·SDK 토큰·페어링 정보가 없습니다. 각자 본인 계정과 직접 발급받은 토큰으로 개인적·비상업적 용도에만 사용하세요.

- 토큰 하나에 연결할 수 있는 기기는 총 50대까지입니다. 이 수는 앱 다운로드 수와 무관합니다. 무료라도 공개 모집·배포하거나 마켓이나 앱 스토어에 올리는 기기에 토큰을 미리 넣으면 안 됩니다. 판매·유상 제공 또는 홍보·보상용 기기도 마찬가지입니다. 약관에서 허용한 범위 밖의 토큰 배포에는 Meta의 사전 서면 허가가 필요합니다.
- 토큰은 폰에서만 입력하세요. 다른 사람에게는 인증 정보가 없는 배포 파일만 전달하고 페어링 전 아래 내용을 알려 주세요. 토큰이나 페어링 파일, 로그, 대화 내용은 전달하거나 공개하지 마세요.
- 접근성으로 화면의 글자와 위치를 읽고 앱을 열거나 누르기·입력·쓸어 넘기기 등을 실행할 수 있습니다. 요청에 필요한 화면 정보, 입력 내용, 캡처 이미지와 통화 음성은 Meta 서버의 내 Muse로 전송될 수 있습니다. 화면에 보이는 민감한 정보가 이미지에 포함될 수 있고 최근 캡처는 다음 이미지로 교체될 때까지 Muse에 남을 수 있습니다.
- 연결 후 전용 대화방을 만들 때 짧게 답해 달라는 안내 한 건을 보냅니다. 방을 확인할 수 없으면 음성 대화를 중단합니다. **이름으로 부르기**는 기본으로 꺼져 있습니다. 켜면 대화 사이에도 잠금 전까지 마이크로 이름을 듣습니다. 호출어 판별은 폰에서 이루어집니다. 비슷한 소리에 반응할 수 있습니다.
- 연결 중 알림 무음을 켜면 음성 답변과 같은 채널을 쓰는 일반 문자 알림도 무음입니다. 권한을 회수하거나 앱을 삭제하기 전에 무음을 끄세요. 제어를 멈추려면 알림에서 일시 중지하거나 Android 접근성에서 MuseSori를 끄세요.

## 무결성 확인

Linux에서는 `sha256sum 파일명`, Mac에서는 `shasum -a 256 파일명`, Windows PowerShell에서는 `Get-FileHash 파일명 -Algorithm SHA256`으로 계산한 값을 대조하세요. 해시가 다르면 설치하지 마세요.

| 대상 | SHA-256 |
|---|---|
| 전체 ZIP | `a99d1475affe0aebcc0fe4a9e579fe2f7e0cf6ba2f4d7846fa4b601e39497eaf` |
| APK | `1e5dd6046e71f90dfbabf8c2d6dc29639ac8cee9630bdf49fb4dfaea0d0bb0c1` |
| Android 서명 인증서 | `e2ba25611bec8108e10a85a384b5d7136425416c68d55c450a1d583841e790ff` |

## 원본과 변경 사항

원작은 [notef-neighbor/musedive-android](https://github.com/notef-neighbor/musedive-android)의 [v0.1.0 소스](https://github.com/notef-neighbor/musedive-android/tree/125d04898d6d38ae4569b286c1426cd2b962893f)입니다. 원본의 **Copyright 2026 notef**와 [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk)의 Meta Platforms, Inc. 및 관계사 저작권 고지를 유지합니다.

mraz125가 한국어 기본 설정, 실시간 연속 대화와 끼어들기, 전용 대화방, 기기 내 이름 호출, 아바타 선택과 포인터, 선택적 알림 무음 및 PC 연결 메뉴를 추가했습니다. 이 버전은 음성 인증 만료 처리, 답변 후 명령 실행과 개인정보 보호를 개선했습니다.

[Apache License 2.0 원문](LICENSE) · [원본 NOTICE와 변경 내역](NOTICE) · [앱과 음성 라이브러리 고지](THIRD_PARTY_NOTICES.md) · [Windows 도구 고지](WINDOWS-NOTICE.txt)

폰의 **상세 설정 → 출처**에서도 앱에 포함된 문서를 오프라인으로 읽을 수 있습니다. 이 저장소는 설치 파일과 안내 배포용입니다. 수정판 앱의 빌드 소스는 비공개입니다. 고지에 나오는 `core/`, `avatar/`, `tools/fetch-wake.py` 등은 **비공개 빌드 소스 기준** 경로입니다. 원작과 외부 라이브러리의 소스는 각 고지의 원본 링크를 참조하세요.
