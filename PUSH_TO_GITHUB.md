# 推送到 GitHub 指南

本仓库已经在本地完全配置好，只需要推送到 GitHub。以下是完成推送的步骤：

## 方法 1：使用浏览器创建仓库并推送（推荐）

1. **在 GitHub 上创建新仓库**
   - 访问：https://github.com/new
   - 仓库名称：`tech-interview-project-guide`
   - 描述：`AI Prompt templates for technical interview preparation - project analysis, architecture diagrams, and resume writing`
   - 选择 **Public** 或 **Private**
   - **不要**勾选 "Initialize this repository with a README"
   - 点击 "Create repository"

2. **推送本地代码**
   
   在终端中执行：
   ```bash
   cd /Users/hang/Desktop/projects/tech-interview-project-guide
   git push -u origin main
   ```

   如果提示需要认证，请按照 GitHub 的提示操作（可能需要使用 Personal Access Token）。

## 方法 2：使用 GitHub CLI（如果已安装）

```bash
cd /Users/hang/Desktop/projects/tech-interview-project-guide
gh repo create tech-interview-project-guide --public --source=. --remote=origin --push
```

## 方法 3：配置 SSH 密钥后推送

1. **生成 SSH 密钥**（如果还没有）：
   ```bash
   ssh-keygen -t ed25519 -C "hang716716@gmail.com"
   ```

2. **添加 SSH 密钥到 GitHub**：
   - 复制公钥：`cat ~/.ssh/id_ed25519.pub`
   - 访问：https://github.com/settings/keys
   - 点击 "New SSH key"
   - 粘贴公钥并保存

3. **更改远程仓库 URL 为 SSH**：
   ```bash
   cd /Users/hang/Desktop/projects/tech-interview-project-guide
   git remote set-url origin git@github.com:HUHANG716/tech-interview-project-guide.git
   git push -u origin main
   ```

## 如果遇到认证问题

### 使用 Personal Access Token (PAT)

1. 创建 PAT：https://github.com/settings/tokens
   - 选择 "Generate new token (classic)"
   - 勾选 `repo` 权限
   - 生成并复制 token

2. 推送时使用 token：
   ```bash
   git push -u origin main
   ```
   - Username：输入您的 GitHub 用户名 `HUHANG716`
   - Password：粘贴您的 Personal Access Token（不是密码）

## 验证推送成功

推送成功后，访问：
https://github.com/HUHANG716/tech-interview-project-guide

您应该能看到所有文件和 README。

---

## 已完成的工作

✅ 创建项目目录结构  
✅ 初始化 Git 仓库  
✅ 创建所有 Prompt 文件  
✅ 创建 README.md  
✅ 创建示例文件  
✅ 创建 LICENSE 和 .gitignore  
✅ 本地 Git 提交  
✅ 添加远程仓库地址  

⏳ 等待推送到 GitHub（需要身份验证）

