<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/lockup-dark.svg" />
    <img src=".github/brand/lockup-light.svg" width="360" alt="ROC" />
  </picture>
</h1>

<p align="center"><b>The same object, through every change.</b></p>

<p align="center">同一个对象，穿过每一次变化。</p>

<p align="center"><a href="https://songhaifan.github.io/roc-ui/">Design space / 设计空间</a> · <a href="https://songhaifan.github.io/roc-ui/skill.html">Install the skill / 安装 Skill</a> · <a href="skills/responsive-object-continuity/SKILL.md">Principles / 核心原则</a> · <a href="CONSTITUTION.md">Project contract / 项目宪法</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/brand/overview-dark.svg" />
  <img src=".github/brand/overview-light.svg" width="1200" alt="ROC workflow illustration; not an application screenshot." />
</picture>

ROC brings an agent skill and an interactive design space into one project. Explore interfaces that retain the object, its state and its context through changes in layout, focus and viewport.

ROC 将 agent skill 与可操作的交互设计空间放在同一个项目中，探索在布局、焦点与视口变化中依然保留对象本身、状态与上下文的界面。

## Method and practice / 方法与实践

| Part / 部分 | Purpose / 用途 | Source / 源码 |
| --- | --- | --- |
| ROC Skill | Cross-framework principles, diagnostic workflow and source-backed cases for agents<br>面向 Agent 的跨框架原则、检查流程与带源码案例 | [skills/responsive-object-continuity/](skills/responsive-object-continuity/) |
| Design space / 设计空间 | Operable cases with shared visual and interaction standards<br>使用共同视觉与交互规范的可操作案例 | [src/](src/) |
| Reusable source / 可复用源码 | Components and registry payloads for bringing cases into another project<br>用于将案例接入其他项目的组件、样式与 registry | [registry/roc/](registry/roc/) |

The same repo owns the principles and their implementations. A case can evolve alongside the behavior it describes. The skill remains independently installable; reading it does not require React or the gallery's npm dependencies.

同一个仓库同时承载设计原则与其实现，案例可以随着其描述的行为共同演进。Skill 可独立安装，阅读它不依赖 React 或 Gallery 的 npm 依赖。

ROC uses existing libraries where they serve the experience. Base UI for interaction, Animate UI for motion, and ROC for visuals, defaults and composition is a useful division of responsibilities. The [constitution](CONSTITUTION.md) records the product and architecture choices.

ROC 在合适的地方使用成熟底层库：由 Base UI 负责交互、Animate UI 负责动效、ROC 负责视觉、默认配置与组合方式。具体产品与架构取舍记录在[项目宪法](CONSTITUTION.md)中。

## Install the skill / 安装 Skill

Download the standalone ZIP from the [skill page](https://songhaifan.github.io/roc-ui/skill.html), extract it and place the `responsive-object-continuity` folder in your agent's supported skill directory.

从[安装页](https://songhaifan.github.io/roc-ui/skill.html)下载独立 ZIP 包，解压后将 `responsive-object-continuity` 文件夹放入 agent 支持的 skill 目录。

For a local checkout, link directly to the canonical source:

对于本地仓库，可直接链接到权威源码目录：

```sh
npm run skill:link
# Default destination: ~/.agents/skills/responsive-object-continuity

# Or choose a destination supported by your agent:
npm run skill:link -- /path/to/agent/skills/responsive-object-continuity
```

The command uses Node's built-in modules and leaves an existing unrelated destination untouched. A linked skill always reads the source in this checkout. Other hosts can copy `skills/responsive-object-continuity/` directly.

该命令仅使用 Node 内置模块，不会覆盖已有的不相关目录；链接后的 skill 始终读取当前仓库源码。其他宿主也可直接复制 `skills/responsive-object-continuity/`。

Ask your agent:

示例请求：

> Use $responsive-object-continuity to make this card expand into its reader while preserving the editor, selection and return position. Verify opening, closing after scrolling, and interruption on desktop and mobile.
>
> 使用 $responsive-object-continuity，让这张卡片展开成阅读器，同时保留编辑器、选区和返回位置。检查展开、滚动后收起，以及桌面和手机上的中途反转。

Start at [SKILL.md](skills/responsive-object-continuity/SKILL.md), then read the relevant cases. The skill covers retained objects and state, safe areas, composition, navigation, drag, linked projections, material behavior and return handoffs. Source review, historical tests and current visual acceptance remain distinct evidence.

从 [SKILL.md](skills/responsive-object-continuity/SKILL.md) 开始阅读，再查看对应案例。Skill 涵盖对象与状态保持、安全区、组合、导航、拖拽、联动投影、材质行为与返回交接；源码审查、历史测试与当前视觉验收分别作为独立证据保留。

## Explore the design space / 探索设计空间

The gallery is one continuous progression: **Design System → Primitives → Interfaces**. Appearance controls update the live cases. Component detail supports focused inspection at desktop, tablet, phone and intermediate widths. Returning to the overview retains the previews and their state.

Gallery 按 **Design System → Primitives → Interfaces** 在同一页面连续展开。外观控件可实时更新案例，组件详情页支持在桌面、平板、手机及过渡宽度下精细检查；返回总览时保留预览及其状态。

The cases include foundation controls, reading surfaces, collections, image inspection, audio, contextual editing and source trays. The gallery imports the same files it distributes; example data and gallery controls stay separate from reusable source.

案例涵盖基础控件、阅读界面、集合、图片检视、音频、上下文编辑与源码托盘。Gallery 直接导入其分发的同一份文件；示例数据与展示控件与可复用源码保持分离。

[Design tokens and boundaries / 设计 tokens 与边界](notes/design-system.md) · [React contracts / React 契约](notes/react-design-system.md) · [Catalog coverage / 目录覆盖](notes/catalog-coverage.md) · [Implementation boundaries / 实现边界](notes/primitives.md)

## Reuse a case / 复用案例

In a React project configured for shadcn:

在已配置 shadcn 的 React 项目中安装案例：

```sh
npx shadcn@latest add https://raw.githubusercontent.com/SonghaiFan/roc-ui/main/public/r/voice-player.json
```

Replace `voice-player` with the component's kebab-case name. React 19+ and CSS import support are required; each payload declares its own dependencies and includes the relevant source, styles and licenses.

将 `voice-player` 替换为对应组件的 kebab-case 名称。需要 React 19+ 与 CSS 导入支持；每份 registry 均声明自身依赖，并包含对应源码、样式与许可。

```tsx
import { VoicePlayer } from "./components/roc/voice-player";

<VoicePlayer src={recordingUrl} label="Recording" />
```

For manual installation, copy every file listed in the selected `public/r/*.json` payload. Customize `className`, `style`, inherited `--roc-*` tokens or the source. Preserve local changes when replacing shared files.

手动安装时，复制所选 `public/r/*.json` 中列出的全部文件，可通过 `className`、`style`、继承的 `--roc-*` tokens 或源码进行定制；替换共享文件时注意保留本地改动。

## Develop and verify / 开发与检查

```sh
npm ci
npm run dev
# http://127.0.0.1:4186

npm run check
npm run build
npm test
npm run test:consumer
```

`build` produces the gallery, registry payloads, downloadable source and the standalone skill package. The `docs/` snapshot is the deployable site. `public/skills/` and `docs/skills/` are generated from the canonical skill source; edit the source under `skills/`. Run a final build after consumer checks to remove their temporary browser fixture before publishing.

`build` 生成 Gallery、registry、可下载源码和独立 Skill 包；`docs/` 是可发布站点快照。`public/skills/` 与 `docs/skills/` 由 `skills/` 权威源码生成，修改请直接在 `skills/` 下进行。消费者检查后请再执行一次构建，以清除临时浏览器 fixture。

For a skill-only change, `npm run check:skill` validates case IDs, the case index and bundled references. `npm run package:skill` rebuilds its standalone files without installing UI dependencies. Run the relevant gallery and browser checks when a case's implementation changes.

仅修改 Skill 时，`npm run check:skill` 用于校验案例 ID、索引与附带参考文件，`npm run package:skill` 可在不安装 UI 依赖的情况下重新打包独立文件。实现变动时需运行对应的 Gallery 与浏览器验收检查。

## License / 许可

[MIT](LICENSE) for ROC source. The standalone skill includes its own license file. Referenced projects and bundled third-party implementations retain their applicable licenses and source notices. Animate UI is an external dependency under its [MIT + Commons Clause license](https://github.com/imskyleen/animate-ui/blob/main/packages/react/LICENSE.md); registry payloads include ROC adapters and dependency declarations rather than copied Animate UI sources.

ROC 源码采用 [MIT](LICENSE) 许可，独立 Skill 包附带自身许可文件。参考项目与随附的第三方实现保留各自适用的许可与源码声明。Animate UI 是采用 [MIT + Commons Clause](https://github.com/imskyleen/animate-ui/blob/main/packages/react/LICENSE.md) 的外部依赖，registry 仅分发 ROC adapter 与依赖声明，而非复制的 Animate UI 源码。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.svg" width="32" height="32" alt="her-os" title="her-os" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.svg" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.svg" width="32" height="32" alt="Token Flow" title="Token Flow" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.svg" width="32" height="32" alt="Aboard" title="Aboard" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.svg" width="32" height="32" alt="ROC" title="ROC" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.svg" width="32" height="32" alt="Structured Text" title="Structured Text" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.svg" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></a>
</p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->

<p align="right">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/frank-signature-dark.svg" />
    <img src=".github/brand/frank-signature-light.svg" width="72" alt="Frank" />
  </picture>
</p>
