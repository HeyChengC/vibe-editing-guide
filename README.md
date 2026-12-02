<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img alt="Vibe 剪辑入门" src="assets/banner-light.png" width="100%">
</picture>

<br>

<h1>Vibe 剪辑入门</h1>

<p><strong>用一张嘴指挥 AI 剪片。</strong><br>
约 6.8 万字 · 88 张电影与作品截图 · 37 段短片段 · 9 个可交互演示 · 32 个动效效果预览与可复制指令。</p>

<p>
  <a href="https://heychengc.github.io/vibe-editing-guide/"><img src="https://img.shields.io/badge/online-%E7%BD%91%E9%A1%B5%E7%89%88%E5%9C%A8%E7%BA%BF%E9%98%85%E8%AF%BB-6D28D9?style=flat-square" alt="Online Guide"></a>
  <a href="docs/README.md"><img src="https://img.shields.io/badge/github-Markdown%20%E7%AB%A0%E8%8A%82%E7%9B%AE%E5%BD%95-16181D?style=flat-square" alt="GitHub Markdown Docs"></a>
  <img src="https://img.shields.io/badge/build-Python%203%20Stdlib-4B505C?style=flat-square" alt="Python 3 Stdlib">
</p>

<p>
  <a href="#在线阅读">在线阅读</a> ·
  <a href="#两种读法">两种读法</a> ·
  <a href="#仓库结构">仓库结构</a> ·
  <a href="#修改与构建">修改与构建</a> ·
  <a href="#版权与准确性说明">版权与准确性</a>
</p>

</div>

---

Vibe 剪辑就是用嘴剪片：你把想要的效果用人话说出来，AI 动手做。纯代码画出来的知识短片、产品动效、拼贴拆解、口播精剪，现在都已经可以这么做。

现阶段它最大的瓶颈不在 AI，在你没办法有效地描述出想要的画面，而描述靠的是储备：有哪些画风，什么叫景别，光和颜色怎么说，镜头可以怎么动，剪辑有哪些手法。这些东西你得先知道有，需要的时候才用得出来。这份手册就是来补这个信息差的，每个知识点讲四件事：是什么，为什么，怎么对 AI 说，怎么用得更好。

模型的能力会不断追平，今天只有顶级模型做得到的事，以后普通模型也做得到。这里教的是「怎么看、怎么说」，换哪个模型都用得上。手册会持续更新，欢迎提 [Issue](https://github.com/HeyChengC/vibe-editing-guide/issues) 一起补。

![一键动效 Prompt](assets/preview-recipes.png)

---

## 在线阅读

| 方式 | 入口 | 特点 |
| :--- | :--- | :--- |
| **网页版（推荐）** | [heychengc.github.io/vibe-editing-guide](https://heychengc.github.io/vibe-editing-guide/) | 带 9 个可交互演示（缓动、转场、运镜、调色、节奏等）与 32 个动效实时预览 |
| **GitHub 直接读** | [章节目录 (`docs/README.md`)](docs/README.md) | 每一章都是排好的页面，片例视频做成了 GIF，点开就能看 |
| **本地离线读** | 下载整个仓库，双击 `index.html` | 不需要装任何东西，断网也能看 |

---

## 两种读法

- **只想要效果和指令**：直接看 [一键动效 Prompt](docs/recipes.md)。三十多个带动态预览的效果，每个下面是可以复制给 AI 的指令；另有六份整片 Prompt 和十句改片常用话。
- **想弄明白为什么**：按下面六部分从头读。

| 部分 | 章节 | 讲什么 |
| :--- | :--- | :--- |
| 开始 | 这份手册怎么用、一条视频的解剖 | AI 是怎么剪片的；帧、轨道、A-roll/B-roll、关键帧 |
| 镜头语言 | 景别角度构图、光与色、运镜 | 一帧画面里能调的全部东西，以及镜头怎么动 |
| 剪辑 | 切点与连贯、蒙太奇节奏转场、声音 | 在哪切、接什么、留多久、声音怎么配 |
| 动效 | 动效的底层规律、文字图形片头、画风图鉴 | 缓动、时长、进场方式；二十种常见画风 |
| 审美 | 向导演和频道学、什么叫好、排片 | 好片子的六条标准、拉片方法、什么内容用什么形式 |
| 落到嘴上 | 一键动效 Prompt、对 AI 说话、术语速查、片单与出处 | 指令模板、感觉词翻译表、改片话术 |

![章节页面](assets/preview-frame.png)

整份手册约 6.8 万字，配了 88 张电影和作品截图、37 段短片段、9 个可交互的演示和 32 个效果预览。每个知识点后面都有一个「别这么说 / 这么说」的对照框，可以一键复制。

---

## 仓库结构

```text
index.html 等 18 个页面    构建好的成品，直接打开或用 GitHub Pages 托管
docs/                     GitHub 里可直接阅读的 Markdown 章节与 GIF
src/                      每一章的正文（HTML 片段）
assets/
  site.css  site.js       样式和交互演示
  recipes.js              一键动效 Prompt 里的预览动画
  template.html           页面模板
  img/  video/            片例截图和短片段
build.py                  把 src/ 拼成成品页面（仅用 Python 3 标准库）
```

---

## 修改与构建

改 `src/` 里对应章节的文件，然后运行：

```bash
python build.py
```

只依赖 Python 3 标准库。脚本会重新生成根目录下的页面，并报告缺失的素材。导航和章节顺序在 `build.py` 顶部的 `NAV` 里。

<details>
<summary><strong>正文简写标签速查（点击展开）</strong></summary>

| 写法 | 生成 |
| :--- | :--- |
| `<fig src="x.jpg" cap="说明" from="出处"/>` | 带说明的图片（文件放 `assets/img/`） |
| `<vid src="x.mp4" cap="说明" from="出处"/>` | 静音循环的片段；加 `sound="1"` 为有声 |
| `<ai><no>…</no><yes>…</yes><why>…</why></ai>` | 「对 AI 这样说」对照框 |
| `<rx demo="名字" t="标题" use="用在哪">指令</rx>` | 一键动效 Prompt 的卡片 |
| `<note>` `<tip>` `<warn>` | 提示框 |
| `<term en="English">中文</term>` | 带英文的术语 |

</details>

---

## 版权与准确性说明

- **版权说明**：教程的文字、页面代码和交互演示由本仓库作者创作。手册中的电影截图、短片段和动效作品片例，版权归各自的作者与出品方所有，这里只为学习与评述而引用，每一处的出处列在 [片单与出处](docs/sources.md) 页。如果你是权利人并认为某处引用不妥，请提 [Issue](https://github.com/HeyChengC/vibe-editing-guide/issues)，会及时移除。转载或二次使用本手册时，请不要把这些片例素材用于商业用途。
- **关于准确性**：手册里有出处的事实（比如剪辑六原则的权重出自沃尔特·默奇的《眨眼之间》）已注明来源。动效时长、语速、音量关系、安全区比例这类数字是行业通行的经验值，用来起步，不是标准。一键动效 Prompt 里的指令按「AI 能照着执行」来写，实际效果会随素材和所用工具有出入。
- **联系作者**：微信 `Yangdavee`（备注来意） · GitHub：[@HeyChengC](https://github.com/HeyChengC)
