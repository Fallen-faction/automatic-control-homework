# 自动控制作业助手

一个面向中文自动控制课程的 Codex Skill。它把题面、教师课件、教材例程和本人修订过的作业串进同一套工作流程，覆盖讲题、绘图、分析、Word 排版和提交邮件草拟。

## 使用

把此仓库克隆到自己的 Codex 技能目录，文件夹名保留为 `automatic-control-homework`。例如在 Windows PowerShell 运行：

```powershell
git clone https://github.com/Fallen-faction/automatic-control-homework.git "$env:USERPROFILE/.codex/skills/automatic-control-homework"
```

若已安装同名个人版，先检查现有版本的自定义内容。打开课程资料所在的工作区，在新的 Codex 聊天中按需调用。

- **新做作业**　“用 $automatic-control-homework 完成本次作业，参考我改好的上两次 PDF，生成 Word。”
- **仅修改原稿**　“在指定段落补充闭环零点对超调的分析，红字另存一份 Word。”
- **讲题**　“结合这道题的传递函数和图，解释穿越频率怎么读。”

普通绘图优先使用课程提供的 Automatic Control Theory（2021 版）；MATLAB 作业使用 MATLAB。课程软件、教材、课件和个人作业由使用者在本地提供。Word、MathType 和 MATLAB 的实机操作依赖本机安装及工具权限。完整流程见 [SKILL.md](SKILL.md)。

## 许可证

本仓库以 [MIT License](LICENSE) 发布。
