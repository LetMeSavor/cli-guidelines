# 变更记录

本文件的格式参照 Keep a Changelog，版本号遵循语义化版本（见 VER 章）。

## [未发布]

### 新增
- `docs/skill-usage.md`：记录 `spec-first-cli` 技能首单（compare-filehash）的使用效果和待回顾的修订候选。

## [1.0.0] - 2026-12-30

### 新增
- 通用规范正文第 0 到 14 章：总则、总原则、命令结构、参数语法、标准选项、帮助手册和版本、输入、输出、错误和退出码、环境变量和配置、交互和无人值守、幂等和安全、编码和换行、版本和兼容性、工程约定。
- 附录 A 平台：Windows 和 Unix 类系统上的落地方式。
- 附录 B 技术栈：Shell、批处理、PowerShell、Python、Go、Rust、Node.js、.NET 的调整要点。
- 工具规范模板 `templates/tool-spec.md`。
- 技能 `skills/spec-first-cli/SKILL.md`：按本规范编写命令行程序的流程。
- 决定记录 `docs/decisions.md`（D1 至 D16）。
- 许可证 `LICENSE`：CC BY 4.0。
- 仓库换行规则 `.gitattributes`。
