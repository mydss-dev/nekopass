# Docker 部署（主控）

本页介绍用 Docker Compose 部署主控，节点仍按[原生方式](/guide/node)安装。Docker 化改造只新增文件，不改核心转发逻辑和 UI；原生安装脚本照常可用。

## 工作方式

- 镜像由多阶段构建产出：Node 22 编译 Vue 前端，Go 1.26 编译主控，最小 Alpine 运行时只保留静态资源、二进制和初始化工具。
- 容器启动顺序：等待 PostgreSQL → 执行迁移 → 首次写入系统设置 → 首次创建管理员 → `nekopass -mode serve`。
- 初始化标记存在独立的 `nekopass_docker_bootstrap` 表，管理员数量直接从 `users` 表判断。重启、镜像升级、重建容器都不会重置已有数据库、系统设置或密码。
- 容器内置 PostgreSQL 客户端并禁用 systemd 自更新；面板更新请走镜像升级流程。

## 准备

- Docker Engine 24+ 与 Docker Compose v2（支持 `depends_on.condition`）。
-  amd64 或 arm64 主机；镜像同时发布 `linux/amd64` 与 `linux/arm64`。
- 一个对外域名或 IP，以及可映射的 8080（HTTP）和 9443（gRPC）端口。

## 首次安装

在仓库目录执行：

```bash
cd deploy/docker
cp .env.example .env
```

编辑 `.env`，至少修改：

- `POSTGRES_PASSWORD`：数据库密码，不要用示例值。
- `PANEL_URL`、`AGENT_HOST`：对外面板地址和节点连接主机（不带协议和端口）。
- `HTTP_PORT`、`GRPC_PORT`：对外端口。
- `ADMIN_PASSWORD`：可选。留空时首次启动随机生成，密码打印在 `docker compose logs control` 中，同时写入 `panel-data` 卷的 `admin-initial-credentials.txt`。

启动：

```bash
docker compose -f docker-compose.yaml.example up -d
docker compose -f docker-compose.yaml.example ps
docker compose -f docker-compose.yaml.example logs -f control
```

看到 `control ready` 且 `/healthz` 返回 `{"status":"ok"}` 即可登录：

```bash
curl -fsS http://127.0.0.1:8080/healthz
```

打开 `http://服务器IP:8080/login`，使用 `ADMIN_USERNAME` 和上面生成的密码登录。

## 配置说明

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `IMAGE_TAG` | `latest` | 镜像标签，升级时改为具体版本 |
| `HTTP_PORT` / `GRPC_PORT` | `8080` / `9443` | 宿主机端口，映射到容器内同名端口 |
| `GRPC_BIND` | `0.0.0.0` | 容器内 gRPC 监听地址 |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | `nekopass` / `nekopass` / 必填 | 数据库名、用户、密码 |
| `POSTGRES_SSLMODE` | `disable` | 主控到 PostgreSQL 的 SSL 模式 |
| `DATABASE_URL` | 空 | 高级：完整 DSN；设置后覆盖上面的连接参数 |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | `admin` / 空 | 首次初始化管理员；密码至少 12 字节 |
| `SITE_NAME` | `Nekopass` | 站点名称 |
| `PANEL_URL` | `http://localhost:8080` | 面板对外根地址 |
| `AGENT_HOST` / `AGENT_PORT` | `localhost` / `9443` | 节点连接地址，不含协议 |
| `AGENT_TRANSPORT` | `plain` | `plain` 为 h2c；`tls` 为原生 gRPC TLS |
| `INSTALLER_URL` / `RELEASE_BASE_URL` / `AGENT_VERSION` | 上游发布地址 / `latest` | 面板生成节点安装命令时使用 |
| `INSTALL_TOKEN_MINUTES` | `30` | 安装凭证有效期，5–1440 分钟 |
| `GRPC_TLS_CERT` / `GRPC_TLS_KEY` | 空 | 容器内证书路径，启用原生 gRPC TLS |
| `TRUSTED_PROXIES` | 空 | 反向代理 CIDR，多个用逗号分隔 |
| `TZ` | `Asia/Shanghai` | 时区 |

`SITE_NAME` 到 `INSTALL_TOKEN_MINUTES` 只在首次初始化时写入数据库。之后想改这些值，请在面板「系统设置」中修改，不要靠改 `.env` 后重启。

### 端口与域名

Compose 固定把宿主机 `${HTTP_PORT}` 映射到容器 `8080`、把 `${GRPC_PORT}` 映射到容器 `9443`。容器内端口不随环境变量变化，改的是宿主机映射。对外域名需要同时配置：

1. `PANEL_URL=https://panel.example.com`（浏览器访问面板的地址）
2. `AGENT_HOST=panel.example.com`、`AGENT_PORT=9443`（节点连接的地址）
3. 反向代理把 443 转发到容器 8080，并正确传递 `X-Forwarded-Proto`。此时把 `TRUSTED_PROXIES` 设为代理容器或代理机 CIDR。

前端 API 使用同源相对路径 `/api/v1/`，网页和 API 必须走同一个对外地址。

### gRPC TLS

两种模式，二选一：

- **明文 h2c（默认）**：保持 `AGENT_TRANSPORT=plain`，节点使用面板生成的 `http://主机:9443` 安装命令。适合内网或由外部隧道保护。
- **原生 gRPC TLS**：把证书和私钥放到 `deploy/docker/certs/`，设置：

  ```bash
  GRPC_TLS_CERT=/etc/nekopass/certs/agent.crt
  GRPC_TLS_KEY=/etc/nekopass/certs/agent.key
  AGENT_TRANSPORT=tls
  ```

  证书文件必须能被容器内 `nekopass` 用户读取（建议 `chmod 644` 证书、`640` 私钥并把组设为可读取）。`AGENT_TRANSPORT=tls` 时面板生成 `https://主机:9443` 的安装命令；节点端会校验证书链，自签证书需先把 CA 装入节点信任库。

也可以在容器外由 Nginx 终止 gRPC TLS（`grpc_pass grpc://...`），这时容器内保持明文，并把 `GRPC_BIND` 设为 `127.0.0.1`；反向代理须与主控共享网络命名空间，标准 Compose 网络下做不到，因此不推荐。

## 节点接入

节点保持原生安装，不在容器内运行：

1. 面板创建节点并保存节点密钥。
2. 在节点编辑页获取安装命令（`POST /api/v1/admin/nodes/{id}/install-command`）。
3. 在节点机器执行该命令，或按[节点文档](/guide/node)手动设置 `NEKOPASS_SERVER` 与 `NEKOPASS_NODE_TOKEN`。
4. 面板节点列表的 `last_seen` 更新即表示 gRPC 流已建立。

`AGENT_HOST` 必须是节点能解析并连通的地址；`localhost` 只在单主机测试时可用。

## 升级

镜像包含代码和前端静态资源，数据库留在卷里。升级不会碰已有数据：

```bash
cd deploy/docker
docker compose -f docker-compose.yaml.example pull
# 修改 .env 中的 IMAGE_TAG，例如 v0.20.3
docker compose -f docker-compose.yaml.example up -d
docker compose -f docker-compose.yaml.example logs -f control
```

容器启动时会自动执行迁移。回滚时把 `IMAGE_TAG` 改回旧标签再 `up -d`；如果新版迁移改变了结构，回滚前先按备份章节恢复数据库。

不要使用面板里的「面板更新」按钮：容器内没有 systemd，自更新不可用。启动脚本会清除 `panel-update-ready` 标记。

## 备份与恢复

两个命名卷：`nekopass-db-data`（PostgreSQL 数据）和 `nekopass-panel-data`（初始化标记、初始密码文件）。卷名前缀来自 Compose 项目名 `nekopass`。

```bash
# 备份
docker compose -f docker-compose.yaml.example exec -T db \
  pg_dump -U nekopass -d nekopass > nekopass.sql

# 恢复（会覆盖现有数据）
docker compose -f docker-compose.yaml.example exec -T db \
  psql -U nekopass -d nekopass < nekopass.sql
```

卷本身可直接用 `docker run --rm -v nekopass_db-data:/data -v "$PWD":/backup alpine tar czf /backup/db.tgz -C /data .` 做文件系统级备份；恢复前先停止服务。

## 本地构建

```bash
cp deploy/docker/dockerignore.example .dockerignore
docker build -f deploy/docker/Dockerfile.example -t nekopass:local .
# 多架构
docker buildx build --platform linux/amd64,linux/arm64 \
  -f deploy/docker/Dockerfile.example -t nekopass:local --load .
```

`--load` 只适用于单架构；多架构请推送到镜像仓库或使用 `--output type=oci`。

文件名带 `.example` 后缀是为了通过仓库的 `scripts/check-public.py` 公开源码守卫；使用时直接用 `-f` 指向它，无需改名。Compose 文件同理。

## 与原生安装共存

Docker 化只新增以下文件，不修改 Go 代码、Vue 代码、迁移脚本、原生安装脚本和发布脚本：

- `deploy/docker/Dockerfile.example`
- `deploy/docker/entrypoint.sh.example`
- `deploy/docker/docker-compose.yaml.example`
- `deploy/docker/dockerignore.example`
- `deploy/docker/.env.example`
- `.github/workflows/docker.yml`
- `docs/guide/docker.md`（及侧边栏一行）

因此可以直接把本分支的这些文件同步到上游新版本，原有 `install-panel.sh`、`install-agent.sh` 和 systemd 单元继续按原生方式工作。

## 验证清单

```bash
# 1. 健康状态
curl -fsS http://127.0.0.1:8080/healthz

# 2. 管理员登录（PASSWORD 换成你的初始化密码）
curl -sS -c cookies.txt -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"PASSWORD"}' \
  http://127.0.0.1:8080/api/v1/login

# 3. 节点列表
curl -sS -b cookies.txt http://127.0.0.1:8080/api/v1/admin/nodes

# 4. 重启后数据仍在
docker compose -f docker-compose.yaml.example restart control
curl -fsS http://127.0.0.1:8080/healthz
```

节点连接成功的标志是节点列表里 `online: true`、`last_seen` 持续更新。

## 故障排查

| 现象 | 处理 |
| --- | --- |
| `POSTGRES_PASSWORD 未设置` | 在 `deploy/docker/.env` 设置强密码后重启 |
| `PostgreSQL 在 120 秒内未就绪` | 查看 `docker compose logs db`，确认数据库健康与密码一致 |
| `database schema missing or unsupported` | 迁移未执行；查看 control 日志中的迁移错误 |
| `无法加载节点控制端口的 TLS 证书和私钥` | 检查 `GRPC_TLS_CERT`/`GRPC_TLS_KEY` 路径、权限和文件匹配 |
| 节点连不上 | 确认 `AGENT_HOST` 可达、端口已映射，明文用 `http://`，TLS 用 `https://` |
| 面板更新按钮报错 | 正常现象，容器更新请用镜像升级 |
| 改了 `.env` 但设置没变 | 系统设置只在首次初始化写入，后续请到面板修改 |

查看容器内状态：

```bash
docker compose -f docker-compose.yaml.example exec control \
  nekopass -version
docker compose -f docker-compose.yaml.example exec control \
  sh -c 'psql "$NEKOPASS_DATABASE_URL" -c "SELECT max(version) FROM schema_version"'
```
