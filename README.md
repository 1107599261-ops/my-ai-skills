# My AI Skills

个人 AI 技能库，收录用于设计、需求分析和软件测试的工作方法。

[![Codex 快捷安装](https://img.shields.io/badge/Codex-快捷安装-13795B?style=for-the-badge)](#快捷安装) [![查看 Skill](https://img.shields.io/badge/poteto--workflow-v1.1-334155?style=for-the-badge)](skills/poteto-workflow/SKILL.md)

## 快捷安装

**方式一 · 直接发给 Codex**　复制下面这句话到 Codex 对话框。

```text
请从 https://github.com/1107599261-ops/my-ai-skills 安装 skills/poteto-workflow 到我的个人技能目录，并验证技能名称和安装路径。
```

**方式二 · 在 Mac 终端安装**　已安装 Node.js 和 Git 时，复制并运行以下命令，按提示确认。它只选择土豆姐工作法，安装范围为当前用户的 Codex。

```sh
npx skills add 1107599261-ops/my-ai-skills --skill poteto-workflow --agent codex --global
```

安装后在 Codex 新对话中输入 `$poteto-workflow`，检查能否选中该技能。若未显示，重启 Codex 后再试。

## [土豆姐工作法 · poteto-workflow](skills/poteto-workflow/SKILL.md)

**V1.1**　每条设计建议都说明改哪里、怎么改，以及怎样检查改动是否符合预期。

根据 [Lauren Tan (@poteto)](https://x.com/poteto) 公开分享的中文整理改编，属于个人实践版本。

根据任务选择复述目标、反向采访、挑战上限、补齐术语、实证验收和预防复发中的一种或多种方法。需求明确时直接执行。

### 使用方法

在支持 Skill 的客户端中导入 `skills/poteto-workflow` 整个目录，保留其中的 `SKILL.md`。在 Codex 中安装后，可以这样调用：

- **设计反馈**　`$poteto-workflow 这个字标要有水的起伏感，保留现有字形结构。请把这个感觉转成设计师能执行的修改建议。`
- **需求访谈**　`$poteto-workflow 我想做一个照片迁移工具。每次问我一个关键问题，最后整理成验收清单。`
- **回归测试**　`$poteto-workflow 测试报告的截图又错位了。请复现问题、定位根因，并给出修复前后的验证结果。`

实际验证需要对应的环境和素材。缺少运行条件时，区分已观察到的现象与待验证的推断。
