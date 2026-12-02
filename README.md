<p align="center">
  <img src="assets/readme-banner.webp" alt="Focus Switch 功能图解：脑图卡片切换、同级进度、查看原题和问 AI" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Noncommercial License" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/Focus-Switch/releases/latest"><img alt="正式版 1.1.4" src="https://img.shields.io/badge/release-v1.1.4-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.4.5+" src="https://img.shields.io/badge/MarginNote-4.4.5%2B-142344?style=flat-square">
  <img alt="支持平台：macOS 和 iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<h1 align="center">Focus Switch</h1>

**Focus Switch（原名 Focus Next）** 是乔木Joe 开发的 MarginNote 4 脑图卡片焦点切换插件。进入一张卡片的焦点后，可以用浮动按钮连续切换卡片、查看同级做题进度，或从导入的题卡回到原题。

## ✨ 功能

| 功能 | 说明 |
| --- | --- |
| **上一张／下一张** | 默认在同级卡片之间切换。也可按深度优先顺序浏览当前整张脑图，包含父子卡片。切换后定位并高亮目标卡片，抵达首尾后停留。 |
| **浮动按钮** | 支持文字或图标，分散摆放或集中成工具条。集中时可选横排或竖排。按钮和设置面板可拖动并记住位置。 |
| **做题进度** | 数字和圆环显示当前卡片在同级中的位置，点击查看序号和总数。即使开启整张脑图切换，统计也只包含同级卡片。 |
| **查看原题** | 从大观园、研可岸或疾风劲草导入的题卡打开对应插件，定位到原题。单独选中的卡片优先于当前焦点。 |
| **问 AI** | 在疾风劲草、大观园数学和 408 题卡上打开题库网站的本题 AI 入口。配合 AI Bridge，也可从普通卡片选择工作流，填入内容后由你发送。 |
| **评论折叠和展开** | 支持对选中的一张或多张卡片操作，未选卡时使用当前焦点。对含有效原题链接的导入题卡，从链接所在评论开始折叠。普通卡片保留主摘录，或在没有主摘录时保留第一条评论。 |

## 🚀 安装

1. 确认 MarginNote 为 **4.4.5 或以上**，在扩展设置开启「允许未认证的扩展」。
2. 从 [GitHub Releases](https://github.com/642827083/Focus-Switch/releases/latest) 下载最新的 **.mnaddon**，用 MarginNote 打开并按提示安装。
3. 打开一个学习集。单击插件图标打开或关闭设置，双击开关插件。原 Focus Next 用户可直接升级并沿用设置。

## 🧭 用法速查

| 我要做什么 | 在哪里操作 |
| --- | --- |
| **开始切换卡片** | 双击任意脑图卡片进入焦点，再点「上一张」或「下一张」。进入焦点后可连续切换。 |
| **在整张脑图内切换** | 打开「卡片切换」，将「切换范围」改为「整张脑图」。前进按当前脑图的前序深度优先顺序，后退按相反顺序。 |
| **把按钮排成一条工具栏** | 在「外观与排列」选择「集中」，再选竖向或横向。拖动按钮或工具条空隙可移动整组。 |
| **在复习时显示进度** | 在「显示按钮」开启「做题进度」，再点击数字圆环查看同级序号和总数。 |
| **打开原题或 AI 工作流** | 在「显示按钮」开启「查看原题」或「问 AI」。选中目标题卡后点击浮动按钮。普通卡片也可通过「问 AI」选择 AI Bridge 工作流。 |

## ⚙️ 兼容与限制

- 查看原题需要安装并启用对应的题库 Bridge。题库网站的 AI 入口还需要登录及对应站点的 AI 权限。AI Bridge 工作流需要安装支持联动的版本。
- 评论折叠和展开依赖 MarginNote 提供相应的原生接口。做题进度显示同级位置，不记录答题结果。
- 切换卡片后由 MarginNote 决定显示位置和比例。iPad 上曾有反馈，缩放超过 100% 时切换可能短暂缩放并回到 100%。

## 🛠 开发

```bash
npm ci
npm test
npm run build
npm run build:release
```

开发构建在仓库根目录生成 `Focus Switch Test.mnaddon`。正式构建生成 `Focus Switch-v<版本号>.mnaddon`，同名安装包已存在时会停止构建。

插件沿用 `cn.marginnote.focus-next` 及原设置键。单击插件图标等待约 0.3 秒以识别双击，识别到双击时取消待执行的单击动作。默认从 `parentNote.childNotes` 读取同级卡片，先调用 `changeFocusToNote(note)`，再在宿主支持时通过 `focusNoteInMindMapById(noteId)` 定位。导航无需 MN Utils 或剪贴板。

- [AI Bridge 工作流联动](docs/ai-bridge-workflows.md)
- [题库网站问 AI](docs/ask-ai.md)
- [脑图定位与缩放说明](docs/viewport-state.md)
- [浮动按钮图标来源与许可](assets/button-icons/README.md)

## 🙏 致谢

- [mn-docs](https://mn-docs.museday.top)——社区维护的 MarginNote 插件 API 文档。
- MarginNote 团队与 [MarginNote 中文社区](https://bbs.marginnote.com.cn)。

## 📄 License

You may use, modify, and distribute the project's original code and documentation for noncommercial purposes. Keep the copyright notice and full license text when redistributing. Commercial use requires prior written permission from the copyright holder. [Noncommercial License](LICENSE)

Third-party icons follow their own licenses. [Icon sources and notices](assets/button-icons/README.md)
