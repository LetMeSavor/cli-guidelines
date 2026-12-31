# 附录 B 技术栈

- 本附录是通用规范的一部分，版本以 `spec.md` 为准
- 状态：正式

本附录说明各语言、各参数解析库在哪些地方默认不符合通用规范，以及怎么调整。只解释，不与正文冲突（GEN-9）。规则前缀为 STK。各库的默认行为可能随版本变化，工具规范里必须写明所用的库和版本。

## B.0 共同规则
- **STK-1 应当** 有成熟的参数解析库时使用库，不手写解析；没有合适的库（例如 Shell 脚本、批处理）时，手写解析必须逐条满足第 3 章。
- **STK-2 必须** 采用一个解析库之前，按下表逐项核对它的默认行为，不符合的地方要么改配置，要么自己补上：

| 核对项 | 对应规则 |
|---|---|
| 是否允许长选项缩写 | ARG-11 |
| 是否接受 `-name`、`/x`、`/?` 写法 | ARG-5、ARG-6 |
| 选项能否写在普通参数后面 | ARG-12 |
| `--` 之后是否一律当普通参数 | ARG-13 |
| 带值选项重复出现、值不同时，是否报错（多数库默认“后一个生效”） | ARG-16 |
| 是否支持“可有可无的值”（应当不用） | ARG-10 |
| 版本选项的短写是不是 `-V`，而不是 `-v` | OPT-2 |
| 用法错误的退出码是不是 2 | ERR-1 |
| 用法错误时输出的是不是两行，而不是整段帮助 | HLP-7 |
| 帮助、版本是否写到标准输出 | HLP-2 |
| 帮助是否优先于用法错误 | HLP-1 |
| 是否默认展开 `@文件`（把文件内容当参数） | PRI-1 |

- **STK-3 必须** 第 3 章的测试（ENG-6）覆盖上表每一项，以免升级库之后默认行为悄悄改变。

## B.1 POSIX Shell 和 Bash
- **STK-4 必须** 手写 `while` 加 `case` 的循环解析参数。内置的 `getopts` 只支持短选项；GNU `getopt` 支持长选项，但 macOS 默认没有，不能依赖。
- **STK-5 应当** Bash 脚本开头写 `set -euo pipefail`，让出错的命令立即中止脚本；用到的每个变量都加双引号。
- **STK-6 必须** 用 `trap` 处理 `INT`、`TERM` 和 `EXIT`，完成 SAF-12 的清理和 PLT-19 的退出码。
- **STK-7 必须** 用 ShellCheck 检查，消除全部警告。（依据：ENG-10）
- 判断控制台：`[ -t 1 ]`（标准输出）、`[ -t 2 ]`（标准错误）。

## B.2 Windows 批处理（`.cmd`、`.bat`）
- **STK-8 必须** 开头写 `setlocal EnableExtensions`，结束用 `exit /b 退出码`，不用不带 `/b` 的 `exit`，以免关掉用户的窗口。
- **STK-9 必须** 手写 `shift` 循环解析参数，并注意 `%`、`!`、`^`、`&` 等特殊字符；开启延迟展开（`EnableDelayedExpansion`）时，含 `!` 的参数会被破坏，必须在工具规范里写明对特殊字符的限制。
- **STK-10 应当** 逻辑复杂的程序不用批处理实现，改由批处理只做入口，调用 PowerShell 或编译型程序完成主要工作。

## B.3 PowerShell
- **STK-11 必须** 作为本规范所说的命令行程序时，不用 `param()` 绑定参数，而是自己解析 `$args`。因为 `param()` 用单横线加单词的写法，并且允许参数名缩写，违反 ARG-5 和 ARG-11。
- **STK-12 应当** 开头写 `Set-StrictMode -Version Latest` 和 `$ErrorActionPreference = 'Stop'`。
- **STK-13 必须** 用 PSScriptAnalyzer 检查，消除全部警告。（依据：ENG-10）
- **STK-14 必须** 用 `exit 退出码` 结束，并确认从 `cmd.exe` 调用时退出码能正确传回。
- 判断控制台：`[Console]::IsOutputRedirected`、`[Console]::IsErrorRedirected` 为假时是控制台。

## B.4 Python（`argparse`）
- **STK-15 必须** 创建解析器时设 `allow_abbrev=False`，关闭长选项缩写。（ARG-11）
- **STK-16 必须** 重写解析器的 `error()` 方法：`argparse` 默认输出用法行加错误行，改为 HLP-7 规定的两行，再以退出码 2 结束。
- **STK-17 必须** 不使用 `nargs='?'` 等可有可无的值（ARG-10）；带值选项重复出现时，自己检查值是否相同（ARG-16）。
- **STK-18 必须** 捕获 `KeyboardInterrupt`，按 INT-7 以退出码 130 结束；捕获 `BrokenPipeError`，按 PLT-20 安静结束。
- **STK-19 必须** 打开文本文件时明确写 `encoding="utf-8"`。Python 3.15 起默认使用 UTF-8 模式，但支持更早版本的程序不能依赖这一点。（ENC-1）
- **STK-20 应当** 用 Ruff 检查。
- 判断控制台：`sys.stdout.isatty()`、`sys.stderr.isatty()`。

## B.5 Go
- **STK-21 禁止** 使用标准库的 `flag` 包：它接受 `-name` 写法，而且遇到第一个普通参数就停止解析，违反 ARG-5 和 ARG-12。应当使用 `spf13/pflag`，或基于它的 `spf13/cobra`。
- **STK-22 必须** 使用 cobra 时：它给 `--version` 自动加的短写是 `-v`，必须改为 `-V`（OPT-2）；设 `SilenceUsage`，避免出错时输出整段帮助（HLP-7）；cobra 不决定退出码，必须在 `main` 里区分用法错误（2）和运行时失败（1）。
- **STK-23 应当** 用 `go vet` 和 staticcheck 检查。
- 判断控制台：`golang.org/x/term` 的 `term.IsTerminal`。

## B.6 Rust（`clap`）
- **STK-24 必须** 不开启 `infer_long_args`（默认关闭），以免允许缩写（ARG-11）。`clap` 默认的 `-V`、`-h` 和用法错误退出码 2 都符合本规范。
- **STK-25 应当** 核对 `clap` 的用法错误输出是否满足 HLP-7；不满足的，在工具规范里写明偏离和理由。
- **STK-26 必须** Rust 程序默认忽略 `SIGPIPE`，向已关闭的管道输出时 `println!` 会崩溃。必须处理写入错误，按 PLT-20 安静结束。
- **STK-27 应当** 用 Clippy 检查。
- 判断控制台：标准库的 `std::io::IsTerminal`。

## B.7 Node.js（`util.parseArgs`）
- **STK-28 应当** 使用内置的 `util.parseArgs`，保持 `strict: true`（默认），未知选项会报错；它不支持缩写，符合 ARG-11。
- **STK-29 必须** `parseArgs` 不生成帮助，也不决定退出码：帮助、版本、手册和退出码都要自己实现；带值选项重复出现时，自己按 ARG-16 检查。
- **STK-30 必须** 监听 `process.stdout` 的 `error` 事件，遇到 `EPIPE` 时按 PLT-20 安静结束。
- 判断控制台：`process.stdout.isTTY`、`process.stderr.isTTY`。

## B.8 C# 和 .NET（`System.CommandLine`）
- **STK-31 必须** 去掉默认帮助选项里的 `/?`、`/h` 等斜杠写法和 `-?`，只保留 `-h` 和 `--help`。（ARG-6）
- **STK-32 必须** 关闭默认开启的 `@文件` 展开（响应文件），以免以 `@` 开头的普通参数被当作文件读取。（PRI-1）
- **STK-33 必须** 给版本选项加上 `-V`；核对用法错误的退出码，改为 2。（OPT-2、ERR-1）
- **STK-34 必须** Windows 上把 `Console.OutputEncoding` 设为 UTF-8（PLT-6）；用 `Console.CancelKeyPress` 处理 Ctrl+C（PLT-15）。
- **STK-35 应当** 开启编译器的代码分析，并把警告当作错误。
- 判断控制台：`Console.IsOutputRedirected`、`Console.IsErrorRedirected` 为假时是控制台。
