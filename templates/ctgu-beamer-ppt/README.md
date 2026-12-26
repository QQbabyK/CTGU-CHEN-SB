# 三峡大学极简深海青蓝 Beamer 模板（通用新手友好版）

本模板基于原版 `Madrid + whale` 极简风格定制，主色为深海青蓝 `RGB(1, 115, 128)`（`#017380`），保留默认圆角立体阴影、纯黑正文、10% 浅主色 `block` 与原版深红 `alertblock`，并带章节进度饼图底栏。适用于**开题报告、中期考核、毕业答辩、组会汇报及英文学术报告**。

**所有内容与场景切换均只需修改 `main.tex`，无需改动 `ctgu_teal_theme.sty`。**

## 快速上手
1. **Overleaf（推荐新手）**：直接上传整个压缩包 → 左上角 **Menu** → **Compiler** 选择 **XeLaTeX** → 点击 **Recompile**。
2. **本地 TeXstudio / VS Code**：默认编译器选择 **XeLaTeX**（或 **LuaLaTeX**），连续编译 2 次即可更新页码与进度饼图。
3. **添加图片**：把图片放进 `figs/` 目录，在 `main.tex` 中用 `\includegraphics[width=\linewidth]{图片名.png}` 直接引用。

## 自定义命令速查（均在 `main.tex` 中调用）
| 命令 / 列型 | 作用 | 使用示例 |
| :--- | :--- | :--- |
| `\advisor{...}` | 封面与尾页显示指导教师（留空自动隐藏） | `\advisor{导师姓名 教授}` |
| `\major{...}` | 封面显示专业名称（留空自动隐藏） | `\major{专业名称（专业代码）}` |
| `\coverlogo{...}` | 设置封面/尾页校徽（默认 `ctgu_logo.png`，写 `{}` 隐藏） | `\coverlogo{ctgu_logo.png}` |
| `\authorlabel{...}` | 修改封面与尾页“报告人：”前缀（答辩/英文汇报用） | `\authorlabel{答辩人：}` |
| `\advisorlabel{...}` | 修改“指导教师：”前缀 | `\advisorlabel{导师：}` |
| `\majorlabel{...}` | 修改“专业：”前缀 | `\majorlabel{研究方向：}` |
| `\setthemecolor{R,G,B}` | 修改全局主题主色 RGB（默认 `1,115,128`） | `\setthemecolor{1, 115, 128}` |
| `\makethanks{大字}{小字}` | 一键生成居中圆角阴影致谢尾页 | `\makethanks{敬请各位老师批评指正！}{汇报完毕，谢谢聆听！}` |
| `Y` / `C{宽}` / `L{宽}` | `tabularx` 三线表列型（自动宽 / 定宽居中 / 定宽左对齐） | `\begin{tabularx}{\textwidth}{L{2.5cm} C{2.6cm} Y}` |
