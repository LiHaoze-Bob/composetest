# Docker 开发流程实例 README

## 项目简介
本文档总结基于 Docker 进行应用开发的完整流程，包含环境配置、容器构建、服务启动及常见问题解决，以 Python Flask + Redis 多容器应用为例。

**实例见菜鸟教程**[runoob](https://www.runoob.com/docker/docker-compose.html)


## 一、环境准备
### 1. 安装工具
- **Docker**：用于构建和运行容器（[下载地址](https://www.docker.com/get-started)）
- **Docker Compose**：用于编排多容器应用（通常随 Docker 一起安装）
- 验证安装：
  ```bash
  docker --version       # 查看 Docker 版本
  docker-compose --version  # 查看 Compose 版本
  ```


## 二、项目结构
推荐的基础目录结构：
```
project/
├── app.py               # 应用主代码（如 Flask 应用）
├── requirements.txt     # 应用依赖（如 Flask、redis）
├── Dockerfile           # 构建应用镜像的配置文件
└── docker-compose.yml   # 多容器编排配置文件
```


## 三、核心配置文件详解

### 1. Dockerfile（构建应用镜像）
定义如何打包应用及运行环境：
```dockerfile
# 基础镜像（Python 3.7 轻量版本）
FROM python:3.7-alpine

# 设置工作目录
WORKDIR /code

# 环境变量（如 Flask 配置）
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0  # 允许容器外部访问

# 安装系统依赖（如需编译库）
RUN apk add --no-cache gcc musl-dev linux-headers

# 复制依赖文件并安装
COPY requirements.txt .
RUN pip install -r requirements.txt

# 复制项目代码到容器
COPY . .

# 启动命令（运行 Flask 服务）
CMD ["flask", "run"]
```


### 2. requirements.txt（应用依赖）
列出应用所需的 Python 库：
```txt
flask==2.0.1
redis==4.3.4
```


### 3. docker-compose.yml（多容器编排）
定义应用服务、网络、端口映射等：
```yaml
services:
  web:  # Flask 应用服务
    build: .  # 基于当前目录的 Dockerfile 构建镜像
    ports:
      - "5001:5000"  # 宿主机端口:容器端口（避免 5000 端口冲突）
    depends_on:
      - redis  # 依赖 redis 服务，确保 redis 先启动
    volumes:
      - .:/code  # 本地目录挂载到容器，实现代码热更新

  redis:  # Redis 服务
    image: "redis:alpine"  # 直接使用官方 Redis 轻量镜像
```


## 四、开发流程步骤

### 1. 编写应用代码
以简单的 Flask + Redis 应用为例（`app.py`）：
```python
from flask import Flask
import redis

app = Flask(__name__)
r = redis.Redis(host='redis', port=6379)  # 连接 redis 服务（容器名作为主机名）

@app.route('/')
def hello():
    r.incr('hits')
    return f"Hello! This page has been visited {r.get('hits').decode('utf-8')} times."

if __name__ == '__main__':
    app.run()
```


### 2. 构建并启动容器
在项目根目录执行：
```bash
# 构建镜像并启动所有服务（首次运行或配置变更后）
docker-compose up --build

# 后台运行（可选）
docker-compose up -d
```

启动成功后，终端会显示服务日志，类似：
```
web-1    |  * Running on http://0.0.0.0:5000
redis-1  | 1:M 01 Jan 00:00:00.000 * Ready to accept connections
```


### 3. 访问应用
通过宿主机浏览器访问：
```
http://localhost:5001  # 对应 docker-compose 中配置的宿主机端口 5001
```


### 4. 停止服务
```bash
# 停止并保留容器
docker-compose stop

# 停止并删除容器、网络（保留镜像）
docker-compose down

# 停止并删除所有（镜像、容器、缓存）
docker-compose down --rmi all
```


## 五、常见问题及解决

### 1. 端口占用（`address already in use`）
- 现象：启动时提示端口被占用（如 5000 端口）。
- 解决：
  ```bash
  # 查找占用端口的进程（macOS/Linux）
  lsof -i :5000
  # 终止进程（替换 PID 为实际进程 ID）
  kill -9 PID
  # 或修改 docker-compose.yml 中的端口映射（如 5001:5000）
  ```


### 2. 镜像拉取失败（`failed to resolve reference`）
- 现象：无法拉取 Redis 或 Python 镜像，提示网络超时。
- 解决：
  - 配置国内镜像加速器（如阿里云）：
    ```json
    # Docker 桌面端 -> Settings -> Docker Engine
    { "registry-mirrors": ["https://xxxx.mirror.aliyuncs.com"] }
    ```
  - 检查网络代理或 DNS 配置（推荐使用 8.8.8.8 或 114.114.114.114）。


### 3. 文件复制错误（`not found`）
- 现象：构建时提示 `requirements.txt` 或代码文件不存在。
- 解决：
  - 确保文件名称拼写正确（如 `requirements.txt` 而非 `requirement.txt`）。
  - 检查文件是否在项目根目录（与 Dockerfile 同级）。
  - 确认 `.dockerignore` 文件未排除必要文件。


## 六、总结
通过 Docker 可实现开发环境的标准化和隔离，结合 Docker Compose 能轻松管理多容器应用。核心优势：
- 环境一致性：避免“本地能跑，部署失败”问题
- 快速迭代：代码挂载实现热更新，无需反复构建镜像
- 简化协作：通过配置文件共享开发环境，减少“环境配置”沟通成本

按上述流程，可快速搭建、运行和调试基于 Docker 的应用。