# Octoffice（简体中文）

[English](../../README.md) · [한국어](README.ko.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md)

**一款用来组建专属 AI 团队的 PC 应用：把 Claude、ChatGPT、Gemini、DeepSeek 等 AI 按你想要的结构进行编排。**

> **这是免费预览版（测试版本）。** 应用仍在开发中，功能和界面会经常变化，也可能存在错误。正式版的价格和条款可能与预览版不同。

## 什么是 Octoffice？

Octoffice 是一款 Windows PC 应用，可以**像安排公司部门一样编排多个 AI**，例如 Claude、ChatGPT/Codex、Gemini 和 DeepSeek。我们计划持续增加可连接的 AI。

- **自定义结构：** 创建部门文件夹，在其中放置主管聊天和成员聊天，再在每个成员聊天下面添加执行具体工作的聊天。就像画组织架构图一样组建团队。
- **每个位置用合适的 AI：** 为每个聊天选择适合其工作的 AI，并可随时更换。
- **主管分配工作：** 主管 AI 向下级聊天发出指示，对方会立即开始工作，完成后自动向上汇报。工作可以逐级下达多层，也可以同时交给多个聊天。
- **重要的事由你决定：** AI 之间传递的指示不等于你的批准。默认情况下，上传、发送、付款和删除前会先询问你。询问的范围取决于你选择的权限模式以及设为“Always allow”的操作；在“Ignore permissions”模式下，大多数操作会直接执行而不询问。
- **各自保留上下文：** 每个聊天都有自己的对话记录和工作文件夹。
- **一个界面，还有手机：** 一眼看清谁在工作、谁在等待批准，也可以用手机查看和批准。
- **应用不收费（预览版）：** Octoffice 使用你已有的各 AI 订阅、额度或 API 密钥，应用本身无需另外付费。

### 结构示例

```
📁 我的公司
 ├─ 🧑‍💼 业务主管 (Claude)
 │
 ├─ 📁 市场团队
 │   ├─ 🧑‍💼 市场主管 (Claude)
 │   ├─ ✍️ 博客负责人 (Gemini)
 │   │   └─ 🛠 博客文章撰写 (DeepSeek)
 │   └─ 🎬 YouTube 负责人 (Claude)
 │       ├─ 🛠 脚本撰写 (Claude)
 │       └─ 🛠 缩略图制作 (Gemini)
 │
 └─ 📁 开发团队
     ├─ 🧑‍💼 开发主管 (Claude)
     └─ 📱 购物应用负责人 (Claude)
         ├─ 🛠 应用开发 (Codex)
         └─ 🛠 应用审查 (Gemini)
```

指示向下传达，汇报向上返回。

## 下载

请在[下载页面（Releases）](https://github.com/RyanLRyou/octoffice/releases)获取最新版本。

| 文件 | 说明 |
|---|---|
| `Octoffice-PC-r169-….exe` | Windows PC 应用 |
| `Octoffice-Phone-….apk` | Android 手机应用（可选） |

## 系统要求

- Windows 10 或 11（64 位）。没有显卡或显卡驱动有问题时，应用会改用 CPU 绘制界面（标题栏显示“WARP”，速度可能稍慢）。
- 你想使用的 AI 的账号（订阅、额度或 API 密钥）：Claude、ChatGPT、Gemini、DeepSeek 等至少一个
- 使用手机应用时：一部 Android 手机

## 安装与首次运行

1. 从下载页面下载 PC 版 `.exe` 文件并运行。
2. 由于应用尚未进行代码签名，Windows 可能会显示“Windows 已保护你的电脑”警告。请点击“更多信息”，再点击“仍要运行”。
3. 在第一个界面中，点击要使用的 AI 的 “Sign in”，会打开该公司的官方登录页面。如果缺少所需的 AI 工具，应用会引导你安装。
4. 应用界面提供 12 种语言（与本 README 相同）。除英语和韩语外，均为 AI 翻译的初稿。初次启动时跟随 Windows 语言，可在 设置 › 界面语言（Settings › Display language）中更改。

## 手机应用（可选）

1. 从下载页面下载 `.apk` 文件并安装到手机。可能需要允许安装未知来源的应用。
2. 在 PC 应用中打开 Settings › Remote connection，点击 “Start remote connection”。
3. 用以下任一方式配对。
   - **二维码：** 点击 “Connect with the phone QR”，用手机相机对准 PC 屏幕上的二维码。
   - **USB：** 用 USB 连接手机并允许 USB 调试，然后点击 “Send the invitation to the Galaxy connected by USB”。
4. 打开 “Connect from anywhere” 后，即使手机不在同一 Wi-Fi 下也能连接。

## 如果你用过更早的预览版（r169-273 或更早）

- 首次运行新的 PC 版本时，数据会复制到新文件夹（`%LOCALAPPDATA%\Octoffice`）。旧文件夹（`%LOCALAPPDATA%\WoneLabsWorkspace`）会保留，不会删除。
- 手机应用已更名，因此**需要安装新的手机应用并重新配对。** 确认新应用正常后，再删除旧应用。

## 数据与隐私

- 对话和设置只保存在你的 PC 上（`%LOCALAPPDATA%\Octoffice`），不会发送到开发者的服务器。
- 打开 “Connect from anywhere” 后，手机连接可能会经过公共中继服务器。内容已加密，中继服务器无法读取。唤醒手机的通知只发送信号，不含对话内容。
- 登录由各 AI 公司的官方工具处理。应用仅在查看或使用 Claude 用量重置额度时读取 Claude Code 保存的登录信息，只发送给 Anthropic，不会另行保存。如果你添加其他账号，其登录文件会保存在你 PC 上的应用数据文件夹中。
- 你发送给 AI 的内容适用该 AI 公司的条款和隐私政策。

## 预览版使用条款

- 本预览版免费提供，供个人测试使用，**按现状提供，不作任何保证。**
- 对于因使用本应用造成的数据丢失或损害，开发者不承担责任。请自行备份重要文件。
- 请勿重新分发、出售、反编译或修改安装文件。如需分享，请提供本仓库的地址。
- 预览版可能会在不另行通知的情况下变更或终止。

## 联系方式

如有问题或建议，请在本仓库的 [Issues](https://github.com/RyanLRyou/octoffice/issues) 中留言。Issues 对所有人公开，请隐去个人信息和截图中的敏感内容。

---

© WoneLabs. 本仓库仅包含安装文件，不公开源代码。
