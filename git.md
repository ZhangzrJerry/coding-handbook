# GitHub 团队合作开发指南

## 一、SSH密钥设置与配置

### 1. 生成SSH密钥
```bash
# 检查是否已有SSH密钥
ls -al ~/.ssh

# 生成新的SSH密钥（使用工作邮箱）
ssh-keygen -t ed25519 -C "your_email@example.com"
# 或使用RSA
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# 按提示操作（建议使用默认路径）
# 可选：设置密码增加安全性
```

### 2. 将SSH密钥添加到ssh-agent
```bash
# 启动ssh-agent
eval "$(ssh-agent -s)"

# 添加SSH私钥到代理
ssh-add ~/.ssh/id_ed25519
# 或
ssh-add ~/.ssh/id_rsa
```

### 3. 将SSH公钥添加到GitHub
```bash
# 复制公钥内容
cat ~/.ssh/id_ed25519.pub
# 或
cat ~/.ssh/id_rsa.pub
```

**在GitHub添加公钥：**
1. 登录GitHub → Settings → SSH and GPG keys
2. 点击 "New SSH key"
3. 标题：自定义名称（如 "Work Laptop"）
4. 密钥类型：保持默认
5. 粘贴复制的公钥内容
6. 点击 "Add SSH key"

### 4. 测试SSH连接
```bash
ssh -T git@github.com
# 看到 "Hi username! You've successfully authenticated..." 表示成功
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
