# lei-skills

个人日常工作中沉淀下来的辅助型 skills 与 steering 规范集合。

这里收录的不是通用框架，而是我在实际使用 AI 编码助手（主要是 Kiro）过程中，
针对遇到的真实问题、踩过的坑、反复出现的场景，逐步提炼出的行为约定与工作流。
每一份都来自具体的一次遭遇或一段重复劳动，目的是让 AI 助手在类似场景下有据可依、行为可预期。

## 这是什么

- **skills**：可被 AI 助手按需加载的能力包，含 `SKILL.md`（符合 Agent Skills 规范）与配套说明。
- **steering**：常驻或按条件注入的规范文件，用于约束 AI 助手在本机 / 本项目中的行为。

两者往往成对出现：steering 是原始规范，skill 是把同一份规范包装成可跨工具复用的形式。

## 目录约定

每个能力独立成一个目录，目录内通常包含：

```
<skill-name>/
    SKILL.md                       # Agent Skills 规范的技能定义（name + description frontmatter）
    <skill-name>-steering.md       # 对应的 Kiro steering 原始规范（可选）
    README.md                      # 该 skill 的使用场景与背景说明
```

## 已收录

| 名称 | 说明 |
|---|---|
| [local-delete-safety](./local-delete-safety/) | 本机删除操作安全规范。约束在本机执行的所有删除操作，防止 AI 助手在清理临时文件时误删。 |

## 使用方式

- 作为 Kiro steering：将对应的 `*-steering.md` 放入项目或全局的 `.kiro/steering/` 目录。
- 作为 Agent Skill：将整个 skill 目录放入支持 Agent Skills 的工具的技能目录（如 `.claude/skills/`）。
- 也可直接阅读，作为团队规范与个人 checklist 参考。

## 说明

这些规范源自个人实践，带有明显的个人环境印记（Windows、PowerShell 5.1、特定盘符布局等）。
复用到其他环境前，请先核对其中的路径、命令与假设是否成立。
