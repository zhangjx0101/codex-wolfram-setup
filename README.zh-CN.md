<div align="center">

# Codex x Wolfram Engine

<img src="assets/Codex-wolfram.png" alt="Codex x Wolfram Engine" width="82%" />

将 Wolfram Engine 集成到 Codex，为学术研究、公式推导、符号验证和 LaTeX 输出提供更稳定的本地计算能力。

[![Wolfram Engine](https://img.shields.io/badge/WOLFRAM-ENGINE%2014.3-4B5563?style=for-the-badge&labelColor=525252)](https://www.wolfram.com/engine/)
[![Codex](https://img.shields.io/badge/AI-CODEX-0F6CBD?style=for-the-badge&labelColor=525252)](https://openai.com/codex/)
[![Compatible](https://img.shields.io/badge/COMPATIBLE-LOCAL%20TERMINAL-1D9A6C?style=for-the-badge&labelColor=525252)](#四如何在-codex-中调用-wolfram)
[![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS%2010%2F11-6B7280?style=for-the-badge&labelColor=525252)](#三环境要求)
[![License](https://img.shields.io/badge/LICENSE-MIT-EAB308?style=for-the-badge&labelColor=525252)](./LICENSE)

[English](./README.md) • [中文版](./README.zh-CN.md)

[为什么需要](#一为什么要做-codex-x-wolfram-engine)
•
[对比 Mathematica](#二wolfram-engine-与-mathematica)
•
[安装步骤](#三环境要求)
•
[调用方式](#四如何在-codex-中调用-wolfram)
•
[工作流示例](#五推荐工作流)
•
[已知问题](#六命令行注意事项)
•
[GitHub 推送总结](#七github-推送总结)

</div>

参考范式：

- Claude Code 版本仓库：`zhangjx0101/claude-code-wolfram-setup`

这份文档是对应的 Codex 版本，面向本地 Windows + PowerShell + VS Code Codex 工作流。

---

## 一、为什么要做 Codex x Wolfram Engine

在理论研究或论文写作中，只靠大模型文本推理通常会有两个问题：

1. 推导思路可能对，但符号细节会错。
2. 数值代入只能验证特例，不能替代符号证明。

所以更稳的结构应该是三层：

1. Codex 负责理解任务、整理文档、组织工作流。
2. Wolfram Engine 负责精确的符号计算、化简、求导、求解和 TeX 输出。
3. 必要时再用数值检验或图形做补充验证。

在这个组合里，Codex 不是“自己硬算”，而是负责：

- 帮你组织问题
- 调用 Wolfram
- 读取结果
- 回写到 README、笔记、报告或论文中

---

## 二、Wolfram Engine 与 Mathematica

| 项目 | Wolfram Engine | Mathematica |
| --- | --- | --- |
| 费用 | 符合条件时可免费使用 | 商业付费 |
| 核心符号引擎 | 与 Mathematica 同源 | 同源 |
| 常用符号能力 | `Solve`、`Simplify`、`D`、`Factor`、`Reduce`、`Integrate`、`TeXForm` | 相同 |
| Notebook 图形界面 | 无 | 有 |
| 适合这里的用途 | 与 Codex 集成的命令行工作流 | 更完整的桌面交互工作流 |

结论很简单：

如果你的目标是让 Codex 调用本地符号计算能力，Wolfram Engine 通常已经够用，差别主要在于没有 Mathematica 的桌面 Notebook 界面。

---

## 三、环境要求

### 1. 操作系统和终端

- Windows 10 或 Windows 11
- PowerShell
- 本地终端可被 Codex 调用

### 2. Wolfram Engine 已安装

在当前验证通过的环境中，Wolfram 可执行文件路径是：

```text
D:\Wolf\wolframscript.exe
```

如果你安装在别的路径，只需要把下文命令中的路径替换掉即可。

### 3. 首次激活

运行：

```powershell
& "D:\Wolf\wolframscript.exe" -activate
```

然后输入：

- Wolfram ID
- password

注意：

- 密码输入时终端一般不会显示字符，这是正常现象。
- 如果遇到网络问题，可能需要重试或切换网络环境。

---

## 四、如何在 Codex 中调用 Wolfram

### 1. 直接跑一条表达式

```powershell
& "D:\Wolf\wolframscript.exe" -code "1+1"
```

预期输出：

```text
2
```

### 2. 运行 `.wl` 文件

```powershell
& "D:\Wolf\wolframscript.exe" -file ".\test_wolfram_minimal.wl"
```

示例内容：

```wl
Print["Wolfram minimal test"];
Print[2 + 2];
```

预期输出：

```text
Wolfram minimal test
4
```

### 3. 推荐封装成 PowerShell 脚本

为了让 Codex 重复调用更稳定，建议提供一个统一入口，比如 `run_wolfram.ps1`，支持：

- `-Code`
- `-File`
- `-LogFile`
- `-WolframPath`

典型调用方式：

```powershell
powershell -ExecutionPolicy Bypass -File .\run_wolfram.ps1 -Code "1+1"
```

```powershell
powershell -ExecutionPolicy Bypass -File .\run_wolfram.ps1 -File .\verify_formula.wl -LogFile .\logs\verify_formula.txt
```

---

## 五、推荐工作流

### 1. 文档或论文先由 Codex 修改

例如：

- 修改理论说明
- 调整结构
- 整理变量定义

### 2. 用 Wolfram 做符号验证

适合交给 Wolfram 的内容包括：

- 求导
- 化简
- 求解
- 比较静态
- 不等式判定
- TeX 输出

### 3. 把结果写回文档

最顺的顺序通常是：

1. Codex 改文档
2. Codex 调 Wolfram
3. Codex 读输出
4. Codex 回写验证后的表达式、结论和说明

---

## 六、命令行注意事项

### 1. 多次 `-code` 调用之间不会自动保留状态

下面这样分两次运行时，第二次不会记住第一次定义的变量：

```powershell
& "D:\Wolf\wolframscript.exe" -code "x = 5"
& "D:\Wolf\wolframscript.exe" -code "x + 1"
```

更稳的做法是：

- 合并到一条 `-code`
- 或者写入 `.wl` 文件

### 2. TeX 输出推荐用 `ToString[TeXForm[expr]]`

推荐：

```powershell
& "D:\Wolf\wolframscript.exe" -code "ToString[TeXForm[expr]]"
```

### 3. 复杂命令尽量放进 `.wl`

如果命令里有很多引号、路径或导出操作，直接写 `.wl` 文件通常比命令行拼接更稳。

---

## 七、GitHub 推送总结

这次项目里还有一个非常实用的经验：Codex 能不能顺利推到 GitHub，关键不只是“你本机有没有登录”，而是“当前执行命令的上下文能不能读到你真实本地凭据”。

### 为什么这次最后能成功

前面失败时，主要问题不是 GitHub 坏了，也不是 git 没装，而是受限执行环境拿不到完整的本机认证上下文。

表现出来就是：

- `gh auth status` 看起来像失效
- `git ls-remote` 读不到可用凭据
- 普通受限命令不能稳定继承你真实的 Windows 登录身份

真正成功是在以下条件同时满足后：

- 本机 GitHub 账号本来就是可用的
- `gh` 和 git 都装好了
- GitHub 相关命令改为提权执行
- 如果仓库目录所有者与当前用户上下文不同，就把它加入 `safe.directory`

### 以后建议怎么操作

最稳的做法是把流程拆成两段：

- 普通编辑阶段：
  - 写 README
  - 整理文件
  - 初始化本地仓库
- GitHub 认证阶段：
  - `gh auth status`
  - `gh repo create`
  - `git ls-remote`
  - `git push`

这些依赖 GitHub 认证的命令，优先走提权执行。

如果 Git 报：

```text
detected dubious ownership
```

就执行：

```powershell
git config --global --add safe.directory D:/path/to/repo
```

### 推荐发布顺序

1. 先在本地写好 `README.md`
2. 新建一个干净的独立仓库目录
3. 运行 `git init`
4. `git add` 和第一次 `git commit`
5. 涉及 GitHub 登录的命令改用提权执行
6. 创建远端仓库
7. 执行 `git push`

### 给未来 Codex 会话的一句话提示

你可以直接告诉 Codex：

> 对于 `gh auth status`、`gh repo create`、`git push` 这类 GitHub 操作，请优先使用提权执行，以便读取我真实本地 GitHub 凭据。

这句话通常就能避免大部分重复的认证误判。

---

## 八、最小仓库结构建议

如果把这个项目做成一个独立仓库，最小结构建议是：

```text
codex-wolfram-setup/
|-- README.md
|-- README.zh-CN.md
|-- LICENSE
|-- run_wolfram.ps1
|-- examples/
|   |-- test_wolfram_minimal.wl
|   `-- verify_formula.wl
`-- assets/
```

---

## 九、结论

Codex 完全可以很好地配合 Wolfram Engine 使用。

关键不在于某个神秘插件，而在于四件事：

- 本机 Wolfram 安装可用
- Codex 能调用到本地终端
- 有稳定的脚本封装
- GitHub 认证命令在正确的本地权限上下文里执行
