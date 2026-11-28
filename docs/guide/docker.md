# Docker 部署（主控）

本页介绍用 Docker Compose 部署主控，节点仍按[原生方式](/guide/node)安装。Docker 化改造只新增文件，不改核心转发逻辑和 UI；原生安装脚本照常可用。

## 工作方式

- 镜像由多阶段构建产出：Node 22 编译 Vue 前端，Go 1.26 编译主控，最小 Alpine 运行时只保留静态资源、二进制和初始化工具。
- 容器启动顺序：校验配置 → 等待 PostgreSQL → 执行迁移 → 首次写入系统设置 → 首次创建管理员 → `nekopass -mode serve`。
- 初始化标记存在独立的 `nekopass_docker_bootstrap` 表，管理员数量直接从 `users` 表判断。重启、镜像升级、重建容器都不会重置已有数据库、系统设置或密码。
- **容器内端口固定为 HTTP 8080 / gRPC 9443**，健康检查始终探测 `127.0.0.1:8080/healthz`。`.env` 里的 `HTTP_PORT` / `GRPC_PORT` 只控制宿主机映射，不会改变容器内监听端口。
- 容器内置 PostgreSQL 客户端并禁用 systemd 自更新；面板更新请走镜像升级流程。

## 准备

- Docker Engine 24+ 与 Docker Compose v2（支持 `depends_on.condition`、`profiles`）。
- amd64 或 arm64 主机；镜像同时发布 `linux/amd64` 与 `linux/arm64`。
- 一个对外域名或 IP，以及可映射的 HTTP / gRPC 端口。
- 一个至少 16 字符的数据库强密码。示例文件故意留空，未设置或弱密码会直接拒绝启动。

## 首次安装

在仓库目录执行：

```bash
cd deploy/docker
cp .env.example .env
```

编辑 `.env`，至少修改：

- `POSTGRES_PASSWORD`：必填，至少 16 字符的强密码。不要使用示例值或常见弱口令。
- `PANEL_URL`、`AGENT_HOST`：对外面板地址和节点连接主机（不带协议和端口）。`PANEL_URL` 留空时自动使用 `http://localhost:<HTTP_PORT>`。
- `HTTP_PORT`、`GRPC_PORT`：宿主机映射端口；改成非默认值时，`AGENT_PORT` 默认跟随 `GRPC_PORT`，无需再改。只有节点经另一个对外端口接入时才显式设置 `AGENT_PORT`。
- `ADMIN_PASSWORD`：可选。留空时首次启动随机生成，密码打印在 `docker compose logs control` 中，同时写入 `panel-data` 卷的 `admin-initial-credentials.txt`；设置时至少 12 字节。

启动：

```bash
docker compose -f docker-compose.yaml.example up -d
docker compose -f docker-compose.yaml.example ps
docker compose -f docker-compose.yaml.example logs -f control
```

看到 `control ready` 且健康检查变为 `healthy` 即可登录：

```bash
curl -fsS http://127.0.0.1:${HTTP_PORT:-8080}/healthz
# {"status":"ok"}
```

打开 `http://服务器IP:${HTTP_PORT:-8080}/login`，使用 `ADMIN_USERNAME` 和上面生成的密码登录。

## 配置说明

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `IMAGE_TAG` | `latest` | 镜像标签，升级时改为具体版本 |
| `HTTP_PORT` / `GRPC_PORT` | `8080` / `9443` | **宿主机**端口，映射到容器内固定的 8080 / 9443 |
| `PROXY_HTTP_PORT` / `PROXY_GRPC_PORT` | `80` / `443` | 可选 Nginx 代理的宿主机端口 |
| `POSTGRES_DB` / `POSTGRES_USER` | `nekopass` / `nekopass` | 数据库名与用户 |
| `POSTGRES_PASSWORD` | 无默认值 | 必填强密码，至少 16 字符；弱密码或示例值拒绝启动 |
| `POSTGRES_SSLMODE` | `disable` | 主控到 PostgreSQL 的 SSL 模式 |
| `DATABASE_URL` | 空 | 高级：完整 DSN；设置后覆盖上面的连接参数 |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | `admin` / 空 | 首次初始化管理员；密码至少 12 字节 |
| `SITE_NAME` | `Nekopass` | 站点名称 |
| `PANEL_URL` | `http://localhost:<HTTP_PORT>` | 面板对外根地址 |
| `AGENT_HOST` / `AGENT_PORT` | `localhost` / 跟随 `GRPC_PORT` | 节点连接地址，不含协议；端口应填**对外** gRPC 端口 |
| `AGENT_TRANSPORT` | `plain` | `plain` 为 h2c；`tls` 为原生 gRPC TLS 或 Nginx 终止 TLS |
| `INSTALLER_URL` / `RELEASE_BASE_URL` / `AGENT_VERSION` | 上游发布地址 / `latest` | 面板生成节点安装命令时使用 |
| `INSTALL_TOKEN_MINUTES` | `30` | 安装凭证有效期，5–1440 分钟 |
| `GRPC_TLS_CERT` / `GRPC_TLS_KEY` | 空 | 容器内证书路径，必须同时设置且公私钥匹配 |
| `TRUSTED_PROXIES` | 空 | 反向代理 CIDR；启用 proxy profile 时为 `172.28.0.10/32` |
| `TZ` | `Asia/Shanghai` | 时区 |

`SITE_NAME` 到 `INSTALL_TOKEN_MINUTES` 只在首次初始化时写入数据库。之后想改这些值，请在面板「系统设置」中修改，不要靠改 `.env` 后重启。

### 非默认端口示例

把 18080 暴露面板、19443 暴露节点控制端口：

```bash
HTTP_PORT=18080
GRPC_PORT=19443
PANEL_URL=http://panel.example.com:18080
AGENT_HOST=panel.example.com
```

`AGENT_PORT` 未设置时自动等于 `GRPC_PORT`。容器内部依然监听 8080 / 9443，`docker compose ps` 会显示 `18080->8080/tcp`、`19443->9443/tcp`，健康检查仍探测容器内 8080。防火墙和安全组需要放行的是宿主机端口。

## 反向代理与 gRPC TLS

Compose 提供可选的 `proxy` 服务（Nginx 1.27），和主控在同一个 bridge 网络中，直接用服务名解析：

- 网页：`proxy_pass http://control:8080`
- 节点：`grpc_pass grpc://control:9443`

**标准 Docker 网络下不需要 host 网络，也不需要共享网络命名空间。** 主控的 gRPC 监听地址固定为 `0.0.0.0:9443`，代理容器可直接连接。

使用方法：

1. 准备证书：`deploy/docker/certs/agent.crt` 与 `agent.key`（节点侧需信任该证书；自签证书要安装到节点信任库）。
2. `.env` 中设置 `AGENT_HOST=节点可达的对外域名`、`AGENT_PORT=${PROXY_GRPC_PORT}`、`AGENT_TRANSPORT=tls`、`TRUSTED_PROXIES=172.28.0.10/32`。代理容器在 `nekopass` 网络中的地址固定为 `172.28.0.10`，这样面板才能正确识别 `X-Forwarded-Proto`。
3. 启动：`docker compose -f docker-compose.yaml.example --profile proxy up -d`。
4. 节点安装命令使用 `https://对外域名:${PROXY_GRPC_PORT}`；TLS 由 Nginx 终止，主控后端保持 h2c。

完整配置见 [`deploy/docker/nginx.conf.example`](https://github.com/mydss-dev/nekopass/blob/main/deploy/docker/nginx.conf.example)。面板 HTTPS 与节点 gRPC TLS 若都要占用 443，需要两个对外地址或两个代理容器，配置中给出了面板 HTTPS 的示例块。

### 原生 gRPC TLS

若不使用 Nginx，可让主控自己持有证书：把证书放入 `deploy/docker/certs/`，设置：

```bash
GRPC_TLS_CERT=/etc/nekopass/certs/agent.crt
GRPC_TLS_KEY=/etc/nekopass/certs/agent.key
AGENT_TRANSPORT=tls
```

启动脚本会检查：两项必须同时设置、文件必须存在且非空、证书与私钥的公钥必须匹配，否则拒绝启动。启用后节点直连 `https://AGENT_HOST:AGENT_PORT`。若同时启用 proxy 服务，应把 Nginx 的 `grpc_pass` 改为 `grpcs://control:9443`，并让 Nginx 信任该证书。

网页和 API 使用同源相对路径 `/api/v1/`，网页和 API 必须走同一个对外地址。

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
docker compose -f docker-compose.yaml.example pull control
# 修改 .env 中的 IMAGE_TAG，例如 v0.20.3
docker compose -f docker-compose.yaml.example up -d
docker compose -f docker-compose.yaml.example logs -f control
```

启动时自动执行迁移，初始化标记会跳过首次设置和管理员创建。回滚时把 `IMAGE_TAG` 改回旧标签再 `up -d`；如果新版迁移改变了结构，回滚前先按备份章节恢复数据库。若从旧版 Compose 文件升级后提示网络配置变化，先执行 `docker compose -f docker-compose.yaml.example down`，再 `up -d`。**任何情况下都不要加 `-v`**，那会删除卷。

不要使用面板里的「面板更新」按钮：容器内没有 systemd，自更新不可用。启动脚本会清除 `panel-update-ready` 标记。

## 备份与恢复

Compose 项目名是 `nekopass`，两个命名卷的实际名称是：

- `nekopass_db-data`：PostgreSQL 数据
- `nekopass_panel-data`：初始化标记、初始密码文件

用 Compose 服务名备份（推荐，不需要知道卷名）：

```bash
# 备份
docker compose -f docker-compose.yaml.example exec -T db \
  pg_dump -U nekopass -d nekopass > nekopass.sql

# 恢复（会覆盖现有数据；先停掉主控避免写入）
docker compose -f docker-compose.yaml.example stop control
docker compose -f docker-compose.yaml.example exec -T db \
  psql -U nekopass -d nekopass < nekopass.sql
docker compose -f docker-compose.yaml.example start control
```

pg_dump 输出的纯 SQL 文件包含数据，请按敏感文件保管。卷级文件系统备份示例：

```bash
docker run --rm \
  -v nekopass_db-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/nekopass-db.tgz -C /data .
```

恢复卷级备份前先 `docker compose down`，把归档解回对应卷，再 `up -d`；不要对正在运行的 PostgreSQL 直接覆盖数据目录。

## 本地构建

```bash
cp deploy/docker/dockerignore.example .dockerignore
docker build -f deploy/docker/Dockerfile.example -t nekopass:local .
# 多架构
docker buildx build --platform linux/amd64,linux/arm64 \
  -f deploy/docker/Dockerfile.example -t nekopass:local --output type=oci,dest=nekopass.oci .
```

文件名带 `.example` 后缀是为了通过仓库的 `scripts/check-public.py` 公开源码守卫；使用时直接用 `-f` 指向它，无需改名。Compose 文件同理。

## 集成测试

`deploy/docker/integration-test.sh.example` 会用真实 Compose 跑一遍首次启动、管理员登录、非默认端口、原生节点 gRPC 接入、强制重建与卷持久化验证。GitHub Actions 在每次推送到 `main` 时自动执行；本地 Docker 主机也可运行：

```bash
NEKOPASS_INTEGRATION_TEST=1 bash deploy/docker/integration-test.sh.example
```

脚本会在退出时执行 `down -v` 并删除临时 `.env`；不要指向已有生产环境目录。

## 与原生安装共存

Docker 化只新增以下文件，不修改 Go 代码、Vue 代码、迁移脚本、原生安装脚本和发布脚本：

- `deploy/docker/Dockerfile.example`
- `deploy/docker/entrypoint.sh.example`
- `deploy/docker/docker-compose.yaml.example`
- `deploy/docker/nginx.conf.example`
- `deploy/docker/dockerignore.example`
- `deploy/docker/.env.example`
- `deploy/docker/integration-test.sh.example`
- `.github/workflows/docker.yml`
- `docs/guide/docker.md`（及侧边栏一行）

因此可以直接把这些文件同步到上游新版本，原有 `install-panel.sh`、`install-agent.sh` 和 systemd 单元继续按原生方式工作。

## 验证清单

```bash
# 1. 健康状态（这里用宿主机映射端口）
curl -fsS http://127.0.0.1:${HTTP_PORT:-8080}/healthz

# 2. 管理员登录（PASSWORD 换成你的初始化密码）
curl -sS -c cookies.txt -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"PASSWORD"}' \
  http://127.0.0.1:${HTTP_PORT:-8080}/api/v1/login

# 3. 节点列表
curl -sS -b cookies.txt http://127.0.0.1:${HTTP_PORT:-8080}/api/v1/admin/nodes

# 4. 重启后数据仍在
docker compose -f docker-compose.yaml.example up -d --force-recreate --no-deps control
curl -fsS http://127.0.0.1:${HTTP_PORT:-8080}/healthz
```

节点连接成功的标志是节点列表里 `online: true`、`last_seen` 持续更新。

## 故障排查

| 现象 | 处理 |
| --- | --- |
| `POSTGRES_PASSWORD 未设置/太短/是弱密码` | 在 `deploy/docker/.env` 设置至少 16 字符的强密码后重启 |
| `GRPC_TLS_CERT 与 GRPC_TLS_KEY 必须同时配置` | 两项都填；Nginx 终止 TLS 时两项都留空 |
| `TLS 证书与私钥不匹配` | 用同一对证书和私钥，确认文件未混用 |
| `PostgreSQL 在 120 秒内未就绪` | 查看 `docker compose logs db`，确认数据库健康与密码一致 |
| `database schema missing or unsupported` | 迁移未执行；查看 control 日志中的迁移错误 |
| 节点连不上 | 确认 `AGENT_HOST`/`AGENT_PORT` 是宿主机可达地址、映射端口已放行；明文用 `http://`，TLS 用 `https://` |
| Nginx 代理后节点连不上 | 确认使用 `--profile proxy`、证书已放入 `certs/`、`grpc_pass grpc://control:9443`，且 `AGENT_PORT` 等于 `PROXY_GRPC_PORT` |
| 面板更新按钮报错 | 正常现象，容器更新请用镜像升级 |
| 改了 `.env` 但设置没变 | 系统设置只在首次初始化写入，后续请到面板修改 |

查看容器内状态：

```bash
docker compose -f docker-compose.yaml.example exec control \
  nekopass -version
docker compose -f docker-compose.yaml.example exec control \
  sh -c 'psql "$NEKOPASS_DATABASE_URL" -c "SELECT max(version) FROM schema_version"'
```
