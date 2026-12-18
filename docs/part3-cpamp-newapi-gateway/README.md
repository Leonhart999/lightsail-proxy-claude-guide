# 第三篇：多模型聚合、用量统计与分 Key 共享（CPAMP + New API）

> 返回首页：[总览导航](../../README.md) ｜ 上一篇：[第二篇：注册 Claude Pro 与 CC Switch 接入](../part2-claude-mullvad-ccswitch/README.md)

完成前两篇后，你已经可以通过 CPA 将 Claude Pro 接入 Claude Code。但在日常长期使用或多人共享时，通常还会遇到三个需求：
- 查看每个账号与模型的调用量、Token 消耗和成功率（**CPAMP**）
- 将 Claude、Codex、Gemini、DeepSeek 及第三方中转聚合到同一个入口，支持按优先级路由与失败自动重试（**New API**）
- 给不同设备或朋友分发独立 API Key，按令牌限制可用模型与额度，不暴露 CPA 主 Key（**New API 令牌管理**）

本篇按实操顺序完成以下 5 个环节：
1. 新增 `cpamp` 与 `gateway` 两条 DNS 记录
2. Docker 部署 **CPAMP（CPA-Manager-Plus）** 并绑定内网 CPA
3. Docker 部署 **New API** 模型网关并配置流式反代
4. 配置多模型渠道、优先级与失败自动重试（`RetryTimes`）
5. 创建按模型受限的独立令牌，并在 CC Switch 及其他客户端中切换接入

> **前提与安全提醒**：本篇基于第一篇已部署好的 Nginx 443 SNI 分流、`*.example.com` 通配符证书与 `/opt/cliproxyapi` 容器环境。所有新服务仍只监听 `127.0.0.1`，**无需重签证书，也无需修改 Lightsail 防火墙**。文中 `example.com`、`<PUB4>`、`sk-...` 均为占位符，请替换为自己的真实值。

---

## 整体调用链路

引入 CPAMP 与 New API 后，所有客户端不再直连 CPA，而是统一通过 New API 转发；CPAMP 则通过 Docker 内网读取 CPA 的状态与统计数据：

```text
客户端（Claude Code / Codex CLI / Cherry Studio / 朋友设备）
  │  各自使用独立的 New API 令牌（可限制可用模型与额度）
  ▼
Nginx 443 → 127.0.0.1:13000  New API（https://gateway.example.com）
  ├─ 渠道 A（Anthropic 协议）──► http://cli-proxy-api:8317（CPA）
  ├─ 渠道 B（OpenAI 协议）   ──► http://cli-proxy-api:8317（CPA）
  ├─ 渠道 C（官方 API）      ──► DeepSeek / OpenAI / Gemini 等官方接口
  └─ 渠道 D（备用中转）      ──► 第三方 OpenAI 兼容上游

Nginx 443 → 127.0.0.1:18317  CPAMP（https://cpamp.example.com）
  └─ Docker 内网直连 http://cli-proxy-api:8317（可视化管理与用量统计）
```

---

## 第一步：添加 DNS 记录

前往你的 DNS 服务商（第一篇为 Spaceship），新增两条 `A` 记录，均指向你的 Lightsail 静态 IPv4 地址（`<PUB4>`），保持**不开启 CDN**：

| 类型 | 主机记录（Host） | 记录值 | 用途 |
| --- | --- | --- | --- |
| `A` | `cpamp` | `<PUB4>` | CPAMP 管理与用量面板 |
| `A` | `gateway` | `<PUB4>` | New API 统一模型网关 |

等待 1–2 分钟后，在本机或服务器验证解析生效：

```bash
dig +short cpamp.example.com gateway.example.com
```

两条记录都返回你的 `<PUB4>` 即可继续。由于第一篇已经签发了 `*.example.com` 通配符证书，这两个新子域名可以直接复用该证书。

---

## 第二步：部署 CPAMP（CPA-Manager-Plus）

CPAMP 是专为 CPA 打造的可视化管理与统计面板，支持查看请求趋势、Token 消耗、账号池状态与配置管理。

### 2.1 确认 CPA 统计开关与 Docker 网络

先确认第一篇 `/opt/cliproxyapi/config.yaml` 中已开启用量统计：

```yaml
observability:
  usage:
    usage-statistics-enabled: true
```

查看 CPA 所在的 Docker 网络名（按第一篇目录 `/opt/cliproxyapi` 启动时，默认网络名为 `cliproxyapi_default`）：

```bash
sudo docker network ls | grep cliproxyapi
```

### 2.2 创建 CPAMP 容器

创建目录 `/opt/cpamp` 并编写 `docker-compose.yml`：

```bash
sudo mkdir -p /opt/cpamp/data && cd /opt/cpamp

sudo tee /opt/cpamp/docker-compose.yml >/dev/null <<'EOF'
services:
  cpa-manager-plus:
    image: seakee/cpa-manager-plus:latest   # 生产建议固定具体版本号
    container_name: cpa-manager-plus
    ports:
      - "127.0.0.1:18317:18317"
    volumes:
      - ./data:/data
    networks:
      - cliproxyapi_default
    mem_limit: 256m
    restart: unless-stopped

networks:
  cliproxyapi_default:
    external: true
EOF

sudo docker compose up -d
```

### 2.3 配置 Nginx 反代

新建 `/etc/nginx/sites-available/cpamp.conf`（将 `example.com` 替换为你的域名）：

```nginx
server {
    listen 127.0.0.1:8443 ssl http2;
    server_name cpamp.example.com;
    include /etc/nginx/snippets/ssl-cert.conf;

    location / {
        proxy_pass http://127.0.0.1:18317;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

启用站点并重载 Nginx：

```bash
sudo ln -s /etc/nginx/sites-available/cpamp.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

### 2.4 初始化绑定 CPA

1. 浏览器访问 `https://cpamp.example.com`。
2. 按初始化引导设置 CPAMP 管理员密码（建议使用独立强密码，不要与 3x-ui 或其他面板复用）。
3. 填写 CPA 连接信息：
   - **CPA 地址**：填写 Docker 内网地址 `http://cli-proxy-api:8317`（不要填 `127.0.0.1`，容器内 `127.0.0.1` 指向 CPAMP 自身）。
   - **管理密钥**：填入第一篇在 CPA `config.yaml` 中设置的管理密钥。
4. 保存后进入面板，即可看到 CPA 的账号列表、实时请求与用量统计图表。

![CPAMP 仪表盘与用量概览](../../assets/images/10-cpamp-dashboard.png)

> **备份提示**：CPAMP 的统计数据与加密密钥存放在 `/opt/cpamp/data/usage.sqlite` 和 `/opt/cpamp/data/data.key`，后续备份或迁移时这两个文件需要成对保存。

---

## 第三步：部署 New API 模型网关

New API 负责统一聚合多个模型上游、按渠道优先级自动切换与重试，并提供细粒度的令牌（API Key）权限与额度管理。在 2 GB 内存的 Lightsail 实例上，使用内置 SQLite 即可流畅运行，无需额外部署 MySQL/Redis。

### 3.1 创建 New API 容器

创建目录 `/opt/new-api` 并编写 `docker-compose.yml`：

```bash
sudo mkdir -p /opt/new-api/{data,logs} && cd /opt/new-api

sudo tee /opt/new-api/docker-compose.yml >/dev/null <<'EOF'
services:
  new-api:
    image: calciumion/new-api:latest        # 生产建议固定具体版本号
    container_name: new-api
    ports:
      - "127.0.0.1:13000:3000"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - ./data:/data
      - ./logs:/app/logs
    networks:
      - cliproxyapi_default
    mem_limit: 384m
    restart: unless-stopped

networks:
  cliproxyapi_default:
    external: true
EOF

sudo docker compose up -d
```

等待约 10–20 秒完成首次建表，查看日志确认启动正常：

```bash
sudo docker logs --tail 30 new-api
```

### 3.2 配置 Nginx 流式反代

新建 `/etc/nginx/sites-available/new-api.conf`（将 `example.com` 替换为你的域名）：

```nginx
server {
    listen 127.0.0.1:8443 ssl http2;
    server_name gateway.example.com;
    include /etc/nginx/snippets/ssl-cert.conf;
    client_max_body_size 50m;

    location / {
        proxy_pass http://127.0.0.1:13000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto https;

        # 关闭缓冲与延长超时，确保长思考与流式输出不中断
        proxy_buffering off;
        proxy_request_buffering off;
        proxy_cache off;
        proxy_read_timeout 1h;
        proxy_send_timeout 1h;
    }
}
```

启用站点并重载 Nginx：

```bash
sudo ln -s /etc/nginx/sites-available/new-api.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

### 3.3 首次初始化与关键安全设置

1. 浏览器打开 `https://gateway.example.com`，按引导创建 Root 管理员账号与强密码，并登录控制台。

![New API 控制台概览](../../assets/images/09-newapi-overview.png)

2. 进入 **系统设置**，立即完成以下三项配置：
   - **关闭公开注册**：在 **身份验证** 中关闭“允许新用户注册”与“允许通过密码注册”，防止陌生人自行注册消耗额度。需要给朋友开号时，由管理员在后台手动创建用户或直接分发子令牌。
   - **设置会话保持与失败重试（`RetryTimes`）**：在 **请求策略 → 会话与重试** 中配置会话保持策略（推荐“优先原渠道，失败允许切换”）及最大重试次数（如 `2`–`3`），当主力渠道限流或偶发 5xx 时自动切换到备用渠道重试。
   - **检查自用模式与模型定价**：如果仅个人或熟人小范围使用，可开启自用模式；若需准确统计费用，在 **模型** 页面为常用模型配置对应倍率，避免未配置的模型触发默认高倍率计费。

![New API 会话与重试策略设置](../../assets/images/11-newapi-settings.png)

---

## 第四步：配置多模型渠道与优先级

进入 New API 后台的 **渠道（Channels）** 页面，将 CPA 以及其他模型上游逐一接入。

### 4.1 接入 CPA 的 Claude（Anthropic 协议）渠道

点击 **添加渠道**，按如下填写：
- **类型**：`Anthropic`
- **名称**：例如 `CPA-Anthropic`
- **代理 / Base URL**：`http://cli-proxy-api:8317`（走 Docker 内网直连，不经公网绕行）
- **密钥**：填写第一篇 CPA `config.yaml` 中 `access.api-keys` 里的客户端 Key（`sk-cpa-...`）
- **模型**：填入 CPA `/v1/models` 实际返回的 Claude 系列模型名
- **优先级**：例如设为 `2`（New API 中**优先级数字越大越优先**）
- **透传选项**：保持默认关闭“强制透传请求体”，以便 OpenAI 格式客户端调用 Claude 时能正常完成协议转换

### 4.2 接入 CPA 的 OpenAI / Codex / Gemini 渠道

如果你还在 CPA 中登录了 Codex 或 Gemini 等 OAuth 账号，再新建一条渠道：
- **类型**：`OpenAI`
- **名称**：例如 `CPA-OpenAI`
- **代理 / Base URL**：`http://cli-proxy-api:8317`
- **密钥**：同样填写 CPA 客户端 Key（`sk-cpa-...`）
- **模型**：填入 CPA 中可用的 GPT / Codex / Gemini 等模型名
- **优先级**：按需设置（例如 `2`）

### 4.3 接入其他上游并配置优先级兜底

如果你有 DeepSeek 官方 API、其他官方接口或第三方 OpenAI 兼容中转，可以继续添加渠道：
- **类型**：按上游协议选择 `OpenAI`、`Anthropic` 或对应厂商类型
- **代理 / Base URL**：填写上游地址（一般不带 `/v1`，以 New API 界面提示为准）
- **密钥**：填写该上游的 API Key
- **模型与优先级**：
  - 同一模型可同时存在于多个渠道中。
  - 主力渠道设置更高优先级（如 `2`），备用渠道设置较低优先级（如 `1`）。
  - 请求到达时优先命中高优先级渠道；若失败，New API 会依据前面设置的 `RetryTimes` 自动回退到低优先级渠道。

### 4.4 测试渠道连通性

在渠道列表页面，依次点击每个渠道右上角的 **测试连接** 按钮，确认返回正常延迟且无报错，同时可在卡片上直观调整各渠道的优先级与权重。

![New API 多模型渠道与优先级管理](../../assets/images/12-newapi-channels.png)

---

## 第五步：按人分 Key、限制模型并接入客户端

### 5.1 创建独立令牌（Token）

进入 **令牌（Tokens）** 页面（`https://gateway.example.com/keys`），点击 **添加令牌**：

- **自用主令牌**：
  - 名称：`self-main`
  - 额度：勾选“无限额度”
  - 高级设置 → 模型限制：留空（不限制模型）
- **分享给朋友或特定工具的受限令牌**：
  - 名称：按人或用途命名，例如 `friend-a`、`cursor-only`
  - 额度：按需设置固定额度与过期时间
  - 高级设置 → **模型限制**：仅勾选允许对方调用的模型

![New API 独立令牌与模型限制管理](../../assets/images/13-newapi-tokens.png)

> **安全原则**：对外只分发 New API 生成的子令牌（`sk-...`），**不要把 CPA 的客户端 Key（`sk-cpa-...`）发给任何人**。如果某个子令牌泄露或不再使用，直接在 New API 后台单独禁用或删除即可，不影响其他人和主账号。

### 5.2 在 CC Switch 中切换到 New API 网关

打开 **CC Switch**，切到 **Claude Code** 标签页，新建或编辑供应商配置：

- **供应商名称**：例如 `Lightsail-Gateway`
- **Base URL / API 地址**：
  ```text
  https://gateway.example.com
  ```
  > 接入 **Claude Code** 时末尾**不要带 `/v1`**。
- **API Key / Auth Token**：填入刚才在 New API 中创建的自用令牌（`sk-...`）
- **模型映射（Opus / Sonnet / Haiku）**：按 New API 渠道中配置的模型名对应填入

保存并点击 **启用（Enable / Switch）**。

如果同时使用 **Codex CLI、Cherry Studio、Chatbox、Cursor** 等 OpenAI 协议客户端，按同样方式配置，仅需将 Base URL 改为带 `/v1` 的地址：

```text
https://gateway.example.com/v1
```

### 5.3 验证全链路与统计面板

新开终端运行测试命令：

```bash
claude -p "reply ok"
```

终端正常返回 `ok` 后，检查以下两处确认链路完全生效：
1. 打开 `https://gateway.example.com`，在 **使用日志** 页面可以看到刚才的调用记录、命中的渠道、首字耗时与消耗 Token。
2. 打开 `https://cpamp.example.com`，在仪表盘与用量分析页面可以看到 CPA 同步记录了本次请求。

![New API 使用日志与调用链路核对](../../assets/images/14-newapi-logs.png)

---

## 第六步：快速自检与日常备份

在服务器上执行以下命令，核对全套容器与资源占用：

```bash
# 1. 检查所有核心服务与容器状态
systemctl is-active nginx x-ui certbot.timer hy2-porthop docker && sudo docker ps

# 2. 核对公网端口（仅应暴露 22 / 80 / 443，CPAMP 18317 与 New API 13000 均仅在 127.0.0.1）
sudo ss -tulpn

# 3. 检查内存与 Swap 使用情况（2 GB 内存实例建议保留充足 Swap）
free -h && sudo docker stats --no-stream
```

### 建议定期备份的文件

| 服务 | 关键路径 | 说明 |
| --- | --- | --- |
| CPA | `/opt/cliproxyapi/config.yaml`、`/opt/cliproxyapi/auths/` | 配置文件与 OAuth 凭证 |
| CPAMP | `/opt/cpamp/data/usage.sqlite`、`/opt/cpamp/data/data.key` | 统计数据库与密钥，需成对备份 |
| New API | `/opt/new-api/data/` | SQLite 数据库（含渠道、令牌与日志） |

使用 SQLite 在线备份命令可避免直接复制正在写入的数据库导致损坏：

```bash
sudo sqlite3 /opt/new-api/data/one-api.db ".backup '/tmp/new-api-backup.db'"
```

> 若你的版本数据文件名为 `new-api.db`，将上面路径中的文件名替换即可。所有备份文件均含敏感凭据，请离线妥善保存，切勿上传至公开仓库。
