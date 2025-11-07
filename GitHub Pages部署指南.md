# 使用GitHub Pages部署MkDocs网站指南

GitHub Pages是一个免费的静态网站托管服务，非常适合部署MkDocs网站。本指南将详细介绍如何使用GitHub Pages部署您的MkDocs网站。

## 方法一：使用GitHub Actions自动部署（推荐）

### 1. 准备工作

#### 1.1 创建GitHub仓库
1. 登录GitHub账户
2. 点击右上角的"+"号，选择"New repository"
3. 输入仓库名称（例如：`mkdocs-site`）
4. 选择"Public"（公开仓库）或"Private"（私有仓库，私有仓库需要付费的GitHub账户才能使用Pages）
5. 点击"Create repository"

#### 1.2 将本地项目推送到GitHub
```bash
# 初始化Git仓库（如果尚未初始化）
git init

# 添加所有文件到暂存区
git add .

# 提交更改
git commit -m "Initial commit"

# 添加远程仓库（替换YOUR_USERNAME为您的GitHub用户名）
git remote add origin https://github.com/YOUR_USERNAME/mkdocs-site.git

# 推送到GitHub
git push -u origin main
```

### 2. 设置GitHub Actions

#### 2.1 创建工作流文件
在项目根目录创建以下目录结构：`.github/workflows/`，然后在该目录下创建`deploy.yml`文件：

```yaml
name: Deploy MkDocs

on:
  push:
    branches: [ main ]  # 当推送到main分支时触发
  pull_request:
    branches: [ main ]  # 当创建针对main分支的PR时触发

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout
      uses: actions/checkout@v4
      
    - name: Setup Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.x'
        
    - name: Install dependencies
      run: |
        pip install mkdocs mkdocs-material
        
    - name: Build site
      run: mkdocs build
      
    - name: Upload artifact
      uses: actions/upload-pages-artifact@v2
      with:
        path: ./site

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    steps:
    - name: Deploy to GitHub Pages
      id: deployment
      uses: actions/deploy-pages@v2
```

#### 2.2 启用GitHub Pages
1. 进入您的GitHub仓库
2. 点击"Settings"选项卡
3. 在左侧菜单中找到"Pages"
4. 在"Build and deployment"部分，将"Source"设置为"GitHub Actions"

### 3. 部署和访问

1. 将`deploy.yml`文件推送到GitHub：
```bash
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Actions workflow"
git push origin main
```

2. 等待GitHub Actions完成构建（可以在"Actions"选项卡中查看进度）

3. 构建完成后，您的网站将部署在：
   `https://YOUR_USERNAME.github.io/mkdocs-site/`

## 方法二：使用mkdocs-gh-deploy插件

### 1. 创建GitHub仓库
首先，您需要按照方法一中的步骤1.1创建GitHub仓库，并将本地项目推送到GitHub。这是使用mkdocs-gh-deploy插件的前提条件。

### 2. 安装插件
```bash
pip install mkdocs-gh-deploy
```

### 3. 修改mkdocs.yml
在您的`mkdocs.yml`文件中添加以下配置：
```yaml
site_name: 公务员考试笔记

# 其他配置...

plugins:
  - search
  - gh-deploy:
      remote_branch: gh-pages  # 部署到gh-pages分支
```

### 3. 部署到GitHub Pages
```bash
# 构建并部署到GitHub Pages
mkdocs gh-deploy

# 或者使用强制部署（覆盖现有内容）
mkdocs gh-deploy --force
```

### 4. 启用GitHub Pages
1. 进入您的GitHub仓库
2. 点击"Settings"选项卡
3. 在左侧菜单中找到"Pages"
4. 在"Build and deployment"部分，将"Source"设置为"Deploy from a branch"
5. 在"Branch"下拉菜单中选择"gh-pages"分支
6. 文件夹选择"/ (root)"
7. 点击"Save"

## 方法三：手动部署（不推荐）

### 1. 创建GitHub仓库
首先，您需要按照方法一中的步骤1.1创建GitHub仓库，并将本地项目推送到GitHub。这是手动部署的前提条件。

### 2. 本地构建
```bash
# 构建静态网站
mkdocs build
```

### 3. 创建gh-pages分支
```bash
# 创建并切换到gh-pages分支
git checkout --orphan gh-pages

# 清空工作目录
git rm -rf .

# 复制构建的文件到工作目录
cp -r site/* .

# 添加所有文件
git add .

# 提交更改
git commit -m "Deploy to GitHub Pages"

# 推送到GitHub
git push origin gh-pages
```

### 3. 启用GitHub Pages
按照方法二中的步骤启用GitHub Pages，选择"gh-pages"分支。

## 自定义域名（可选）

### 1. 添加CNAME文件
在`docs`目录下创建`CNAME`文件，内容为您的域名：
```
your-custom-domain.com
```

### 2. 配置DNS
在您的域名提供商处添加以下DNS记录：
- 类型：CNAME
- 名称：www（或@）
- 值：YOUR_USERNAME.github.io
- TTL：自动

### 3. 在GitHub中启用自定义域名
1. 进入仓库的"Settings" > "Pages"
2. 在"Custom domain"字段中输入您的域名
3. 勾选"Enforce HTTPS"
4. 点击"Save"

## 常见问题解决

### 1. 图片不显示
- 确保图片路径使用相对路径
- 检查图片文件名是否正确（大小写敏感）
- 确保图片文件已提交到仓库

### 2. 样式不正确
- 检查`mkdocs.yml`中的主题配置
- 确保所有必要的CSS文件已包含

### 3. 构建失败
- 检查GitHub Actions的日志
- 确保所有依赖项已正确安装
- 检查Markdown文件语法是否正确

### 4. 部署后网站未更新
- 清除浏览器缓存
- 检查GitHub Actions是否成功完成
- 确保更改已推送到正确的分支

## 高级配置

### 1. 使用自定义主题
在`mkdocs.yml`中配置：
```yaml
theme:
  name: material
  palette:
    primary: blue
    accent: blue
  font:
    text: Roboto
    code: Roboto Mono
```

### 2. 添加插件
```yaml
plugins:
  - search
  - minify:
      minify_html: true
  - git-revision-date-localized:
      type: datetime
      timezone: Asia/Shanghai
```

### 3. 自定义CSS和JS
在`mkdocs.yml`中添加：
```yaml
extra_css:
  - stylesheets/extra.css

extra_javascript:
  - javascripts/extra.js
```

## 更新网站

使用GitHub Actions自动部署时，只需将更改推送到main分支：
```bash
git add .
git commit -m "Update content"
git push origin main
```

GitHub Actions将自动构建并部署您的网站。

## 总结

GitHub Pages是托管MkDocs网站的绝佳选择，特别是对于开源项目和个人博客。使用GitHub Actions自动部署是最推荐的方法，它可以确保您的网站始终保持最新状态，而无需手动干预。