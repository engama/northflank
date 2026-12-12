# northflank

部署在 [Northflank](https://app.northflank.com/t) 免费容器上的一个**单容器代理服务**：容器内跑一个 Node.js 服务 + [sing-box](https://github.com/SagerNet/sing-box) + [cloudflared](https://github.com/cloudflare/cloudflared)，通过 **Cloudflare 隧道（Argo 固定隧道 / 临时隧道）** 把流量送出容器，对外暴露一个 **VLESS over WebSocket** 订阅入口，客户端（sing-box / v2rayNG / Clash 等）用订阅链接即可上网。

- 镜像：`ghcr.io/engama/northflank`（amd64 + arm64 多架构）
- 入口端口：`3000`（支持 `PORT` 环境变量，适配 Railway / Koyeb 等动态端口平台）
- 健康检查：`GET /healthz` 返回 `{"status":"ok"}`
- 订阅地址：`GET /sub`（默认），返回 base64 订阅；带 `clash-verge` 等 UA 时返回 YAML（Clash 配置）
- 根路径 `GET /` 返回一个简易状态页

---

## 目录结构

```
.
├── Dockerfile                  # 镜像构建：alpine 3.22 + nodejs + sing-box + cloudflared
├── index.js                    # 主程序（混淆后的单文件，VERSION 3.1.0）
└── .github/workflows/docker.yml  # GitHub Actions：手动构建多架构镜像并推 GHCR + 冒烟测试
```

---

## 一、构建镜像

### 方式 A：GitHub Actions 构建（推荐）

镜像由 `.github/workflows/docker.yml` 构建并推送到 GHCR，**只支持手动触发**（`workflow_dispatch`）：

1. 打开仓库 **Actions → docker → Run workflow**
2. 可选输入：
   - `tag`：额外推送的版本标签，例如 `v2.0.0`（留空则自动用 `v日期-时间` 作为版本号）
   - `latest`：是否同时推 `latest`（默认勾选）
3. 构建完成后镜像在：`ghcr.io/engama/northflank:latest`

构建流程还会跑一个 **冒烟测试**：用 `DISABLE_TUNNEL=1` 启动容器，校验 `/healthz`、`/sub`、Clash UA 返回、sing-box 客户端配置合法性等。

> 私有仓库 / fork 时，第一次推送前需要在 GHCR 里给 `GITHUB_TOKEN` 授予 `packages: write` 权限（workflow 里已声明，一般自动生效）。

### 方式 B：本地构建

需要 Docker（建议 BuildKit / buildx）：

```powershell
docker build -t northflank .
```

Dockerfile 要点：

- `--platform=$BUILDPLATFORM` 的 fetch 阶段用构建机原生架构下载 sing-box（musl 变体优先）和 cloudflared，避免 arm64 在 QEMU 下龟速解压
- 运行阶段是 `alpine:3.22` + `nodejs` + `gcompat` + `tzdata`，以非 root 用户 `app`(10001) 运行
- `SINGBOX_VERSION=1.14.6` 是构建参数，可按需改
- 环境变量 `NODE_OPTIONS=--max-old-space-size=64`、`TZ=Asia/Shanghai`

---

## 二、运行

### 1. 本地 Docker 运行

最小启动（关掉隧道，只起 Node 服务 + sing-box 本机出口）：

```powershell
docker run -d --name northflank -p 3000:3000 `
  -e UUID=你的UUID `
  -e DISABLE_TUNNEL=1 `
  -e CF_HOSTS=example.com `
  northflank
```

然后访问 `http://127.0.0.1:3000/sub` 就能拿到订阅（节点直连 `example.com` 的 443/2053 等端口）。

> `CF_HOSTS` 格式：`域名` 或 `域名:端口#别名`，逗号分隔多个，例如
> `CF_HOSTS=a.sin.fan,b.sin.fan:2053#cf2`
> 每一项会生成一个优选节点；`#` 后面是节点备注别名。

### 2. 部署到 Northflank

1. 在 Northflank 新建服务，镜像填 `ghcr.io/engama/northflank:latest`
2. 端口映射 `3000`
3. 按需设置环境变量（见下表）
4. 如需固定隧道（推荐）：在 Cloudflare 后台建好 Tunnel，把 Tunnel 的域名填到 `ARGO_DOMAIN`，Token 填到 `ARGO_TOKEN`
5. 启动后容器内 cloudflared 会连上 Cloudflare Edge，客户端经 Cloudflare 网络进入容器

---

## 三、环境变量

程序内置默认值，环境变量可覆盖。主要变量：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `PORT` | `3000` | HTTP 服务端口（平台注入动态端口时用） |
| `UUID` | 空 | VLESS 节点的 UUID，**建议必填**，可用 [uuidgenerator.net](https://www.uuidgenerator.net/) 生成 |
| `NODE_NAME` | 空 | 节点/容器名，用于节点命名 |
| `SUB_PATH` | `/sub` | 订阅路径 |
| `SUB_TOKEN` | 空 | 订阅 token；设置后订阅链接要带 `?token=` 才返回内容（纯 token 会被忽略） |
| `WS_PATH` | `/` | WebSocket 路径 |
| `CF_HOSTS` | `saas.sin.fan` | Cloudflare 优选入口列表，`域名[:端口][#别名]` 逗号分隔 |
| `PUBLIC_PORTS` | `443` | 额外暴露的直连端口（逗号分隔），每个端口生成一个 `名字-端口` 节点 |
| `PUBLIC_HOST` | 空 | 节点地址里使用的入口域名（优先于 `ARGO_DOMAIN`） |
| `ARGO_DOMAIN` | 空 | Cloudflare 固定隧道域名（临时隧道则留空） |
| `ARGO_TOKEN` | 空 | Cloudflare Tunnel 的 Token |
| `TUNNEL_PROTOCOL` | 空 | 隧道协议（h2 / http2 等） |
| `TUNNEL_IP_VERSION` | `4` | 隧道 IP 版本 |
| `MULTIPLEX` | `1` | 是否开启 sing-box multiplexing |
| `DISABLE_TUNNEL` | 空 | `1/true/yes` 关闭 cloudflared 隧道（本地调试用） |
| `DISABLE_SINGBOX` | 空 | `1/true/yes` 跳过 sing-box（只跑 Node 服务） |
| `SINGBOX_BIN` | `/usr/local/bin/sing-box` | sing-box 可执行文件路径 |
| `CLOUDFLARED_BIN` | `/usr/local/bin/cloudflared` | cloudflared 可执行文件路径 |
| `RUN_DIR` | 空 | 运行时目录（日志等） |

注意：`ARGO_TOKEN` 填了但 `ARGO_DOMAIN` 没填时，程序会提示「填了 ARGO_TOKEN 但没填 ARGO_DOMAIN」之类的日志。

---

## 四、验证

```powershell
# 健康检查
curl http://127.0.0.1:3000/healthz          # {"status":"ok"}

# 订阅（base64）
curl http://127.0.0.1:3000/sub

# Clash 格式订阅（UA 触发）
curl -A "clash-verge/v2.0.0" http://127.0.0.1:3000/sub   # YAML

# 订阅里的错误路径应返回 404
curl -o NUL -w "%{http_code}" http://127.0.0.1:3000/sub/does-not-exist
```

拿到 `/sub` 的 base64 解码后应包含 `vless://...type=ws...` 链接，导入 sing-box / v2rayNG 即可使用。

---

## 五、常见坑

- **UUID 没填**：节点链接里 uuid 为空，客户端会拒连 —— 先 `docker run -e UUID=...` 生成一个
- **CF_HOSTS 没配优选**：默认 `saas.sin.fan`，国内直连 Cloudflare 可能很慢，建议换成 [CloudFlareYes](http://ip.flares.cloud/) 之类的优选 IP
- **arm64 构建慢**：Dockerfile 已用 `$BUILDPLATFORM` 下载阶段解决，但本地 buildx 跨架构仍建议开 QEMU
- **订阅 404**：`SUB_PATH` 或 `SUB_TOKEN` 拼错了，访问 `/sub/<token>` 试试
- **端口注入**：Northflank / Railway 会注入 `PORT`，健康检查和订阅都跟着 `PORT` 走，别写死 3000

---

## 参考

- 仓库：<https://github.com/engama/northflank>
- Northflank 控制台：<https://app.northflank.com/t>
- sing-box 客户端配置生成参考：仓库冒烟测试里校验的 `vless + ws + tls` 结构
- 类似部署思路：[Northflank+Cloudflare 免费 VPS 教程（B 站）](https://www.bilibili.com/video/BV1SCfpBtEei/)
-相关安装视频： https://www.youtube.com/watch?v=tlVvV8SOiDQ
-对应的博客地址：https://blog.imxiaohe.com/2026/11/1.html
