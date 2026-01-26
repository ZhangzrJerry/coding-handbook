# GitHub 团队合作开发指南

## 零、安装必须的依赖

### 1. Git安装

**Windows系统：**
```bash
# 方式一：下载Git官方安装包
# 访问 https://git-scm.com/download/win 下载最新版本

# 方式二：使用包管理器（推荐）
# 使用 Chocolatey
choco install git

# 使用 Winget
winget install --id Git.Git -e --source winget

# 安装完成后验证
git --version
```

**macOS系统：**
```bash
# 方式一：使用Homebrew（推荐）
brew install git

# 方式二：使用Xcode Command Line Tools
xcode-select --install

# 方式三：下载官方安装包
# 访问 https://git-scm.com/download/mac

# 验证安装
git --version
```

**Linux系统：**
```bash
# Debian/Ubuntu
sudo apt update
sudo apt install git

# Fedora
sudo dnf install git

# CentOS/RHEL
sudo yum install git

# Arch Linux
sudo pacman -S git

# 验证安装
git --version
```

### 2. Git初始配置

```bash
# 设置用户名和邮箱（必须）
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"

# 设置默认分支名称为main
git config --global init.defaultBranch main

# 设置默认编辑器
git config --global core.editor "code --wait"  # VS Code
# git config --global core.editor "vim"  # Vim
# git config --global core.editor "nano"  # Nano

# 启用颜色输出
git config --global color.ui auto

# 设置换行符处理（Windows用户重要）
# Windows
git config --global core.autocrlf true
# macOS/Linux
git config --global core.autocrlf input

# 查看所有配置
git config --list
```

### 3. 推荐安装的辅助工具

**3.1 Git GUI工具（可选）**
```bash
# GitHub Desktop（适合初学者）
# 下载：https://desktop.github.com/

# GitKraken（功能强大）
# 下载：https://www.gitkraken.com/

# SourceTree（免费）
# 下载：https://www.sourcetreeapp.com/

# VS Code Git扩展（推荐）
# - GitLens
# - Git Graph
# - Git History
```

**3.2 终端增强工具**
```bash
# Oh My Zsh（macOS/Linux）
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 启用Git插件（编辑 ~/.zshrc）
# plugins=(git)

# Git Bash增强（Windows）
# 使用 Cmder 或 Windows Terminal
```

**3.3 Git命令行增强**
```bash
# 安装 git-extras（额外的Git命令）
# macOS
brew install git-extras

# Ubuntu/Debian
sudo apt install git-extras

# 安装 tig（文本界面的Git浏览器）
# macOS
brew install tig

# Ubuntu/Debian
sudo apt install tig

# 使用方法
tig  # 在Git仓库目录中运行
```

### 4. 验证安装完成

```bash
# 检查Git版本
git --version
# 应显示：git version 2.x.x 或更高

# 检查Git配置
git config --global user.name
git config --global user.email

# 检查SSH（如果已配置）
ssh -T git@github.com

# 显示完整配置
git config --list --show-origin
```

### 5. 常见问题排查

**问题1：Git命令未找到**
```bash
# 确认Git已安装
which git  # macOS/Linux
where git  # Windows

# 如果未找到，检查环境变量PATH
echo $PATH  # macOS/Linux
echo %PATH%  # Windows
```

**问题2：中文乱码**
```bash
# 设置Git正确显示中文
git config --global core.quotepath false
git config --global gui.encoding utf-8
git config --global i18n.commit.encoding utf-8
git config --global i18n.logoutputencoding utf-8
```

**Windows额外设置（Shell环境变量）：**
```bash
# 添加到 ~/.bashrc 或 ~/.bash_profile
export LESSCHARSET=utf-8
```

**问题3：网络连接问题**
```bash
# 设置代理（如需要，替换为您的代理地址和端口）
git config --global http.proxy http://proxy-server:port
git config --global https.proxy https://proxy-server:port

# 取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy

# 增加超时时间
git config --global http.postBuffer 524288000
git config --global http.lowSpeedLimit 0
git config --global http.lowSpeedTime 999999
```

### 6. 推荐的全局配置

```bash
# 创建快捷命令（alias）
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# 使用示例
git st  # 等同于 git status
git lg  # 美化的日志显示
```

## 一、SSH密钥设置与配置

### 1. 生成SSH密钥（按操作系统）

**Windows系统：**
```bash
# 打开 Git Bash 或 PowerShell

# 检查是否已有SSH密钥
ls ~/.ssh
# 或在PowerShell中
dir $HOME\.ssh

# 生成新的SSH密钥（推荐使用ed25519）
ssh-keygen -t ed25519 -C "your_email@example.com"
# 如果系统不支持ed25519，使用RSA
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# 按提示操作：
# 1. 保存位置：直接回车使用默认路径 C:\Users\你的用户名\.ssh\id_ed25519
# 2. 设置密码：可选，建议设置以增加安全性
```

**macOS系统：**
```bash
# 打开终端（Terminal）

# 检查是否已有SSH密钥
ls -al ~/.ssh

# 生成新的SSH密钥（推荐使用ed25519）
ssh-keygen -t ed25519 -C "your_email@example.com"
# 如果使用旧版macOS（<10.15），使用RSA
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# 按提示操作：
# 1. 保存位置：直接回车使用默认路径 /Users/你的用户名/.ssh/id_ed25519
# 2. 设置密码：可选，建议设置以增加安全性
```

**Linux系统：**
```bash
# 打开终端

# 检查是否已有SSH密钥
ls -al ~/.ssh

# 生成新的SSH密钥（推荐使用ed25519）
ssh-keygen -t ed25519 -C "your_email@example.com"
# 如果系统不支持ed25519（非常旧的版本），使用RSA
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# 按提示操作：
# 1. 保存位置：直接回车使用默认路径 /home/你的用户名/.ssh/id_ed25519
# 2. 设置密码：可选，建议设置以增加安全性
```

### 2. 将SSH密钥添加到ssh-agent（按操作系统）

**Windows系统：**
```bash
# 方式一：使用Git Bash
# 启动ssh-agent
eval "$(ssh-agent -s)"

# 添加SSH私钥
ssh-add ~/.ssh/id_ed25519
# 或
ssh-add ~/.ssh/id_rsa

# 方式二：使用PowerShell（Windows 10+）
# 注意：设置自动启动会使ssh-agent持续运行，这可能带来安全风险
# 仅在个人开发机器上使用，不建议在共享或公共机器上使用
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent

# 添加SSH私钥
ssh-add $HOME\.ssh\id_ed25519
```

**macOS系统：**
```bash
# macOS 12 (Monterey) 及更新版本
# ssh-agent 自动运行，直接添加密钥

# 添加SSH私钥到agent并保存到钥匙串
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
# 或
ssh-add --apple-use-keychain ~/.ssh/id_rsa

# macOS 11 及更早版本
ssh-add -K ~/.ssh/id_ed25519

# 配置SSH自动加载密钥（推荐）
# 创建或编辑 ~/.ssh/config 文件
# 注意：macOS使用 `Host *` 配合钥匙串功能，对所有SSH连接有效
cat >> ~/.ssh/config << EOF
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
EOF
```

**Linux系统：**
```bash
# 启动ssh-agent
eval "$(ssh-agent -s)"

# 添加SSH私钥到agent
ssh-add ~/.ssh/id_ed25519
# 或
ssh-add ~/.ssh/id_rsa

# 配置SSH自动加载密钥（可选）
# 编辑 ~/.ssh/config 文件
# 注意：Linux通常针对特定主机配置，如只为GitHub设置
mkdir -p ~/.ssh
cat >> ~/.ssh/config << EOF
Host github.com
  AddKeysToAgent yes
  IdentityFile ~/.ssh/id_ed25519
EOF

# 设置正确的权限
chmod 600 ~/.ssh/config
```

### 3. 将SSH公钥添加到GitHub

**Windows系统：**
```bash
# 方式一：使用Git Bash
cat ~/.ssh/id_ed25519.pub
# 或
cat ~/.ssh/id_rsa.pub

# 方式二：使用PowerShell
Get-Content $HOME\.ssh\id_ed25519.pub
# 或使用type命令
type $HOME\.ssh\id_ed25519.pub

# 方式三：使用clip命令直接复制到剪贴板
clip < ~/.ssh/id_ed25519.pub  # Git Bash
Get-Content $HOME\.ssh\id_ed25519.pub | clip  # PowerShell
```

**macOS系统：**
```bash
# 方式一：查看并手动复制
cat ~/.ssh/id_ed25519.pub
# 或
cat ~/.ssh/id_rsa.pub

# 方式二：直接复制到剪贴板（推荐）
pbcopy < ~/.ssh/id_ed25519.pub
# 或
pbcopy < ~/.ssh/id_rsa.pub

# 复制后会提示：公钥已复制到剪贴板
```

**Linux系统：**
```bash
# 方式一：查看并手动复制
cat ~/.ssh/id_ed25519.pub
# 或
cat ~/.ssh/id_rsa.pub

# 方式二：使用xclip复制到剪贴板（需先安装xclip）
# Ubuntu/Debian
sudo apt install xclip
xclip -selection clipboard < ~/.ssh/id_ed25519.pub

# Fedora
sudo dnf install xclip
xclip -selection clipboard < ~/.ssh/id_ed25519.pub

# 方式三：使用xsel（替代工具）
sudo apt install xsel
xsel --clipboard < ~/.ssh/id_ed25519.pub
```

**在GitHub添加公钥（所有系统通用）：**
1. 登录GitHub账号
2. 点击右上角头像 → Settings（设置）
3. 左侧菜单选择 "SSH and GPG keys"
4. 点击绿色按钮 "New SSH key"
5. 填写信息：
   - **Title（标题）**：自定义名称，如 "Work Laptop - Windows" 或 "Personal MacBook"
   - **Key type（密钥类型）**：保持默认 "Authentication Key"
   - **Key（密钥）**：粘贴复制的公钥内容（以 `ssh-ed25519` 或 `ssh-rsa` 开头）
6. 点击 "Add SSH key" 按钮
7. 如提示，输入GitHub密码确认

### 4. 测试SSH连接（所有系统通用）

```bash
# 测试SSH连接
ssh -T git@github.com

# 首次连接会提示：
# The authenticity of host 'github.com (IP地址)' can't be established.
# 输入 yes 继续

# 成功连接后会显示：
# Hi username! You've successfully authenticated, but GitHub does not provide shell access.

# 如果连接失败，使用详细模式排查
ssh -vT git@github.com
```

### 5. 常见SSH问题排查

**问题1：ssh-add报错"Could not open a connection to your authentication agent"**
```bash
# Windows (Git Bash)
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Windows (PowerShell)
Start-Service ssh-agent
ssh-add $HOME\.ssh\id_ed25519

# macOS/Linux
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**问题2：Permission denied (publickey)**
```bash
# 1. 确认SSH密钥已添加到ssh-agent
ssh-add -l

# 2. 确认公钥已添加到GitHub
# 访问 https://github.com/settings/keys 检查

# 3. 检查SSH配置文件权限（Linux/macOS）
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# 4. 测试详细输出
ssh -vT git@github.com
```

**问题3：macOS钥匙串问题（密码重复输入）**
```bash
# 将SSH密钥添加到macOS钥匙串
ssh-add --apple-use-keychain ~/.ssh/id_ed25519

# 配置~/.ssh/config自动加载
cat >> ~/.ssh/config << EOF
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
EOF
```

## 二、仓库连接与初始化

### 1. 克隆仓库
```bash
# 使用SSH链接克隆
git clone git@github.com:username/repository.git

# 进入项目目录
cd repository
```

### 2. 配置用户信息
```bash
# 设置全局用户信息（建议每个仓库单独设置）
git config user.name "Your Name"
git config user.email "your_email@example.com"

# 为特定仓库设置（推荐）
git config --local user.name "Your Name"
git config --local user.email "your_email@example.com"
```

## 三、分支管理规范

### 1. 分支命名规范
- **主分支**：`main` 或 `master`
- **功能分支**：`feat/简短描述`（如 `feat/user-authentication`）
- **修复分支**：`fix/问题描述`（如 `fix/login-error`）
- **热修复**：`hotfix/紧急问题`（如 `hotfix/critical-security`）
- **发布分支**：`release/版本号`（如 `release/v1.2.0`）

### 2. 创建新功能分支
```bash
# 首先确保在main分支并获取最新代码
git checkout main
git pull origin main

# 创建并切换到新功能分支
git checkout -b feat/your-feature-name

# 或分开操作
git branch feat/your-feature-name
git checkout feat/your-feature-name
```

## 四、开发工作流程

### 1. 日常开发步骤
```bash
# 1. 开始工作前，同步主分支最新代码
git checkout main
git pull origin main

# 2. 切换到自己的功能分支
git checkout feat/your-feature-name

# 3. 如果分支已存在，合并主分支最新代码
git merge main
# 或使用rebase（保持提交历史整洁）
git rebase main

# 4. 开始编码...
```

### 2. 提交更改
```bash
# 查看修改状态
git status

# 查看具体更改内容
git diff

# 添加修改文件到暂存区
git add .  # 添加所有修改
# 或
git add file1.js file2.js  # 添加特定文件

# 提交更改（使用有意义的提交信息）
git commit -m "feat: 添加用户登录功能

- 实现JWT认证
- 添加登录表单验证
- 优化错误处理

Closes #123"  # 关联Issue

# 推送到远程分支
git push origin feat/your-feature-name
```

### 3. 提交信息规范
使用Conventional Commits格式：
- `feat:` 新功能
- `fix:` 修复bug
- `docs:` 文档更新
- `style:` 代码格式调整
- `refactor:` 重构代码
- `test:` 测试相关
- `chore:` 构建过程或工具更改

## 五、创建合并请求（Pull Request）

### 1. 在GitHub上创建PR
1. 推送分支后访问GitHub仓库页面
2. 点击 "Compare & pull request" 按钮
3. 填写PR信息：
   - **标题**：清晰描述改动（如 "feat: 添加用户登录功能"）
   - **描述**：
     - 改动的目的
     - 相关Issue编号
     - 测试说明
     - 截图（如涉及UI）
   - **Reviewers**：指定代码审查人员
   - **Assignees**：指定处理人员
   - **Labels**：添加标签（如 `enhancement`、`bug`）
   - **Projects**：关联项目
   - **Milestone**：关联里程碑

### 2. PR模板示例
```markdown
## 变更描述
简要说明本次PR的目的和主要内容

## 相关Issue
关联的Issue编号，如：Closes #123, Fixes #456

## 改动类型
- [ ] 新功能（feat）
- [ ] 修复（fix）
- [ ] 文档更新（docs）
- [ ] 代码样式调整（style）
- [ ] 重构（refactor）
- [ ] 测试相关（test）
- [ ] 其他（chore）

## 检查清单
- [ ] 代码遵循项目规范
- [ ] 已进行自测
- [ ] 添加/更新了相关测试
- [ ] 文档已更新
- [ ] 代码审查意见已处理

## 测试说明
描述如何进行测试或验证

## 截图（如适用）
```

## 六、代码审查与合并

### 1. 代码审查流程
- 等待至少1-2位审查员批准
- 所有CI检查通过
- 解决审查意见
- 更新分支解决冲突

### 2. 解决冲突
```bash
# 当PR有冲突时
git checkout feat/your-feature-name
git fetch origin
git merge origin/main
# 或
git rebase origin/main

# 手动解决冲突后
git add .
git commit -m "resolve conflicts"
git push origin feat/your-feature-name
```

### 3. 合并PR
- **Squash and merge**：将多个commit合并为一个（推荐）
- **Rebase and merge**：保持线性历史
- **Create a merge commit**：保留所有提交历史

## 七、最佳实践

### 1. 分支生命周期管理
每个功能分支应遵循清晰的生命周期：从主分支创建 → 开发提交 → 定期同步主分支变更 → 发起合并请求 → 代码审查 → 测试验证 → 合并回主分支 → 删除远程分支。建议在合并PR后立即删除远程功能分支，保持仓库整洁，同时可在本地保留分支以备后续参考。对于已发布版本的热修复，应从发布分支创建`hotfix/`分支，修复后同时合并到主分支和发布分支，确保代码同步。

### 2. 合理配置.gitignore文件
项目根目录的`.gitignore`文件是防止敏感信息和无关文件进入版本库的关键。应根据项目类型（如Node.js、Python、Java等）使用相应的模板，并添加项目特定的忽略项，如本地配置文件（`.env.local`、`config/development.yml`）、IDE目录（`.vscode/`、`.idea/`）、系统文件（`.DS_Store`、`Thumbs.db`）以及编译输出目录（`dist/`、`build/`、`*.class`）。建议团队统一维护该文件，避免将个人开发环境产生的临时文件提交至仓库。

### 3. 提交原子化与频率
每次提交应代表一个逻辑上完整的变更单元，避免将多个不相关功能或修复混在同一提交中。提交信息需清晰描述“为什么”进行此次变更，而不仅仅是“做了什么”。建议频繁提交（一天多次），这不仅能减少代码丢失风险，也便于后期定位问题。在推送前，可使用`git rebase -i`交互式整理本地提交历史，将琐碎提交合并为更有意义的单元。

### 4. 善用.gitkeep文件
Git无法追踪空目录。若需保留某个空目录结构（如`logs/`、`uploads/`），可在其中创建名为`.gitkeep`的空文件并将其提交，以此实现目录占位。相较于随意放置文件，这种做法更具语义性。

### 5. 保护主分支与代码审查文化
在仓库设置中，应为主分支（如`main`）启用分支保护规则，通常要求：所有合并必须通过Pull Request、必须经过指定数量的代码审查批准、必须通过所有状态检查（CI）。这确保了代码质量。团队应培养积极的代码审查文化，审查时聚焦于代码逻辑、设计、可读性与潜在风险，并提出建设性意见。

### 6. 及时同步与冲突预防
养成每天开始工作前和提交前，先从远程拉取最新变更的习惯。使用`git pull --rebase`可以保持提交历史的线性整洁。鼓励团队成员在独立的功能模块上工作，减少代码重叠。当需要修改他人代码时，优先沟通。

### 7. 利用Git钩子与自动化
利用Git的客户端钩子（如`pre-commit`、`commit-msg`）自动化执行代码格式检查（Prettier, Black）、静态分析（ESLint, Pylint）或提交信息格式验证。这有助于在提交前捕获常见问题，统一团队代码风格。可将这些钩子脚本纳入版本控制，方便团队成员共享。
