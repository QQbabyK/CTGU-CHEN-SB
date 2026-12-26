# CTGU-CHEN-SB

课题组共享 **AI Skill 与科研工作流规范** 仓库，方便成员统一绘图风格、文档排版、数值仿真及日常科研协作标准。

## 目录结构

```text
CTGU-CHEN-SB/
├── README.md
├── skills/
│   ├── academic-figure-style-workflow/
│   │   └── SKILL.md
│   └── ctgu-beamer-ppt/
│       └── SKILL.md
└── templates/
    └── ctgu-beamer-ppt/
        ├── README.md
        ├── main.tex
        ├── ctgu_teal_theme.sty
        └── figs/
            └── ctgu_logo.png
```

## 当前技能清单

| 技能名称 | 目录 | 说明 |
| :--- | :--- | :--- |
| `academic-figure-style-workflow` | [`skills/academic-figure-style-workflow/SKILL.md`](skills/academic-figure-style-workflow/SKILL.md) | 出版级中英文学术矢量示意图（可编辑 SVG）及算法流程图/技术路线图（`.drawio`）绘制规范，涵盖低饱和彩图与纯灰度双版本、`Times New Roman` + 宋体混排、物理几何严谨性、交付前审计与配对命名规则。 |
| `ctgu-beamer-ppt` | [`skills/ctgu-beamer-ppt/SKILL.md`](skills/ctgu-beamer-ppt/SKILL.md) | 支持三峡大学极简深海青蓝 LaTeX Beamer 模板及 PowerPoint `.pptx` 严格视觉复刻，统一课题组学术表达风格。 |

## 如何使用

- **支持 Skill 的 AI 平台（如支持导入 `SKILL.md` 的 Agent）**
  下载对应技能目录下的 `SKILL.md`（或克隆本仓库），直接导入或保存为技能即可。
- **普通对话式 AI（网页版 Gemini / ChatGPT / Claude / DeepSeek 等）**
  1. 下载对应的 `SKILL.md` 作为附件发给 AI，或
  2. 复制 `SKILL.md` 全文粘贴到平台的「项目指令 / 自定义指令 / 系统提示词」中，并在任务前说明“请按该规范执行”。

### `templates/ctgu-beamer-ppt/` 模板使用说明

- **LaTeX / Beamer 用户（XeLaTeX 编译）**
  1. 使用 `templates/ctgu-beamer-ppt/` 目录下的 `main.tex`、`ctgu_teal_theme.sty` 与 `figs/ctgu_logo.png`。
  2. 请使用 **XeLaTeX** 编译（建议执行两次 `xelatex main.tex` 以确保目录、交叉引用与页码正确生成）。
- **非 LaTeX 用户（PowerPoint 复刻）**
  可直接借助 `skills/ctgu-beamer-ppt/SKILL.md` 规范，使用 PowerPoint `.pptx` 进行严格视觉复刻（无需本地安装 LaTeX 环境），并配合 `figs/ctgu_logo.png` 保持与深海青蓝 Beamer 模板一致的课题组学术表达风格。

## 共享与维护约定

1. **新增技能**：请在 `skills/<skill-name>/SKILL.md` 下新建独立文件夹，并在本 `README.md` 的技能清单表中补充一行说明。
2. **脱敏共享**：上传前请移除个人账号、私有云端文件夹 ID、本地绝对路径及未公开项目数据，只保留可复用的通用规范、模板或示例脚本。
3. **版本更新**：如需调整通用规范，请直接提交清晰的 Commit 说明，方便课题组成员同步跟进。
## 团队协作与审核规则

1. **问题反馈与建议（Issues）**：遇到模板编译报错、PowerPoint 排版异常或有新场景需求时，点击仓库顶部 **Issues -> New issue**，写明问题与使用环境并附截图。
2. **提交修改与贡献新技能（Pull Request）**：点击右上角 **Fork** 到个人账号（协作者可新建分支），在自己分支中修改模板、`SKILL.md` 或新增 `skills/<skill-name>/SKILL.md` 后，通过 **Contribute -> Open pull request** 提交合并请求并说明改动原因；严禁在公共模板或技能中混入个人姓名、学号、未公开数据或本地私有路径。
3. **维护者审核流程**：维护者在 **Pull requests -> Files changed** 中逐行核对（确认无个人信息泄露、符合极简视觉与学术严谨规范、代码/模板可正常使用），通过后点击 **Review changes -> Approve** 并 **Merge pull request** 合并至 `main`；需要修改时在对应行留评并选择 **Request changes**，待修改完成后再合并。
