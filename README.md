# Git 命令使用 · 实验一实操仓库

《智能软件工程》实验一「Git 命令使用」的完整实操记录。本仓库由 `git init -b main` 从零建立，按实验指导书走通 8 个步骤，保留了真实的提交历史、分支合并拓扑与冲突解决记录。

## 步骤与对应提交

| 步骤 | 内容 | 关键命令 / 提交 |
| --- | --- | --- |
| 01 | 环境配置 | `git --version`（2.55.0.windows.3）、`git config --global --list` |
| 02 | 初始化与首次提交 | `git init -b main`、`git add README.md`、`4fe8b90 docs: 初始化仓库并添加 README` |
| 03 | 状态流转与常用命令 | `git status`、`git diff`、`git diff --cached`、`git ls-files`、`git restore --staged`、`6e14fc7 feat: 添加 file2.txt` |
| 04 | 版本回退与撤销 | `git reset --soft HEAD~1`、`git reset --hard 4fe8b90...`、`git commit --amend` → `cd0aa4d` |
| 05 | 分支管理 | `git switch -c feature/login`、`git merge feature/login` → `9d342e6`、`git branch -d` |
| 06 | 合并冲突与解决 | `branch-a` / `branch-b` 同改 README 首行引发 CONFLICT，人工解决 → `0dedbc5` |
| 07 | 远程协作 | 本地裸仓库模拟 origin，`git push -u origin main`、`git clone`、`git pull --rebase` |
| 08 | 完整闭环 | `git status` working tree clean，`git log --graph` 见 `terminal-output.txt` |

## 文件说明

- `README.md`：本说明（对应步骤 02 创建的 README，已扩展为实验说明）
- `file2.txt`：步骤 03 添加
- `login.txt`：步骤 05 功能分支产出
- `config.txt`：步骤 05 主分支产出
- `terminal-output.txt`：步骤 01–08 的真实终端命令回显与 `git log --graph --all` 输出

## 关键命令清单（22 条）

`git --version` / `git config --global --list` / `git config --global core.autocrlf false` / `git init -b main` / `git status --short` / `git add` / `git commit -m` / `git log --oneline` / `git diff` / `git diff --cached` / `git log --oneline --graph --all` / `git log -n 2` / `git ls-files` / `git restore --staged` / `git reset --soft HEAD~1` / `git reset --hard <哈希>` / `git commit --amend` / `git branch` / `git switch -c` / `git merge` / `git branch -d` / `git remote add` + `git push -u` + `git clone` + `git pull --rebase`。
