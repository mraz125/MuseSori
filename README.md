# MuseSori 0.2.0

**[Android APK 내려받기 · 33.70 MB](https://github.com/mraz125/MuseSori/releases/download/v0.2.0/MuseSori-0.2.0.apk)** · Android 8 이상 · ARM64 / ARMv7

**APK 하나로 시작하세요.** 휴대전화에서 이메일로 기기를 등록하고 PC 없이 내 Muse와 대화하거나 “계산기 열어 줘”처럼 폰 조작을 요청할 수 있습니다. PC는 공식 Muse 대화 알림의 자동 무음을 선택할 때만 필요합니다.

**notef**의 [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0)을 바탕으로 **mraz125**가 수정한 무료 비공식 커뮤니티판입니다. 기본 언어는 한국어입니다. Meta와 원작자는 이 버전을 배포하거나 보증하지 않습니다.

## 0.2.0 수정판 · 빌드 4

이미 0.2.0을 사용 중이어도 APK를 다시 내려받아 **기존 앱 위에 설치**하세요. 앱을 삭제할 필요가 없습니다. 설치 후 **상세 설정 맨 아래**에서 `0.2.0 (4)`를 확인하세요. 앱 ID와 서명은 그대로이며 처음 배포한 파일과 SHA-256 값은 다릅니다.

- **통화 끊김** · 내 목소리 판정이 늦어져도 답변 전에 한 말을 새 끼어들기로 처리하지 않도록 고쳤습니다. 통화 시작 전에 네트워크가 잠깐 끊기면 한 번 더 연결을 시도합니다. 통화 중에는 전송이 밀려도 답변을 계속 재생하며, 밀린 음성을 2초 안에 보내지 못하면 통화를 종료합니다.
- **작업 실패 확인** · 뒤이어 들어온 명령이 먼저 요청한 그림의 위치 정보를 지우던 문제를 고쳤습니다. **상세 설정 → 최근 명령**에서 실패한 작업과 원인을 확인하세요. 대상을 못 찾은 경우와 화면 변화를 확인하지 못한 경우가 구분됩니다. 결과를 확인하지 못했다면 같은 명령을 다시 내리기 전에 화면을 먼저 확인하세요.
- **통화 오류** · 다시 통화하기 전에 **상세 설정 → 연결 상태**를 확인하세요. `V-SOCKET-HTTP502`는 통화용 연결을 여는 중에 받은 서버 응답이고 `V-STREAM-LINK`는 통화를 시작한 뒤 음성 전송 연결이 끊겼다는 뜻입니다. `V-STREAM-BACKLOG`는 음성 전송이 2초 이상 밀린 경우이고 `V-OVERFLOW`는 음성 처리가 밀렸을 때 표시됩니다. 문의할 때는 코드만 알려 주세요.

GitHub가 자동으로 만든 **Source code** 압축 파일에는 처음 공개한 0.2.0의 안내와 고지만 들어 있습니다. 수정판 검증에는 릴리스에 첨부된 **SHA256SUMS.txt**를 사용하세요.

이 수정판은 PC에서 합성 음성과 Android 가상 기기로 검증했습니다. Galaxy S23 Ultra 실기기에서 같은 증상이 해소됐는지는 아직 확인하지 못했습니다.

## 0.1.1에서 0.2.0으로 달라진 점

- **내 목소리 등록**을 홈과 상세 설정에 추가했습니다. 등록한 목소리로 이름을 부르거나 작게 말할 때, 대화 중 끼어들 때 첫소리를 더 잘 잡도록 조정했습니다. 야외 소음이 크면 여전히 놓칠 수 있습니다.
- **화면 위에 그리기**를 지원합니다. “재생 버튼에 동그라미 쳐 줘”처럼 말하면 보이는 대상에 맞춰 표시합니다. 영상 위에 체크, 하트, 글씨도 남길 수 있습니다. “표시 지워 줘”로 지울 수 있습니다.
- **대화 진행 상태**를 아바타, 홈, 알림에 색과 문구로 표시합니다. 듣는 중인지, Muse의 응답을 기다리는지, 작업 중인지 구분할 수 있습니다.
- **응답과 화면 확인**에서 첫 음성 전송과 카메라 미리보기 확인에 걸리는 시간을 줄이도록 처리 과정을 다듬었습니다. 화면 표시 명령은 설명을 줄이고 바로 실행하도록 개선했습니다. 실제 응답 시간은 연결 상태와 Muse 처리 시간에 따라 달라집니다.
- **등록과 재연결** 중 문제가 생기면 중단된 단계와 오류 코드를 표시합니다. 아래 표에서 추가 인증과 연결 실패 등 오류별 확인 방법을 볼 수 있습니다.

<details>
<summary>English</summary>

### MuseSori for Android

### Maintenance update · 0.2.0 build 4

If you already have 0.2.0, download the APK again and **install it over the existing app**. Check for `0.2.0 (4)` at the bottom of **Details**. The package ID and signing certificate are unchanged. File checksums differ from the first build.

- **Call stability** · Speech captured before an answer no longer pauses it when speaker verification finishes late. A temporary network failure before the call starts can trigger one retry. Incoming speech keeps playing during a temporary upload backlog. If the backlog does not clear within two seconds, the call ends.
- **Command failures** · A later command no longer discards the position of an earlier queued mark. **Details → Last commands** distinguishes a missing target from an unconfirmed screen change. Check the screen before repeating an action whose effect could not be verified.
- **Call errors** · Before starting another call, check **Details → Connection**. `V-SOCKET-HTTP502` is a server response while opening the voice connection, `V-STREAM-LINK` indicates a connection loss after call admission, `V-STREAM-BACKLOG` means the upload backlog lasted two seconds, and `V-OVERFLOW` means audio processing fell behind. Share only the code when asking for help.

The automatic **Source code** archives contain only the original 0.2.0 documentation and notices. Verify this build against the **SHA256SUMS.txt** release asset.

Tests used synthetic voice and an Android emulator on a PC. The reported symptoms have yet to be verified on physical Galaxy S23 Ultra hardware.

### Changes from 0.1.1 to 0.2.0

- Register your voice on Home or in Details. Wake by name, quiet speech and interruptions now use improved speech onset detection. Outdoor noise can still interfere.
- Mark a visible control, label or playing video with a check, circle, heart, sketch or text. Ask to clear the marks when done.
- Follow listening, waiting, processing and action results through colors and labels on the avatar, Home and the notification.
- We reduced local work before sending speech and checking the camera preview, and shortened spoken confirmations for drawing commands. Network and Muse processing time still vary.
- Registration and reconnection now show the stage and error code. See the table below for extra verification, gateway errors and other steps.

Talk to your Muse in Korean and control your phone by voice. Tap the avatar at the edge of the screen to start a conversation in a dedicated side chat. You can interrupt an answer, adjust speech speed from 1.0× to 1.5× or enable on-device wake by name. Korean is the default language. You can select English during setup.

This free, unofficial community edition by **mraz125** is based on **notef**’s [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0). Neither Meta nor the original authors distribute or endorse this edition.


**Install and register on your phone**

1. Download **MuseSori-0.2.0.apk** from the link above. Check the SHA-256 below. You need Android 8 or later on ARM64 or ARMv7. Install over 0.1.0 or 0.1.1 to keep your registration. If already registered, start the connection without requesting a new code.
2. Read the data notice and [SDK token terms](https://gadgets.muse.ai/sdk-terms). **Before registering**, open **Settings → Accessibility → Installed apps** (or **Downloaded apps**) → **MuseSori**. Review access, then turn on **Use MuseSori**. The accessibility shortcut is optional. Return to the app. If MuseSori is greyed out on a Galaxy phone, tap it to read the warning. Go to **Settings → Apps → MuseSori → ⋮ → Allow restricted settings**, then return to Accessibility and enable MuseSori. Stop if the warning persists.
3. In the official Muse app on this phone, check your account and allow community devices. Register in MuseSori using the [SDK token](https://gadgets.muse.ai/settings/sdk-tokens) and email for **that same account**. Request an email code, enter it on the approval screen and register the phone. Follow any account selection or additional verification prompts. No PC or password is required.
4. This unofficial flow sends the email and code to Meta and the SDK token and temporary account authorization to Muse. The email address is visible. Keep tokens and codes private. The verified device key and SDK token are encrypted on this phone.
5. Review microphone access, block sensitive apps and start the connection. Wait for **Connected** before tapping the avatar.

**My voice and screen marks**

- On the home screen, tap **Register my voice**. You can also use **Details → My voice**. In a quiet place, read two sentences and the name prompt, then save. You can register again or delete the profile here. Name wake-up has its own switch. The phone checks your voice for wake-up and calls. No enrollment recording is saved or sent. Only encrypted voice features are stored locally. Matched call audio goes to Muse. This optional filter takes time, can miss short replies and may pass similar or overlapping voices. Never use it to verify identity.
- Ask Muse to “Draw a check in the top right of the video”, “Circle this button” or “Write Important at the bottom”. The marks stay over the current app without editing the video. Say “Clear the marks” or tap **×**. Switching apps, locking, pausing or disconnecting clears them too. Blocked apps are excluded. A protected screen can prevent Muse from seeing the target.

Outdoor noise can make recognition less reliable. Marks can follow the bounds of a named button or label.

**Call status** · Lime means checking the speaker, green means listening, blue means waiting, yellow marks the end of speech, and purple means processing. Light blue means reading the screen, orange means acting, teal means done, red means failed, and pink means speaking. Yellow does not confirm that a command succeeded.

### Registration and connection codes

**Registration saved** means that this phone has a device key. Check the current connection and last error in **Details → Connection status**. A working control connection does not guarantee voice calling for the account.

**`C5-HTTP502`** means the server could not reach your Muse. First check whether the account in the official Muse app **on this phone** matches the account for the email and SDK token used in MuseSori. Different phones may use different accounts. Allow community devices, open the same Muse in the official app, then return to MuseSori. A temporary server problem can also cause 502 with matching accounts. Let it reconnect before considering a reinstall or a new token.

The first part of a registration code identifies the step. The rest explains why it stopped. `A1-NET` means the first login request received no response. `B1-CHECK-FACTOR` means another verification step remains after the email code. Check which methods the phone offers.

| Code | What to check |
|---|---|
| `A1` · `A2` · `A3` | Starting login, looking up sign-in methods, requesting email. After the request completes, check the address and spam folder. |
| `B1` · `B2` · `B3` | Confirming the code or extra verification, requesting device authorization, checking the target Muse. For `B3-DENIED`, check community device access and the token for this account. |
| `B1-CHECK` | Further verification is needed even if the official app is signed in. Follow supported account, SMS or authenticator prompts when offered. |
| `CHECK-ACCOUNT` · `CHECK-FACTOR` | Account selection or the extra factor cannot be completed here. Check your account and available sign-in methods. |
| `CHECK-SECURITY` · `CHECK-PROFILE` · `CHECK-OTHER` | Complete pending security, profile or consent steps, or other checks in the official app first. |
| `-HTTPnnn` · `-DENIED` · `-WAIT` | HTTP status at this step, request refused, or wait before trying again. Follow the prompt. |
| `-NET` · `-FORMAT` · `-TIME` | No response, unreadable response, or expired verification. Check connectivity and version. Request a new code if expired. |
| `-STOP` · `-SAVE` · `-APP` | Interrupted, secure storage failed, or registration incomplete. Check that the phone is unlocked and consent is active. For storage or completion failures, check the Muse device list and registration state before retrying. |
| `C1-DNS` · `C1-TCP` · `C1-TIME` · `C1-WS` | Name lookup, server connection, timeout, or opening the live connection. Check the network and retry. |
| `C1-TLS` · `C1-AUTH` | Secure connection check failed or access was refused. Check automatic date and time, account and device approval. Keep security checks enabled. |
| `C1-HTTP404` · `C1-HTTP409` · `C1-HTTP429` · `C1-HTTP` | Missing route, conflict, rate limit or other HTTP response. Check for duplicate connections and wait. |
| `C2` · `C2-DATA` | No answer to the secure handshake or it could not be completed. |
| `C3` · `C3-DROP` | Device connection was unanswered or interrupted before acknowledgment. Check device settings in the official app. |
| `C4-DROP` · `C4-END` · `C4-DATA` · `C4-QUEUE` | Disconnected, closed by the server, invalid data, or queue full. Wait for reconnection. |
| `C5-HTTP503` · `C5-HTTP504` | The server could not reach Muse or timed out. Check again shortly. |

A separate automatic wake status describes the recovery attempt. For HTTP 401, 403 or 404, open the same Muse in the official app and return. For 429 or 503, wait. Share **only the stage and code** when reporting a problem. Never send an email address, token, verification code, device key, log or full screenshot.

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

- **휴대전화 설치 및 업데이트**에는 맨 위의 APK만 받으세요. 한국어 호출 모델과 목소리 구분 모델이 포함됩니다. ARM64와 ARMv7을 지원하며 x86과 x86_64는 지원하지 않습니다.
- **자동 무음 설정**을 원하는 분만 [선택 도구 ZIP · 35.02 MB](https://github.com/mraz125/MuseSori/releases/download/v0.2.0/MuseSori-0.2.0.zip)을 받으세요. 같은 APK와 그림을 곁들인 한국어 안내 **시작하기.html**이 들어 있습니다.
- [SHA256SUMS.txt](https://github.com/mraz125/MuseSori/releases/download/v0.2.0/SHA256SUMS.txt)에서 내려받은 파일을 확인하세요. [릴리스](https://github.com/mraz125/MuseSori/releases/tag/v0.2.0)의 자동 생성 **Source code** 압축 파일에는 문서와 고지만 들어 있습니다.

## 휴대전화에서 처음 시작하기

1. APK의 출처와 아래 해시를 확인하고 설치하세요. **MuseSori → 다음**에서 정보 사용 안내와 [개인용 토큰 약관](https://gadgets.muse.ai/sdk-terms)을 읽고 동의하는 경우에만 계속하세요.
2. **기기 등록 전에 접근성을 켜세요.** 3단계 **접근성에서 MuseSori 켜기 → 설정 열기**를 누르세요. 갤럭시에서는 **설정 → 접근성 → 설치된 앱 → MuseSori**로 들어갑니다. 기종에 따라 **다운로드한 앱** 또는 **설치된 서비스**로 표시됩니다. **MuseSori 사용**을 켜고 권한 내용을 읽은 뒤 허용하세요. **바로가기** 스위치는 별개입니다.
3. 갤럭시에서 MuseSori가 회색이면 먼저 눌러 제한 경고를 확인하세요. **설정 → 애플리케이션 → MuseSori → 오른쪽 위 ⋮(점 3개) → 제한된 설정 허용**을 누르세요. 다시 **설정 → 접근성 → 설치된 앱 → MuseSori**에서 사용을 허용하세요. 메뉴가 없거나 보안 경고가 계속되면 진행을 멈추세요. MuseSori에 돌아와 완료 표시를 확인하고 **다음**을 누르세요.
4. **이 폰의 공식 Muse 앱**에서 로그인한 계정과 **커뮤니티 기기 허용**을 확인하세요. MuseSori 4단계 **계정으로 등록하기**에서 **같은 계정**의 [SDK 토큰](https://gadgets.muse.ai/settings/sdk-tokens)과 **Muse 가입 이메일**을 사용하세요. 토큰은 붙여 넣은 뒤 클립보드에서 지우세요. 이메일은 화면에 보입니다.
5. **인증번호 받기**를 누르고 승인 화면이 뜨면 이메일로 받은 번호를 입력한 뒤 **이 폰에 등록**을 누르세요. 계정 선택이나 2단계 인증이 나오면 본인 계정과 화면에 지정된 인증 수단을 확인하세요. 비밀번호는 입력하지 마세요.
6. **돌아가서 계속**을 누르고 마이크와 알림 권한을 검토하세요. **차단할 앱**에서 은행·인증·비밀번호 관리 앱을 선택한 뒤 **시작**을 누르세요. **상세 설정 → 연결 상태**에 ‘연결됨’이 표시되면 아바타를 눌러 대화하세요.

**0.1.0 또는 0.1.1에서 업데이트** · 기존 앱을 지우지 말고 새 APK를 설치하세요. 앱 ID `io.github.mraz125.musesori`와 서명이 같습니다. 등록 정보가 있으면 **연결 시작**을 누르세요. 별도 앱으로 설치한 시험판의 데이터는 옮겨지지 않습니다.

## 내 목소리 등록 (선택)

1. 통화를 끝내고 홈의 **내 목소리 등록**을 누르세요. **상세 설정 → 내 목소리**에서도 열 수 있습니다.
2. 조용한 곳에서 **말하기 시작**을 누르고 ‘듣고 있어요’가 보이면 평소 목소리로 읽으세요. 안내에 따라 두 문장과 이름을 한 번씩 읽고 **저장**을 누르세요.
3. 이후 통화와 이름 호출에서 등록한 목소리를 구별합니다. **이름으로 부르기**는 별도로 켜세요. 같은 화면에서 **다시 등록**하거나 **삭제**할 수 있습니다.

등록 녹음은 저장하거나 전송하지 않습니다. 목소리 특징값만 이 폰에 암호화해 보관하고, 삭제하면 특징값과 암호화 키를 지웁니다. 통화 중 일치한다고 판단한 음성은 Muse에 전송됩니다. 판단에 시간이 걸리고, 짧은 대답을 놓치거나 비슷한 목소리와 겹친 말이 통과할 수 있습니다. 본인 인증용으로 사용하지 마세요.

## 화면이나 영상에 표시하기

일반 앱과 재생 중인 영상에서 Muse에게 위치와 모양을 말하세요. “오른쪽 위에 초록색 체크해 줘”, “이 버튼에 동그라미 쳐 줘”, “가운데에 별을 그려 줘”, “아래에 ‘중요’라고 써 줘”처럼 요청할 수 있습니다.

표시는 영상 원본을 바꾸지 않고 화면 위에 유지됩니다. **“마지막 표시 취소해 줘”**로 하나씩 되돌리거나 **“표시 모두 지워 줘”** 또는 **×**로 전부 지우세요. 앱 전환·잠금·일시 중지·연결 종료 시에도 지워집니다. 차단한 앱은 제외되며 보호된 화면에서는 Muse가 내용을 보지 못해 정확한 위치를 찾기 어려울 수 있습니다.

### 등록·연결 오류 코드

**기기 등록 정보 저장됨**은 이 폰에 등록 키를 보관했다는 뜻입니다. **상세 설정 → 연결 상태**에서 ‘연결됨’과 최근 오류를 확인하세요. 기기 제어가 연결되어도 계정의 음성 통화 지원 여부는 별개입니다.

**`C5-HTTP502`가 뜨면** 이 폰의 **공식 Muse 앱에 로그인한 계정**과 **MuseSori 등록에 쓴 이메일·SDK 토큰의 계정**이 같은지 먼저 확인하세요. 다른 폰과 계정을 맞출 필요는 없습니다. 같은 계정에서 커뮤니티 기기를 허용하고, 공식 앱에서 해당 Muse와 대화를 연 뒤 MuseSori로 돌아오세요. 계정이 일치해도 서버가 Muse에 일시적으로 닿지 못하면 502가 나올 수 있습니다. 먼저 재연결을 기다리세요. 앱 삭제나 토큰 재발급부터 할 필요는 없습니다.

등록 오류는 앞부분이 진행 단계이고 뒷부분이 중단 이유입니다. `A1-NET`은 로그인 시작 단계에서 응답을 받지 못했다는 뜻입니다. `B1-CHECK-FACTOR`가 뜨면 인증번호 확인 뒤에 추가 인증이 남아 있습니다. 화면에 안내된 방법을 확인하세요.

| 화면에 나온 코드 | 확인할 내용 |
|---|---|
| `A1` · `A2` · `A3` | 순서대로 로그인 시작, 인증 방법 조회, 이메일 발송 요청입니다. 발송 요청이 끝났다면 가입 주소와 스팸함을 확인하세요. |
| `B1` · `B2` · `B3` | 인증번호·추가 인증 확인, 기기 권한 발급, 연결 대상 확인입니다. `B3-DENIED`라면 공식 앱에서 해당 계정의 커뮤니티 기기 허용과 토큰을 확인하세요. |
| `B1-CHECK` | 추가 확인이 필요합니다. 안내가 뜨면 본인 계정을 선택하고 문자 또는 인증 앱 등 지원되는 방법으로 확인하세요. 공식 앱에 이미 로그인했더라도 표시될 수 있습니다. |
| `CHECK-ACCOUNT` · `CHECK-FACTOR` | 계정 선택 또는 추가 인증을 여기서 마칠 수 없습니다. 본인 계정과 사용할 수 있는 인증 수단을 확인하세요. |
| `CHECK-SECURITY` · `CHECK-PROFILE` · `CHECK-OTHER` | 보안 확인, 프로필·동의 절차 또는 그 밖의 확인이 남았습니다. 공식 앱에서 먼저 확인한 뒤 다시 시도하세요. |
| `-HTTP번호` · `-DENIED` · `-WAIT` | 해당 단계의 서버 응답 번호, 요청 거절, 대기 요청입니다. 요청을 반복하지 말고 화면 안내를 따르세요. |
| `-NET` · `-FORMAT` · `-TIME` | 서버 응답 없음, 응답을 읽지 못함, 인증 시간 만료입니다. 연결과 앱 버전을 확인하고 만료된 경우 새 번호를 받으세요. |
| `-STOP` · `-SAVE` · `-APP` | 인증 중단, 암호화 저장 실패, 등록 완료 실패입니다. 잠금 해제와 동의 상태를 확인하세요. 저장이나 완료에 실패했다면 재시도 전에 공식 Muse 기기 목록과 이 앱의 등록 상태를 확인하세요. |
| `C1-DNS` · `C1-TCP` · `C1-TIME` · `C1-WS` | 주소 조회, 서버 접속, 응답 시간, 실시간 연결 열기 단계입니다. 네트워크를 확인하고 다시 시도하세요. |
| `C1-TLS` · `C1-AUTH` | 보안 연결 확인 실패 또는 연결 승인 거절입니다. 자동 날짜·시간, 계정과 기기 승인을 확인하세요. 보안 기능은 켜 두세요. |
| `C1-HTTP404` · `C1-HTTP409` · `C1-HTTP429` · `C1-HTTP` | 연결 경로 없음, 연결 충돌, 요청 과다, 그 밖의 서버 응답입니다. 중복 연결을 확인하고 잠시 기다리세요. |
| `C2` · `C2-DATA` | 보안 연결 요청에 답이 없거나 보안 연결을 맺지 못했습니다. |
| `C3` · `C3-DROP` | 기기 연결 요청에 답이 없거나 완료 전에 끊겼습니다. 공식 앱의 기기 설정을 확인하세요. |
| `C4-DROP` · `C4-END` · `C4-DATA` · `C4-QUEUE` | 연결 후 통신 끊김, 서버의 종료, 데이터 처리 실패, 대기량 초과입니다. 자동 재연결을 기다리세요. |
| `C5-HTTP503` · `C5-HTTP504` | 서버가 Muse에 연결할 수 없거나 응답이 늦었습니다. 잠시 후 다시 확인하세요. |

‘자동 깨우기 응답 HTTP’가 함께 나오면 뒤의 번호는 재연결 시도에 대한 별도 응답입니다. 401·403·404는 공식 앱에서 같은 계정의 Muse를 열고 돌아오세요. 429·503은 잠시 기다리세요. 문의 시 **단계와 오류 코드만** 알려 주세요. 이메일, 토큰, 인증번호, 등록 키, 로그, 전체 화면은 공유하지 마세요.

## 공식 Muse 대화 알림 자동 무음 (선택)

Android 12 이상에서 지원하며 처음에는 꺼져 있습니다. 같은 ‘대화’ 채널의 문자 답변도 무음이 됩니다. 음성 통화를 끝내도 제어 연결이 유지되면 무음이 계속됩니다.

1. 저전력 블루투스 광고를 지원하는 본인 PC에 ZIP을 풀고 **시작하기.html**을 여세요. Ubuntu·Omarchy는 **연결하기.sh**, macOS는 **연결하기.command**, Windows 10·11 x64는 **연결하기.exe**를 씁니다. Windows 실행 파일에는 게시자 서명이 없고 Mac 스크립트는 공증되지 않았습니다. 경고가 뜨거나 차단되면 중단하고 보안 설정을 유지하세요.
2. 필요한 경우 **1**로 도구를 준비하세요. USB로 연결해 본인 PC의 디버깅만 허용하고 블루투스와 위치를 켜세요. **2**로 점검하고 **5**를 선택하세요. **4**는 폰에서 계정을 등록하는 방법만 안내합니다.
3. 폰의 **상세 설정 → 공식 Muse 대화 알림 → 이 PC 등록**에서 본인 PC를 확인하고 연결하세요. Android의 알림 접근 권한은 다른 앱의 알림까지 볼 수 있는 넓은 권한입니다. MuseSori는 알림 본문 수신을 요청하지 않고 공식 Muse의 ‘대화’ 중요도만 조절합니다.
4. 동의하는 경우 알림 접근을 허용하고 **연결 중에만 무음**을 켜세요. 설정이 끝나면 USB 디버깅을 끄세요. 권한 회수나 앱 삭제 전에는 무음을 먼저 끄고 원래 상태를 확인하세요.

## 대화와 연결

연두는 내 목소리 확인, 초록은 듣는 중, 파랑은 수신 대기, 노랑은 수신 확인, 보라는 처리 중입니다. 하늘색은 화면 확인, 주황은 실행 중, 청록은 완료, 빨강은 실패, 분홍은 답변 중입니다. 수신 확인은 발화가 끝났다는 신호이며 명령이 성공했다는 뜻은 아닙니다.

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
| 전체 ZIP | `a4fc960b48a2b6fe7affdb70cbc8beda5fe4f9062e4e66ddc67a9f0185859e57` |
| APK | `f09e0ed0b9c8629cebcffbd4a2d51eeb728209510c5af421065c778abc8899d9` |
| Android 서명 인증서 | `e2ba25611bec8108e10a85a384b5d7136425416c68d55c450a1d583841e790ff` |

## 원본과 변경 사항

원작은 [notef-neighbor/musedive-android](https://github.com/notef-neighbor/musedive-android)의 [v0.1.0 소스](https://github.com/notef-neighbor/musedive-android/tree/125d04898d6d38ae4569b286c1426cd2b962893f)입니다. 원본의 **Copyright 2026 notef**와 [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk)의 Meta Platforms, Inc. 및 관계사 저작권 고지를 유지합니다.

mraz125가 한국어 기본 설정, 실시간 연속 대화와 끼어들기, 전용 대화방, 기기 내 이름 호출, 아바타 선택과 포인터, 선택적 알림 무음 및 PC 연결 메뉴를 추가했습니다. 휴대전화에서 이메일로 기기를 등록할 수 있습니다. 0.2.0에서는 추가 인증과 연결 오류 안내를 개선하고 내 목소리 등록과 화면에 그리기를 추가했습니다.

[Apache License 2.0 원문](LICENSE) · [원본 NOTICE와 변경 내역](NOTICE) · [앱과 음성 라이브러리 고지](THIRD_PARTY_NOTICES.md) · [Windows 도구 고지](WINDOWS-NOTICE.txt)

폰의 **상세 설정 → 출처**에서도 앱에 포함된 문서를 오프라인으로 읽을 수 있습니다. 이 저장소는 설치 파일과 안내 배포용입니다. 수정판 앱의 빌드 소스는 비공개입니다. 고지에 나오는 `core/`, `avatar/`, `tools/fetch-wake.py` 등은 **비공개 빌드 소스 기준** 경로입니다. 원작과 외부 라이브러리의 소스는 각 고지의 원본 링크를 참조하세요.
