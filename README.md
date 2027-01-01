# 命令行程序通用规范

一份适用于任何平台、任何语言的命令行程序规范：规定参数、帮助、输出、错误、交互、安全、编码和工程上的统一规则，让用户不读源码就能预测程序的行为，也让人和 AI 按同一套规矩编写、审查和测试程序。

## 文件

| 路径 | 内容 |
|---|---|
| `docs/spec.md` | 通用规范正文，第 0 到 14 章 |
| `docs/platforms.md` | 附录 A：各平台（Windows、Unix 类系统）上怎么落地 |
| `docs/stacks.md` | 附录 B：各语言和参数解析库需要调整的默认行为 |
| `docs/decisions.md` | 制定本规范时的决定记录 |
| `templates/tool-spec.md` | 具体工具的规范模板 |
| `skills/spec-first-cli/SKILL.md` | 给 AI 助手用的技能：按本规范编写命令行程序的流程 |
| `docs/skill-usage.md` | `spec-first-cli` 技能的使用记录和待回顾的修订候选 |
| `CHANGELOG.md` | 变更记录 |
| `LICENSE` | 许可证全文（CC BY 4.0） |

正文、两个附录、模板和技能是一个整体，版本号只写在 `docs/spec.md` 里。

## 怎么用

1. 先读 `docs/spec.md` 第 0 章，按程序的规模确定要遵守的范围（GEN-4）。
2. 写新程序时，把 `templates/tool-spec.md` 复制到程序仓库的 `docs/spec.md`，填写工具规范，确认后再写代码（ENG-1）。
3. 实现时，对照附录 A 处理平台差异，对照附录 B 调整参数解析库的默认行为。
4. 按工具规范里的规则编号编写测试（ENG-6）。

## 交给 AI 使用

- 支持技能的 AI 助手：把 `skills/spec-first-cli/` 作为技能导入，并把 `docs/` 和 `templates/` 放进技能的 `references/` 目录。
- 其他 AI：把整个仓库，或者 `SKILL.md` 加上 `docs/` 和 `templates/` 里的文件一起发给它，说明“按 SKILL.md 的流程来做”。

## 规则的写法

- 每条规则都有编号，例如 `ARG-11`，测试、决定记录和工具规范都按编号引用。
- 强度参照 RFC 2119：**必须/禁止**没有例外；**应当/不应**可以不遵守，但要写明理由；**可以**是可选项。

## 依据

POSIX 工具语法约定、GNU 编码规范、clig.dev、RFC 2119、语义化版本、约定式提交、Keep a Changelog、NO_COLOR 约定。

## 许可证

© 2026 LetMeSavor & Grok。

本规范以[知识共享署名 4.0 国际许可协议](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)（CC BY 4.0）发布：可以自由复制、修改和再发布，包括商业用途，只需注明出处。全文见 `LICENSE`。
