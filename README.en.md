<p align="center">
  <img src="assets/readme-banner.webp" alt="Focus Switch features: mind-map navigation, study progress, source questions, and Ask AI" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Noncommercial License" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/Focus-Switch/releases/latest"><img alt="Release 1.1.4" src="https://img.shields.io/badge/release-v1.1.4-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.4.5+" src="https://img.shields.io/badge/MarginNote-4.4.5%2B-142344?style=flat-square">
  <img alt="Platforms: macOS and iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<h1 align="center">Focus Switch</h1>

**Focus Switch**, formerly Focus Next, is a MarginNote 4 extension by Joe233333 for navigating mind-map cards. Once you focus a card, use floating controls to move through the map, check your position among sibling cards, or return to the source question from an imported card.

## ✨ Features

| Feature | What it does |
| --- | --- |
| **Previous and next** | Move between sibling cards by default or traverse the current mind map in depth-first order, including parent and child cards. The extension locates and highlights each target and stops at either end. |
| **Floating controls** | Choose text or icon buttons. Place them separately or group them in a horizontal or vertical toolbar. The buttons and settings panel remember where you drag them. |
| **Study progress** | See your position among sibling cards as a number and a ring. Click or tap to see your position and the total. The indicator counts siblings even when navigation spans the entire map. |
| **Open the original question** | From a card imported by Daguanyuan Bridge, Yankean Bridge, or Jifengjincao Bridge, open the matching extension and locate the source question. A single selected card takes priority over the focused card. |
| **Ask AI** | Open the source website's AI tutor for supported Jifengjincao, Daguanyuan Math, and 408 questions. With AI Bridge installed, you can also select a workflow for an ordinary card. You submit the populated prompt yourself. |
| **Collapse and expand comments** | Work on one or more selected cards or on the focused card when nothing is selected. On imported cards with a valid source link, collapse from the link onward. On other cards, keep the main excerpt visible, or keep the first comment visible if there is no excerpt. |

## 🚀 Installation

1. Use **MarginNote 4.4.5 or later**. Enable **Allow uncertified extensions** in the extension settings.
2. Download the latest **.mnaddon** package from [GitHub Releases](https://github.com/642827083/Focus-Switch/releases/latest), open it with MarginNote, and follow the prompts.
3. Open a study set. Click the extension icon once to open or close settings. Double-click it to enable or disable the extension. Existing Focus Next settings carry over when you upgrade.

## 🧭 Quick reference

The Chinese labels match the controls in the extension.

| To do this | Use these controls |
| --- | --- |
| **Start navigating cards** | Double-click a mind-map card to focus it, then use **上一张** (Previous) or **下一张** (Next). You can keep moving once the card is in focus. |
| **Navigate across the whole map** | In **卡片切换** (Card Navigation), set **切换范围** (Scope) to **整张脑图** (Whole Mind Map). Forward follows depth-first preorder in the current map. Backward follows the reverse order. |
| **Group buttons in one toolbar** | In **外观与排列** (Appearance and Layout), choose **集中** (Grouped), then select vertical or horizontal. Drag a button or any gap in the toolbar to move the group. |
| **Show study progress** | Turn on **做题进度** (Study Progress) under **显示按钮** (Visible Buttons). Select the ring to see your position and the sibling count. |
| **Open a source question or an AI workflow** | Turn on **查看原题** (Open Original Question) or **问 AI** (Ask AI) under **显示按钮** (Visible Buttons). Select a question card and use the floating button. Ask AI also offers AI Bridge workflows for ordinary cards. |

## ⚙️ Compatibility and limitations

- Opening an original question requires the corresponding question-bank Bridge to be installed and enabled. The website AI option also requires a signed-in account with AI access on that site. Workflows require a compatible version of AI Bridge.
- Collapsing and expanding comments require support from MarginNote's native interfaces. Study progress counts sibling cards and does not record answers.
- MarginNote controls the viewport after each focus change. On iPad, switching cards has been reported to briefly zoom and return to 100% when starting above 100%.

## 🛠 Development

```bash
npm ci
npm test
npm run build
npm run build:release
```

The development build creates `Focus Switch Test.mnaddon` in the repository root. The release build creates `Focus Switch-v<version>.mnaddon` and stops if that package already exists.

The extension retains the `cn.marginnote.focus-next` identifier and its existing settings keys. Single-click handling waits about 0.3 seconds to detect a double-click. A double-click cancels the pending single-click action. Sibling navigation reads `parentNote.childNotes`, switches focus with `changeFocusToNote(note)`, and locates the card with `focusNoteInMindMapById(noteId)` when supported. Navigation requires neither MN Utils nor clipboard access.

- [AI Bridge workflow integration (Chinese)](docs/ai-bridge-workflows.md)
- [Ask AI on question-bank websites (Chinese)](docs/ask-ai.md)
- [Mind-map positioning and zoom notes (Chinese)](docs/viewport-state.md)
- [Toolbar icon sources and licenses (Chinese)](assets/button-icons/README.md)

## 🙏 Acknowledgments

- [mn-docs](https://mn-docs.museday.top), the community-maintained MarginNote extension API documentation.
- The MarginNote team and the [MarginNote Chinese community](https://bbs.marginnote.com.cn).

## 📄 License

You may use, modify, and distribute the project's original code and documentation for noncommercial purposes. Keep the copyright notice and full license text when redistributing. Commercial use requires prior written permission from the copyright holder. [Noncommercial License](LICENSE)

Third-party icons follow their own licenses. [Icon sources and notices](assets/button-icons/README.md)
