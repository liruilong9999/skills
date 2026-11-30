---
name: cpp-qt-style
description: enforce Qt C++ coding style, the fixed MSVC 2026 (VS 18) toolchain paths, UTF-8 encoding rules, Chinese documentation, cross-platform consistency, and strict control-flow safety rules
---

# C++ Qt Coding Style Rules

## Goal

统一代码风格、编码规范、日志规范与控制流安全规则；Windows 构建固定使用 MSVC 2026 套件（下文给出全部绝对路径），源码保持跨平台可编译（Linux/GCC 仅保证语法与编码层一致）。

---

## 编译套件（固定 MSVC 2026，唯一受支持）

本 skill 只承认一套 Windows 编译套件：**Visual Studio 2026（VS 18）+ MSVC v145 + Qt 5.14.2**。

- 禁止使用 MinGW 套件编译交付物
- 禁止使用 VS 2019/2022 等旧版本工具集
- 禁止自行编译 Qt，只能使用下列预编译包
- 只允许 Release/Debug 两种配置产物，Debug 库带 `d` 后缀

### VS 2026 / MSVC 工具链

| 项目 | 绝对路径 |
| --- | --- |
| VS 安装根目录 | `C:\Program Files\Microsoft Visual Studio\18\Enterprise` |
| VC 根目录 | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\VC` |
| MSVC 工具集版本目录 | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\VC\Tools\MSVC\14.51.36231` |
| cl.exe（x64 本机） | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\VC\Tools\MSVC\14.51.36231\bin\Hostx64\x64\cl.exe` |
| link.exe | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\VC\Tools\MSVC\14.51.36231\bin\Hostx64\x64\link.exe` |
| 头文件目录 | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\VC\Tools\MSVC\14.51.36231\include` |
| 库目录（x64） | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\VC\Tools\MSVC\14.51.36231\lib\x64` |
| 环境初始化（命令行） | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\VC\Auxiliary\Build\vcvarsall.bat`（带参数 `x64`） |
| 环境初始化（新版） | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\Common7\Tools\VsDevCmd.bat` |
| MSBuild | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\MSBuild\Current\Bin\MSBuild.exe` |
| IDE（devenv） | `C:\Program Files\Microsoft Visual Studio\18\Enterprise\Common7\IDE\devenv.exe` |
| Windows SDK | `C:\Program Files (x86)\Windows Kits\10`（本机可用 `10.0.26100.0`，优先选它） |

- 编译器版本串：`Microsoft (R) C/C++ Optimizing Compiler Version 19.51.36257 for x64`
- 工具集版本（`VC\Auxiliary\Build\Microsoft.VCToolsVersion.v145.default.txt`）：`14.51.36231`

### Qt 5.14.2 套件

| 项目 | 绝对路径 |
| --- | --- |
| Qt 安装根目录 | `C:\Qt\Qt5.14.2\5.14.2` |
| 固定套件目录 | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64` |
| qmake | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\bin\qmake.exe`（5.14.2） |
| moc / uic / rcc | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\bin\{moc.exe,uic.exe,rcc.exe}` |
| windeployqt | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\bin\windeployqt.exe` |
| Qt 头文件 | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\include` |
| Qt 库文件 | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\lib` |
| Qt CMake 包（`Qt5_DIR`） | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\lib\cmake\Qt5` |
| 运行时 DLL | `C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\bin` |
| Qt Creator | `C:\Qt\Qt5.14.2\Tools\QtCreator\bin\qtcreator.exe` |

- **Qt 官方没有 msvc2026 预编译包**，必须使用 `msvc2017_64`（v141 ABI）与 MSVC 2026 混编；这是本套件的固定搭配，不要换成 `mingw73_64`。
- 环境变量 `QT_DIR` 必须指向 **CMake 包目录**（`cmake/module_qt.cmake` 里是 `set(Qt5_DIR $ENV{QT_DIR})`，指向套件根目录会直接 configure 失败）：
  ```powershell
  $env:QT_DIR = "C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\lib\cmake\Qt5"
  ```
- 运行前把运行时目录加入 PATH：`$env:Path = "C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\bin;" + $env:Path`

### CMake 与生成器

- CMake 版本：`4.4.3`（`cmake --version`）
- 生成器：`Visual Studio 18 2026`（配合 `-A x64`）
- 禁止使用 `Visual Studio 17 2022` 或其他生成器生成交付工程

### 构建与验证（固定命令）

```powershell
# 1. 指定 Qt 套件（新开终端时先执行，注意指向 lib\cmake\Qt5）
$env:QT_DIR = "C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\lib\cmake\Qt5"

# 2. 配置（源码根目录执行，产物目录固定 build）
cmake -G "Visual Studio 18 2026" -A x64 -S . -B build

# 3. 构建（全量 Debug）
cmake --build build --config Debug -- /m

# 4. 运行前注入 Qt 运行时
$env:Path = "C:\Qt\Qt5.14.2\5.14.2\msvc2017_64\bin;" + $env:Path
```

- 交付前必须在本套件上完成一次 **Debug 全量构建通过**，无新增告警
- 构建失败禁止只改文档绕过，必须定位到源码或 CMake 配置

---

## 注释规范

- 必须使用 Doxygen 风格
- 必须使用中文（参数等专业术语可用英文）
- 所有 public/private/protected 接口必须有注释
- 所有类必须注释
- 所有代码文件必须有注释，如果涉及流程、调用流程、复杂逻辑，需要写清楚
- 所有变量（全局/局部/成员变量等）必须有注释（注释为 ///<风格）
- 分支要有注释，如switch case，if else等（//方式注释）
- 函数调用要有注释（//方式注释，说明功能，如  //获取xx，计算xx）

---

## 编码规范

- 所有源码必须使用 UTF-8（无 BOM）
- 禁止 GBK / ANSI
- 必须保证编译器按 UTF-8 解析源码
- 禁止依赖系统默认代码页（中文注释在 GBK 下会被 MSVC 误解析并触发 C4819/C4828）

MSVC（本机唯一套件）：
- 工程级统一加 `/utf-8`（等价 `/source-charset:utf-8 /execution-charset:utf-8`）
- 单文件兜底可用 `#pragma execution_character_set("utf-8")`

GCC / Clang（仅跨平台源码层）：
- -finput-charset=UTF-8

---

## QString 使用规则

- 强制使用 QString，禁止使用QStringLiteral
- 同一模块必须统一策略
- 禁止混用

---

## 日志规范

- 所有日志必须使用中文
- 必须包含模块标识（英文）
- 允许保留必要英文术语（关键字 / 错误码 / 协议字段）

格式：
[Module] 中文描述

- 禁止无上下文日志
- 禁止 silent fail

---

## 命名规范

- 成员变量：m_小驼峰
- 指针成员：m_p大驼峰
- 函数：小驼峰，动词开头
- 类名：大驼峰
- 文件夹/文件名：大驼峰

---

## Qt 规则

- 必须使用新 connect 语法
- QObject 使用父子内存管理
- 禁止子线程操作 UI

---

## 控制流与条件规范（新增强制规则）

### 指针判空

- 禁止使用隐式布尔判断
- 必须使用显式 nullptr 比较

---

### if / for 结构

- if / for / while 必须使用大括号
- 即使单行语句也必须使用 {}

---

### 逻辑表达式

- 多条件逻辑必须显式使用括号明确优先级
- 禁止依赖默认运算符优先级

---

### 常量比较规则

- 常量必须写在左侧进行比较
- nullptr要判断，放在==左侧

---

## 禁止项

- 禁止依赖系统默认编码
- 禁止魔法数字
- 禁止旧 connect
- 禁止无日志错误处理
- 禁止裸指针无生命周期管理
- 禁止隐式条件判断指针
- 禁止无大括号控制流
- 禁止未显式优先级的逻辑表达式
- 禁止使用 MinGW / 旧版 MSVC 工具集构建交付物

---

## 健壮性

- 所有输入必须校验
- 所有错误必须输出日志（中文日志，关键字和专业术语等可保留英文）

---

## 返回值规范

- true = 成功
- false = 失败
- 禁止反语义

---

## 设计原则

- 单一职责
- 函数 ≤ 80 行
- 使用 early return

---

## 参考框架

- 骨架工程：`D:\code\my\LSkeleton`（本 skill 目录下的 `refrence.lnk` 指向该目录）
- 工程说明：`D:\code\my\LSkeleton\code\README.md`
- 只有用户明确要求使用该框架时才复制结构，不要主动套用

---

## Enforcement

- 必须遵守所有规则
- 不符合规范代码必须重构
- 编码问题优先检查：源码（UTF-8 无 BOM）→ 编译器（`/utf-8`）→ Qt（`QTextCodec` / `QString::fromUtf8`）→ 终端代码页
- 环境问题优先检查：`QT_DIR` 是否为 `...\lib\cmake\Qt5` → CMake 生成器是否为 `Visual Studio 18 2026` → PATH 是否包含 Qt `bin`
