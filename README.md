# MuseSori 0.1.1

**[Android APK 내려받기 · 27.87 MB](https://github.com/mraz125/MuseSori/releases/download/v0.1.1/MuseSori-0.1.1.apk)** · Android 8 이상 · ARM64 / ARMv7

**APK 하나로 시작하세요.** 휴대전화에서 이메일로 기기를 등록하고 PC 없이 내 Muse와 대화하거나 “계산기 열어 줘”처럼 폰 조작을 요청할 수 있습니다. PC는 공식 Muse 대화 알림의 자동 무음을 선택할 때만 필요합니다.

**notef**의 [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0)을 바탕으로 **mraz125**가 수정한 무료 비공식 커뮤니티판입니다. 기본 언어는 한국어입니다. Meta와 원작자는 이 버전을 배포하거나 보증하지 않습니다.

<details>
<summary>English</summary>

### MuseSori for Android

Talk to your Muse in Korean and control your phone by voice. Tap the avatar at the edge of the screen to start a conversation in a dedicated side chat. You can interrupt an answer, adjust speech speed from 1.0× to 1.5× or enable on-device wake by name. Korean is the default language. You can select English during setup.

This free, unofficial community edition by **mraz125** is based on **notef**’s [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0). Neither Meta nor the original authors distribute or endorse this edition.


**Install and register on your phone**

1. Download **MuseSori-0.1.1.apk** from the link above. Android 8 or newer on ARM64 or ARMv7 is required. This version omits x86 and x86_64. Check the SHA-256 below. Install over 0.1.0 to keep your registration.
2. Read the data notice and the [SDK token terms](https://gadgets.muse.ai/sdk-terms). For a new installation, choose account registration. Enter your own [SDK token](https://gadgets.muse.ai/settings/sdk-tokens) and the email you use for Muse. Request a code, wait for the approval screen, enter the emailed code and register this phone. You do not need a PC or a password.
3. This unofficial flow sends the email and code to Meta and the SDK token and temporary account authorization to Muse. The address is visible so you can check it. Keep the token and code private. The verified device key and SDK token are encrypted on this phone.
4. Review accessibility and microphone access, block sensitive apps, then start the connection. Check the connection status before tapping the avatar. If registration already exists, start the connection without requesting another code.

**Optional conversation alerts** · On Android 12 or newer, the ZIP contains the same APK and PC tools for automatic silencing. This is off by default. Use menu **5** only with your own compatible computer. Review notification access, which can expose other notifications. Turn off USB debugging afterwards. The Windows helper is unsigned and the Mac script is not notarized. Keep your security protections enabled.

**Privacy and controls**

Read the [Muse Gadget SDK token terms](https://gadgets.muse.ai/sdk-terms) before pairing. This download contains no account, SDK token or pairing credentials. The Apache license for the SDK code grants no token rights. Use your own token only for personal, noncommercial use with your own account.

A single token may be linked to at most 50 devices in total. That limit does not allow public distribution of devices with an embedded token. Do not embed a token in devices offered publicly, listed in a marketplace or app store, sold for consideration, or supplied as a promotion, incentive or reward. Other distribution of a token requires Meta’s prior written permission. Share only the original, credential-free release files and explain the data handling below before anyone pairs.

Accessibility lets the app read and operate the screen. Call audio and screen information, including screenshots and text you enter, may be sent to Meta. A screenshot may remain with your Muse until replaced. Block sensitive apps and pause access when private information is visible. Never share your token, pairing data or logs.

The app sends one short setup message when creating the side chat. If it cannot verify the chat, voice calls stop. Wake by name is off by default. When enabled, the phone listens locally between calls while unlocked. Similar sounds can start a call. Silencing Muse conversation alerts also silences ordinary messages on that channel. Turn this option off before removing permissions or uninstalling.

See the checksums below and the [license](LICENSE), [original notice and changes](NOTICE), [app and speech credits](THIRD_PARTY_NOTICES.md) and [Windows notices](WINDOWS-NOTICE.txt). On your phone, open **Details → Credits**.

This repository distributes releases and documentation. The modified app's build sources are private. Paths such as `core/`, `avatar/` and `tools/fetch-wake.py` in the credits refer to that build tree. GitHub's automatic source archives contain the distribution documents only.

</details>

## 내려받기

- **휴대전화 설치 및 업데이트**에는 맨 위의 APK만 받으세요. 0.1.0에서 x86과 x86_64용 라이브러리를 제외해 51.21 MB에서 27.87 MB로 45.58% 줄였습니다. 한국어 호출 모델과 두 ARM 버전은 그대로 들어 있습니다.
- **자동 무음 설정**을 원하는 분만 [선택 도구 ZIP · 28.97 MB](https://github.com/mraz125/MuseSori/releases/download/v0.1.1/MuseSori-0.1.1.zip)을 받으세요. 같은 APK와 그림을 곁들인 한국어 안내 **시작하기.html**이 들어 있습니다.
- [SHA256SUMS.txt](https://github.com/mraz125/MuseSori/releases/download/v0.1.1/SHA256SUMS.txt)에서 내려받은 파일을 확인하세요. [릴리스](https://github.com/mraz125/MuseSori/releases/tag/v0.1.1)의 자동 생성 **Source code** 압축 파일에는 문서와 고지만 들어 있습니다.

## 휴대전화에서 처음 시작하기

1. APK의 출처와 아래 해시를 확인하고 설치하세요. **MuseSori → 다음**에서 정보 사용 안내를 읽고 동의하는 경우에만 계속하세요.
2. **계정으로 등록하기**에서 본인의 [Muse Gadgets SDK 토큰](https://gadgets.muse.ai/settings/sdk-tokens)을 붙여 넣고 클립보드에서 지우세요. [개인용 토큰 약관](https://gadgets.muse.ai/sdk-terms)을 먼저 확인하세요.
3. **Muse 가입 이메일**을 입력하고 주소를 확인하세요. **인증번호 받기**를 누르고 이메일 발송 요청이 끝날 때까지 화면을 열어 두고 기다리세요. 주소는 보이고 토큰과 인증번호는 가려집니다.
4. 기기 등록 승인 화면이 뜨면 방금 받은 번호를 입력하고 **이 폰에 등록**을 누르세요. 앱이 기기 권한을 발급받고 연결 대상을 확인합니다. 공식 Muse 앱에서 PC를 추가할 필요가 없습니다.
5. **돌아가서 계속**을 누르고 접근성과 마이크 권한을 검토하세요. **차단할 앱**에서 은행·인증·비밀번호 관리 앱을 선택한 뒤 **시작**을 누르세요. **상세 설정 → 연결 상태**에 ‘연결됨’이 표시되면 아바타를 눌러 대화하세요.

**0.1.0에서 업데이트** · 기존 앱을 지우지 말고 새 APK를 설치하세요. 앱 ID `io.github.mraz125.musesori`와 서명이 같습니다. 저장된 등록 정보가 있으면 **연결 시작**을 누르세요. 별도로 설치한 시험용 앱의 데이터는 옮겨지지 않습니다.

**인증 메일이 오지 않으면** · 로그인 시작, 인증 방식 확인, 이메일 발송 요청 중 어느 단계에서 멈췄는지 확인하세요. 발송 요청 뒤에는 스팸함과 가입 이메일을 확인하세요. 문의할 때는 표시된 단계와 오류 코드만 알려 주세요. 이메일 주소, SDK 토큰, 인증번호, 등록 키, 로그는 보내지 마세요.

## 공식 Muse 대화 알림 자동 무음 (선택)

Android 12 이상에서 지원하며 처음에는 꺼져 있습니다. 같은 ‘대화’ 채널의 문자 답변도 무음이 됩니다. 음성 통화를 끝내도 제어 연결이 유지되면 무음이 계속됩니다.

1. 저전력 블루투스 광고를 지원하는 본인 PC에 ZIP을 풀고 **시작하기.html**을 여세요. Ubuntu·Omarchy는 **연결하기.sh**, macOS는 **연결하기.command**, Windows 10·11 x64는 **연결하기.exe**를 씁니다. Windows 실행 파일에는 게시자 서명이 없고 Mac 스크립트는 공증되지 않았습니다. 경고가 뜨거나 차단되면 중단하고 보안 설정을 유지하세요.
2. 필요한 경우 **1**로 도구를 준비하세요. USB로 연결해 본인 PC의 디버깅만 허용하고 블루투스와 위치를 켜세요. **2**로 점검하고 **5**를 선택하세요. **4**는 폰에서 계정을 등록하는 방법만 안내합니다.
3. 폰의 **상세 설정 → 공식 Muse 대화 알림 → 이 PC 등록**에서 본인 PC를 확인하고 연결하세요. Android의 알림 접근 권한은 다른 앱의 알림까지 볼 수 있는 넓은 권한입니다. MuseSori는 알림 본문 수신을 요청하지 않고 공식 Muse의 ‘대화’ 중요도만 조절합니다.
4. 동의하는 경우 알림 접근을 허용하고 **연결 중에만 무음**을 켜세요. 설정이 끝나면 USB 디버깅을 끄세요. 권한 회수나 앱 삭제 전에는 무음을 먼저 끄고 원래 상태를 확인하세요.

## 대화와 연결

**상세 설정 → Muse 말하기 속도**에서 1.0~1.5배를 선택하세요. 기본은 1.2배입니다. 음성이 늦게 도착하면 끊김을 줄이기 위해 재생 속도를 잠시 낮춥니다. 답변 도중에 말해도 됩니다.

통화 준비 중 일시적인 연결 오류가 생기면 한 번까지 다시 시도합니다. 이미 보낸 음성이나 명령은 자동으로 다시 보내지 않습니다. Muse 업데이트 후에 인증 오류가 반복되면 공식 앱에서 연결된 기기와 음성 통화 지원 여부를 확인하세요. 앱이나 등록 키를 먼저 지우지 마세요.

## 연결 전에 꼭 확인하세요

**등록하기 전에** [Muse Gadget SDK 토큰 약관](https://gadgets.muse.ai/sdk-terms)과 아래 정보 처리 안내를 읽으세요. SDK 코드의 Apache 라이선스는 토큰 사용권을 부여하지 않습니다. 배포 파일에는 계정·SDK 토큰·페어링 정보가 없습니다. 각자 본인 계정과 직접 발급받은 토큰으로 개인적·비상업적 용도에만 사용하세요.

- 토큰 하나에 연결할 수 있는 기기는 총 50대까지입니다. 이 수는 앱 다운로드 수와 무관합니다. 무료라도 공개 모집·배포하거나 마켓이나 앱 스토어에 올리는 기기에 토큰을 미리 넣으면 안 됩니다. 판매·유상 제공 또는 홍보·보상용 기기도 마찬가지입니다. 약관에서 허용한 범위 밖의 토큰 배포에는 Meta의 사전 서면 허가가 필요합니다.
- **비공식 인증** 과정에서 이메일과 인증번호는 Meta로, SDK 토큰과 일시적인 계정 권한은 Muse로 직접 보냅니다. 비밀번호를 입력하지 마세요. 확인된 기기 키와 SDK 토큰은 이 폰에 암호화해 저장합니다. **이 폰의 등록 키 삭제**는 내 폰에 있는 데이터를 지웁니다. 연결된 기기와 토큰 발급 내역은 Muse에서 따로 확인하고 필요하면 해제하세요.
- 토큰은 폰에서만 입력하세요. 다른 사람에게는 인증 정보가 없는 배포 파일만 전달하고 페어링 전 아래 내용을 알려 주세요. 토큰이나 페어링 파일, 로그, 대화 내용은 전달하거나 공개하지 마세요.
- 접근성으로 화면의 글자와 위치를 읽고 앱을 열거나 누르기·입력·쓸어 넘기기 등을 실행할 수 있습니다. 요청에 필요한 화면 정보, 입력 내용, 캡처 이미지와 통화 음성은 Meta 서버의 내 Muse로 전송될 수 있습니다. 화면에 보이는 민감한 정보가 이미지에 포함될 수 있고 최근 캡처는 다음 이미지로 교체될 때까지 Muse에 남을 수 있습니다.
- 연결 후 전용 대화방을 만들 때 짧게 답해 달라는 안내 한 건을 보냅니다. 방을 확인할 수 없으면 음성 대화를 중단합니다. **이름으로 부르기**는 기본으로 꺼져 있습니다. 켜면 대화 사이에도 잠금 전까지 마이크로 이름을 듣습니다. 호출어 판별은 폰에서 이루어집니다. 비슷한 소리에 반응할 수 있습니다.
- 제어를 멈추려면 알림에서 일시 중지하거나 Android 접근성에서 MuseSori를 끄세요.

## 무결성 확인

Linux에서는 `sha256sum 파일명`, Mac에서는 `shasum -a 256 파일명`, Windows PowerShell에서는 `Get-FileHash 파일명 -Algorithm SHA256`으로 계산한 값을 대조하세요. 해시가 다르면 설치하지 마세요.

| 대상 | SHA-256 |
|---|---|
| 전체 ZIP | `d2089626dbf70cc149f761905951bcf93ea0743e9aee4da9bc1c8dde716eebb5` |
| APK | `59ffba6171e8b5c161c4492f9d1166a970255a7a1daa02acbf5047393a41bda7` |
| Android 서명 인증서 | `e2ba25611bec8108e10a85a384b5d7136425416c68d55c450a1d583841e790ff` |

## 원본과 변경 사항

원작은 [notef-neighbor/musedive-android](https://github.com/notef-neighbor/musedive-android)의 [v0.1.0 소스](https://github.com/notef-neighbor/musedive-android/tree/125d04898d6d38ae4569b286c1426cd2b962893f)입니다. 원본의 **Copyright 2026 notef**와 [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk)의 Meta Platforms, Inc. 및 관계사 저작권 고지를 유지합니다.

mraz125가 한국어 기본 설정, 실시간 연속 대화와 끼어들기, 전용 대화방, 기기 내 이름 호출, 아바타 선택과 포인터, 선택적 알림 무음 및 PC 연결 메뉴를 추가했습니다. 0.1.1에서는 휴대전화에서 이메일로 기기를 등록하고 각 인증 단계의 진행 상황을 확인할 수 있습니다.

[Apache License 2.0 원문](LICENSE) · [원본 NOTICE와 변경 내역](NOTICE) · [앱과 음성 라이브러리 고지](THIRD_PARTY_NOTICES.md) · [Windows 도구 고지](WINDOWS-NOTICE.txt)

폰의 **상세 설정 → 출처**에서도 앱에 포함된 문서를 오프라인으로 읽을 수 있습니다. 이 저장소는 설치 파일과 안내 배포용입니다. 수정판 앱의 빌드 소스는 비공개입니다. 고지에 나오는 `core/`, `avatar/`, `tools/fetch-wake.py` 등은 **비공개 빌드 소스 기준** 경로입니다. 원작과 외부 라이브러리의 소스는 각 고지의 원본 링크를 참조하세요.
