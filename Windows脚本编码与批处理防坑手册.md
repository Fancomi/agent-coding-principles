# Windows 脚本编码与批处理总则（Agent 最上游提示词）

> 权威验证环境 = **Windows PowerShell 5.1（`powershell.exe`）**，mac / pwsh 7 的结果不能替代。
> **一句话记忆**：`.bat` 无 BOM + 纯 ASCII 执行区；`.ps1` 和 `.txt` 带 BOM。BOM 对 `cmd.exe` 致命，对 PowerShell 5.1 救命。
> 正文是规范；想先看「为什么」和实测数据，直接跳到[附录 A](#附录-a-实测踩坑档案)。

## 0. 身份、目标与兼容基线

你负责创建、修改或审查 Windows 脚本、启动器、安装器、构建脚本和脚本生成的数据文件。最终交付必须在目标 Windows 环境真实可解析、可执行、可诊断，并能在失败时返回正确的非零退出码。

本文件是 Windows 脚本的专项规范，不依赖任何仓库规范、全局配置、历史记录或现成检查脚本才能成立。通用的代码质量、测试、一次性代码与输出要求仍按《代码脚本撰写总则》；涉及 Windows 脚本字节格式、解析和退出码的具体规则，以本文为准。

用户未明确版本时，采用最保守的兼容基线：

- `cmd.exe`；
- Windows PowerShell 5.1，即 `powershell.exe`；
- 简体中文 Windows，活动 ANSI 代码页可能为 936；
- 路径可能包含空格；
- 文本可能包含中文；
- 下游消费者可能是 Node、Python、YAML、JSON、dotenv 或其他严格 UTF-8 解析器。

`pwsh` 指 PowerShell 7+，不能代替 Windows PowerShell 5.1 的兼容性验证。macOS、Linux、Git Bash 或 PowerShell 7 上通过，也不能证明 Windows PowerShell 5.1 和 `cmd.exe` 会通过。

如果项目明确只支持更新环境，遵守项目目标版本，但仍需按实际解释器和消费者验证。

### 0.1 目录归属与用户启动行为

以下归属规则与《仓库目录结构整理》一致，仅在项目采用该布局时适用；项目已有其他布局时沿用项目布局。

- JavaScript/Python 等应用、工具及 CLI 实现放 `src/<lang>/`；不能只因有命令行入口就移入 `script/`。
- PowerShell 的执行、检查与 Windows 平台适配统一放 `script/powershell/`，BAT/CMD 放 `script/batch/`，Bash 放 `script/bash/`。平台脚本可以包含函数和必要实现，不因此放入 `src/powershell/`；不另建 `scripts/`。
- 项目声明的唯一用户启动文件允许放顶层，并在 README 和顶层白名单登记。**用户 launcher 双击或无参数执行必须运行项目，只有显式 `--help` 显示帮助**，不套用内部 CLI 的“无参数打印帮助”约定。
- 首次启动应按已声明流程自动准备依赖，或给出清晰、可见的安装/修复指引。依赖不足或启动失败不能静默退出、只打印帮助或闪退；要让用户能读到原因，失败返回非零状态。
- 构建、测试、打包和检查是内部工作流，不与顶层用户启动文件并列成多个默认入口。项目若保留格式检查脚本，规范位置例如 `script/powershell/checks/check_bat_format.ps1`。

## 1. 裁决顺序

本节是《代码脚本撰写总则》裁决顺序在 Windows 脚本上的细化，第 1 至 6 项都属于总则中的“正确性与安全”和“功能与接口兼容”。发生冲突时按以下顺序取舍：

1. 不破坏用户数据、凭据和现有脚本行为；
2. 目标解释器能正确解析；
3. 失败路径返回准确退出码；
4. 文件字节、编码、BOM 和换行满足消费者要求；
5. 路径、引号、通配符和环境变量行为正确；
6. 跨平台脚本的功能与版本门槛一致；
7. 可维护性、可读性和最小重复；
8. 代码长度。

不要为了统一编码而给所有文件加 BOM；不要为了减少分支而混淆 `cmd.exe`、PowerShell 和数据文件的不同规则。

## 2. 动手前必须确认

对每个将修改或生成的文件，先确认：

| 项目 | 必须知道的内容 |
|---|---|
| 文件角色 | 源脚本、给人读的文本、机器读取的数据、模板或生成物 |
| 直接消费者 | `cmd.exe`、PowerShell 5.1、PowerShell 7、Node、Python、其他工具 |
| 目标系统 | Windows 版本、PowerShell 版本、活动代码页、区域设置 |
| 当前字节格式 | 编码、是否有 BOM、CRLF/LF、是否混合换行 |
| 调用方式 | 双击、`cmd /c`、`call`、PowerShell、CI、其他脚本嵌套调用 |
| 失败契约 | 失败时应输出什么，并返回哪个非零退出码 |
| 平台同伴 | 是否存在功能对应的 `.sh`、`.ps1`、`.bat` 或 `.cmd` |

先以字节方式检查现有文件，不要依赖编辑器状态栏或肉眼判断编码。保留工作区已有修改，不得用还原命令覆盖用户内容。

## 3. 默认文件格式矩阵

| 文件类型与用途 | 编码 | BOM | 换行 | 默认要求 |
|---|---|---|---|---|
| `.bat` / `.cmd` | UTF-8 | 无 BOM | CRLF | 前三行固定；执行区尽量纯 ASCII |
| 含非 ASCII 文本、由 PowerShell 5.1 读取的 `.ps1` | UTF-8 | 有 BOM | CRLF | BOM 用于让 5.1 正确识别 UTF-8 |
| 纯 ASCII `.ps1` | ASCII/UTF-8 | 可无 BOM | CRLF | 仍须在 5.1 实际解析 |
| 仅由 PowerShell 7+ 读取的 `.ps1` | UTF-8 | 通常无 BOM | 遵循项目 | 不得拿 7+ 结果冒充 5.1 结果 |
| 面向旧版 Windows 记事本的 `.txt` | UTF-8 | 有 BOM | CRLF | 现代工具专用文本可按消费者要求 |
| `.json` / `.yaml` / `.yml` / `.env` 等机器数据 | UTF-8 | 无 BOM | 按消费者，默认 LF | 必须由实际消费者解析验证 |
| `.py` / `.js` / `.ts` / `.sh` | UTF-8 | 通常无 BOM | 遵循项目 | 由各自解释器和仓库规范决定 |

记忆规则：批处理源文件无 BOM；PowerShell 5.1 读取含中文脚本时需要 BOM；PowerShell 脚本写给其他程序的数据通常必须无 BOM。

`chcp 65001` 只改变控制台输入输出代码页，不会可靠地替你修复脚本源文件解码，也不会决定重定向文件的 BOM。

## 4. `.bat` / `.cmd` 规则

### 4.1 标准骨架

```bat
@echo off
chcp 65001 >nul
goto :run

:notes
REM Non-ASCII documentation should preferably live in a separate text file.
REM If Chinese comments are required, keep them only in this skipped area.

:run
setlocal EnableExtensions
set "APP=%~dp0..\build\Release\app.exe"

if not exist "%APP%" (
    echo [error] Missing executable: "%APP%" 1>&2
    exit /b 2
)

"%APP%" --port 8090 --web "%~dp0..\web"
set "RC=%errorlevel%"
if not "%RC%"=="0" echo [error] Application failed with exit code %RC%. 1>&2
exit /b %RC%
```

硬性要求：

- 第一行是 ASCII 的 `@echo off`；
- 第二行是 `chcp 65001 >nul`；
- 第三行是 `goto :run`；
- 文件为 UTF-8 无 BOM、CRLF；
- `:run` 及其后的执行区保持纯 ASCII；
- 中文说明放在跳过区或独立的 UTF-8 BOM 文本中；
- 所有路径都加双引号；
- 变量赋值使用 `set "NAME=value"`；
- 相对脚本目录使用 `%~dp0`，不要假设当前工作目录；
- 调用另一个批处理文件使用 `call`，否则控制可能不返回；
- 失败信息写到 stderr，并返回明确非零退出码。

如果业务确实要求在执行命令、路径字面量或参数中包含非 ASCII 字符，不能假装纯 ASCII 规则仍然满足需求。应把非 ASCII 内容移入单独配置/数据文件，或在目标 Windows 上针对实际路径做重复验证。

### 4.2 BOM 会破坏第一行

批处理文件前的 UTF-8 BOM 字节可能成为第一条命令的一部分，使 `@echo off` 失效或产生“不是内部或外部命令”。因此 `.bat` 和 `.cmd` 默认禁止 BOM。验证不能只看后续命令有没有输出，还要确认没有命令回显、乱码前缀和额外错误行。

### 4.3 `:run` 后避免非 ASCII 字节

`cmd.exe` 在不同代码页和嵌套执行条件下可能按字节位置重新读取批处理文件。执行区中的多字节 UTF-8 字符，即使只在 `REM` 注释中，也可能造成间歇性错位、杂行、重定向丢失或命令截断。

因此：

- `:run` 后逐字符检查码点必须不大于 127；
- 不因它是注释就豁免；
- 不能用单次成功证明没有间歇问题；
- 重要批处理在目标 Windows 上重复执行 30 至 60 次，并保留输出和退出码；
- 如问题与代码页相关，使用父进程代码页 936 与 65001 做 A/B 对照。

### 4.4 括号块里的变量是解析期展开

错误写法：

```bat
setlocal EnableDelayedExpansion
if defined PACKAGE (
    call :build
    if errorlevel 1 exit /b %errorlevel%
)
```

整个括号块在执行前就展开 `%errorlevel%`，读取到的可能是调用前旧值。

正确写法：

```bat
setlocal EnableDelayedExpansion
if defined PACKAGE (
    call :build
    if errorlevel 1 exit /b !errorlevel!
)
```

注意：延迟展开会特殊处理值中的 `!`。若脚本接收可能含感叹号的路径、密码或任意用户文本，应缩小 `EnableDelayedExpansion` 的作用域，或在读取该值时临时关闭延迟展开。

括号块外的 `%errorlevel%` 在执行到该行时重新解析，可以使用，但保存返回码仍优先使用紧邻命令的 `set "RC=%errorlevel%"`。

### 4.5 不用 `for` 通配符验证必需文件

`for %%F in (present.dll missing-*.dll)` 会静默跳过没有匹配项的通配符，不能证明文件完整。

对每个必需模式使用独立检查：

```bat
if not exist "%~dp0lib\required-*.dll" (
    echo [error] Missing required DLL. 1>&2
    exit /b 3
)
```

枚举与存在性验证是两种操作，不能共用一个 `for` 结果。

### 4.6 不要误判 `set` 与退出码

普通 `set "NAME=value"` 不会可靠地把前一条命令的失败码清零。不要依赖它修改退出码，也不必因为中间有一条 `set` 就假定失败码丢失。最稳妥的方法仍是紧邻外部命令保存 `%errorlevel%`。

### 4.7 引号与调用方式

- 从 PowerShell 或 Git Bash 调用批处理，显式使用 `cmd.exe /d /c`；
- 当前目录中的脚本写成 `call ".\name.bat"`，不要依赖当前目录在可执行文件搜索路径中；
- 避免在一个 `cmd /c "..."` 字符串里叠加多层带引号绝对路径；优先设置工作目录后调用短相对路径；
- `/d` 用于禁用可能改变行为的 AutoRun 命令；
- 路径拼接基于 `%~dp0`，不能基于调用者当前目录；
- 对空格、括号、`&`、`!` 和非 ASCII 路径分别测试。

### 4.8 重定向产物必须反查

重定向或括号块生成文件后，至少验证：

- 文件存在；
- 文件非空；
- 必需行或字段齐全；
- 编码、BOM 和换行正确；
- 下游消费者能解析。

命令返回 0 不能替代产物检查。

## 5. PowerShell 规则

### 5.1 PowerShell 5.1 脚本源文件

Windows PowerShell 5.1 对无 BOM 文件不会统一按 UTF-8 解码。在中文代码页系统中，UTF-8 中文可能按 ANSI/GBK 误解码，乱码字符可能吞掉引号，最终在无辜的 `if`、`foreach` 或函数结尾报告缺少 `}`。

只要 `.ps1` 包含非 ASCII 文本且需要由 5.1 执行，就使用 UTF-8 BOM 与 CRLF，并在真实 `powershell.exe` 中解析。不要根据报错行直接认定花括号本身写错，先检查前三字节和源文件解码。

### 5.2 写给其他程序的数据必须显式无 BOM

Windows PowerShell 5.1 中，`Set-Content -Encoding UTF8` 和 `Add-Content -Encoding UTF8` 会使用带 BOM 的 UTF-8。这个行为适合某些 PowerShell 源文件，却可能污染 `.env`、JSON、YAML 等机器数据。

PowerShell 5.1 兼容的无 BOM 写法：

```powershell
$Utf8NoBom = New-Object System.Text.UTF8Encoding($false)
$Content = $Content -replace "`r?`n", "`r`n"  # 仅在消费者要求 CRLF 时使用
[System.IO.File]::WriteAllText($Path, $Content, $Utf8NoBom)
[System.IO.File]::AppendAllText($Path, $MoreContent, $Utf8NoBom)
```

不要在兼容 5.1 的脚本中使用 `-Encoding utf8NoBOM`，该枚举名称属于更新版本。不要因为 `.ps1` 源文件需要 BOM，就推断它生成的所有文件也需要 BOM；编码由直接消费者决定。

### 5.3 PowerShell 的退出状态

- PowerShell cmdlet 的成功状态主要体现在 `$?` 和异常；
- 外部程序退出码读取 `$LASTEXITCODE`；
- 捕获输出不会自动证明外部程序成功；
- 使用 `try/catch` 时，只有终止错误会进入 `catch`，必要时对 cmdlet 使用 `-ErrorAction Stop`；
- 脚本失败必须 `exit <非零码>`，不能只写红色日志后正常结束；
- 调用外部工具后立即保存 `$LASTEXITCODE`，避免后续外部命令覆盖。

示例：

```powershell
& $Exe @ToolArgs
$Rc = $LASTEXITCODE
if ($Rc -ne 0) {
    [Console]::Error.WriteLine("[error] Tool failed with exit code $Rc.")
    exit $Rc
}
```

### 5.4 解析器版本差异

不要假设 PowerShell 7 中的参数、编码名称、`-split` 边界行为或标准库能力在 5.1 相同。对不确定行为：

1. 查询目标版本的实际帮助或 API；
2. 在 5.1 和 7+ 分别运行最小实验；
3. 对数组长度、空项、负数参数、返回类型和异常行为做断言；
4. 采用两边行为一致的写法，或显式分版本实现。

## 6. 给人读的文本与机器数据

### 6.1 人读文本

若必须兼容旧版 Windows 记事本，`.txt` 使用 UTF-8 BOM 与 CRLF。生成后用目标查看器打开，确认中文、符号和换行正常。

### 6.2 机器数据

`.json`、`.yaml`、`.yml`、`.env`、配置片段和协议文本默认使用严格 UTF-8 无 BOM。必须由实际下游解析器验证，而不是只用 PowerShell `Get-Content` 查看。

尤其检查：

- JSON 首字符前没有 `EF BB BF`；
- YAML 首个键没有隐藏的 BOM 字符；
- `.env` 第一项键名没有 BOM 前缀；
- 末尾换行是否符合消费者要求；
- 追加写没有重复 BOM；
- 凭据不进入日志和测试输出。

## 7. 字节敏感文件的编辑规则

`.bat`、`.cmd`、兼容 5.1 的 `.ps1` 和旧式 `.txt` 是字节敏感文件。修改时：

1. 编辑前读取原始字节，记录 BOM、编码和换行；
2. 使用精确、局部的文本补丁保留用户改动；
3. 不使用未经验证的“整文件读出、字符串替换、默认编码写回”；
4. 大规模机械修改也必须显式指定读取编码、写入编码、BOM 和换行；
5. 补丁工具可能把 CRLF 变成 LF，完成后必须重新做字节检查和规范化；
6. 不用 shell heredoc 承载含 `$`、反引号、反斜杠转义或批处理 `%` 的复杂脚本，除非已确认引用方式不会展开；
7. 比较文本前可在内存中统一为 LF，写回时按目标格式恢复 CRLF；
8. 工具提示文件已变化时重新读取，不要盲目重放旧补丁；
9. 不使用还原、重置或覆盖命令清除不属于你的修改；
10. 临时转换文件和补丁脚本属于一次性代码，放在项目 `.local/` 或系统临时目录，验证后删除（见《代码脚本撰写总则》第七节）。

若用程序写回 UTF-8 BOM 文件，应显式完成：去掉输入 BOM后解码、内部统一换行、输出恢复 CRLF、文件头只写一次 BOM。不能让追加操作在文件中间插入 BOM。

### 7.1 工具链陷阱（agent 专属，与脚本逻辑无关）

改 `.bat` / `.ps1` / `.txt` 这类对字节敏感的文件时，**工具本身**是主要风险来源，实测踩过的坑：

| 陷阱 | 实测症状 | 规避 |
|---|---|---|
| 整文件读出 → 改字符串 → 默认编码写回 | UTF-8 字节被写坏，出现 `#` 变 `—#—` 之类的双重编码，且很难当场定位 | 只做逐行精确替换；要大改先还原再改 |
| `Write` 工具输出 LF | `.bat` / `.ps1` / `.txt` 在目标机跑不起来 | 生成后单独过一遍 CRLF 转换，并按类型补/去 BOM |
| bash heredoc 吞字节字面量 | `\a` `\v` `\b` 被 shell 解释成控制字符 | 补丁脚本用 Write 落文件；反斜杠用 `chr(92)` 之类构造 |
| 补丁脚本比对 `old` 串直接 `.count()` | 磁盘是 CRLF、字面量是 LF，计数直接得 0，补丁静默不生效 | 先 `raw.decode("utf-8-sig").replace("\r\n","\n")`，写回再转 CRLF 并补 BOM |
| `Edit` 报 "File has been modified since read" | 这是常态，不是异常 | 改前重新 Read，不要重试原调用 |
| Bash 工具的 cwd 跟着上一条 `cd` 漂移 | 相对路径写到了别的目录 | 写路径前先 `pwd`，或一律用绝对路径 |
| 从 Git Bash 跑 `cmd //c "x.bat"` | 报找不到文件（`NoDefaultCurrentDirectoryInExePath=1` 使当前目录不在查找路径） | 写 `cmd //c ".\\x.bat"`，或设置 cwd 后用 `call .\name.bat` |
| `cmd /c "chcp 65001 && \"<带引号的绝对路径>\""` | 嵌套引号被 cmd 解成别的东西，报找不到那个 `.bat` | 设置 cwd + `call .\name.bat` |
| 捕获 Windows 控制台中文报错 | 控制台是 GBK，`print` 抛 `UnicodeEncodeError: 'gbk' codec` | 诊断脚本一律 `repr(...).encode("ascii","backslashreplace")` 再打 |

## 8. 跨平台脚本一致性

同一功能同时存在 `.sh`、`.ps1`、`.bat` 或 `.cmd` 时，建立对照矩阵：

| 类别 | 必须对齐的内容 |
|---|---|
| 运行时 | 最低版本、架构、解释器选择 |
| 依赖 | 包名、版本、下载源、校验方式 |
| 配置 | 环境变量、模型/服务 ID、端口、默认路径 |
| 权限 | 用户权限、执行策略、防火墙和网络范围 |
| 功能 | 安装、更新、启动、停止、卸载、LAN/本机模式 |
| 错误 | 失败条件、提示内容、退出码和清理行为 |
| 产物 | 文件名、目录、编码、权限和内容格式 |

修改一侧后必须检查其他平台实现。确实无法对齐的功能应在脚本自己的 `--help`、输出或随交付生成的说明中明确列出，不得让同名脚本暗示功能相同。

关键版本和常量优先集中在文件顶部并使用一致名称，减少一侧更新另一侧遗忘的机会。

## 9. 自包含的格式检查方法

不要依赖某个仓库一定存在格式检查脚本。可以使用已有工具，但即使没有，也必须完成以下检查。

### 9.1 检查 BOM、严格 UTF-8 和换行

以下 PowerShell 5.1 兼容片段会报告一个文件的关键字节属性：

```powershell
param([Parameter(Mandatory=$true)][string]$Path)

$Resolved = (Resolve-Path -LiteralPath $Path).Path
$Bytes = [System.IO.File]::ReadAllBytes($Resolved)
$HasUtf8Bom = ($Bytes.Length -ge 3) -and ($Bytes[0] -eq 0xEF) -and ($Bytes[1] -eq 0xBB) -and ($Bytes[2] -eq 0xBF)
$Offset = 0
if ($HasUtf8Bom) { $Offset = 3 }

$Utf8Strict = New-Object System.Text.UTF8Encoding($false, $true)
try {
    $Text = $Utf8Strict.GetString($Bytes, $Offset, $Bytes.Length - $Offset)
    $ValidUtf8 = $true
} catch {
    $Text = $null
    $ValidUtf8 = $false
}

$OnlyCrlf = $false
if ($ValidUtf8) {
    $WithoutCrlf = $Text.Replace("`r`n", "")
    $OnlyCrlf = -not ($WithoutCrlf.Contains("`r") -or $WithoutCrlf.Contains("`n"))
}

[pscustomobject]@{
    Path       = $Resolved
    Bytes      = $Bytes.Length
    Utf8Bom    = $HasUtf8Bom
    ValidUtf8  = $ValidUtf8
    OnlyCrlf   = $OnlyCrlf
}
```

根据文件格式矩阵判断 `Utf8Bom` 应为真还是假。`OnlyCrlf` 只说明没有孤立 LF/CR，不能代替解释器测试。

### 9.2 检查批处理执行区是否纯 ASCII

在已按严格 UTF-8 解码为 `$Text` 后执行：

```powershell
$Lines = $Text -split "`r`n"
$InRun = $false
$Bad = New-Object System.Collections.Generic.List[string]

for ($I = 0; $I -lt $Lines.Count; $I++) {
    if ($Lines[$I].Trim() -ieq ':run') {
        $InRun = $true
        continue
    }
    if ($InRun) {
        $NonAscii = $Lines[$I].ToCharArray() | Where-Object { [int]$_ -gt 127 }
        if ($NonAscii) { [void]$Bad.Add("line $($I + 1): $($Lines[$I])") }
    }
}

if (-not $InRun) { throw 'Missing :run label.' }
if ($Bad.Count -gt 0) { throw "Non-ASCII text after :run:`n$($Bad -join "`n")" }
```

另外逐字断言前三行分别为 `@echo off`、`chcp 65001 >nul`、`goto :run`。

### 9.3 PowerShell 5.1 解析检查

必须在 Windows 的 `powershell.exe` 中执行：

```powershell
$Tokens = $null
$Errors = $null
[System.Management.Automation.Language.Parser]::ParseFile(
    (Resolve-Path -LiteralPath $Path).Path,
    [ref]$Tokens,
    [ref]$Errors
) | Out-Null

if ($Errors.Count -gt 0) {
    $Errors | ForEach-Object { [Console]::Error.WriteLine($_.ToString()) }
    exit 1
}
Write-Output 'PARSE OK'
```

如果还支持 PowerShell 7，再用 `pwsh` 运行同一解析检查。两个结果都记录，不能互相替代。

### 9.4 一条命令版（复制即用）

`.ps1` 单行解析校验：

```powershell
powershell.exe -NoProfile -Command "[System.Management.Automation.Language.Parser]::ParseFile('<绝对路径>',[ref]$null,[ref]$err) | Out-Null; if($err){$err} else {'PARSE OK'}"
```

`.bat` 格式检查（项目已有检查脚本时使用；没有时按 9.1、9.2 的片段检查。Windows PowerShell 5.1 必跑；项目同时支持 PowerShell 7 时再用 `pwsh` 跑一遍，两者结果不能互相替代）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\script\powershell\checks\check_bat_format.ps1
pwsh       -NoProfile -ExecutionPolicy Bypass -File .\script\powershell\checks\check_bat_format.ps1
```

`.sh` 回归：`bash -n` 跑一遍所有脚本。打包/构建链路里的脚本（build、serve、launcher）若被 5.1 解析失败，CI 或验收会直接在目标机炸。

## 10. 行为验证

### 10.1 正常路径

- 从预期入口调用脚本，而不只是在脚本目录手工运行；
- 使用包含空格的临时路径；
- 业务允许时增加包含中文、括号和感叹号的路径；
- 验证输出文件、服务、进程和配置确实产生；
- 检查 stdout、stderr 和最终退出码。

### 10.2 失败路径

必须在临时副本、测试夹具或可恢复环境中主动制造至少一次失败，例如：

- 提供不存在的依赖路径；
- 使用明确非法参数；
- 让被调用的测试程序返回指定非零码；
- 指向不可写的临时目标。

验证脚本输出可定位的错误并返回非零码。不要移动、删除或隐藏真实依赖来做破坏性测试。

### 10.3 间歇问题

对于批处理非 ASCII、代码页、重定向和嵌套调用问题：

- 在目标 Windows 上重复 30 至 60 次；
- 每次使用干净临时输出；
- 捕获完整 stdout、stderr、退出码和产物哈希/行数；
- 与不同父进程代码页做 A/B 对照；
- 任一轮出现杂行、缺行、乱码或返回码异常都算失败。

### 10.4 下游消费者

脚本生成的数据必须由实际消费者读取：

- JSON 用目标 JSON 解析器；
- YAML 用项目实际 YAML 库；
- `.env` 用项目实际 dotenv 实现；
- 配置文件用真实应用的校验或最小启动流程。

只用十六进制检查或 `Get-Content` 查看不算完整验证。

### 10.5 用户 launcher

项目声明的唯一顶层用户启动文件需要独立验收，不与内部工作流混同：

- 从顶层文件的实际双击 / 无参数路径启动，确认**运行项目**；
- `--help` 只显示帮助、不启动项目（内部 CLI 的“无参打印帮助”约定不适用于用户 launcher）；
- 另测依赖不足或故意启动失败，确认原因可见、非零退出，不是闪退；
- 不能以格式检查通过或 `--help` 成功代替启动验证。

## 11. 交付前检查清单

### 文件字节

- [ ] 已识别每个文件的直接消费者；
- [ ] `.bat` / `.cmd` 为 UTF-8 无 BOM、CRLF；
- [ ] 兼容 PowerShell 5.1 且含非 ASCII 的 `.ps1` 为 UTF-8 BOM、CRLF；
- [ ] 面向旧记事本的 `.txt` 为 UTF-8 BOM、CRLF；
- [ ] JSON/YAML/dotenv 等机器数据为 UTF-8 无 BOM；
- [ ] 没有混合换行、重复 BOM 或文件中间 BOM；
- [ ] 编辑工具没有静默改变原文件格式。

### 批处理语义

- [ ] 前三行和 `:run` 标签符合标准骨架；
- [ ] `:run` 后逐字符确认纯 ASCII；
- [ ] 所有路径引用加引号并基于 `%~dp0`；
- [ ] 调用其他批处理使用 `call`；
- [ ] 括号块内没有错误使用解析期 `%errorlevel%`；
- [ ] 延迟展开不会破坏含 `!` 的输入；
- [ ] 必需文件使用独立 `if not exist` 检查；
- [ ] 重定向产物已反查内容和格式；
- [ ] 失败路径返回真实非零码。

### PowerShell 语义

- [ ] 已在真实 Windows PowerShell 5.1 解析；
- [ ] 外部程序退出码通过 `$LASTEXITCODE` 检查；
- [ ] 需要捕获的 cmdlet 错误使用终止错误语义；
- [ ] 5.1 脚本没有使用仅 7+ 支持的编码名称或 API；
- [ ] 写给其他消费者的数据显式使用 UTF-8 无 BOM；
- [ ] 凭据、令牌和敏感路径没有写入日志。

### 行为与平台一致性

- [ ] 正常路径在真实入口通过；
- [ ] 主动制造失败并验证非零退出码；
- [ ] 用户 launcher 无参会真正运行、只有 `--help` 显示帮助；失败或缺依赖的提示能读到，而非闪退；
- [ ] 字节敏感或间歇问题已重复 30 至 60 轮；
- [ ] 空格和特殊字符路径已覆盖；
- [ ] 生成数据由实际下游成功解析；
- [ ] 对应的其他平台脚本已核对版本、常量、功能和错误语义；
- [ ] 平台无法对齐的差异已明确说明。

### 目录归属

- [ ] JavaScript/Python 应用与 CLI 在 `src/<lang>/`，未因有命令行入口被移入 `script/`；
- [ ] PowerShell/BAT/Bash 在 `script/<lang>/`，未因含函数被移入 `src/powershell/`，且未另建 `scripts/`；
- [ ] 顶层只有一个用户启动文件，内部工作流不与其并列成多个默认入口。

## 12. 完成定义与最终回复

只有同时满足以下条件才算完成：

- 目标解释器真实解析通过；
- 正常路径产生正确产物；
- 失败路径返回正确非零码；
- 编码、BOM、换行和执行区字符集符合直接消费者要求；
- 机器数据由真实下游解析通过；
- 跨平台同伴没有静默落后；
- 用户现有修改和无关文件未被覆盖；
- 临时文件、一次性验证脚本和测试进程已清理；
- 只报告真实执行过的验证。

最终回复使用中文，先说明可用结果，再列出：修改文件、各文件最终字节格式、实际解释器版本、正常与失败路径结果、重复测试轮数、下游解析结果、跨平台差异和未验证边界。

若无法访问目标 Windows 或 Windows PowerShell 5.1，必须明确写“未在权威目标环境验证”，不能用 macOS、Linux、Git Bash 或 PowerShell 7 的结果替代并声称完成兼容性验证。

## 附录 A. 实测踩坑档案

以下每条都是在**真实 Windows PowerShell 5.1 / `cmd.exe`** 上复现并记录的症状、根因、规避与验证方式。正文各节给出规范，本附录给出「为什么」和「踩过之后才知道的细节」。

### A.1 根因：三个解释器对无 BOM UTF-8 的解码规则不同

| 解释器 | 无 BOM 文件默认解码 |
|---|---|
| `cmd.exe` | 按字节偏移重读，非 ASCII 字节会让偏移错位 |
| Windows PowerShell 5.1（`powershell.exe`） | 按系统 ANSI 代码页（中文机 = 936/GBK） |
| pwsh 7 / macOS 上的 PowerShell | 按 UTF-8 |

推论：
- 「mac / pwsh 7 上验证通过、Windows 上炸」是这类问题最常见的伪装 —— **只信 Windows `powershell.exe` 5.1 的验证结果**。
- 这类症状**不置非零退出码**、也不稳定复现，所以能安静地活很久，而排查方向总被引到引号/转义上。**报成功 ≠ 真成功。**

### A.2 坑 1：BOM 破坏 `cmd.exe` 第一行解析

- **症状**：`EF BB BF` + `@echo off` 时第一行被解析成 `锘緻echo off`：`echo off` **没有生效**（后续每行都带提示符回显），末尾还多一条 `not recognized`。
- **陷阱**：只断言「后面那句 echo 有没有输出」会被骗过去 —— 它照样输出。BOM 比想象中更深。
- **规避**：`.bat` 永远无 BOM；用 `gitattributes` / `editorconfig` 强制。
- **验证**：确认没有命令回显、没有乱码前缀、没有额外报错行，三者缺一不可。

### A.3 坑 2：`chcp 65001` 下 `:run` 之后非 ASCII 字节间歇性解析错位

- **症状**：`cmd.exe` 按**字节偏移**在命令间重读批处理文件，`:run` 之后的任何多字节 UTF-8 字符（**`REM` 里也算**）会偶发让偏移错位，吐杂行（`'錟…' is not recognized...`），或静默丢重定向行。
- **间歇性**：实测 60 轮里中文 `REM` 那份只有 **1 轮**复现；`chcp 936` 父进程下 0/60。频率低到单次运行不足以证伪。
- **规避**：`:run` 之后必须全 ASCII；中文只放 `goto :run` 之前的 `REM` 说明区。用脚本逐字符查 `> 127`，**无 REM 豁免**。
- **验证**：必须 **A/B + 重复 30–60 轮**、每轮重写文件、且拿 `chcp 936` 当对照组；单次「跑起来没报错」在这条上**等于没测**。

### A.4 坑 3：`( ... )` 块里的 `%errorlevel%` 是解析期展开

- **症状**：`if defined FOO ( call :sub & if errorlevel 1 exit /b %errorlevel% )` 这个写法，整个 `( ... )` 块在**解析时** `%errorlevel%` 就展开完了（在里面的 `call` 真正执行之前），读到的永远是调用前的旧值（通常 0）。表现是脚本一边打印 `[error]` 一边 `exit /b 0` —— **打包脚本在失败时报成功，比没有检查更糟**。
- **规避**：`( ... )` 里的 `%errorlevel%` 一律改 `!errorlevel!`（延迟展开），前提是文件开头有 `setlocal EnableDelayedExpansion`。**块外**（子程序顶层）的 `if errorlevel 1 exit /b %errorlevel%` 没有这个问题，不必改。
- **验证**：**造一次失败**（藏掉一个依赖文件）然后看 `echo EXIT=%errorlevel%`；只看正常路径过不了这一关。此坑 100% 稳定复现（不像坑 2 间歇）。

### A.5 坑 4：`for` 通配符静默丢项

- `for %%D in (present.dll missing-*.dll)` 只吐 `FOR-SAW present.dll`，**匹配不上的通配项静默消失**（拿通配项去匹配当前目录）。
- 同一目录下 `if not exist "missing-*.dll"` 正确报告缺失。
- **规避**：查文件存在性只能用独立的 `if not exist "..."`，不要靠 `for` 的枚举结果。

### A.6 坑 5：`set` 不会清 errorlevel

- `set "FOO=bar"` **不会**清 errorlevel，所以 `call x.bat` 与 `if errorlevel 1` 之间夹一句 `set "PATH=..."` 是安全的。别为此加多余保护。

### A.7 坑 6：重定向块整行静默丢失（成因未定）

- 曾经真实发生过（`README_RUN.txt` 少 5 行 / `README_UPDATE.txt` 少 8 行），但专门构造实验**未能复现**，**成因未定**，不要归到坑 2 上。
- 便宜防线仍留着：`copy` 出去的文件用 `if not exist` 反查落地，并核对必需行是否齐全。

### A.8 坑 7：批处理格式检查脚本自身的洞

- 某版 `check_bat_format.ps1` 用 `-split "`r`n", -1`，而 `-1` 在 PowerShell 7 里是「从末尾取 1 段」，于是**整个文件被当成一行**，每条断言都对着一整份文本比 —— 检查看着在跑、实际什么都没验。5.1 忽略负数（返回全部段）所以看不出来。
- 已改成正则形式。教训：写**任何**批处理检查脚本时都要意识到 **两个解释器行为有差异，不能只在一台机器上验**；检查脚本本身也要能证明「它抓到过问题」。

### A.9 权威验证环境

- 权威环境 = **Windows PowerShell 5.1（`powershell.exe`）**。记录这些实测时的 Windows 机器没有安装 `pwsh` 7；其他机器以实际安装情况为准。
- 交互式验证 `.bat` 时，`chcp 65001` 的父进程与 `chcp 936` 的父进程要分别跑一遍，因为 `cmd.exe` 的读文件行为与代码页强相关。
