# 安装与启用指南

## 安装步骤

本 Skill 已内置在项目的 `.trae/skills/ruankao-jicheng2/` 目录下，无需额外安装。

## 启用 Skill

在 Trae 编辑器中打开本项目后，Skill 会自动加载。当你输入以下关键词时，Skill 会被自动触发：

- `软考`、`系统集成`、`项目管理工程师`
- `ruankao`、`软考集成`、`备考`
- `学习Day`、`继续学习`
- `查看进度`、`复习Day`

## 验证安装

在对话框中输入以下指令验证 Skill 是否正常工作：

```
帮助
```

如果返回帮助文档，说明 Skill 已正常加载。

## 目录确认

确认以下目录结构完整：

```
.trae/skills/ruankao-jicheng/
├── SKILL.md
├── INSTALL.md
├── HELP.md
├── learning-records/
├── data/
│   ├── progress.json
│   └── quiz_results/
├── references/
│   ├── syllabus.md
│   ├── chapter-summaries.md
│   ├── exam-questions.md
│   ├── mock-exam.md
│   ├── answer-templates.md
│   ├── laws-and-standards.md
│   ├── mnemonics.md
│   └── glossary.md
└── study-plan/
    ├── README.md
    ├── week1.md
    ├── week2.md
    ├── week3.md
    ├── week4.md
    └── sprint.md
```

## 常见问题

**Q: Skill 没有自动触发怎么办？**
A: 可以手动输入 `学习Day1` 来触发 Skill。

**Q: 如何重置学习进度？**
A: 删除 `data/progress.json` 文件即可重新开始。

**Q: 学习记录保存在哪里？**
A: 每日记录保存在 `learning-records/day{N}.md`，练习结果在 `data/quiz_results/`。
