# 变更记录

本文件的格式参照 Keep a Changelog，版本号遵循语义化版本（见 VER 章）。

## [1.0.1] - 2027-01-01

### 新增
- `docs/skill-usage.md`：记录 `spec-first-cli` 技能首单（compare-filehash）的使用效果和回顾结果。
- 附录 B.8 新增 STK-36（重复带值选项）、STK-37（不依赖库的默认错误和动作）、STK-38（错误消息语言），并按 `System.CommandLine` 3.0.1 实测补充 STK-31 至 STK-33 的说明。

### 变更
- HLP-4 的选项列表补充按控制台显示宽度对齐（中文等全角字符按两列计算）。
- STK-2 核对表注明带值选项重复出现的默认行为因库而异。
- `skills/spec-first-cli/SKILL.md`：第 2 节补充规范冲突自检，第 3 节要求估算各方案投入，第 5、7 节补充构建顺序和真实控制台验证项，新增第 8 节使用记录。
- 模板里的通用规范依据版本更新为 1.0.1。

### 修复
- 解决 HLP-7 与 IN-3 在“标准输入是控制台且文件为 `-`”时的冲突：HLP-7 的例外补上 IN-3 规定的情况。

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
