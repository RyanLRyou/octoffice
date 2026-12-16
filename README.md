<a id="korean"></a>

# 옥토피스 (Octoffice)

**한국어** · [English](#english)

**클로드, 챗GPT, 제미나이, 딥시크 등 여러 AI를 원하는 조직 구조로 배치해 나만의 AI 팀을 만드는 PC 앱**

> **무료 미리보기(시험판)입니다.** 개발 중이라 기능과 화면이 자주 바뀌고 오류가 있을 수 있습니다. 정식 판의 가격과 조건은 미리보기와 다를 수 있습니다.

## 옥토피스란?

옥토피스는 클로드, 챗GPT·코덱스, 제미나이, 딥시크 등 여러 AI를 **회사 조직처럼 배치해서 쓰는** 윈도우 PC 앱입니다. 연결할 수 있는 AI는 계속 늘려 갈 예정입니다.

- **원하는 구조로 배치:** 부서 폴더를 만들고, 그 안에 총괄과 담당 채팅을 두고, 담당 밑에는 실제 작업을 하는 제작 채팅을 붙입니다. 조직도를 그리듯 나만의 팀을 꾸릴 수 있습니다.
- **자리마다 맞는 AI:** 채팅마다 일에 맞는 AI를 앉히고, 쓰다가 바꿀 수 있습니다.
- **총괄이 일을 나눠 맡김:** 총괄 AI가 아래 채팅에 일을 지시하면 그 채팅이 바로 일하고, 끝나면 보고가 자동으로 올라옵니다. 여러 단계 아래까지, 여러 채팅에 동시에 맡길 수 있습니다.
- **중요한 일은 내가 결정:** AI끼리 주고받은 지시는 내 승인이 아닙니다. 업로드, 발송, 결제, 삭제 같은 일은 항상 나에게 묻습니다.
- **담당별로 기억하는 맥락:** 채팅마다 자기 업무 대화와 작업 폴더를 따로 가집니다.
- **한 화면, 휴대폰까지:** 누가 일하는 중이고 누가 승인을 기다리는지 한눈에 보고, 휴대폰으로도 확인하고 승인합니다.
- **앱 이용료 없음(미리보기):** 이미 쓰고 있는 각 AI의 구독, 크레딧, API 키를 그대로 씁니다. 앱 때문에 따로 내는 비용은 없습니다.

### 예시 구조

```
📁 우리 회사
 ├─ 🧑‍💼 사업총괄 (클로드)
 │
 ├─ 📁 마케팅팀
 │   ├─ 🧑‍💼 마케팅총괄 (클로드)
 │   ├─ ✍️ 블로그 담당 (제미나이)
 │   │   └─ 🛠 블로그 글 제작 (딥시크)
 │   └─ 🎬 유튜브 담당 (클로드)
 │       ├─ 🛠 대본 제작 (클로드)
 │       └─ 🛠 썸네일 제작 (제미나이)
 │
 └─ 📁 개발팀
     ├─ 🧑‍💼 개발총괄 (클로드)
     └─ 📱 쇼핑몰 앱 담당 (클로드)
         ├─ 🛠 앱 제작 (코덱스)
         └─ 🛠 앱 검수 (제미나이)
```

지시는 아래로 내려가고, 결과 보고는 위로 올라옵니다.

## 내려받기

[내려받기 페이지(Releases)](https://github.com/RyanLRyou/octoffice/releases)에서 최신 판을 받으세요.

| 파일 | 설명 |
|---|---|
| `Octoffice-PC-r169-….exe` | 윈도우 PC 앱 |
| `Octoffice-Phone-….apk` | 안드로이드 휴대폰 앱 (선택) |

## 필요한 것

- 윈도우 10 또는 11 (64비트). 그래픽 카드가 없거나 드라이버에 문제가 있으면 CPU로 화면을 그립니다(제목줄에 「WARP」 표시, 조금 느릴 수 있음).
- 쓰려는 AI의 계정(구독, 크레딧 또는 API 키). 클로드, 챗GPT, 제미나이, 딥시크 등 하나 이상
- 휴대폰 앱을 쓸 때: 안드로이드 휴대폰

## 설치와 첫 실행

1. 내려받기 페이지에서 PC용 `.exe` 파일을 받아 실행합니다.
2. 윈도우가 「Windows의 PC 보호」 경고를 띄울 수 있습니다. 아직 코드 서명을 하지 않은 앱이라서 그렇습니다. 「추가 정보」 → 「실행」을 누르세요.
3. 처음 화면에서 쓸 AI의 「로그인」을 누르면 각 회사의 공식 로그인 화면이 열립니다. 필요한 AI 도구가 없으면 앱이 설치를 안내합니다.
4. 화면 언어는 처음에 윈도우 언어를 따릅니다(한국어 또는 영어). 설정 › 화면 언어에서 바꿀 수 있습니다.

## 휴대폰 앱 (선택)

1. 내려받기 페이지에서 `.apk` 파일을 받아 휴대폰에 설치합니다. 「출처를 알 수 없는 앱 설치 허용」이 필요할 수 있습니다.
2. PC 앱에서 설정 › 원격 연결 › 「원격 연결 시작」을 누릅니다.
3. 다음 두 가지 중 하나로 짝짓습니다.
   - **QR:** 「휴대폰 QR로 연결」을 누르고, 휴대폰 기본 카메라로 PC 화면의 QR을 비춥니다.
   - **USB:** 휴대폰을 USB로 연결하고 USB 디버깅을 허용한 뒤, 「USB로 연결한 갤럭시에 초대 전달」을 누릅니다.
4. 「어디서나 연결」을 켜 두면 같은 와이파이가 아니어도 연결됩니다.

## 이전 미리보기(r169-273 이하)를 쓰던 분

- 새 PC 판을 처음 실행하면 데이터가 새 폴더(`%LOCALAPPDATA%\Octoffice`)로 복사됩니다. 옛 폴더(`%LOCALAPPDATA%\WoneLabsWorkspace`)는 지우지 않고 남겨 둡니다.
- 휴대폰은 앱 이름이 바뀌어서 **새 휴대폰 앱을 설치하고 다시 짝지어야** 합니다. 옛 휴대폰 앱은 새 앱이 잘 되는 것을 확인한 뒤 지우세요.

## 데이터와 개인정보

- 대화와 설정은 내 PC(`%LOCALAPPDATA%\Octoffice`)에만 저장됩니다. 개발사 서버로 보내지 않습니다.
- 휴대폰 연결에서 「어디서나 연결」을 켜면 공용 중계 서버를 거칠 수 있습니다. 내용은 암호화되어 있어 중계 서버가 읽을 수 없습니다. 휴대폰 깨우기 알림은 대화 내용 없이 신호만 보냅니다.
- 앱은 AI 회사의 인증 파일이나 토큰을 읽거나 복사하지 않습니다. 로그인은 각 회사의 공식 도구가 처리합니다.
- AI에 보내는 내용은 내가 로그인한 AI 회사의 약관과 개인정보 정책을 따릅니다.

## 미리보기 이용 조건

- 이 미리보기는 개인이 시험해 보는 용도로 무료 제공되며, **있는 그대로(무보증)** 제공됩니다.
- 앱 사용으로 생긴 데이터 손실이나 손해에 대해 개발사는 책임지지 않습니다. 중요한 자료는 따로 백업해 주세요.
- 설치 파일을 다시 배포하거나, 판매하거나, 분해·변형하지 마세요. 다른 분께는 이 저장소 주소를 알려 주세요.
- 미리보기는 예고 없이 바뀌거나 끝날 수 있습니다.

## 문의

문제나 제안은 이 저장소의 [문의 게시판(Issues)](https://github.com/RyanLRyou/octoffice/issues)에 남겨 주세요. 문의 게시판은 누구나 볼 수 있으니 개인정보나 화면 속 민감한 내용은 가려서 올려 주세요.

---

<a id="english"></a>

# Octoffice (English)

[한국어](#korean) · **English**

**A PC app for building your own AI team: arrange Claude, ChatGPT, Gemini, DeepSeek and other AIs in the structure you want.**

> **This is a free preview (test build).** It is still in development, so features and screens change often and there may be bugs. Pricing and terms for the full release may differ from the preview.

## What is Octoffice?

Octoffice is a Windows PC app that lets you **arrange several AIs, such as Claude, ChatGPT/Codex, Gemini and DeepSeek, like the departments of a company.** We plan to keep adding more AIs.

- **Your own structure:** Create department folders, place lead and staff chats inside them, and attach working chats under each staff chat. Build your team the way you would draw an org chart.
- **The right AI for each seat:** Choose the AI that fits each chat's job, and switch it at any time.
- **Leads hand out work:** A lead AI sends instructions to the chats below it. Each chat starts working right away, and its report comes back up automatically when it finishes. Work can be handed down several levels and to many chats at once.
- **You decide what matters:** Instructions passed between AIs are not your approval. Uploads, sending, payments and deletions always ask you first.
- **Each seat keeps its own context:** Every chat has its own conversation history and working folder.
- **One screen, plus your phone:** See at a glance who is working and who is waiting for approval, and check or approve from your phone.
- **No app fee (preview):** Octoffice uses the subscriptions, credits or API keys you already have for each AI. There is nothing extra to pay for the app itself.

### Example structure

```
📁 My company
 ├─ 🧑‍💼 Business lead (Claude)
 │
 ├─ 📁 Marketing team
 │   ├─ 🧑‍💼 Marketing lead (Claude)
 │   ├─ ✍️ Blog writer (Gemini)
 │   │   └─ 🛠 Blog post drafts (DeepSeek)
 │   └─ 🎬 YouTube manager (Claude)
 │       ├─ 🛠 Script writing (Claude)
 │       └─ 🛠 Thumbnail making (Gemini)
 │
 └─ 📁 Development team
     ├─ 🧑‍💼 Development lead (Claude)
     └─ 📱 Shopping app owner (Claude)
         ├─ 🛠 App building (Codex)
         └─ 🛠 App review (Gemini)
```

Instructions go down, and reports come back up.

## Download

Get the latest build from the [Releases](https://github.com/RyanLRyou/octoffice/releases) page.

| File | Description |
|---|---|
| `Octoffice-PC-r169-….exe` | Windows PC app |
| `Octoffice-Phone-….apk` | Android phone app (optional) |

## Requirements

- Windows 10 or 11 (64-bit). Without a graphics card, or when the graphics driver has a problem, the app draws on the CPU instead ("WARP" appears in the title bar, and it may be a little slower).
- An account for each AI you want to use (a subscription, credits or an API key): at least one of Claude, ChatGPT, Gemini, DeepSeek and others
- For the phone app: an Android phone

## Install and first run

1. Download the PC `.exe` from Releases and run it.
2. Windows may show a "Windows protected your PC" warning, because the app is not code-signed yet. Click "More info", then "Run anyway".
3. On the first screen, click "Sign in" for each AI you want to use. Each company's official sign-in page opens. If a required AI tool is missing, the app shows you how to install it.
4. The screen language follows your Windows language at first (Korean or English). You can change it in Settings › Screen language.

## Phone app (optional)

1. Download the `.apk` from Releases and install it on your phone. You may need to allow installing apps from unknown sources.
2. In the PC app, go to Settings › Remote connection and click 「원격 연결 시작」 (Start remote connection).
3. Pair in one of two ways. Some of these buttons are still shown in Korean on the English screen; the English meaning is in brackets.
   - **QR:** Click 「휴대폰 QR로 연결」 (Connect phone with QR) and point your phone's camera at the QR code on the PC screen.
   - **USB:** Connect the phone by USB, allow USB debugging, then click 「USB로 연결한 갤럭시에 초대 전달」 (Send invitation to the Galaxy phone connected by USB).
4. Turn on 「어디서나 연결」 (Connect from anywhere) to connect even when the phone is not on the same Wi-Fi.

## If you used an earlier preview (r169-273 or older)

- The first time the new PC build runs, it copies your data to a new folder (`%LOCALAPPDATA%\Octoffice`). The old folder (`%LOCALAPPDATA%\WoneLabsWorkspace`) is kept, not deleted.
- The phone app has a new name, so **install the new phone app and pair again.** Remove the old phone app after you have checked that the new one works.

## Data and privacy

- Your conversations and settings are stored only on your PC (`%LOCALAPPDATA%\Octoffice`). They are not sent to the developer's servers.
- With "Connect from anywhere" on, the phone connection may pass through a public relay server. The content is encrypted, so the relay cannot read it. Phone wake-up notifications send only a signal, with no conversation content.
- The app does not read or copy the AI companies' credential files or tokens. Each company's official tool handles login.
- What you send to an AI is covered by that AI company's terms and privacy policy.

## Preview terms

- This preview is provided free of charge for personal testing, **as is, without warranty.**
- The developer is not responsible for data loss or damage caused by using the app. Please keep your own backups of important files.
- Do not redistribute, sell, decompile or modify the installation files. Share this repository's address instead.
- The preview may change or end without notice.

## Contact

Report problems or suggestions in this repository's [Issues](https://github.com/RyanLRyou/octoffice/issues). Issues are public, so please hide personal information and anything sensitive in screenshots.

---

© WoneLabs. 이 저장소에는 설치 파일만 있으며, 소스 코드는 공개하지 않습니다.
This repository contains installation files only; the source code is not published.
