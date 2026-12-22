# MuseSori 0.2.0

**[Android APK 내려받기 · 28.06 MB](https://github.com/mraz125/MuseSori/releases/download/v0.2.0/MuseSori-0.2.0.apk)** · Android 8 이상 · ARM64 / ARMv7

**APK 하나로 시작하세요.** 휴대전화에서 이메일로 기기를 등록하고 PC 없이 내 Muse와 대화하거나 “계산기 열어 줘”처럼 폰 조작을 요청할 수 있습니다. PC는 공식 Muse 대화 알림의 자동 무음을 선택할 때만 필요합니다.

**notef**의 [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0)을 바탕으로 **mraz125**가 수정한 무료 비공식 커뮤니티판입니다. 기본 언어는 한국어입니다. Meta와 원작자는 이 버전을 배포하거나 보증하지 않습니다.

## 0.1.0에서 달라진 점

**작은 목소리로 말할 때** 첫 음절을 놓치지 않도록 음성 입력 처리를 조정했습니다. 화면 위에 체크 표시나 글씨를 요청할 수 있고, 앱 이름이 불분명하면 먼저 어떤 앱을 열지 확인합니다.

**사용 후기를 남기려면** [Issues](https://github.com/mraz125/MuseSori/issues)에 휴대전화 모델, Android 버전, 시도한 동작, 기대한 결과와 실제 결과를 적어 주세요. 연결 문제는 오류 코드만 적고, 계정 정보·인증번호·토큰·녹음·개인 화면은 첨부하지 마세요.

- 갤럭시에서 접근성 항목이 회색일 때 경고 확인부터 **제한된 설정 허용**, 접근성 사용까지 앱 안에서 순서대로 안내합니다.
- 전용 방이 없는 경우에만 첫 메시지로 **MuseSori 전용**이라는 제목을 요청합니다. 이 앱에 저장된 방은 사용자가 바꾼 이름 그대로 이어서 씁니다. 앱 데이터를 지우면 이전 방을 찾지 못할 수 있습니다. Muse가 실제 제목을 적용했는지는 공식 Muse 앱에서 확인하세요.
- 처음 음성 통화를 준비하다 연결이 중단되면 MuseSori에 등록한 계정으로 공식 Muse 앱에서 통화가 되는지 확인하도록 안내합니다. 연결 단계에서 자동으로 시험 통화를 걸지는 않습니다.
- **상세 설정 → 호출과 화면 표시**에서 대기 중과 활동 중 아바타 크기를 각각 75~150% 범위에서 슬라이더로 1% 단위로 조절하고, 드래그하는 동안 미리보기에서 선택한 크기를 바로 확인할 수 있습니다. 새 설치에서는 각각 75%로 시작하고 기존에 저장한 크기는 유지됩니다. **상단 아이콘만** 표시해도 두 크기 설정은 보관됩니다.
- 이름 호출과 통화에 자동 소음 필터를 적용했습니다. 기존에 목소리를 등록한 경우 **등록값 삭제 후 전환**을 눌러야 음성 기능을 다시 쓸 수 있습니다. 큰 소음이나 겹친 말이 있으면 호출을 놓치거나 주변 말소리가 입력될 수 있습니다.

- **화면 위치** · 최근 화면에서 읽은 글자·버튼은 관찰 ID와 항목 번호로, 사진 속 위치는 전체 JPEG 픽셀로 지정합니다. 화면 dp 좌표와 사진 픽셀 좌표를 섞지 않으며 스크롤·화면 변경 뒤에는 다시 확인합니다. 화면 속 대상을 항상 정확히 알아낸다는 뜻은 아닙니다.

- 통화 중 **“설정 열어 줘”**로 인식되면 이 폰에서 Android 설정 첫 화면 열기를 요청합니다. “결정 열어 줘”처럼 앱 이름이 불분명하면 실행을 멈추고 “어떤 앱을 열까요?”라고 묻습니다. 이때 “휴대폰 설정 앱을 열어 주세요”라고 다시 말해 주세요. “일정”을 설정으로 바꾸지 않습니다. 하위 메뉴로 들어가거나 설정값을 바꾸지 않습니다. 잠금·일시 정지·설정 앱 차단 중에는 열리지 않습니다. 화자를 인증하지 않으므로 주변 말소리로도 열릴 수 있습니다. 통화 음성은 Muse로 전송되며 설정 열기 결과에는 화면 내용이 담기지 않습니다. **입력 전달**은 설정 앱이 앞에 있지만 첫 화면은 확인되지 않았다는 뜻입니다. **결과 미확인**이면 다시 시도하기 전에 화면을 확인하세요.

### 통화 안정성과 명령 결과 확인

- **통화 끊김** · 답변 전에 녹음된 말을 새 끼어들기로 처리하지 않도록 고쳤습니다. 통화 시작 전에 네트워크가 잠깐 끊기면 한 번 더 연결을 시도합니다. 통화 중에는 전송이 밀려도 답변을 계속 재생하며, 밀린 음성을 2초 안에 보내지 못하면 통화를 종료합니다.
- **작업 실패 확인** · 뒤이어 들어온 명령이 먼저 요청한 그림의 위치 정보를 지우던 문제를 고쳤습니다. **상세 설정 → 최근 명령**에서 실패한 작업과 원인을 확인하세요. 대상을 못 찾은 경우와 화면 변화를 확인하지 못한 경우가 구분됩니다. 결과를 확인하지 못했다면 같은 명령을 다시 내리기 전에 화면을 먼저 확인하세요.
- **통화 오류** · 다시 통화하기 전에 **상세 설정 → 연결 상태**를 확인하세요. `V-SOCKET-HTTP502`는 통화용 연결을 여는 중에 받은 서버 응답이고 `V-STREAM-LINK`는 통화를 시작한 뒤 음성 전송 연결이 끊겼다는 뜻입니다. `V-STREAM-BACKLOG`는 음성 전송이 2초 이상 밀린 경우이고 `V-OVERFLOW`는 음성 처리가 밀렸을 때 표시됩니다. 문의할 때는 코드만 알려 주세요.

### 0.2.0에 포함된 주요 기능

화면이나 재생 중인 영상 위에 **그리기**로 표시할 수 있습니다. 아바타·홈·알림에는 **듣기·대기·처리·실행 상태**가 색과 문구로 나타납니다. 첫 음성 전송과 카메라 미리보기 확인에 걸리는 시간을 줄이고 기기 등록과 재연결 단계별 오류를 표시합니다. 실제 응답 시간은 연결 상태와 Muse에 따라 달라집니다. 명령의 성공 여부는 실행 결과로 확인하세요.

<details>
<summary>English</summary>

### MuseSori for Android

### Changes since 0.1.0

We adjusted how the microphone captures the first syllable of quiet speech. Ask Muse to mark the screen or add text. If the app name is unclear, MuseSori asks which app to open.

**Feedback** is welcome in [Issues](https://github.com/mraz125/MuseSori/issues). Include your phone model, Android version, what you tried, and the expected and actual results. For connection errors, share only the error code. Leave out account details, verification codes, tokens, recordings and personal screenshots.

- During a call, the explicit Korean request **“설정 열어 줘”** asks Android to open Settings home on this phone. If MuseSori detects an unclear app name such as “결정 열어 줘”, it stops and asks which app to open. Say **“휴대폰 설정 앱을 열어 주세요”** to request Android Settings. A request for the calendar (“일정”) stays separate. It does not navigate to a submenu or change any setting. A locked screen, paused access or a blocked Settings app prevents launch. Background speech can trigger the action because the app does not authenticate speakers. Call audio goes to Muse. The Settings result contains no screen content. **Input delivered** means Settings is in front but its home screen is unconfirmed. If the outcome is unknown, check the screen before trying again.
- The app guides Galaxy users through the accessibility warning, restricted-setting permission and service switch in order.
- When the dedicated side chat is absent, one setup message asks Muse to title a new room **MuseSori 전용**. If the app has the room ID, it reuses that room and keeps any title you chose. Clearing app data can prevent it from finding the room. Check the actual title in the official Muse app.
- If the first voice call is interrupted while preparing, the app suggests checking voice calling in the official Muse app for the account registered with MuseSori. Pairing itself does not make a test call.
- Adjust idle and active avatar sizes independently with sliders from 75 to 150 percent in one-percent steps, with the selected size shown in each preview while dragging under **Details → Voice and display**. Both start at 75 percent on a new install. Saved sizes remain unchanged. Settings persist in status-icon-only mode.
- Wake by name and calls use automatic noise filtering. If you previously enrolled your voice, choose **Delete old voice registration and switch** to resume voice features. Loud noise and overlapping voices can still lead to missed words or unintended input.

- **Screen positions** · MuseSori uses the latest observation ID and item number to locate a label or button. It measures image points and boxes in JPEG pixels across the full returned image. It checks the screen again after scrolling or a screen change. Visual recognition can still be wrong.

### Call stability and command results

- **Call stability** · Speech captured before an answer no longer pauses the new reply. A temporary network failure before the call starts can trigger one retry. Incoming speech keeps playing during a temporary upload backlog. If the backlog does not clear within two seconds, the call ends.
- **Command failures** · A later command no longer discards the position of an earlier queued mark. **Details → Last commands** distinguishes a missing target from an unconfirmed screen change. Check the screen before repeating an action whose effect could not be verified.
- **Call errors** · Before starting another call, check **Details → Connection**. `V-SOCKET-HTTP502` is a server response while opening the voice connection, `V-STREAM-LINK` indicates a connection loss after call admission, `V-STREAM-BACKLOG` means the upload backlog lasted two seconds, and `V-OVERFLOW` means audio processing fell behind. Share only the code when asking for help.

### Main features introduced in 0.2.0

Mark the screen or video. Follow listening, waiting, processing and action stages by colors and text on the avatar, Home and notification. First speech upload and camera preview checks received local latency improvements, and registration or reconnection reports a stage and error code. Actual response time still depends on the connection and Muse. A status color alone does not confirm an action succeeded.

Talk to your Muse in Korean and control your phone by voice. Tap the avatar at the edge of the screen to start a conversation in a dedicated side chat. You can interrupt an answer, adjust speech speed from 1.0× to 1.5× and use on-device wake by name after opening the app, agreeing to data use and granting microphone permission. You can turn it off in Details. Korean is the default language. You can select English during setup.

This free, unofficial community edition by **mraz125** is based on **notef**’s [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0). Neither Meta nor the original authors distribute or endorse this edition.


**Install and register on your phone**

1. Download **MuseSori-0.2.0.apk** from the link above. Check the SHA-256 below. You need Android 8 or later on ARM64 or ARMv7. Install over 0.1.0 to keep your registration. If already registered, start the connection without requesting a new code. Each personal phone pairs independently. Do not share a token or verification code. Use one voice call at a time. Simultaneous calling across phones is not assured.
2. Read the data notice and [SDK token terms](https://gadgets.muse.ai/sdk-terms). **Before registering**, open **Settings → Accessibility → Installed apps** (or **Downloaded apps**) → **MuseSori**. Review access, then turn on **Use MuseSori**. The accessibility shortcut is optional. Return to the app.
   - If **MuseSori is greyed out on a Galaxy**, tap it under **Settings → Accessibility → Installed apps** to read the warning first.
   - Open **Settings → Apps → MuseSori → ⋮ (top right) → Allow restricted settings**. Stop if the menu is missing or the warning persists.
   - Return to **Settings → Accessibility → Installed apps → MuseSori**, switch on **Use MuseSori**, review the permissions and tap **Allow**. Go back to MuseSori, check for the completion mark and tap **Next**.
3. For the Muse account you want MuseSori to use, allow community devices and register with that account's [SDK token](https://gadgets.muse.ai/settings/sdk-tokens) and sign-up email. Request an email code, enter it on the approval screen and register the phone. Follow any account selection or additional verification prompts. No PC or password is required for direct registration. MuseSori does not inspect or require a match with the official Muse app’s locally signed-in account; authorization and connection to the target Muse account must still succeed.
4. This unofficial flow sends the email and code to Meta and the SDK token and temporary account authorization to Muse. The email address is visible. Keep tokens and codes private. The verified device key and SDK token are encrypted on this phone.
5. Review microphone access, block sensitive apps and start the connection. Wait for **Connected** before tapping the avatar.

If registration is saved but the connection is pending, keep MuseSori running and check **Details → Connection** for the current stage and recent code. MuseSori automatically retries if a connection reply is late or the gateway reports a temporary failure. `502` alone does not diagnose an account mismatch. For an authentication denial, check the MuseSori account’s token, email confirmation and community-device permission. Do not delete registration just because the initial connection has not completed.

If you previously enrolled your voice, **Delete old voice registration and switch** removes the encrypted voice data and its key from this phone. Pairing and your wake setting stay in place. **Later** keeps the data and key on this phone and pauses calls and wake by name. You can review the choice again in **Details → Voice and display → Review voice settings change**.

**Voice input and screen marks**

- Voice enrollment has been removed. A new install enables wake by name after opening the app, agreeing to data use and granting microphone permission. While connected and unpaused, it listens locally until lock. You can turn it off in **Details → Voice and display**. Existing saved choices remain. Call audio goes to Muse. While Android identifies playback as navigation guidance and briefly afterward, MuseSori suppresses microphone input. It may miss words spoken at the same time. Directions from a separate car speaker and nearby voices may still be captured. Loud surroundings can mask soft speech and wake words.
- Ask Muse to “Draw a check in the top right of the video”, “Circle this button” or “Write Important at the bottom”. The marks stay over the current app without editing the video. Say “Clear the marks” or tap **×**. Switching apps, locking, pausing or disconnecting clears them too. Blocked apps are excluded. A protected screen can prevent Muse from seeing the target.

### Registration and connection codes

**Registration saved** means that this phone has a device key. Check the current connection and last error in **Details → Connection status**. A working control connection does not guarantee voice calling for the account.

**`C5-HTTP502`** means the connection server returned HTTP 502. **The code alone does not prove an account mismatch.** The target Muse may still be becoming available. Keep MuseSori running while it retries. If this persists, open Muse with the target account on another trusted device or browser, then check that account’s verification and community-device permission. The token and sign-up email must belong to that account. MuseSori does not check or require a matching sign-in in the official app on this phone; changing its local sign-in is not required. The target account must still approve the device and accept the connection. Pair other personal phones independently without sharing credentials.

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
| `C2` · `C2-DATA` | No handshake response yet (automatically retried), or invalid handshake data. |
| `C3` · `C3-DROP` | No reply to the device connection yet (automatically retried), or the link dropped before acknowledgment. |
| `C4-DROP` · `C4-END` · `C4-DATA` · `C4-QUEUE` | Disconnected, closed by the server, invalid data, or queue full. Wait for reconnection. |
| `C5-HTTP503` · `C5-HTTP504` | The connection server returned HTTP 503 or 504. Check automatic reconnection. |

A separate automatic wake status describes the recovery attempt. For HTTP 401, 403 or 404, check the target account’s authentication and device approval. For 429 or 503, wait. Share **only the stage and code** when reporting a problem. Never send an email address, token, verification code, device key, log or full screenshot.

**Optional conversation alerts** · On Android 12 or newer, the ZIP contains the same APK and PC tools for automatic silencing. This is off by default. Use menu **5** only with your own compatible computer. Review notification access, which can expose other notifications. Turn off USB debugging afterwards. The Windows helper is unsigned and the Mac script is not notarized. Keep your security protections enabled.

**Privacy and controls**

Read the [Muse Gadget SDK token terms](https://gadgets.muse.ai/sdk-terms) before pairing. This download contains no account, SDK token or pairing credentials. The Apache license for the SDK code grants no token rights. Use your own token only for personal, noncommercial use with your own account.

A single token may be linked to at most 50 devices in total. That limit does not allow public distribution of devices with an embedded token. Do not embed a token in devices offered publicly, listed in a marketplace or app store, sold for consideration, or supplied as a promotion, incentive or reward. Other distribution of a token requires Meta’s prior written permission. Share only the original, credential-free release files and explain the data handling below before anyone pairs.

After you use the wake name or tap the talk button, the phone holds your first words briefly in memory while connecting. It sends them to Muse only after verifying the dedicated chat and discards them if the connection fails or you cancel. Using the Android screenshot shortcut also saves the image in the photos app.

Accessibility lets the app read and operate the screen. Call audio and screen information, including screenshots and text you enter, may be sent to Meta. A screenshot may remain with your Muse until replaced. Block sensitive apps and pause access when private information is visible. Never share your token, pairing data or logs.

Only when the dedicated side chat is absent does one setup message ask Muse to title a new room **MuseSori 전용** and carry out simple commands without repeating the instruction, with only a brief confirmation or error when needed. Ordinary questions keep their normal replies. An existing room, including its user-chosen title, is reused. After confirmed deletion a new chat is created on the next connection or call. Clearing local data may remove the ID needed to find the old chat. If it cannot verify the chat, voice calls stop. On a new install, wake by name is on after you open the app, agree to data use and grant microphone permission. While connected and unpaused, the phone listens locally between calls until lock. You can turn it off. Existing saved choices remain. Similar sounds can start a call. Silencing Muse conversation alerts also silences ordinary messages on that channel. Turn this option off before removing permissions or uninstalling.

See the checksums below and the [license](LICENSE), [original notice and changes](NOTICE), [app and speech credits](THIRD_PARTY_NOTICES.md) and [Windows notices](WINDOWS-NOTICE.txt). On your phone, open **Details → Credits**.

This repository distributes releases and documentation. The modified app's build sources are private. Paths such as `core/`, `avatar/` and `tools/fetch-wake.py` in the credits refer to that build tree. GitHub's automatic source archives contain the distribution documents only.

</details>

## 내려받기

- **휴대전화 설치 및 업데이트**에는 맨 위의 APK만 받으세요. 이름을 알아듣는 한국어 호출 모델이 포함됩니다. ARM64와 ARMv7을 지원하며 x86과 x86_64는 지원하지 않습니다.
- **자동 무음 설정**을 원하는 분만 [선택 도구 ZIP · 29.45 MB](https://github.com/mraz125/MuseSori/releases/download/v0.2.0/MuseSori-0.2.0.zip)을 받으세요. 같은 APK와 그림을 곁들인 한국어 안내 **시작하기.html**이 들어 있습니다.
- [SHA256SUMS.txt](https://github.com/mraz125/MuseSori/releases/download/v0.2.0/SHA256SUMS.txt)에서 내려받은 파일을 확인하세요. [릴리스](https://github.com/mraz125/MuseSori/releases/tag/v0.2.0)의 자동 생성 **Source code** 압축 파일에는 문서와 고지만 들어 있습니다.

## 휴대전화에서 처음 시작하기

1. APK의 출처와 아래 해시를 확인하고 설치하세요. **MuseSori → 다음**에서 정보 사용 안내와 [개인용 토큰 약관](https://gadgets.muse.ai/sdk-terms)을 읽고 동의하는 경우에만 계속하세요.
2. **기기 등록 전에 접근성을 켜세요.** 3단계 **접근성에서 MuseSori 켜기 → 설정 열기**를 누르세요. 갤럭시에서는 **설정 → 접근성 → 설치된 앱 → MuseSori**로 들어갑니다. 기종에 따라 **다운로드한 앱** 또는 **설치된 서비스**로 표시됩니다. **MuseSori 사용**을 켜고 권한 내용을 읽은 뒤 허용하세요. **바로가기** 스위치는 별개입니다.
3. 갤럭시에서 **MuseSori가 회색이면** 먼저 **설정 → 접근성 → 설치된 앱 → MuseSori**를 눌러 제한 경고를 확인하세요.
   - **설정 → 애플리케이션 → MuseSori**를 여세요. **오른쪽 위 ⋮(점 3개)**에서 **제한된 설정 허용**을 누르세요. 메뉴가 없거나 보안 경고가 계속되면 진행을 멈추세요.
   - 다시 **설정 → 접근성 → 설치된 앱 → MuseSori**로 돌아가 **MuseSori 사용**을 켜고 권한 안내를 읽은 뒤 허용하세요. MuseSori에 돌아와 **완료 ✓**를 확인하고 **다음**을 누르세요.
4. MuseSori 4단계 **계정으로 등록하기**에서 MuseSori에 연결할 계정의 [SDK 토큰](https://gadgets.muse.ai/settings/sdk-tokens)과 **그 계정의 Muse 가입 이메일**을 사용하세요. 해당 계정에서 **커뮤니티 기기**를 허용하세요. MuseSori는 이 폰의 공식 Muse 앱 로그인 계정을 확인하거나 같은 계정을 요구하지 않습니다. 대상 Muse 계정의 승인과 연결은 별도로 성공해야 합니다. 토큰은 붙여 넣은 뒤 클립보드에서 지우세요. 이메일은 화면에 보입니다.
5. **인증번호 받기**를 누르고 승인 화면이 뜨면 이메일로 받은 번호를 입력한 뒤 **이 폰에 등록**을 누르세요. 계정 선택이나 2단계 인증이 나오면 본인 계정과 화면에 지정된 인증 수단을 확인하세요. 비밀번호는 입력하지 마세요.
6. **돌아가서 계속**을 누르고 마이크와 알림 권한을 검토하세요. **차단할 앱**에서 은행·인증·비밀번호 관리 앱을 선택한 뒤 **시작**을 누르세요. **상세 설정 → 연결 상태**에 ‘연결됨’이 표시되면 아바타를 눌러 대화하세요.

등록 정보가 저장됐지만 연결이 아직 완료되지 않았다면 MuseSori를 켜 두고 **상세 설정 → 연결 상태**의 현재 단계와 최근 코드를 확인하세요. 연결 응답이 늦거나 서버에서 일시적인 오류를 반환하면 자동으로 다시 연결합니다. `502`만으로 계정 불일치를 판정하지 마세요. 인증 거부라면 MuseSori 계정의 토큰·이메일 확인·커뮤니티 기기 허용을 점검하세요. 첫 연결이 늦다는 이유만으로 등록 키를 지우지 마세요.

**0.1.0에서 업데이트** · 기존 앱을 지우지 말고 새 APK를 설치하세요. 앱 ID `io.github.mraz125.musesori`와 서명이 같은 배포본은 등록 정보를 유지합니다. 등록 정보가 있으면 **연결 시작**을 누르세요. 별도 앱으로 설치한 시험판의 데이터는 옮겨지지 않습니다. 여러 개인 폰은 각각 등록하고 토큰·인증번호를 공유하지 마세요. 음성 통화는 한 번에 한 폰에서 사용하세요. 동시 통화는 보장되지 않습니다.

## 음성 입력

기존 목소리 등록자는 **등록값 삭제 후 전환**을 누르면 이 폰에 저장된 목소리 특징과 해당 암호화 키가 삭제됩니다. 기기 연결과 이름 호출 설정은 유지됩니다. **나중에**를 선택하면 기존 등록값과 키는 남고 음성 통화와 이름 호출은 보류됩니다. **상세 설정 → 호출과 화면 표시 → 음성 설정 변경 사항 확인**에서 다시 선택할 수 있습니다.

목소리 등록을 제거했습니다. 새 설치에서는 앱을 열어 정보 사용에 동의하고 마이크 권한을 허용한 뒤 이름 호출이 켜집니다. 연결 중이고 일시 중지가 아닐 때 잠금 전까지 폰 안에서 이름을 듣습니다. **상세 설정 → 호출과 화면 표시 → 이름으로 부르기**에서 끌 수 있고 기존에 저장한 선택은 유지됩니다. 통화 음성은 Muse로 전송됩니다. Android가 내비게이션 안내로 표시한 소리가 재생되는 동안과 직후에는 입력을 보류해, 동시에 말한 내용도 놓칠 수 있습니다. 차량 스피커의 안내나 주변 사람의 말은 입력될 수 있습니다. 큰 소음 속에서는 작은 목소리나 이름 호출을 놓칠 수 있습니다.

## 화면이나 영상에 표시하기

일반 앱과 재생 중인 영상에서 Muse에게 위치와 모양을 말하세요. 글자·버튼은 최근 화면의 정확한 항목으로, 영상의 대상은 새 캡처의 전체 JPEG 픽셀 위치로 지정합니다. 화면이 스크롤되거나 바뀌면 다시 확인해야 하며 모호한 대상을 추측하지 않습니다. “오른쪽 위에 초록색 체크해 줘”, “이 버튼에 동그라미 쳐 줘”, “가운데에 별을 그려 줘”, “아래에 ‘중요’라고 써 줘”처럼 요청할 수 있습니다.

표시는 영상 원본을 바꾸지 않고 화면 위에 유지됩니다. **“마지막 표시 취소해 줘”**로 하나씩 되돌리거나 **“표시 모두 지워 줘”** 또는 **×**로 전부 지우세요. 앱 전환·잠금·일시 중지·연결 종료 시에도 지워집니다. 차단한 앱은 제외되며 보호된 화면에서는 Muse가 내용을 보지 못해 정확한 위치를 찾기 어려울 수 있습니다.

### 등록·연결 오류 코드

**기기 등록 정보 저장됨**은 이 폰에 등록 키를 보관했다는 뜻입니다. **상세 설정 → 연결 상태**에서 ‘연결됨’과 최근 오류를 확인하세요. 기기 제어가 연결되어도 계정의 음성 통화 지원 여부는 별개입니다.

**`C5-HTTP502`가 뜨면** 연결 요청에서 서버가 502로 응답한 것입니다. **이 코드만으로 계정 불일치를 판정할 수 없습니다.** MuseSori에 등록한 이메일과 SDK 토큰이 연결하려는 동일 계정의 것인지 확인하세요. 그 계정의 이메일·추가 인증과 커뮤니티 기기 허용이 끝났는지도 확인하세요. MuseSori는 이 폰에 설치된 공식 Muse 앱의 로그인 계정을 확인하거나 같은 계정을 요구하지 않습니다. 다른 계정을 사용하더라도 대상 Muse 계정의 승인과 연결은 별도로 성공해야 합니다. 다른 개인 폰은 각각 등록하되 인증 정보는 공유하지 마세요. 대상 Muse가 아직 연결 준비 중이면 502 뒤에 자동으로 회복될 수 있습니다. MuseSori를 켜 두고 재연결을 확인하세요. 계속되면 등록 대상 계정으로 신뢰하는 다른 기기나 브라우저에서 Muse를 열어 보세요. 이 폰의 공식 앱 로그인 계정을 바꿀 필요는 없습니다. 첫 오류만으로 앱 삭제나 토큰 재발급부터 하지 마세요.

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
| `C2` · `C2-DATA` | 보안 연결 요청에 답이 없거나 보안 연결을 맺지 못했습니다. 일시적이면 자동 재연결로 회복될 수 있습니다. |
| `C3` · `C3-DROP` | 기기 연결 요청에 답이 없거나 완료 전에 끊겼습니다. 일시적이면 자동 재연결로 회복될 수 있습니다. 반복되면 대상 계정의 기기 승인 상태를 확인하세요. |
| `C4-DROP` · `C4-END` · `C4-DATA` · `C4-QUEUE` | 연결 후 통신 끊김, 서버의 종료, 데이터 처리 실패, 대기량 초과입니다. 자동 재연결을 기다리세요. |
| `C5-HTTP503` · `C5-HTTP504` | 연결 요청 중 서버가 503 또는 504로 응답했습니다. 자동 재연결 상태를 확인하세요. |

‘자동 깨우기 응답 HTTP’가 함께 나오면 뒤의 번호는 재연결 시도에 대한 별도 응답입니다. 401·403·404는 대상 Muse 계정의 인증·기기 승인을 확인하세요. 429·503은 잠시 기다리세요. 문의 시 **단계와 오류 코드만** 알려 주세요. 이메일, 토큰, 인증번호, 등록 키, 로그, 전체 화면은 공유하지 마세요.

## 공식 Muse 대화 알림 자동 무음 (선택)

이 폰에 공식 Muse 앱이 설치된 경우에만 의미가 있습니다. Android 12 이상에서 지원하며 처음에는 꺼져 있습니다. 같은 ‘대화’ 채널의 문자 답변도 무음이 됩니다. 음성 통화를 끝내도 제어 연결이 유지되면 무음이 계속됩니다.

1. 저전력 블루투스 광고를 지원하는 본인 PC에 ZIP을 풀고 **시작하기.html**을 여세요. Ubuntu·Omarchy는 **연결하기.sh**, macOS는 **연결하기.command**, Windows 10·11 x64는 **연결하기.exe**를 씁니다. Windows 실행 파일에는 게시자 서명이 없고 Mac 스크립트는 공증되지 않았습니다. 경고가 뜨거나 차단되면 중단하고 보안 설정을 유지하세요.
2. 필요한 경우 **1**로 도구를 준비하세요. USB로 연결해 본인 PC의 디버깅만 허용하고 블루투스와 위치를 켜세요. **2**로 점검하고 **5**를 선택하세요. **4**는 폰에서 계정을 등록하는 방법만 안내합니다.
3. 폰의 **상세 설정 → 공식 Muse 대화 알림 → 이 PC 등록**에서 본인 PC를 확인하고 연결하세요. Android의 알림 접근 권한은 다른 앱의 알림까지 볼 수 있는 넓은 권한입니다. MuseSori는 알림 본문 수신을 요청하지 않고 공식 Muse의 ‘대화’ 중요도만 조절합니다.
4. 동의하는 경우 알림 접근을 허용하고 **연결 중에만 무음**을 켜세요. 설정이 끝나면 USB 디버깅을 끄세요. 권한 회수나 앱 삭제 전에는 무음을 먼저 끄고 원래 상태를 확인하세요.

## 대화와 연결

**상세 설정 → Muse 말하기 속도**에서 1.0~1.5배를 선택하세요. 새 설치에서는 1.0배로 시작하고 기존에 저장한 속도는 유지됩니다. 음성이 늦게 도착하면 끊김을 줄이기 위해 재생 속도를 잠시 낮춥니다. 답변 도중에 말해도 됩니다.

통화 준비 중 일시적인 연결 오류가 생기면 한 번까지 다시 시도합니다. 이미 보낸 음성이나 명령은 자동으로 다시 보내지 않습니다. Muse 업데이트 후에 인증 오류가 반복되면 공식 앱에서 연결된 기기와 음성 통화 지원 여부를 확인하세요. 앱이나 등록 키를 먼저 지우지 마세요.

## 연결 전에 꼭 확인하세요

**등록하기 전에** [Muse Gadget SDK 토큰 약관](https://gadgets.muse.ai/sdk-terms)과 아래 정보 처리 안내를 읽으세요. SDK 코드의 Apache 라이선스는 토큰 사용권을 부여하지 않습니다. 배포 파일에는 계정·SDK 토큰·페어링 정보가 없습니다. 각자 본인 계정과 직접 발급받은 토큰으로 개인적·비상업적 용도에만 사용하세요.

- 토큰 하나에 연결할 수 있는 기기는 총 50대까지입니다. 이 수는 앱 다운로드 수와 무관합니다. 무료라도 공개 모집·배포하거나 마켓이나 앱 스토어에 올리는 기기에 토큰을 미리 넣으면 안 됩니다. 판매·유상 제공 또는 홍보·보상용 기기도 마찬가지입니다. 약관에서 허용한 범위 밖의 토큰 배포에는 Meta의 사전 서면 허가가 필요합니다.
- **비공식 인증** 과정에서 이메일과 인증번호는 Meta로, SDK 토큰과 일시적인 계정 권한은 Muse로 직접 보냅니다. 비밀번호를 입력하지 마세요. 확인된 기기 키와 SDK 토큰은 이 폰에 암호화해 저장합니다. **이 폰의 등록 키 삭제**는 내 폰에 있는 데이터를 지웁니다. 연결된 기기와 토큰 발급 내역은 Muse에서 따로 확인하고 필요하면 해제하세요.
- 토큰은 폰에서만 입력하세요. 다른 사람에게는 인증 정보가 없는 배포 파일만 전달하고 페어링 전 아래 내용을 알려 주세요. 토큰이나 페어링 파일, 로그, 대화 내용은 전달하거나 공개하지 마세요.
- 호출하거나 대화 버튼을 누른 뒤 첫마디는 연결 중에만 잠시 폰 메모리에 보관합니다. 전용 대화방을 확인한 뒤 Muse로 보내고, 연결에 실패하거나 취소하면 버립니다. Android의 화면 캡처 키를 사용하면 이미지가 사진 앱에도 저장됩니다.
- 접근성으로 화면의 글자와 위치를 읽고 앱을 열거나 누르기·입력·쓸어 넘기기 등을 실행할 수 있습니다. 요청에 필요한 화면 정보, 입력 내용, 캡처 이미지와 통화 음성은 Meta 서버의 내 Muse로 전송될 수 있습니다. 화면에 보이는 민감한 정보가 이미지에 포함될 수 있고 최근 캡처는 다음 이미지로 교체될 때까지 Muse에 남을 수 있습니다.
- 새 방을 만들 때 **MuseSori 전용**이라는 제목과 단순 명령을 되풀이하지 않고 바로 실행하며 필요한 확인이나 오류는 짧게 알리도록 첫 안내 한 건으로 요청합니다. 이름을 바꿔도 같은 방을 씁니다. 삭제가 확인되면 다음 연결 또는 통화 시작 때 새 방을 만듭니다. 앱 데이터가 지워지면 기존 방을 찾지 못할 수 있습니다. 방을 확인할 수 없으면 음성 대화를 중단합니다. **이름으로 부르기**는 새 설치에서 앱을 열어 정보 사용에 동의하고 마이크 권한을 허용하면 켜집니다. 연결 중이고 일시 중지가 아닐 때 대화 사이에도 잠금 전까지 폰 안에서 이름을 듣습니다. 직접 끌 수 있고 기존에 저장한 선택은 유지됩니다. 호출어 판별은 폰에서 이루어집니다. 비슷한 소리에 반응할 수 있습니다.
- 제어를 멈추려면 알림에서 일시 중지하거나 Android 접근성에서 MuseSori를 끄세요.

## 무결성 확인

Linux에서는 `sha256sum 파일명`, Mac에서는 `shasum -a 256 파일명`, Windows PowerShell에서는 `Get-FileHash 파일명 -Algorithm SHA256`으로 계산한 값을 대조하세요. 해시가 다르면 설치하지 마세요.

| 대상 | SHA-256 |
|---|---|
| 전체 ZIP | `92daf5ce473b3980dcedbbf4e37996342da4f8706594aa76181a692e2ee56477` |
| APK | `a518b42f26175e931e6841578c1fdf6b9b635721052e9ef3cdcb41132aea6217` |
| Android 서명 인증서 | `e2ba25611bec8108e10a85a384b5d7136425416c68d55c450a1d583841e790ff` |

## 원본과 변경 사항

원작은 [notef-neighbor/musedive-android](https://github.com/notef-neighbor/musedive-android)의 [v0.1.0 소스](https://github.com/notef-neighbor/musedive-android/tree/125d04898d6d38ae4569b286c1426cd2b962893f)입니다. 원본의 **Copyright 2026 notef**와 [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk)의 Meta Platforms, Inc. 및 관계사 저작권 고지를 유지합니다.

mraz125가 한국어 기본 설정, 실시간 연속 대화와 끼어들기, 전용 대화방, 기기 내 이름 호출, 아바타 선택과 포인터, 선택적 알림 무음 및 PC 연결 메뉴를 추가했습니다. 휴대전화에서 이메일로 기기를 등록할 수 있습니다. 0.2.0에서는 추가 인증과 연결 오류 안내, 화면에 그리기를 추가했습니다. 이번 수정에서는 목소리 등록을 제거하고 배경 소음·되울림 처리, 화면 대상 좌표와 진단 안내를 보완했습니다.

[Apache License 2.0 원문](LICENSE) · [원본 NOTICE와 변경 내역](NOTICE) · [앱과 음성 라이브러리 고지](THIRD_PARTY_NOTICES.md) · [Windows 도구 고지](WINDOWS-NOTICE.txt)

폰의 **상세 설정 → 출처**에서도 앱에 포함된 문서를 오프라인으로 읽을 수 있습니다. 이 저장소는 설치 파일과 안내 배포용입니다. 수정판 앱의 빌드 소스는 비공개입니다. 고지에 나오는 `core/`, `avatar/`, `tools/fetch-wake.py` 등은 **비공개 빌드 소스 기준** 경로입니다. 원작과 외부 라이브러리의 소스는 각 고지의 원본 링크를 참조하세요.
