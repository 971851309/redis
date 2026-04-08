# redis

## 1. 项目概述

本目录为 **Redis for Windows** 发行包内容（可执行程序、调试符号、说明文档与示例配置）。用于在 Windows 上启动 Redis 服务器（默认监听配置见 `redis.windows.conf` 中 `port 6379`）。不包含自研应用源码。

## 2. 技术栈

### 前端

无。

### 后端

- Redis 服务器进程（`redis-server.exe` 等，以目录内实际文件名为准）

### 数据库

- Redis 内存数据存储（键值、列表等原生数据结构）

### 开发工具与运维

- Windows 服务配置：`redis.windows-service.conf`
- 说明文档：`Redis on Windows.docx`、`Redis on Windows Release Notes.docx`
- 诊断工具：`redis-check-aof.exe`、`redis-check-dump.exe`、`redis-benchmark.exe` 等

## 3. 项目架构

Redis 为**单进程多线程模型**的服务端程序（具体实现以官方为准）。从使用者视角：

- 客户端通过 TCP（默认 6379）连接服务器。
- 服务器按 `redis.windows.conf` 中参数决定端口、超时、持久化策略等。
- 可选安装为 Windows 服务（由 `redis.windows-service.conf` 描述）。

本目录不构成“微服务”或多模块业务系统，而是运行时与其工具链。

## 4. 目录结构

```
redis/
├── README.md
├── redis.windows.conf           # 常规启动用配置示例（含 port 6379 等）
├── redis.windows-service.conf    # 作为 Windows 服务运行时的配置模板
├── Redis on Windows.docx         # 平台说明文档
├── Redis on Windows Release Notes.docx
├── Windows Service Documentation.docx
├── redis-server.exe（及同类可执行文件，以目录列表为准）
├── redis-benchmark.exe / redis-cli.exe 等工具
├── *.pdb                         # 调试符号
└── EventLog.dll 等              # Windows 相关依赖库
```

## 5. 核心文件说明

### 项目入口文件和配置文件

- `redis.windows.conf`：主配置入口；决定监听端口、日志、内存策略等（文件体量较大，按需检索关键字如 `port`、`save`、`appendonly`）。
- `redis.windows-service.conf`：服务模式下额外限制与路径说明（文件头部注明 Windows 下不支持 daemonize 等）。

### 核心业务逻辑实现

- 由 Redis 可执行文件内部实现；本目录不提供 C 源码。

### 数据模型和 API 接口

- **数据模型**：Redis 原生类型（string、hash、list、set、sorted set 等）。
- **接口**：Redis 协议（RESP），由 `redis-cli` 或任意语言客户端调用。

### 关键组件和服务模块

- **持久化与修复工具**：`redis-check-aof`、`redis-check-dump`。
- **压测工具**：`redis-benchmark`。

部署时请查阅官方文档，确认 Windows 版本的维护状态与安全配置。
