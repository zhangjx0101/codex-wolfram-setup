<div align="center">

# Codex x Wolfram Engine

<img src="assets/Codex-wolfram.png" alt="Codex x Wolfram Engine" width="82%" />

将 Wolfram Engine 集成到 Codex，为学术研究和符号推导提供更稳定的本地计算能力。

[![Wolfram Engine](https://img.shields.io/badge/WOLFRAM-ENGINE%2014.3-4B5563?style=for-the-badge&labelColor=525252)](https://www.wolfram.com/engine/)
[![Codex](https://img.shields.io/badge/AI-CODEX-0F6CBD?style=for-the-badge&labelColor=525252)](https://openai.com/codex/)
[![Compatible](https://img.shields.io/badge/COMPATIBLE-LOCAL%20TERMINAL-1D9A6C?style=for-the-badge&labelColor=525252)](#basic-usage-with-codex)
[![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS%2010%2F11-6B7280?style=for-the-badge&labelColor=525252)](#what-you-need)
[![License](https://img.shields.io/badge/LICENSE-MIT-EAB308?style=for-the-badge&labelColor=525252)](./LICENSE)

[English](./README.md) • [中文版](./README.zh-CN.md)

[为什么需要](#why-this-setup-matters)
•
[对比 Mathematica](#wolfram-engine-vs-mathematica)
•
[安装步骤](#installation-and-activation)
•
[调用方式](#basic-usage-with-codex)
•
[工作流示例](#best-practices-for-codex-workflows)
•
[已知问题](#important-command-line-caveats)

</div>

Reference pattern:

- Claude Code version: `zhangjx0101/claude-code-wolfram-setup`

This document is the Codex-oriented counterpart of that repository, rewritten for a local Windows + PowerShell + VS Code Codex workflow.

---

## Why this setup matters

In theoretical writing, relying only on an LLM usually creates two weak points:

1. The reasoning path may look right, but symbolic details can still be wrong.
2. Numerical substitution can test examples, but it cannot replace symbolic proof.

So a more reliable workflow is three-layered:

1. Codex organizes the task, edits files, and manages the workflow.
2. Wolfram Engine performs exact symbolic computation.
3. Optional numerical checks or plots are used as additional verification.

In that setup, Codex is not the calculator itself. Codex acts as the coordinator:

- structure the derivation task
- call Wolfram
- read the output
- write the result back into notes, reports, or Markdown

---

## Codex version vs Claude Code version

The Claude Code version is centered on Bash-style invocation like:

```bash
"/d/Wolf/wolframscript.exe" -code "..."
```

The Codex version is centered on local Windows execution, typically:

```powershell
& "D:\Wolf\wolframscript.exe" -code "..."
```

or through a wrapper script such as:

```powershell
powershell -ExecutionPolicy Bypass -File .\run_wolfram.ps1 -Code "1+1"
```

The underlying idea is the same. The main difference is the execution environment:

- Claude Code README assumes Bash path conventions
- Codex here is framed around PowerShell and local terminal execution

---

## What you need

### Environment

- Windows
- Codex running through a local terminal or VS Code integration
- Wolfram Engine already installed locally

### Verified Wolfram path

In the working setup used for this document, the verified executable path is:

```text
D:\Wolf\wolframscript.exe
```

If your machine uses another location, replace it consistently in the commands below.

---

## Wolfram Engine vs Mathematica

| Item | Wolfram Engine | Mathematica |
| --- | --- | --- |
| Price | Free for eligible developer use | Paid |
| Symbolic kernel | Same core engine | Same core engine |
| Symbolic operations | `Solve`, `Simplify`, `D`, `Factor`, `Reduce`, `Integrate`, `TeXForm` | Same |
| GUI notebook | No | Yes |
| Best use here | Command-line integration with Codex | Full desktop interactive workflow |

Conclusion:

For Codex-assisted symbolic derivation, Wolfram Engine is usually enough. The missing part is mainly the notebook GUI, not the symbolic kernel.

---

## Installation and activation

### 1. Create a Wolfram account

Go to the Wolfram Engine download page and register for a Wolfram ID.

### 2. Install Wolfram Engine

During installation, you can keep the default path or choose a custom path such as:

```text
D:\Wolf\
```

Typical key files include:

```text
D:\Wolf\
|-- wolframscript.exe
|-- WolframKernel.exe
|-- wolfram.exe
|-- MathKernel.exe
`-- ...
```

### 3. Activate once online

Run:

```powershell
& "D:\Wolf\wolframscript.exe" -activate
```

You will be prompted for:

- Wolfram ID
- password

Notes:

- Password input does not echo on screen. That is normal.
- If activation fails with connectivity errors, a VPN or network retry may be necessary.
- If login fails repeatedly, resetting to a simple password without special characters can help.

---

## Basic usage with Codex

### Direct expression execution

```powershell
& "D:\Wolf\wolframscript.exe" -code "1+1"
```

Expected output:

```text
2
```

### Run a `.wl` file

```powershell
& "D:\Wolf\wolframscript.exe" -file ".\test_wolfram_minimal.wl"
```

Example file:

```wl
Print["Wolfram minimal test"];
Print[2 + 2];
```

Expected output:

```text
Wolfram minimal test
4
```

---

## Recommended wrapper script

For repeatable use inside Codex, a small PowerShell wrapper is cleaner than hardcoding the executable path every time.

Example `run_wolfram.ps1` behavior:

- accept either `-Code` or `-File`
- optionally accept `-LogFile`
- optionally accept `-WolframPath`
- search common local install paths automatically

Typical usage:

```powershell
powershell -ExecutionPolicy Bypass -File .\run_wolfram.ps1 -Code "1+1"
```

```powershell
powershell -ExecutionPolicy Bypass -File .\run_wolfram.ps1 -File .\verify_formula.wl -LogFile .\logs\verify_formula.txt
```

---

## Common symbolic commands

### Simplify

```powershell
& "D:\Wolf\wolframscript.exe" -code "Simplify[expr]"
```

### FullSimplify

```powershell
& "D:\Wolf\wolframscript.exe" -code "FullSimplify[expr]"
```

### Derivative

```powershell
& "D:\Wolf\wolframscript.exe" -code "D[f[x,y], x]"
```

### Solve

```powershell
& "D:\Wolf\wolframscript.exe" -code "Solve[{eq1==0, eq2==0}, {x, y}]"
```

### Factor

```powershell
& "D:\Wolf\wolframscript.exe" -code "Factor[expr]"
```

### Inequality reduction

```powershell
& "D:\Wolf\wolframscript.exe" -code "Reduce[expr > 0, x, Reals]"
```

### Export LaTeX

```powershell
& "D:\Wolf\wolframscript.exe" -code "ToString[TeXForm[expr]]"
```

### Export figure

```powershell
& "D:\Wolf\wolframscript.exe" -code "Export[\"Figure_SW.pdf\", Plot[Sin[x], {x, 0, 2 Pi}]]"
```

---

## Verified tests

These are the most useful sanity checks after installation.

### Test 1: executable exists

```powershell
Test-Path "D:\Wolf\wolframscript.exe"
```

Expected:

```text
True
```

### Test 2: version

```powershell
& "D:\Wolf\wolframscript.exe" -version
```

### Test 3: arithmetic

```powershell
& "D:\Wolf\wolframscript.exe" -code "1+1"
```

Expected:

```text
2
```

### Test 4: TeX export

```powershell
& "D:\Wolf\wolframscript.exe" -code "ToString[TeXForm[x^2/(2*y+1)]]"
```

Expected:

```text
\frac{x^2}{2 y+1}
```

### Test 5: script execution

```powershell
& "D:\Wolf\wolframscript.exe" -file ".\test_wolfram_minimal.wl"
```

Expected:

```text
Wolfram minimal test
4
```

---

## Why Codex may appear to fail at first

This is one of the most important practical points.

If Codex is running commands inside a restricted agent or sandbox context, it may not inherit your normal local user environment correctly. In that case, Wolfram calls can fail even though Wolfram itself is installed and working on your machine.

So the real distinction is not:

- "Can Codex theoretically use Wolfram?"

The real question is:

- "Is Codex actually executing in your real local user environment?"

If the command reaches your local terminal context, Wolfram can work normally.

---

## Best practices for Codex workflows

### 1. Use Wolfram for symbolic work, not raw LLM guessing

Prefer Wolfram for:

- symbolic derivation
- simplification
- comparative statics
- sign checks
- LaTeX-ready formula export

### 2. Use `.wl` files for long derivations

Short expressions are fine in `-code`.

For longer workflows, use `.wl` files because they are:

- easier to edit
- easier to review
- easier to rerun
- less fragile than long escaped command strings

### 3. Write logs when verification matters

If a derivation supports a paper, note, or report, keep a plain-text log of the Wolfram output.

### 4. Keep generated formulas close to the manuscript

The smoothest workflow is:

1. Codex edits the manuscript or note.
2. Codex runs Wolfram verification.
3. Codex reads the result.
4. Codex writes back the verified symbolic expression in Markdown or LaTeX.

---

## Important command-line caveats

### State is not preserved across separate `-code` calls

Each call starts a fresh kernel.

So this does not work across separate commands:

```powershell
& "D:\Wolf\wolframscript.exe" -code "x = 5"
& "D:\Wolf\wolframscript.exe" -code "x + 1"
```

The second call will not know the old value of `x`.

Use one of these instead:

- combine steps into a single `-code` call
- save and reload state explicitly
- move the whole derivation into a `.wl` file

### `ToString[TeXForm[expr]]` is safer than postfix `// TeXForm`

In command-line use, postfix formatting may not yield the final string you want.

Prefer:

```powershell
& "D:\Wolf\wolframscript.exe" -code "ToString[TeXForm[expr]]"
```

### Quoting gets messy for long commands

If the expression contains many quotes, file paths, or exports, move it into a `.wl` file.

---

## Minimal repository structure

If you want to turn this into a standalone repo, a clean minimal structure is:

```text
codex-wolfram-setup/
|-- README.md
|-- run_wolfram.ps1
|-- examples/
|   |-- test_wolfram_minimal.wl
|   `-- verify_formula.wl
`-- logs/
```

That structure is enough for:

- setup documentation
- one wrapper script
- a few example `.wl` files
- optional logs

---

## Suggested prompt note for future Codex sessions

You can tell Codex something like:

> Wolfram Engine is installed locally and can be called through `D:\Wolf\wolframscript.exe`. For symbolic derivation, simplification, solving, TeX export, and figure export, prefer Wolfram over raw reasoning. Use `.wl` files for long derivations and keep logs when verification matters.

---

## GitHub push summary for Codex

One practical lesson from this project is that GitHub operations in Codex depend heavily on execution context.

### Why the push finally worked

The main issue was not that GitHub was unavailable on the machine. The real issue was that sandboxed commands could not fully access the local authenticated context.

Earlier failures showed up as:

- `gh auth status` appearing invalid
- `git ls-remote` failing to read usable credentials
- authenticated git commands not seeing the same local Windows account context

The push succeeded once GitHub-related commands were run through elevated execution, which allowed Codex to use the real local credential chain.

### What to do in the future

For future Codex sessions, split the workflow into two parts:

- normal workspace editing: write files, restructure docs, initialize the local repo
- elevated GitHub operations: run `gh auth status`, `gh repo create`, `git ls-remote`, and `git push`

If Git warns about `dubious ownership`, add the repository as a safe directory:

```powershell
git config --global --add safe.directory D:/path/to/repo
```

### Recommended publish workflow

1. Prepare `README.md` locally.
2. Create a clean standalone repository folder.
3. Run `git init`, `git add`, and the first `git commit`.
4. Use elevated execution for GitHub-authenticated commands.
5. Create the remote repository.
6. Push with `git push`.

### Suggested instruction for future sessions

You can tell Codex this directly:

> For GitHub operations such as `gh auth status`, `gh repo create`, and `git push`, use elevated execution so the commands can access my real local GitHub credentials.

That one sentence usually prevents most repeated authentication confusion.

---

## Bottom line

Codex can work well with Wolfram Engine.

The key is not a special plugin. The key is:

- a working local Wolfram installation
- commands executed in your real local environment
- a repeatable wrapper script
- a workflow where Codex orchestrates and Wolfram computes
