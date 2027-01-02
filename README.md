# 青龙 QingLong（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-qinglong`，发布者：`LFY`）由第三方开发者基于开源项目 **青龙 QingLong（Apache-2.0）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source QingLong project, Apache-2.0 License）。
>
> - 上游开源仓库：<https://github.com/whyour/qinglong>（Apache License 2.0）
> - 上游官方文档：<https://qinglong.online/guide/getting-started/installation-guide>
> - 官方容器镜像：`whyour/qinglong:2.25.0-debian`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`，内置非 root 用户 `qinglong` `5432:5432`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方 Debian 镜像 `whyour/qinglong:2.25.0-debian`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中 `version` 按 TOS 7 §4.2.1 纯数字版本号规范填写为 `2.25.0`（镜像标签中的 `-debian` 为上游官方 Debian 非 root 兼容变体后缀）。

## 简介

青龙（QingLong）是一款支持多语言的定时任务与自动化脚本管理平台，所有脚本、配置、依赖缓存与日志均保存在您的本地 TerraMaster NAS 中：

- 支持 **Python3**（3.11）、**JavaScript / Node.js**（v24）、**Shell** 与 **TypeScript** 脚本管理与定时调度
- 提供直观的 Web 管理界面，支持在线脚本编辑、任务实时日志查看、环境变量管理与仓库/单文件订阅
- 内置多渠道消息通知与 Node.js（`pnpm`）/ Python3（`pip`）依赖管理
- 采用内置 SQLite 数据库与原生 Node.js 调度器，轻量化免外部数据库部署

## 非 root 架构设计与选型说明

为严格满足 TerraMaster TOS 7 应用安全规范（禁止以 `root` 用户运行容器），本包经过逐行源码与镜像审计后选用 **`whyour/qinglong:2.25.0-debian` + `user: "5432:5432"` + `QL_SCHEDULER=node`** 组合：

- **为何 `2.25.0-debian` + `5432:5432` 可无根纯净运行**：
  1. **专用非 root 用户与目录属主**：上游 `Dockerfile.debian` 预置了专用非 root 用户 `qinglong:qinglong`（UID/GID `5432:5432`），设置 `HOME=/home/qinglong`，并将 `/ql`（含 `static/`、`shell/`、`node_modules/`、`python-base/`）与 `/home/qinglong` 全部归属为 `5432:5432`。TOS 7 安装阶段按 §9.6.1 自动对宿主机挂载目录 `./data`（`/Volume<N>/DockerAppData/lfy-qinglong/data`）执行 `chown` 至 `5432`，启动时 `ensure_ql_permissions()` 与 PM2（写入 `/home/qinglong/.pm2`）均无权限错误。
  2. **零 Nginx、非特权端口**：v2.25.0 已彻底移除 Nginx，由 Express 直接在非特权端口 `5700` 提供 Web UI 与 `/api/*` 服务；内部 gRPC 监听 `5500` 端口并将 mTLS 证书写入 `/ql/data/config/grpc/`。
  3. **零 `crond`、原生 Node.js 调度器**：Debian 镜像未依赖 root 权限的 `crond`，显式配置 `QL_SCHEDULER=node` 后完全使用内置 `node-cron` 调度器，仅向 `/ql/data/config/crontab.list` 同步任务表，无需调用系统 `crontab`。
  4. **脚本与依赖缓存全量落盘 `/ql/data`**：Node.js（`PNPM_HOME=/ql/data/dep_cache/node`）、Python3（`PYTHON_HOME=/ql/data/dep_cache/python3`、`PIP_CACHE_DIR`）、Bash 与 TypeScript 任务均以 `5432:5432` 正常运行。
- **为何不选用 Alpine `2.25.0` 或 `1000:1000`**：
  - Alpine 版 `whyour/qinglong:2.25.0` 未创建非 root 用户（`/ql` 属主为 `root:root`、`HOME=/root`），且 BusyBox `crond` 强制需要 root 权限（上游官方 README 亦明确要求非 root 场景必须使用 `debian` 镜像）。
  - Debian 版中 `/ql` 与 `/ql/shell/preload/` 属主固定为 `5432:5432`，若改用 `1000:1000` 将在启动检查 `ensure_ql_permissions()`（创建 `/ql/.tmp`）时直接失败退出。
- **安全与合规透明说明**：
  - 未修改的上游官方 Debian 镜像包含 `/etc/sudoers.d/qinglong`（`NOPASSWD: ALL`）；经核查源码，上游 `maybeSudo()` **仅在**用户于 Web 界面“依赖管理”中主动安装 Linux `apt` 系统包或修改容器系统时区时才会触发，在容器启动、任务定时调度及日常 Python3/Node.js/Shell 脚本运行过程中均**不会**调用 `sudo`。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **青龙 QingLong (Community)** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-qinglong-x86_64.tar.gz` / `lfy-qinglong-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `whyour/qinglong:2.25.0-debian`、创建数据目录并将 `./data` 属主设置为 `5432:5432`，随后启动容器（首次启动需初始化 SQLite 数据库并生成内部 gRPC mTLS 证书，请等待约 15–60 秒直至健康检查就绪）。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-qinglong/data` 将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-qinglong-x86_64.tar.gz` 与 `lfy-qinglong-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 首次初始化与使用说明

1. **访问 Web 界面与初始化向导**：
   - 安装启动后，点击桌面图标或访问 `http://<您的NAS局域网IP>:15700`（新标签页打开）。
   - 本应用采用端口映射模式与青龙独立账号认证机制，不经过 TOS 网关统一登录；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。
   - **零硬编码凭据**：首次访问将自动跳转至 `/initialization` 初始化向导页面，请按提示配置可选的消息通知渠道并创建您的管理员用户名与强密码。
2. **脚本、订阅与依赖管理**：
   - 完成初始化登录后，即可在 Web 界面中添加定时任务、订阅脚本仓库、管理环境变量与查看实时执行日志。
   - 通过界面安装的 Node.js（`pnpm`）与 Python3（`pip`）依赖缓存均持久化保存在 `/ql/data/dep_cache/`（宿主机 `/Volume<N>/DockerAppData/lfy-qinglong/data/dep_cache/`），重启与重装应用后无需重复下载。
3. **公网访问与 HTTPS 反向代理建议**：
   - 如需公网访问，强烈建议通过 **HTTPS 反向代理**（TOS 反向代理 / Nginx / Caddy / Traefik 等）将域名反代至 `http://<您的NAS局域网IP>:15700`，并启用 WebSocket 转发（`Upgrade` / `Connection`）与 `X-Real-IP` / `X-Forwarded-For` 头以保证实时日志与终端功能正常；同时建议在青龙“系统设置”中开启强密码与两步验证（2FA）。
4. **数据备份**：
   - 全部配置、数据库、脚本、依赖与日志持久化保存在 `/Volume<N>/DockerAppData/lfy-qinglong/data`，定期备份该目录即可完整保留实例数据。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `15700` | `5700` | TCP (HTTP) | 青龙 Web 管理界面、HTTP API 与 `/api/health` 健康检查入口（公网访问建议前置 HTTPS 反向代理） |

> **内部端口说明**：容器内部 gRPC 通信端口 `5500` 仅用于进程间 mTLS 内部通信，**不对外映射或暴露**。

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `15700` | 提供青龙 Web UI 与 HTTP API 服务（桥接网络端口映射 `15700:5700`，未使用 `network_mode: host`，不暴露内部 gRPC 端口 `5500`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-qinglong/data` | 挂载至容器内 `/ql/data`（`./data:/ql/data`），持久化保存配置、SQLite 数据库、脚本、订阅仓库、依赖缓存与日志 |
| 用户：`lfy-qinglong`（TOS 平台用户）/ `5432:5432`（容器内非 root `qinglong:qinglong` UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `5432:5432` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有持久化运行时数据均严格写入 `/Volume<N>/DockerAppData/lfy-qinglong/data`（容器内 `/ql/data`），不向宿主机 `/tmp`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-qinglong/data/`，除非特别注明） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `config/`（`config.sh`、`auth.json`、`token.json`、`crontab.list`、`extra.sh`、`task_before.{sh,js,py}`、`task_after.sh`、`dependence-proxy.sh`、`bak/`、`grpc/{ca,server,client}.{key,crt}`） | 应用主配置、认证凭据、定时任务表、任务钩子与内部 gRPC mTLS 证书 | Shell / JSON / PEM / 文本 | 首次启动与初始化时自动创建 | 通常 < 5 MB（含认证与证书，请纳入备份） | 持久化：重启与重装均保留 |
| `db/database.sqlite`（及 SQLite 日志/临时文件） | 青龙主 SQLite 数据库（任务、环境变量、订阅、依赖与系统配置） | SQLite3 | 首次启动自动创建 | 随任务与配置记录缓慢增长，建议定期备份 | 持久化：重启与重装均保留 |
| `scripts/`（含用户脚本、`sendNotify.js`、`notify.py`、`ql_sample.{js,py}`） | 用户托管与内置通知脚本目录 | JS / Python / Shell / TS | 首次启动自动初始化 | 随用户添加脚本增长 | 持久化：重启与重装均保留 |
| `repo/`、`raw/` | 订阅的 Git 仓库与单文件脚本缓存目录 | Git / 脚本文本 | 用户添加订阅并拉取时按需创建 | 随订阅仓库增长，删除订阅时可清理 | 持久化：重启与重装均保留 |
| `log/`（含 `log/.tmp/`、`log/update/`） | 各定时任务与更新任务执行日志 | 文本日志 | 任务执行时按需创建 | 可通过青龙内置日志清理任务按天数自动轮转删除 | 持久化：按清理策略轮转 |
| `syslog/`（`YYYY-MM-DD.log`） | Winston 系统运行日志 | 结构化文本 | 容器启动后持续写入 | 自动按日轮转，单文件上限 20 MB，默认保留 7 天 | 持久化：自动轮转清理 |
| `dep_cache/`（`node/` `PNPM_HOME`、`python3/` `PYTHON_HOME` / `PYTHONUSERBASE` / `pip/`） | 用户安装的 Node.js 与 Python3 第三方依赖包与下载缓存 | 包目录 / 缓存文件 | 安装依赖时按需创建 | 随安装的依赖增长，可于“依赖管理”中卸载或清理缓存 | 持久化：重启与重装均保留 |
| `deps/`（`sendNotify.js`、`notify.py`） | 内置公共依赖与通知模块目录 | JS / Python | 首次启动自动同步 | < 1 MB | 持久化：重启与重装均保留 |
| `upload/`、`bak/`、`ssh.d/` | Web 上传文件、配置备份与仓库拉取 SSH 密钥配置目录 | 二进制 / 归档 / SSH 配置 | 对应操作时按需创建 | 由用户上传与备份操作决定 | 持久化：重启与重装均保留 |
| 容器内部临时路径（非持久化，仅限容器可写层）：`/ql/.tmp/`、`/ql/shell/preload/{env.sh,env.js,env.py,__ql_notify__.js,__ql_notify__.py,lang_env.sh}`、`/home/qinglong/.pm2/`、`/home/qinglong/.ssh/` | 启动权限校验临时目录、脚本运行时环境变量预加载文件、PM2 进程状态与 `qinglong` 用户 SSH 状态 | 临时文件 / 预加载脚本 | 容器启动与任务执行期间在容器层内生成 | 仅在容器内保持轻量状态（不写入宿主机目录） | 临时：随容器重建自动重置 |
| 容器标准输出日志（Docker 日志驱动托管） | 入口启动日志与 PM2 标准错误流（`/proc/1/fd/2`） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-qinglong` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖）
  - `QL_SCHEDULER=node`：显式启用内置 Node.js（`node-cron`）调度器，避免依赖 root 权限 `crond`
- **健康检查**：每 `30s` 执行 `curl -fsS --noproxy '*' http://127.0.0.1:5700/api/health`（`timeout: 10s`、`retries: 3`、`start_period: 60s`，预留首次启动 SQLite 初始化与 gRPC mTLS 证书生成时间），同时校验 HTTP 服务与内部 gRPC/调度器就绪状态。
- **应用元数据**：通过 `x-app-meta.web` 声明 Web 访问入口（`port: 15700`，`protocol: http`）。

## 本地构建

在 `lfy-qinglong/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-qinglong
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-qinglong.lang`、`lfy-qinglong.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-qinglong-x86_64.tar.gz`
- `dist/lfy-qinglong-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-qinglong-tos7/issues>
- 上游官方文档：<https://qinglong.online/guide/getting-started/installation-guide>
- 上游项目仓库：<https://github.com/whyour/qinglong>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与青龙 QingLong 功能本身相关的问题请反馈至上游仓库。

## 更新日志

### 2.25.0
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构 Debian 镜像 `whyour/qinglong:2.25.0-debian`
- 配置非 root 运行用户（`5432:5432`）、内置 Node.js 调度器（`QL_SCHEDULER=node`）、Web 端口映射 `15700:5700`（不暴露内部 gRPC `5500`）、持久化目录 `./data:/ql/data`、`/api/health` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-qinglong.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **青龙 QingLong**（<https://github.com/whyour/qinglong>，`Copyright 2021 WHYOUR <https://github.com/whyour>`）采用 **Apache License, Version 2.0** 开源，完整未删节的 Apache-2.0 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `whyour/qinglong:2.25.0-debian` 镜像，未修改或重新编译任何上游 QingLong 源码或镜像内容。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-qinglong-tos7/blob/main/PRIVACY.md

Third-party API disclosure: The panel itself calls no third-party APIs by default. Scripts and tasks you add may connect to services you choose; review scripts before running them, as they execute with the app container user permissions.

## 审核整改说明（清单 TOS-APP-CL-20261231-01）

2027-01-01 收到 x86_64 有条件批准（已上架）审核结果，整改项 C10/C2/C3–C6/S11/T1。逐项说明：

- C10/C2：源码仓库公开，README 完整；上游 Apache-2.0 许可证全文见 LICENSE，应用名为 QingLong (Community)，图标自绘，与上游无隶属关系。
- C3/C4/C5/C6：隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-qinglong-tos7/blob/main/PRIVACY.md），覆盖保存期、用户权利、安全措施、第三方共享与删除渠道；面板默认不调用第三方 API，用户自行添加的脚本/任务连接的服务由用户决定，实际行为与声明一致。
- S11：容器以非 root `5432:5432` 运行，无 privileged、无 host 网络，数据目录为相对 bind mount 并归该用户所有。
- T1（CVE）：2027-01-01 以 Trivy 0.69.3 扫描官方镜像 whyour/qinglong:2.25.0-debian，共 4 个 CRITICAL、212 个 HIGH。绝大多数位于 Debian 12 基础库（krb5、curl、sqlite3、openssh-client、zlib 等，同一 CVE 在多个包重复计数，Debian 暂无修复版本）及镜像内置 Node 工具链（pnpm 8.3.1、tar、brace-expansion 等）；本包原样引用官方镜像不做修改，无法在打包层单独升级这些组件，将在上游发布基于新版基础镜像/依赖的修复版本后第一时间升级。部署于局域网、非 root（5432:5432）运行；青龙会执行用户脚本，未修复前切勿直接暴露公网，并只运行可信脚本。

### aarch64 审核整改说明（清单 TOS-APP-CL-20270101-01）

2027-01-02 aarch64 版有条件批准上架，整改项 C10/C3/T1 与 x86_64 版相同：C10 源码仓库公开、README 完整；C3 隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-qinglong-tos7/blob/main/PRIVACY.md）；T1 见上文 Trivy 0.69.3 扫描结论（官方镜像 whyour/qinglong:2.25.0-debian 多架构同版，4 个 CRITICAL、212 个 HIGH 多在 Debian 12 基础库与内置 Node 工具链，本包原样引用官方镜像，上游修复后第一时间升级，局域网非 root 运行、切勿直接暴露公网且只运行可信脚本）。下个版本提交时将引用本清单号复核。
