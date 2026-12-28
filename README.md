<a id="english"></a>

# Octoffice

<a id="korean"></a>

**English** · [한국어](docs/readme/README.ko.md) · [简体中文](docs/readme/README.zh-CN.md) · [繁體中文](docs/readme/README.zh-TW.md) · [日本語](docs/readme/README.ja.md) · [Español](docs/readme/README.es.md) · [Français](docs/readme/README.fr.md) · [Português (Brasil)](docs/readme/README.pt-BR.md) · [Deutsch](docs/readme/README.de.md) · [Русский](docs/readme/README.ru.md) · [Українська](docs/readme/README.uk.md) · [Türkçe](docs/readme/README.tr.md)

**A PC app for building your own AI team: arrange Claude, ChatGPT, Gemini, DeepSeek and other AIs in the structure you want.**

> **This is a free preview (test build).** It is still in development, so features and screens change often and there may be bugs. Pricing and terms for the full release may differ from the preview.

## What is Octoffice?

Octoffice is a Windows PC app that lets you **arrange several AIs, such as Claude, ChatGPT/Codex, Gemini and DeepSeek, like the departments of a company.** We plan to keep adding more AIs.

- **Your own structure:** Create department folders, place lead and staff chats inside them, and attach working chats under each staff chat. Build your team the way you would draw an org chart.
- **The right AI for each seat:** Choose the AI that fits each chat's job, and switch it at any time.
- **Leads hand out work:** A lead AI sends instructions to the chats below it. Each chat starts working right away, and its report comes back up automatically when it finishes. Work can be handed down several levels and to many chats at once.
- **You decide what matters:** Instructions passed between AIs are not your approval. By default, the app asks you before uploads, sending, payments and deletions. How often it asks depends on the permission mode you choose and on anything you have set to "Always allow"; in "Ignore permissions" mode, most actions run without asking.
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
4. The screen language follows your Windows language at first. The app is available in 12 languages (the same as this README). All except English and Korean are AI-translated drafts. You can change the language in Settings › Display language.

## Phone app (optional)

1. Download the `.apk` from Releases and install it on your phone. You may need to allow installing apps from unknown sources.
2. In the PC app, go to Settings › Phone & other PCs and click "Start remote connection".
3. Pair in one of two ways.
   - **QR:** Click "Connect with the phone QR" and point your phone's camera at the QR code on the PC screen.
   - **USB:** Connect the phone by USB, allow USB debugging, then click "Send the invitation to the Galaxy connected by USB".
4. Turn on "Connect from anywhere" to connect even when the phone is not on the same Wi-Fi.

## If you used an earlier preview (r169-273 or older)

- The first time the new PC build runs, it copies your data to a new folder (`%LOCALAPPDATA%\Octoffice`). The old folder (`%LOCALAPPDATA%\WoneLabsWorkspace`) is kept, not deleted.
- The phone app has a new name, so **install the new phone app and pair again.** Remove the old phone app after you have checked that the new one works.

## Data and privacy

- Your conversations and settings are stored only on your PC (`%LOCALAPPDATA%\Octoffice`). They are not sent to the developer's servers.
- With "Connect from anywhere" on, the phone connection may pass through a public relay server. The content is encrypted, so the relay cannot read it. Phone wake-up notifications send only a signal, with no conversation content.
- Each AI company's official tool handles login. The app reads Claude Code's saved login only to check or use Claude usage-reset credits, sends it only to Anthropic, and does not store it. If you add extra accounts, their login files are kept in the app's data folder on your PC.
- What you send to an AI is covered by that AI company's terms and privacy policy.

## Preview terms

- This preview is provided free of charge for personal testing, **as is, without warranty.**
- The developer is not responsible for data loss or damage caused by using the app. Please keep your own backups of important files.
- Do not redistribute, sell, decompile or modify the installation files. Share this repository's address instead.
- The preview may change or end without notice.

## Contact

Report problems or suggestions in this repository's [Issues](https://github.com/RyanLRyou/octoffice/issues). Issues are public, so please hide personal information and anything sensitive in screenshots.

---

© WoneLabs. This repository contains installation files only; the source code is not published.
