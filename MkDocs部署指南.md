# MkDocs网站部署到Linux云服务器指南

本指南将帮助您将MkDocs网站部署到Linux云服务器，实现公网访问。

## 方法一：使用Nginx + MkDocs静态文件

### 1. 准备工作

#### 1.1 在本地生成静态网站
```bash
# 在您的项目目录下执行
mkdocs build
```

这将在项目目录下生成一个`site`文件夹，包含所有静态HTML文件。

#### 1.2 上传文件到服务器
使用scp或rsync将整个项目文件夹上传到服务器：
```bash
# 使用scp上传
scp -r /path/to/your/mkdocs/project username@your-server-ip:/home/username/

# 或使用rsync（推荐，对于大文件夹更高效）
rsync -avz /path/to/your/mkdocs/project/ username@your-server-ip:/home/username/mkdocs-project/
```

### 2. 服务器配置

#### 2.1 安装必要软件
```bash
# 更新软件包列表
sudo apt update

# 安装Python和pip（如果尚未安装）
sudo apt install python3 python3-pip

# 安装Nginx
sudo apt install nginx

# 安装MkDocs
pip3 install mkdocs
```

#### 2.2 生成静态网站
```bash
# 进入项目目录
cd /home/username/mkdocs-project

# 生成静态网站
mkdocs build
```

#### 2.3 配置Nginx
创建一个新的Nginx配置文件：
```bash
sudo nano /etc/nginx/sites-available/mkdocs
```

添加以下内容（替换your-domain.com为您的域名或服务器IP）：
```nginx
server {
    listen 80;
    server_name your-domain.com;  # 或使用您的服务器IP

    root /home/username/mkdocs-project/site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # 如果您想使用域名，可以添加以下配置以支持HTTPS
    # listen 443 ssl;
    # ssl_certificate /path/to/your/certificate.crt;
    # ssl_certificate_key /path/to/your/private.key;
}
```

启用该配置：
```bash
# 创建符号链接
sudo ln -s /etc/nginx/sites-available/mkdocs /etc/nginx/sites-enabled/

# 测试配置
sudo nginx -t

# 重启Nginx
sudo systemctl restart nginx
```

### 3. 防火墙设置

如果您的服务器启用了防火墙（如ufw），请允许HTTP和HTTPS流量：
```bash
sudo ufw allow 'Nginx Full'
```

## 方法二：使用Docker部署（推荐）

### 1. 安装Docker
```bash
# 更新软件包列表
sudo apt update

# 安装Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# 启动Docker服务
sudo systemctl start docker
sudo systemctl enable docker
```

### 2. 创建Dockerfile
在您的项目根目录创建一个名为`Dockerfile`的文件：
```dockerfile
FROM python:3.9-slim

WORKDIR /app

# 安装MkDocs和主题
RUN pip install mkdocs mkdocs-material

# 复制项目文件
COPY . .

# 构建网站
RUN mkdocs build

# 使用Nginx提供静态文件服务
FROM nginx:alpine
COPY --from=0 /app/site /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 3. 构建和运行Docker容器
```bash
# 构建Docker镜像
docker build -t mkdocs-site .

# 运行容器
docker run -d -p 80:80 --name mkdocs-container mkdocs-site
```

## 方法三：使用Git自动部署（适合频繁更新）

### 1. 在服务器上设置Git仓库
```bash
# 安装Git
sudo apt install git

# 创建裸仓库
mkdir /home/username/mkdocs-git.git
cd /home/username/mkdocs-git.git
git init --bare
```

### 2. 设置Git钩子
创建post-receive钩子：
```bash
nano /home/username/mkdocs-git.git/hooks/post-receive
```

添加以下内容：
```bash
#!/bin/bash
GIT_REPO=/home/username/mkdocs-git.git
TMP_GIT_CLONE=/tmp/mkdocs
PUBLIC_WWW=/home/username/mkdocs-project

git clone $GIT_REPO $TMP_GIT_CLONE
cd $TMP_GIT_CLONE
mkdocs build
rm -rf $PUBLIC_WWW/site
cp -r $TMP_GIT_CLONE/site $PUBLIC_WWW/
rm -rf $TMP_GIT_CLONE
```

使钩子可执行：
```bash
chmod +x /home/username/mkdocs-git.git/hooks/post-receive
```

### 3. 在本地设置远程仓库
```bash
# 在本地项目目录中
git remote add deploy username@your-server-ip:/home/username/mkdocs-git.git

# 推送更改到服务器
git push deploy master
```

## 方法四：使用GitHub Actions + 云服务器（自动化部署）

### 1. 在GitHub仓库中设置Actions
在项目根目录创建`.github/workflows/deploy.yml`：
```yaml
name: Deploy MkDocs

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.x'
        
    - name: Install dependencies
      run: |
        pip install mkdocs mkdocs-material
        
    - name: Build site
      run: mkdocs build
      
    - name: Deploy to server
      uses: appleboy/ssh-action@v0.1.4
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /path/to/your/mkdocs-project
          git pull origin main
          mkdocs build
```

### 2. 设置GitHub Secrets
在GitHub仓库的Settings > Secrets中添加：
- `HOST`: 您的服务器IP
- `USERNAME`: 服务器用户名
- `SSH_KEY`: 您的SSH私钥

## 安全建议

1. **使用HTTPS**：考虑使用Let's Encrypt免费SSL证书
2. **防火墙配置**：只开放必要的端口
3. **定期更新**：保持系统和软件包最新
4. **备份**：定期备份您的网站内容

## 访问您的网站

完成上述步骤后，您可以通过以下方式访问您的网站：
- 使用服务器IP：`http://your-server-ip`
- 使用域名：`http://your-domain.com`（如果配置了域名）

## 故障排除

1. **Nginx 403错误**：检查文件权限
2. **Nginx 404错误**：检查root路径是否正确
3. **无法访问**：检查防火墙设置和Nginx状态

## 更新网站

对于方法一和方法二：
1. 在本地更新内容
2. 重新生成静态文件（`mkdocs build`）
3. 上传到服务器

对于方法三和方法四：推送Git更改即可自动更新