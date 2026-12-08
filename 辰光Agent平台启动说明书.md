# 辰光 Agent 平台 — 启动说明书

> 适用：本仓库当前版本
> 最后更新：2026-12-09

## 一、项目简介

辰光 Agent 平台是一站式 AI Agent 管理平台，包含模型管理、Prompt 编排、知识库 RAG、工具调用、Agent 版本发布等模块。

| 层 | 技术栈 |
|----|--------|
| 后端 | FastAPI + SQLAlchemy 2.0（异步）+ SQLite（本地免 Docker） |
| 前端 | React 19 + TypeScript + Vite |
| 缓存 | fakeredis（内存实现，无需安装 Redis） |
| 对象存储 | MinIO（可选，未启动时仅文件上传功能不可用） |

## 二、环境要求

| 软件 | 版本要求 | 说明 |
|------|----------|------|
| Python | 3.10 及以上 | 安装时务必勾选 **"Add Python to PATH"** |
| Node.js | 18 及以上 | 前端运行必需（自带 npm） |
| 操作系统 | Windows 10 / 11 | |

> MySQL / Redis / MinIO 在本地开发时**均不需要**，项目已内置 SQLite + fakeredis 作为替代。

## 三、一键启动（推荐）

1. 双击项目根目录下的 `start.bat`。
2. 脚本按顺序自动完成以下 5 步：

   | 步骤 | 说明 |
   |------|------|
   | [1/5] | 检查 Python 环境，虚拟环境损坏时自动重建 |
   | [2/5] | 检查并安装后端依赖（首次运行需数分钟） |
   | [3/5] | 初始化 / 升级数据库 |
   | [4/5] | 检查并安装前端依赖 |
   | [5/5] | 启动前后端服务并打开浏览器 |

3. 首次运行会安装依赖、初始化数据库，耗时较长，请耐心等待，不要中途关闭窗口。

### 启动成功后

| 项目 | 地址 |
|------|------|
| 前端界面 | http://localhost:5173 |
| 后端 API 文档 | http://localhost:8080/docs |
| 健康检查 | http://localhost:8080/health |
| 默认账号 | `admin` / `123456` |

## 四、手动启动

需要分别启动前后端时：

```bash
# 后端（在项目根目录）
.venv\Scripts\python.exe -m uvicorn src.main:app --host 127.0.0.1 --port 8080

# 前端（在 app 目录）
cd app
npm.cmd run dev
```

> 首次手动启动前，请先执行：
> ```bash
> .venv\Scripts\python.exe -m pip install -r requirements.txt
> .venv\Scripts\python.exe bootstrap_db.py
> cd app && npm.cmd install
> ```

## 五、常见问题排查

### 1. 虚拟环境损坏（"依赖安装失败" / "did not find executable"）
- **现象**：运行 `start.bat` 后报依赖安装失败，或提示 `did not find executable at ...`。
- **原因**：`.venv` 记录的 Python 路径失效（Python 重装、更换目录或更换用户后常见）。
- **解决**：新版 `start.bat` 会自动检测并重建。也可手动删除 `.venv` 目录后重新运行 `start.bat`。

### 2. 缺少 minio 模块（`ModuleNotFoundError: No module named 'minio'`）
- **现象**：后端启动报缺少 `minio`。
- **原因**：`requirements.txt` 曾缺失该依赖（已修复并补充 `minio==7.2.20`）。
- **解决**：若仍出现，手动执行：
  ```bash
  .venv\Scripts\python.exe -m pip install minio
  ```

### 3. 未检测到 Node.js/npm
- **现象**：提示「未检测到 Node.js/npm」。
- **原因**：未安装 Node.js 或未加入 PATH。
- **解决**：前往 <https://nodejs.org> 下载 LTS 版本安装（默认会自动配置 PATH），安装后重新运行 `start.bat`。

### 4. 后端依赖安装慢 / 失败
- **现象**：`pip install` 卡住或超时。
- **原因**：默认 PyPI 源网络不稳定。
- **解决**：切换国内镜像后重试：
  ```bash
  .venv\Scripts\python.exe -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
  ```

### 5. 端口被占用
- **现象**：提示「端口 8080 / 5173 已被占用」。
- **解决**：关闭占用端口的程序，或查看占用进程：
  ```bash
  netstat -ano | findstr :8080
  ```

### 6. 启动慢约 20 秒 / 日志出现 "minio 桶创建失败"
- **现象**：后端启动耗时约 20 秒，日志显示 MinIO 连接失败。
- **原因**：本地未运行 MinIO，客户端重试连接超时。
- **说明**：属**正常现象**，仅文件上传功能暂不可用，不影响其它功能。如需文件上传，可启动可选基础设施：
  ```bash
  docker compose -f docker/docker-compose.yaml up -d
  ```

## 六、停止服务

直接关闭两个弹出的命令行窗口即可，窗口标题分别为：
- `辰光Agent-后端 8080`
- `辰光Agent-前端 5173`

## 七、目录与数据说明

| 路径 | 说明 |
|------|------|
| `chenguang.db` | SQLite 数据库文件（删除后重新运行 `start.bat` 会重建演示数据） |
| `.venv/` | Python 虚拟环境（可安全删除，脚本会自动重建） |
| `app/node_modules/` | 前端依赖 |
| `logs/` | 运行日志 |
| `.env` | 环境变量配置（可选，复制 `.env.example` 生成） |

## 八、本次修复内容

1. `start.bat` 增加虚拟环境有效性校验，损坏时自动重建 `.venv`。
2. `requirements.txt` 补充缺失的 `minio` 依赖。
3. `start.bat` 增加 Node.js/npm 检测，缺失时给出明确安装提示。
