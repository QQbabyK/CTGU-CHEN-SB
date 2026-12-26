# CTGU-CHEN-SB

课题组共享 **AI Skill 与科研工作流规范** 仓库，方便成员统一绘图风格、文档排版、数值仿真及日常科研协作标准。

## 目录结构

```text
CTGU-CHEN-SB/
├── README.md
└── skills/
    └── academic-figure-style-workflow/
        └── SKILL.md
```

## 当前技能清单

| 技能名称 | 目录 | 说明 |
| :--- | :--- | :--- |
| `academic-figure-style-workflow` | [`skills/academic-figure-style-workflow/SKILL.md`](skills/academic-figure-style-workflow/SKILL.md) | 出版级中英文学术矢量示意图（可编辑 SVG）及算法流程图/技术路线图（`.drawio`）绘制规范，涵盖低饱和彩图与纯灰度双版本、`Times New Roman` + 宋体混排、物理几何严谨性、交付前审计与配对命名规则。 |

## 如何使用

- **支持 Skill 的 AI 平台（如支持导入 `SKILL.md` 的 Agent）**
  下载对应技能目录下的 `SKILL.md`（或克隆本仓库），直接导入或保存为技能即可。
- **普通对话式 AI（网页版 Gemini / ChatGPT / Claude / DeepSeek 等）**
  1. 下载对应的 `SKILL.md` 作为附件发给 AI，或
  2. 复制 `SKILL.md` 全文粘贴到平台的「项目指令 / 自定义指令 / 系统提示词」中，并在任务前说明“请按该规范执行”。

## 共享与维护约定

1. **新增技能**：请在 `skills/<skill-name>/SKILL.md` 下新建独立文件夹，并在本 `README.md` 的技能清单表中补充一行说明。
2. **脱敏共享**：上传前请移除个人账号、私有云端文件夹 ID、本地绝对路径及未公开项目数据，只保留可复用的通用规范、模板或示例脚本。
3. **版本更新**：如需调整通用规范，请直接提交清晰的 Commit 说明，方便课题组成员同步跟进。
