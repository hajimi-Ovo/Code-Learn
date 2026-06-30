```markdown
# Git 多人协作开发完整流程

> 本文档基于实际项目经验总结，涵盖从 Fork 到 PR 合并的完整流程，适合初学者系统学习 Git 协作开发。

---

## 目录

1. [前置准备](#前置准备)
   
2. [日常开发流程](#日常开发流程)
3. [冲突解决](#冲突解决)
4. [常用 Git 别名配置](#常用-git-别名配置)
5. [知识地图](#知识地图)

---

## 前置准备

### 1. Fork 原项目

在 GitHub 网页上点击原项目右上角的 **Fork** 按钮，将项目复制到自己的 GitHub 账户下。

### 2. 克隆自己的仓库到本地

```bash
git clone https://github.com/你的用户名/项目名.git
```

### 3. 进入项目目录         

```bash
cd 项目名
```

### 4. 添加原项目为上游仓库（upstream）

```bash
git remote add upstream https://github.com/原作者/项目名.git
```

### 5. 验证远程仓库配置

```bash
git remote -v
```

预期输出：

```
origin    https://github.com/你的用户名/项目名.git (fetch)
origin    https://github.com/你的用户名/项目名.git (push)
upstream  https://github.com/原作者/项目名.git (fetch)
upstream  https://github.com/原作者/项目名.git (push)
```

---

## 日常开发流程

### 步骤 1：同步上游最新代码

```bash
# 切到主分支
git checkout main

# 拉取上游最新代码
git pull upstream main

# 推送到自己的远程仓库（保持同步）
git push origin main
```

### 步骤 2：创建功能分支

```bash
# 创建并切换到新分支（分支名格式：feature/功能描述）
git checkout -b feature/用户登录优化

# 或分两步执行：
# git branch feature/用户登录优化
# git checkout feature/用户登录优化
```

### 步骤 3：开发与提交

```bash
# 查看当前状态
git status

# 添加修改的文件到暂存区
git add .                    # 添加所有修改
git add src/login.js        # 只添加特定文件

# 提交到本地仓库
git commit -m "feat: 优化用户登录验证逻辑"

# 查看提交历史
git log --oneline           # 简洁版
git log                     # 详细版
```

### 步骤 4：同步上游更新（二选一）

> **说明**：在继续开发前，如果上游有新更新，需要同步到你的分支。

#### 方式 A：使用合并（推荐新手）

```bash
# 1. 切到主分支拉取最新
git checkout main
git pull upstream main

# 2. 切回开发分支
git checkout feature/用户登录优化

# 3. 把主分支的更新合并进来
git merge main

# 4. 若有冲突，解决后执行：
git add .
git commit -m "merge: 合并上游最新代码"

# 5. 推送开发分支到远程
git push origin feature/用户登录优化
```

#### 方式 B：使用变基（保持历史干净）

```bash
# 1. 切到主分支拉取最新
git checkout main
git pull upstream main

# 2. 切回开发分支
git checkout feature/用户登录优化

# 3. 变基到最新主分支
git rebase main

# 4. 若有冲突，解决后执行：
git add .
git rebase --continue

# 5. 强制推送（变基改了历史，需加 --force）
git push origin feature/用户登录优化 --force
```

### 步骤 5：提交 Pull Request（PR）

```bash
# 1. 确保分支已推送到远程
git push origin feature/用户登录优化

# 2. 在 GitHub 网页上操作：
#    - 打开你的仓库页面
#    - 点击 "Pull Request" 按钮
#    - 选择 base: 原项目的 main，compare: feature/用户登录优化
#    - 填写 PR 标题和描述
#    - 点击 "Create Pull Request"
```

### 步骤 6：PR 审核通过后合并

> **注意**：此步骤通常由项目维护者操作，但了解流程有助于理解完整链路。

```bash
# 确保本地 main 是最新的
git checkout main
git pull upstream main

# 拉取 PR 分支（如尚未合并）
git pull origin feature/用户登录优化

# 合并到 main（--no-ff 保留分支历史）
git merge --no-ff feature/用户登录优化 -m "merge: 合并用户登录优化功能"

# 推送到上游（需有写入权限）
git push upstream main

# 同步到自己的远程仓库
git push origin main
```

### 步骤 7：清理分支

```bash
# 删除本地开发分支
git branch -d feature/用户登录优化

# 删除远程开发分支
git push origin --delete feature/用户登录优化
```

---

## 完整流程图（速查版）

```text
┌─────────────────────────────────────────────────────────────┐
│ 1. git clone <你的仓库>                                     │
│ 2. git remote add upstream <原项目地址>                     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. git checkout main                                      │
│ 4. git pull upstream main                                 │
│ 5. git push origin main                                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 6. git checkout -b feature/新功能                         │
│ 7. 写代码... git add . && git commit -m "message"         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 8. git checkout main                                       │
│ 9. git pull upstream main                                  │
│ 10. git checkout feature/新功能                             │
│ 11. git merge main  （或 git rebase main）                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 12. git push origin feature/新功能                        │
│ 13. 在 GitHub 创建 Pull Request                           │
│ 14. 审核通过后合并                                         │
│ 15. git branch -d feature/新功能                          │
│ 16. git push origin --delete feature/新功能               │
└─────────────────────────────────────────────────────────────┘
```

---

## 冲突解决

### 冲突发生时的处理步骤

```bash
# 查看哪些文件冲突
git status

# 手动编辑冲突文件，删除以下标记：
# <<<<<<< HEAD
# 你的修改内容
# =======
# 上游的修改内容
# >>>>>>> branch-name

# 解决后标记为已解决
git add .

# 根据操作方式选择下一步：
git commit -m "fix: 解决合并冲突"   # merge 方式
# 或
git rebase --continue              # rebase 方式
```

### 放弃当前操作

```bash
git merge --abort      # 放弃合并
git rebase --abort     # 放弃变基
```

---

## 常用 Git 别名配置

```bash
# 配置别名（一次性设置，全局生效）
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"

# 使用示例
git st          # git status
git co main     # git checkout main
git lg          # 漂亮的提交图
```

---

## 核心概念速记

| 概念 | 通俗理解 |
| :--- | :--- |
| **分支** | 一个指向某次提交的指针，只占几字节空间 |
| **合并（Merge）** | 把主分支的新内容拉进当前分支 |
| **变基（Rebase）** | 把当前分支的提交挪到主分支的最新位置后面 |
| **origin** | 你自己在 GitHub 上的仓库（默认远程名） |
| **upstream** | 原作者的仓库（需手动添加） |
| **HEAD** | 指向当前所在分支的指针 |

---

## 知识地图

完成本流程学习后，已掌握以下能力：

- [x] Fork + Clone 远程仓库
- [x] 远程仓库管理（origin / upstream）
- [x] 分支创建与切换
- [x] 合并（Merge）
- [x] 变基（Rebase）
- [x] 冲突解决
- [x] Pull Request 提交流程
- [x] 分支清理
- [x] Git 底层原理（指针、共享存储）
