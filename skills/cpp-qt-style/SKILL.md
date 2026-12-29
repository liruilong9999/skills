---
name: cpp-qt-style
description: enforce Qt/C++ coding style
---

# C++ Qt Coding Style Rules

## Goal

统一代码风格、编码规范、日志规范与控制流安全规则；Windows 构建默认使用 MSVC 套件，源码保持跨平台可编译（Linux/GCC 仅保证语法与编码层一致）。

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
- 禁止魔法数字（仅用一次除外，写好魔法数字注释）
- 禁止旧 connect
- 禁止无日志错误处理
- 禁止裸指针无生命周期管理
- 禁止隐式条件判断指针
- 禁止无大括号控制流
- 禁止未显式优先级的逻辑表达式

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
