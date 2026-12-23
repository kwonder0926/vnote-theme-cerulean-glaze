# Cerulean Glaze (晴空釉彩) — VNote 4 Theme

一款为 [VNote 4.x](https://github.com/vnotex/vnote)（Qt 6.9+）打造的现代化亮色护眼主题。采用纯白无滤镜基底与和谐多色语义配色，提供全套重绘双色 SVG 图标、重构的 Markdown 预览排版与高对比度护眼代码高亮。

A modern, eye-friendly light theme for **VNote 4.x (Qt 6.9+)** featuring a crisp porcelain-white canvas, harmonious semantic accents, 170+ custom dual-tone SVG icons, refined UI chrome, and high-contrast syntax highlighting.

---

## 🖼️ 效果预览 / Screenshots

### 阅读模式 / Read Mode

![Read Mode](./screenshots/preview-read.png)

### 编辑模式与大纲 / Edit Mode & Outline

![Edit Mode](./screenshots/preview-edit.png)

### 设置界面 / Settings UI

![Settings](./screenshots/preview-settings.png)



## ✨ 特性亮点 / Features

- **清爽亮色护眼体系**：纯白内容区配合淡灰蓝侧边栏与微渐变层次，长时间阅读和编写文档不易疲劳。
- **全套重绘双色 SVG 图标**：覆盖笔记本、大纲、标签、搜索、片段、任务、编辑器工具栏、设置与窗口控件等 170+ 图标，统一圆角线条与语义色彩。
- **现代 Qt 6 界面打磨**：
  - 紧凑自适应侧边栏与悬浮圆角大纲卡片；
  - 醒目的晴空石青渐变选中态（聚焦 / 失焦状态均清晰可见）；
  - 统一风格的弹窗输入框、下拉菜单、复选框、单选框及主/次按钮；
  - 彩色胶囊状态栏与细圆角滚动条。
- **高质感 Markdown 阅读与编辑体验**：
  - 全宽阅读视图，无多余左右留白；
  - 代码块右上角毛玻璃悬浮工具栏（一键复制 / 折叠）与对齐行号支持；
  - 编辑模式与阅读模式一致的高对比度语法高亮，光标行与选区层次清晰。

## 🎨 核心语义色板 / Color Palette

| 角色   | 色值        | 主要用途                   |
|:---- |:--------- |:---------------------- |
| 石青主色 | `#2563EB` | 选中焦点、H1/H2 标题、主按钮、有序列表 |
| 鸢尾绛紫 | `#7C3AED` | H3 标题、大纲图标、代码关键字       |
| 松柏纯绿 | `#15803D` | 引用块、字符串高亮、任务与保存反馈      |
| 朱砂玫瑰 | `#E11D48` | 行内代码、无序列表符号、代码运算符      |
| 琥珀琉璃 | `#D97706` | 文件夹、搜索、数字常量、警告提示       |

## 📦 安装方法 / Installation

1. 下载本仓库（点击 `Code → Download ZIP` 或使用 `git clone`）。
2. 打开 VNote，进入 **设置 → 外观 → 主题**，点击 **打开路径** 进入用户主题目录（`themes/`）。
3. 将本仓库中的 `cerulean-glaze` 文件夹完整复制到 `themes/` 目录下（如已有旧版，请先删除旧文件夹）。
4. **完全重启 VNote**，在 **设置 → 外观 → 主题** 中选择 **晴空釉彩 (Cerulean Glaze)** 即可。

> **环境要求**：推荐使用 VNote 4.19+ / 4.20+（基于 Qt 6.9+）。

## 📁 目录结构 / Directory Structure

```text
.
├── cerulean-glaze/                  # VNote 主题核心目录（安装时复制此文件夹）
│   ├── palette.json                 # 主题元数据与语义色板令牌
│   ├── interface.qss                # Qt 界面样式表
│   ├── web.css                      # Markdown 阅读模式与 HTML 导出样式
│   ├── highlight.css                # 阅读模式代码块语法高亮与行号样式
│   ├── text-editor.theme            # 编辑器配色与 Markdown 源码语法样式
│   ├── editor-highlight.theme       # 通用代码编辑器高亮主题
│   ├── markdown-editor-highlight.theme # Markdown 代码块编辑器高亮主题
│   ├── *.svg                        # 控件矢量资源（箭头、复选框、树引导线等）
│   └── icons/                       # 143 个全量定制功能图标
├── screenshots/                     # 主题效果预览截图目录 / Preview screenshots
│   ├── preview-edit.png             # 编辑模式与大纲预览图 / Edit mode & outline preview
│   ├── preview-read.png             # 阅读模式预览图 / Read mode preview
│   └── preview-settings.png         # 设置界面预览图 / Settings UI preview
├── Cerulean-Glaze-Showcase.md       # 主题演示文档（用于截图展示）/ Demo showcase document
├── CONTRIBUTING.md                  # 贡献与修改指南
├── LICENSE                          # MIT 开源许可证
├── .gitignore                       # Git 忽略规则 / Git ignore rules
└── README.md
```

## 🤝 参与贡献 / Contributing

欢迎所有人自由修改、二次创作并提交改进！详情请查看 [CONTRIBUTING.md](./CONTRIBUTING.md)。

1. Fork 本仓库；
2. 创建你的特性分支：`git checkout -b feat/your-improvement`；
3. 在本地 VNote 中验证修改效果；
4. 提交更改并发起 Pull Request。

## 📄 开源协议 / License

本项目基于 [MIT License](./LICENSE) 开源，允许自由使用、修改与分发。
