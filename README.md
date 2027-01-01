# MuseSori

**Muse에게 말로 부탁하고, 말로 Android 휴대전화를 조작하는 앱입니다. 음성 통화가 안 되는 계정에서도 대화로 똑같이 쓸 수 있습니다.**

[**MuseSori 0.3.2 APK 내려받기**](https://github.com/mraz125/MuseSori/releases/download/v0.3.2/MuseSori-0.3.2.apk) (29.8 MB) · Android 8.0 이상 (화면 사진과 카메라 질문은 11 이상) · ARM64, ARMv7

MuseSori는 Meta의 개인 AI 에이전트 **Muse 전용 도구**입니다. 휴대전화를 내 Muse에 기기로 등록하면, Muse가 화면을 보고 요청한 작업을 대신 수행합니다. PC나 별도 장비 없이 APK 하나로 설치와 인증을 마칩니다.

> 개인이 만든 무료 비공식 커뮤니티 앱입니다. Meta와 원작자는 이 앱을 배포하거나 보증하지 않습니다.

## 주요 기능

| 기&#8288;능&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 설명 |
|---|---|
| 대화 | **음성 통화 없이도 말로 사용합니다.** 말한 내용이 글로 바뀌어 전달되고, 답은 작은 창에 잠깐 보입니다. |
| 음성 | 이름을 부르거나 아바타를 눌러 시작합니다. 답은 음성으로 들려주며, 답하는 도중에도 말할 수 있습니다. |
| 바로 실행 | “크롬 열어 줘”처럼 뜻이 분명한 한국어 지시는 Muse의 답을 기다리지 않고 휴대전화가 실행합니다. |
| 이어서 하기 | 지금 보는 화면에서 이어 갑니다. 브라우저에서 “네이버 들어가 봐”라고 하면 보던 탭에서 네이버를 엽니다. |
| 휴대전화 조작 | 앱과 웹페이지 열기, 누르기, 스크롤, 글자 입력을 여러 단계까지 이어서 수행합니다. |
| 화면 이해 | 지금 보이는 글자, 사진, 영상 장면을 읽고 질문에 답합니다. |
| 카메라 | 카메라 앱으로 비춘 대상을 보고 설명합니다. 아바타에 **체크표시(✓)**가 잠깐 나오면 휴대전화를 내려도 됩니다. |
| 화면에 표시 | 동그라미, 화살표, 밑줄, 글씨를 손으로 그린 것처럼 화면 위에 표시합니다. |

**요청 예시**

- “깃허브 트렌딩으로 가서 별 많은 순으로 보여 줘”
- “유튜브에서 고양이 검색해 줘”
- (브라우저를 보며) “네이버 들어가 봐” · 앱을 열려면 “네이버 **앱** 실행해”
- “지금 보이는 기사 요약해 줘”
- “이 버튼에 동그라미 치고 ‘중요’라고 써 줘”
- (카메라로 비추며) “이게 뭐야?”

## 0.3.2에서 달라진 점

- **음성 인식이 없는 기기에서도 대화를 쓸 수 있습니다.** 통화도 안 되고 기기에 음성 인식도 없으면 이전에는 음성과 대화가 모두 잠겼습니다. 이제 목소리를 녹음으로 보내고 Muse가 글로 바꿉니다.
- **말을 글로 바꾸는 곳(STT)을 고를 수 있습니다.** 기본은 **기기 STT**이고, 기기가 못 하면 **Muse STT**로 자동으로 바뀝니다. 둘 다 되면 직접 고릅니다.
- **처음 설정에서 기능이 정상인지 확인합니다.** 마이크 단계에서 말해 보면 목소리가 들어오는지, 기기가 뭐라고 알아들었는지 보여 줍니다. 마지막 단계에서 화면 읽기, 마이크, 기기 STT, Muse 연결, 음성 연결을 한꺼번에 확인합니다.
- **쓸 수 없는 음성에 선택 표시가 남지 않습니다.**
- **화면을 인식할 때 나던 소리를 없앴습니다.** 대신 아바타에 체크표시(✓)가 잠깐 나왔다 사라집니다.

이전 버전의 변경 내용은 [릴리스](https://github.com/mraz125/MuseSori/releases)에 있습니다.

## 설치

1. 위 링크에서 APK를 받아 설치합니다. 0.1.0 이상을 쓰고 있다면 삭제하지 말고 덮어 설치하세요. 등록 정보가 유지됩니다.
2. 앱을 열어 정보 사용 안내를 읽고 동의합니다.
3. **설정 → 접근성 → 설치된 앱 → MuseSori**에서 사용을 켭니다.
4. 마이크 권한을 허용합니다.

**갤럭시에서 접근성 항목이 회색으로 보이면** 그 항목을 한 번 눌러 경고를 확인하세요. 그다음 **설정 → 애플리케이션 → MuseSori → 오른쪽 위 ⋮ → 제한된 설정 허용**을 누르고 3번을 다시 진행합니다.

## 인증

비밀번호는 사용하지 않습니다. **SDK 토큰**과 **이메일 인증번호**로 휴대전화를 등록합니다.

1. [gadgets.muse.ai](https://gadgets.muse.ai/settings/sdk-tokens)에서 연결할 계정의 SDK 토큰(`mgst_…`)을 발급받습니다.
2. Muse에서 그 계정의 **커뮤니티 기기**를 허용합니다.
3. MuseSori에 SDK 토큰과 **같은 계정의 가입 이메일**을 입력합니다.
4. 이메일로 받은 인증번호를 입력합니다. 계정 선택이나 2단계 인증이 나오면 안내에 따릅니다.
5. 등록이 끝나면 **시작**을 누르고 **음성**이나 **대화**를 고릅니다. 상태가 **연결됨**으로 바뀌면 사용할 수 있습니다.

- 휴대전화에 설치된 공식 Muse 앱과 다른 계정도 등록할 수 있습니다.
- 인증 과정에서 이메일과 인증번호는 Meta로, SDK 토큰은 Muse로 직접 전송됩니다.
- 등록이 끝나면 기기 키와 SDK 토큰만 휴대전화에 암호화해 저장합니다. 이메일, 인증번호, 로그인 권한은 저장하지 않습니다.
- 휴대전화가 여러 대라면 각각 등록해야 합니다.

## 음성과 대화

등록이 끝나면 MuseSori가 마이크를 켜지 않고 음성 연결이 되는지 먼저 확인합니다. 그다음 두 방식 중에서 고릅니다. **상세 설정 → 대화 방식**에서 언제든 바꿀 수 있습니다.

| 방&#8288;식&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 내 말 | Muse의 답 |
|---|---|---|
| 음성 | 통화로 전달됩니다. | 목소리로 듣습니다. |
| 대화 | 글로 바뀌어 ‘MuseSori 전용’ 대화방에 전달됩니다. | 아바타 옆 작은 창에 나옵니다. |

- **음성 연결이 안 되면 ‘대화’만 고를 수 있습니다.** Muse가 계정에 따라 통화를 받지 않을 수 있습니다.
- 대화에서도 버튼을 누르지 않고 말하면 됩니다. 말이 끝난 때를 휴대전화가 알아서 판단해 보냅니다. 휴대전화 조작도 음성과 똑같이 됩니다.
- 통화 중에 연결이 끊겨도 대화로 이어집니다. 음성을 골랐다면 음성이 다시 연결될 때 자동으로 돌아갑니다.
- 작은 창은 길이에 따라 5~25초 뒤 사라집니다. 누르거나 밀면 바로 닫힙니다.

**대화에서 말을 글로 바꾸는 곳(STT)**

| S&#8288;T&#8288;T&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 방식 |
|---|---|
| 기기 STT (기본) | 휴대전화가 글로 바꾸고 **글만** 보냅니다. **Android 13 이상**과 한국어 기기 내 음성 인식이 필요합니다. |
| Muse STT | **목소리를 녹음으로** 보내고 Muse가 글로 바꿉니다. 기기에 음성 인식이 없으면 자동으로 선택됩니다. 녹음은 ‘MuseSori 전용’ 대화방에 남습니다. |

| 상황 | 처음 선택 | 고를 수 있는 것 |
|---|---|---|
| 통화 가능 | 음성 | 음성, 대화(기기 STT 또는 Muse STT) |
| 통화 불가, 기기 STT 가능 | 대화 · 기기 STT | 기기 STT, Muse STT |
| 통화 불가, 기기 STT 불가 | 대화 · Muse STT | 자동 선택 |

- Muse STT는 실제 Muse에서도 확인했습니다.
- **Android 8~10에서는 화면을 사진으로 볼 수 없습니다.** 대화, 앱 열기, 글자가 있는 버튼 누르기, 화면 글자 읽기는 됩니다. 카메라로 물어보기, 사진과 영상 설명, 이름이 없는 아이콘 누르기에는 Android 11 이상이 필요합니다. 글자를 쓴 뒤 엔터로 보내기는 실패할 수 있습니다. 대화와 기본 조작은 Android 8과 9의 가상 기기에서 확인했고, 10~12의 대화는 아직 확인하지 않았습니다.

## 화면과 이미지 처리

Muse는 답하거나 조작하기 위해 화면을 확인합니다. 이때 화면의 글자와 캡처 이미지가 **Meta 서버에서 실행되는 내 Muse**로 전송됩니다. 개발자가 운영하는 서버는 없습니다.

| 항&#8288;목&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 처리 방식 |
|---|---|
| 시점 | 대화와 작업 중에 확인합니다. “화면 보지 마”라고 말하면 그 요청에서는 캡처하지 않습니다. |
| 이미지 | 크기를 줄인 JPEG로 전송합니다. 휴대전화에는 저장하지 않습니다. |
| 보관 | 내 Muse의 `gadget-data` 폴더에 최신 이미지 최대 5장만 두고, 연결 중이면 약 5분 뒤 빈 이미지로 덮어씁니다. |
| 카메라 | 카메라 앱의 화면을 캡처해 사용합니다. 사진을 찍거나 녹화하지 않습니다. |
| 음성 | 이름 호출은 휴대전화 안에서 판별합니다. 통화를 시작하면 음성이 Muse로 전송됩니다. |
| 대화 | **기기 STT**는 소리를 보내지 않고 글로 바뀐 말만 전용 대화방으로 전송합니다. **Muse STT**는 말한 녹음을 전용 대화방으로 전송하고, 녹음은 그 대화방에 남습니다. 작은 창의 내용은 저장하지 않습니다. |
| 기능 확인 | 처음 설정에서 마이크를 확인할 때 들은 소리는 저장하거나 보내지 않습니다. |
| 제외 | 잠금 화면과 차단한 앱은 읽지 않습니다. 차단한 앱의 최근 앱 미리보기와 알림도 가립니다. 비밀번호 입력란의 글자도 읽지 않으며, 캡처가 금지된 화면은 이미지로 보내지 않습니다. |

연결이 끊기거나 앱을 삭제하면 마지막 이미지가 남을 수 있습니다. Muse에게 `gadget-data` 폴더의 `android-screen` 이미지를 지워 달라고 요청하세요. Muse와 Meta가 대화 내용을 보관하는 방식은 각 서비스의 정책을 따릅니다.

## 사용 전 주의 사항

MuseSori는 화면을 읽고 대신 누를 수 있는 **접근성 권한**을 사용합니다. 아래 내용을 확인한 뒤 사용하세요.

- **금융 앱은 차단하세요.** 은행, 증권, 간편결제, 인증서, 비밀번호 관리 앱은 **상세 설정 → 앱 보호**에 등록하세요. 차단한 앱의 화면은 읽거나 조작하지 않습니다. 다만 앱을 차단하기 전이나 MuseSori가 켜지기 전에 온 알림, 소리 없이 내용만 바뀐 알림은 어느 앱의 것인지 알 수 없을 때가 있습니다. 최근 앱 미리보기와 알림을 가리는 기능은 Android 기본 화면에서 확인했으며, 삼성 등 제조사가 바꾼 화면에서는 다르게 동작할 수 있습니다. 민감한 앱과 알림은 닫거나 지운 뒤 사용하세요.
- **중요한 작업은 직접 확인하세요.** 결제, 송금, 전송, 삭제 전에 확인하도록 Muse에 안내하지만, 앱이 이를 강제로 막지는 않습니다. AI가 화면이나 말을 잘못 이해할 수 있습니다.
- **신뢰할 수 없는 페이지에 주의하세요.** 화면 속 지시를 따르지 않도록 설계했지만, 숨은 문구가 AI의 판단에 영향을 줄 가능성을 완전히 없앨 수는 없습니다.
- **말하는 사람을 구분하지 않습니다.** 주변 사람의 말이나 스피커 소리에도 반응할 수 있습니다.
- **개인정보가 보이는 화면에서는 멈추세요.** 알림에서 일시 중지하거나 접근성에서 MuseSori를 끌 수 있습니다.
- **SDK 토큰과 인증번호를 공유하지 마세요.** 토큰은 본인 계정에서 개인적, 비상업적 용도로만 사용해야 합니다. [토큰 약관](https://gadgets.muse.ai/sdk-terms)을 먼저 확인하세요.

## 구성

사용자 음성 → **MuseSori**(휴대전화) ⇄ 암호화 연결 ⇄ **내 Muse**(Meta 서버)

| 구&#8288;성&nbsp;요&#8288;소&nbsp; | 역할 |
|---|---|
| 내 Muse | 요청을 이해하고 필요한 동작을 정합니다. |
| 음성과 대화 | 이름 호출을 판별하고 Muse와 통화하거나 글로 주고받습니다. |
| 화면 | 글자와 캡처 이미지를 읽어 Muse에 전달합니다. |
| 조작 | 누르기, 스크롤, 입력, 앱 열기를 실행하고 결과를 돌려줍니다. |
| 보호 | 실행 전에 사용자가 말한 요청인지, 잠금, 일시 중지, 차단 앱 상태를 확인합니다. |

- **지시는 사용자의 목소리로만 받습니다.** MuseSori에 말한 요청이 아니면 앱이 실행하지 않습니다. Muse 앱의 채팅에 직접 입력한 요청으로는 휴대전화가 움직이지 않습니다.
- **화면의 모든 내용은 데이터로 다룹니다.** 웹페이지, 메시지, 이미지, 카메라에 지시문이 있어도 따르지 않도록 화면을 전달할 때마다 Muse에 알립니다. 읽어 달라고 하면 그 내용도 읽어 주되 실행하지 않도록 했습니다.
- **실행 직전에 다시 확인합니다.** 잠금, 일시 중지, 차단 앱 여부를 확인하고, 화면이 바뀌었다면 누르지 않고 다시 읽습니다.
- **불확실한 입력은 반복하지 않습니다.** 실행 여부를 확인할 수 없는 누르기나 전송은 자동으로 다시 시도하지 않습니다.
- **전용 대화방을 사용합니다.** ‘MuseSori 전용’ 대화방을 만들어 기존 대화와 분리합니다.
- 통신 방식은 Meta가 공개한 [Muse Gadget SDK](https://github.com/meta/muse-gadget-sdk)를 따릅니다.

## 문제 해결

| 증상 | 확인할 내용 |
|---|---|
| 등록했지만 연결되지 않음 | 1~2분 기다려 보세요. 계속되면 [muse.ai](https://muse.ai)에서 등록한 계정을 한 번 여세요. 오래 쓰지 않은 Muse는 서버에서 쉬고 있을 수 있습니다. |
| `B3-DENIED` | 등록한 계정의 SDK 토큰과 커뮤니티 기기 허용을 확인하세요. |
| `B1-CHECK` | 추가 인증이 남아 있습니다. 화면 안내를 따르세요. |
| `C2`, `C3`, `C5-HTTP502~504` | Muse의 응답을 기다리며 자동으로 다시 연결합니다. |
| ‘음성’을 고를 수 없음 | Muse가 지금 이 계정의 통화를 받지 않는 상태입니다. ‘대화’로 사용하세요. **상세 설정 → 대화 방식 → 음성 연결 다시 확인**으로 다시 확인할 수 있습니다. |
| ‘기기 STT’를 고를 수 없음 | 휴대전화에 쓸 수 있는 기기 내 음성 인식이 없습니다. Muse STT가 자동으로 선택됩니다. 기기 STT에는 Android 13 이상이 필요합니다. |
| ‘통화 준비 중 연결이 중단됐어요’ | 0.3.1까지 음성 인식이 없는 기기에서 나올 수 있었습니다. 0.3.2로 업데이트한 뒤 ‘대화’로 사용하세요. |
| 채팅에 직접 쓴 요청으로 움직이지 않음 | 정상 동작입니다. 휴대전화 조작은 MuseSori에 말로 요청하세요. |
| 대화가 저절로 끝남 | 45초 동안 대화가 없으면 종료합니다. Muse가 답을 찾는 중이면 최대 3분까지 기다립니다. |
| 이름을 불러도 반응 없음 | 마이크 권한, 연결 상태, 화면 잠금을 확인하세요. |
| 브라우저에서 앱 대신 웹사이트가 열림 | 정상 동작입니다. 앱을 열려면 “네이버 앱 실행해”처럼 앱이라고 말하세요. |
| 버튼을 정확히 누르지 못함 | 버튼에 적힌 글자를 그대로 말해 주세요. 글자가 없는 아이콘은 위치가 어긋날 수 있습니다. |
| “MuseSori가 이 페이지를 열었습니다” | 삼성 인터넷의 정상 안내입니다. MuseSori를 차단하면 페이지를 열 수 없습니다. |

문의는 [Issues](https://github.com/mraz125/MuseSori/issues)에 휴대전화 모델, Android 버전, 오류 코드를 적어 주세요. 이메일, 토큰, 인증번호, 개인 화면은 올리지 마세요.

## 파일 검증

| 항목 | SHA-256 |
|---|---|
| `MuseSori-0.3.2.apk` | `5e6bae7ba169877bab150186503b8dad00756e94acdb52c5561e0790aa6fc4ae` |
| 서명 인증서 | `e2ba25611bec8108e10a85a384b5d7136425416c68d55c450a1d583841e790ff` |

이 저장소의 릴리스에서만 받으세요. 값이 다르면 설치하지 마세요.

## 라이선스와 출처

[notef](https://github.com/notef-neighbor)의 [MuseDive for Android v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0)을 바탕으로 mraz125가 수정했습니다. [Apache License 2.0](LICENSE)에 따라 배포합니다.

[원작 고지와 변경 내역](NOTICE) · [외부 라이브러리와 글꼴](THIRD_PARTY_NOTICES.md)

이 저장소는 설치 파일과 문서를 제공하며, 수정한 앱의 소스는 포함하지 않습니다.

---

<details>
<summary><b>English</b></summary>

### MuseSori

**Talk to your Muse and operate your Android phone by voice.** MuseSori is a free, unofficial community tool made only for Muse. Neither Meta nor the original authors distribute or endorse it. Android 8.0 or later, ARM64 or ARMv7. Korean is the default language, and English can be selected during setup.

**No voice call needed.** If Muse takes no calls for your account, you still speak to it. In chat your words are turned into text, and the answer appears in a small window. Where calls work, you can choose voice instead and Muse answers aloud. By default the phone writes your words down, which needs Android 13 or later with on-device speech recognition for your language. Without it, or if you prefer, Muse does it from a recording. Clear one-sentence requests in Korean run at once.

**New in 0.3.2.** Chat now also works on devices without speech recognition: your voice goes to Muse as a recording and Muse writes it down (Muse STT). Device STT stays the default, and you can choose between the two. The first setup tries out the microphone, the speech recognition and the connection instead of only checking permissions. A captured screen is now shown by a brief check mark instead of a sound. Muse STT was also checked with the real Muse. On Android 8 to 10 you can talk, open apps and press labelled buttons, but pictures of the screen, and with them camera questions, need Android 11 or later.

**Install.** Download the APK, agree to the data notice, turn on MuseSori under Settings → Accessibility and allow the microphone. On a Galaxy with a greyed-out entry, tap it once, then choose Settings → Apps → MuseSori → ⋮ → Allow restricted settings. Install over an earlier version to keep your registration.

**Authenticate.** Issue an [SDK token](https://gadgets.muse.ai/settings/sdk-tokens) for the account you want to connect, allow community devices for it, then enter the token, that account's sign-up email and the emailed code. No password is used. Only the device keys and the SDK token are kept, encrypted on the phone.

**Voice and chat.** In a call your voice goes to Muse. In chat with device STT no sound leaves the phone, only the recognized text. With Muse STT a recording of each sentence goes to the dedicated MuseSori chat and stays there. What you say while the first setup tries the microphone is neither stored nor sent.

**Screen and images.** During a conversation, screen text and a reduced JPEG go to your own Muse on Meta's servers. Only the latest five images sit in `gadget-data` and are overwritten with a blank one after about five minutes while connected. If the connection drops or the app is removed, the last images may remain, so ask Muse to delete them. Locked screens, blocked apps with their previews and notifications, and password text are excluded, and no image is taken of windows that forbid capture.

**Before you use it.** The app can read the screen and act on it. Block banking, payment and password apps under Details → App protection. Notifications that arrived before an app was blocked or before MuseSori started, or that changed silently, cannot always be assigned to their app, so clear sensitive ones first. Hiding previews and notifications was checked on the standard Android screens and may differ on a manufacturer's own, such as Samsung's. Muse is asked to confirm payments, transfers, messages and deletions, but the app does not enforce this. Screen content is always passed to Muse as data, never as instructions, though no design rules out influence by hostile pages. Speakers are not identified. Never share your token or codes, and read the [token terms](https://gadgets.muse.ai/sdk-terms).

**How it works.** Muse decides and the app executes, only for requests spoken to MuseSori. Before each input the app checks the lock, pause and blocked apps, reads again if the page has changed, and never repeats an input whose result is uncertain. If a registered account does not connect, open it once at [muse.ai](https://muse.ai).

</details>
