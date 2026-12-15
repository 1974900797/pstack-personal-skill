# pstack-personal-skill

从 [cursor/plugins · pstack](https://github.com/cursor/plugins/tree/main/pstack)（poteto 的工程方法论插件，MIT 协议）学习、提炼并个人化改编的 **AI 协作工程技能包**。

## 来源项目确认结论

pstack **是**一个"高质量编码 + 节省 token"双重定位的项目：

| 定位 | 依据（pstack 原文） |
| --- | --- |
| 高质量编码（反 slop） | "pstack helps you write **less, but higher quality code**" —— 目标不是最大化代码行数，恰恰相反 |
| 节省 token | **Guard the Context Window**（上下文窗口有限且不可再生，每个 token 都要挣得自己的位置）、**Laziness Protocol**（最小变更、倾向删除）、**no-prose**（删掉不能被代码/类型/lint 强制的散文规则）、**Build the Lever**（可重跑工具替代手工重复） |

一句话方法论：**数据结构先行、最小变更、产出可重跑工具、用真实产物验证、上下文只装有用的。**

## 包内容

| 文件 | 内容 |
| --- | --- |
| `SKILL.md` | 技能主文件（中文）。装进 Claude Code / Cursor 后每次任务自动生效的核心铁律 |
| `principles.md` | 24 条原则的中文速查卡（按核心/架构/验证/委派/元方法分组），附触发场景 |
| `playbooks.md` | 实战手册。首个 playbook 是本次实战沉淀的《协议组帧器开发法》，后续持续追加 |

## 安装为 Claude Code 个人技能

```bash
# 方式一：作为项目技能
mkdir -p .claude/skills/pstack-personal
cp SKILL.md principles.md playbooks.md .claude/skills/pstack-personal/

# 方式二：作为全局技能（所有项目生效）
mkdir -p ~/.claude/skills/pstack-personal
cp SKILL.md principles.md playbooks.md ~/.claude/skills/pstack-personal/
```

安装后输入 `/pstack-personal` 或直接描述任务，模型会按技能执行。

## 升级机制（不断学习加强）

1. **每次实战后**：若出现新的错误类别/成功模式，把教训回写进 `principles.md`（一行原则）或 `playbooks.md`（一个步骤），这是 pstack 的 **Encode Lessons in Structure** 原则——教训写成结构，不写成聊天记忆。
2. **版本记录**：改动 `SKILL.md` 头部 `version:` 字段并 git commit，形成可回溯的技能演进史。
3. **向源头学习**：定期 diff 上游 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) 的新原则/新 playbook，择优吸收。

## 许可

上游 pstack 为 MIT License，本改编包同样按 MIT 提供。
