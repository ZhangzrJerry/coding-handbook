# GitHub 团队协作开发指南

> 简洁实用的Git与GitHub协作指南，涵盖从环境配置到团队协作的核心要点

## 目录
- [快速开始](#快速开始)
- [SSH密钥配置](#ssh密钥配置)
- [日常工作流程](#日常工作流程)
- [Pull Request流程](#pull-request流程)
- [最佳实践](#最佳实践)

---

## 快速开始

### 1. 安装Git

```bash
# Windows
winget install Git.Git

# macOS
brew install git

# Linux (Ubuntu/Debian)
sudo apt update && sudo apt install git
```

### 2. 基础配置

```bash
# 设置用户信息（必须）
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"

# 推荐配置
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global color.ui auto

# 换行符处理
git config --global core.autocrlf true    # Windows
git config --global core.autocrlf input   # macOS/Linux

# 实用别名
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --graph --oneline --decorate"
```

### 3. 验证安装

```bash
git --version
git config --list
```

---

## SSH密钥配置

### 1. 生成SSH密钥

```bash
# 推荐使用ed25519算法
ssh-keygen -t ed25519 -C "your_email@example.com"

# 旧系统使用RSA
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# 按提示操作：
# 1. 保存位置：回车使用默认路径（~/.ssh/id_ed25519）
# 2. 密码：可选，建议设置
```

### 2. 添加到ssh-agent

**macOS/Linux:**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# macOS额外步骤：添加到钥匙串
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

**Windows (Git Bash):**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Windows (PowerShell):**
```powershell
Start-Service ssh-agent
ssh-add $HOME\.ssh\id_ed25519
```

### 3. 添加公钥到GitHub

```bash
# 复制公钥到剪贴板
pbcopy < ~/.ssh/id_ed25519.pub              # macOS
clip < ~/.ssh/id_ed25519.pub                # Windows Git Bash
Get-Content ~/.ssh/id_ed25519.pub | clip    # Windows PowerShell
cat ~/.ssh/id_ed25519.pub                   # Linux (手动复制)
```

**GitHub操作：**
1. 访问 [GitHub SSH设置](https://github.com/settings/keys)
2. 点击 "New SSH key"
3. 填写标题（如 "Work Laptop"）
4. 粘贴公钥内容
5. 点击 "Add SSH key"

### 4. 测试连接

```bash
ssh -T git@github.com

# 成功显示：Hi username! You've successfully authenticated...
```

### 常见问题

**ssh-agent错误：**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Permission denied：**
```bash
# 检查密钥是否添加
ssh-add -l

# 检查文件权限（Linux/macOS）
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

---

## 日常工作流程

### 1. 克隆仓库

```bash
git clone git@github.com:username/repository.git
cd repository
```

### 2. 分支命名规范

| 类型 | 前缀 | 示例 |
|------|------|------|
| 新功能 | `feat/` | `feat/user-login` |
| 修复 | `fix/` | `fix/login-error` |
| 热修复 | `hotfix/` | `hotfix/security-patch` |
| 发布 | `release/` | `release/v1.2.0` |

### 3. 创建功能分支

```bash
# 更新主分支
git checkout main
git pull origin main

# 创建并切换到新分支
git checkout -b feat/your-feature-name
```

### 4. 开发与提交

```bash
# 查看状态
git status

# 添加更改
git add .                    # 所有文件
git add file1.js file2.js   # 特定文件

# 提交（遵循Conventional Commits规范）
git commit -m "feat: 添加用户登录功能

- 实现JWT认证
- 添加表单验证
- 优化错误处理

Closes #123"

# 推送到远程
git push origin feat/your-feature-name
```

### 5. 提交信息规范

| 类型 | 说明 | 示例 |
|------|------|------|
| `feat:` | 新功能 | `feat: 添加用户注册功能` |
| `fix:` | 修复bug | `fix: 修复登录页面跳转错误` |
| `docs:` | 文档更新 | `docs: 更新API文档` |
| `style:` | 代码格式 | `style: 格式化代码` |
| `refactor:` | 重构 | `refactor: 重构用户模块` |
| `test:` | 测试 | `test: 添加单元测试` |
| `chore:` | 构建/工具 | `chore: 更新依赖` |

### 6. 同步主分支更新

```bash
# 方法1：merge（保留分支历史）
git checkout feat/your-feature-name
git merge main

# 方法2：rebase（线性历史，推荐）
git checkout feat/your-feature-name
git rebase main
```

---

## Pull Request流程

### 1. 创建PR

1. 推送分支后访问GitHub仓库
2. 点击 "Compare & pull request"
3. 填写PR信息：
   - **标题**：清晰描述改动（如 `feat: 添加用户登录功能`）
   - **描述**：改动目的、相关Issue、测试说明
   - **Reviewers**：指定审查人员
   - **Labels**：添加标签（如 `enhancement`、`bug`）

### 2. PR描述模板

```markdown
## 变更说明
简要描述本次PR的目的和主要内容

## 相关Issue
Closes #123

## 改动类型
- [ ] 新功能 (feat)
- [ ] 修复 (fix)
- [ ] 文档 (docs)
- [ ] 重构 (refactor)
- [ ] 其他 (chore)

## 检查清单
- [ ] 代码遵循项目规范
- [ ] 已进行自测
- [ ] 添加/更新了测试
- [ ] 文档已更新

## 测试说明
描述如何测试或验证此改动
```

### 3. 解决冲突

```bash
# 获取最新代码
git fetch origin
git merge origin/main

# 解决冲突后
git add .
git commit -m "resolve conflicts"
git push origin feat/your-feature-name
```

### 4. 合并策略

| 策略 | 说明 | 使用场景 |
|------|------|----------|
| **Squash and merge** | 合并所有commit为一个 | 功能分支有多个临时提交 |
| **Rebase and merge** | 保持线性历史 | 提交历史整洁 |
| **Merge commit** | 保留所有提交 | 需要完整历史记录 |

---

## 最佳实践

### 1. 提交原则

✅ **DO（推荐）**
- 每次提交代表一个完整的逻辑变更
- 使用清晰、有意义的提交信息
- 提交前使用 `git diff` 检查更改
- 小步快跑，频繁提交

❌ **DON'T（避免）**
- 一次提交包含多个不相关的更改
- 使用模糊的提交信息（如 "fix bug"、"update"）
- 提交生成文件、临时文件、密钥等敏感信息
- 长时间不提交，积累大量更改

### 2. 分支管理

- **保护主分支**：启用分支保护规则，要求PR和代码审查
- **定期清理**：合并后删除已完成的功能分支
- **及时同步**：每天开始工作前拉取最新代码
- **小而专注**：每个分支只解决一个问题或实现一个功能

### 3. 代码审查

- 至少1-2位成员审查批准
- 所有CI/CD检查通过
- 及时响应审查意见
- 保持建设性和友好的沟通

### 4. .gitignore配置

```bash
# 常见需要忽略的内容
node_modules/          # 依赖包
.env                   # 环境变量
.DS_Store              # macOS系统文件
*.log                  # 日志文件
dist/                  # 构建输出
.vscode/               # 编辑器配置（可选）
```

### 5. 使用Git钩子

```bash
# 安装pre-commit（代码格式化和检查）
pip install pre-commit
pre-commit install

# 在.pre-commit-config.yaml中配置规则
# 示例：自动格式化、lint检查、提交信息验证
```

### 6. 常用命令速查

```bash
# 撤销操作
git reset HEAD~1              # 撤销最后一次提交（保留更改）
git reset --hard HEAD~1       # 撤销最后一次提交（丢弃更改）
git checkout -- file.txt      # 撤销文件的修改

# 暂存工作
git stash                     # 暂存当前更改
git stash pop                 # 恢复暂存的更改
git stash list                # 查看暂存列表

# 查看历史
git log --oneline             # 简洁日志
git log --graph --all         # 图形化分支历史
git blame file.txt            # 查看文件每行的修改者

# 远程操作
git remote -v                 # 查看远程仓库
git fetch origin              # 获取远程更新（不合并）
git pull origin main          # 获取并合并远程更新

# 分支操作
git branch -a                 # 查看所有分支
git branch -d feat/old        # 删除本地分支
git push origin --delete feat/old  # 删除远程分支
```

---

## 故障排查

### Git配置问题

```bash
# 检查配置
git config --list

# 重置配置
git config --global --unset user.name
git config --global user.name "Your Name"
```

### 网络问题

```bash
# 设置代理
git config --global http.proxy http://proxy-server:port
git config --global https.proxy https://proxy-server:port

# 取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy

# 增加超时时间
git config --global http.postBuffer 524288000
```

### 中文乱码

```bash
git config --global core.quotepath false
git config --global gui.encoding utf-8
git config --global i18n.commit.encoding utf-8
git config --global i18n.logoutputencoding utf-8
```

---

## 推荐资源

- 📖 [Pro Git Book（中文版）](https://git-scm.com/book/zh/v2)
- 🎓 [GitHub Skills](https://skills.github.com/)
- 🔧 [GitHub Desktop](https://desktop.github.com/) - 图形化Git工具
- 🔌 [GitLens for VS Code](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - 强大的Git扩展
- 📝 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/) - 提交信息规范

---

**文档维护：** 如有问题或建议，欢迎提交Issue或PR改进本文档。