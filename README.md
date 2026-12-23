# CFPulse

**把订阅管理搬进 Cloudflare Worker。** CFPulse 是一个可直接部署在 Cloudflare Workers 上的订阅管理面板：不用服务器、不用容器、不用源站，部署一个 Worker，就能生成、管理和分发自己的节点订阅。

当前版本：**v1.0.0**

## 为什么用 CFPulse

- **零服务器部署**：全部运行在 Cloudflare Workers，免费额度即可起步；配置保存在 KV，面板里改完保存即生效。
- **优选节点自动汇聚**：多来源优选 IP / 域名自动抓取、去重、按地区配额分配，香港、日本、新加坡等低延迟地区优先；也可以关闭优选，只用自己的域名节点。
- **多协议一键下发**：VLESS、Trojan、xhttp 可同时启用，一份订阅同时生成多种节点，客户端按需选择。
- **十种客户端格式**：Clash / Mihomo、Stash、Surge、Sing-Box、Loon、Quantumult X、V2Ray、v2rayNG、NekoRay、Shadowrocket，面板点选客户端即可复制对应订阅地址。
- **订阅默认隐藏**：订阅地址为 `/<UUID>/sub`，公开路径默认关闭，避免节点信息被随意抓取。
- **全息 HUD 面板**：深空黑底、青色发光边框、左侧导航、粒子星网与光标拖尾特效（可一键关闭），中 / فارسی / English 三语，手机端自适应。

## 功能一览

| 模块 | 说明 |
| --- | --- |
| 选择客户端 | 点选客户端，下方即显示该格式的订阅地址，一键复制 |
| 系统状态 | Worker 地区、ProxyIP 可用数、ECH 状态、港 / 日 / 新节点实测数量、当前配置摘要 |
| 延迟测试 | 在浏览器本地对下发节点逐个计时，按地区汇总最快 / 中位，帮你挑本地最快的节点 |
| 配置管理 | 地区、协议、ALPN、DoH、Trojan 密码、订阅名与刷新间隔 |
| 优选订阅生成 | 汇聚 / 生成器 / 随机官方 / 关闭四种模式，切换即预览节点变化 |
| 内置优选类型 | 原生地址 / 优选域名 / 优选 IP / 自定义优选独立开关 |
| 优选筛选 | IPv4 / IPv6、移动 / 联通 / 电信、端口筛选 |
| 高级控制 | API 管理、地区匹配、降级、仅 TLS 节点、优选开关（进阶模式显示） |
| ProxyIP 中转 | 直连失败自动重试中转，地区就近匹配，SOCKS5 兜底，面板一键测可用性 |
| ECH | 加密客户端握手，面板检测配置状态，默认关闭，确认客户端支持再开启 |
| 网络测试 | Google、YouTube、Netflix、ChatGPT、Claude 等可达性与延迟一键检测 |
| 路径配置 | 首页伪装、订阅 / WS 路径、公开别名开关 |

面板分**标准模式**与**进阶模式**：日常只看常用项，进阶模式才展开高级控制、ProxyIP、ECH 等全部设置。`Ctrl+S` 随时保存。

## 快速部署

### 方式一：Cloudflare 控制台（推荐新手）

1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Workers & Pages** → **Create Worker**，起个名字后点 **Deploy**。
2. 进入该 Worker → **Edit code**，删掉默认代码，把本仓库 `worker.js` 全文粘贴进去 → **Deploy**。
3. **Settings → Variables and Secrets** 添加：
   - Secret `UUID`（必填）：自己生成一个随机 UUID，它就是你的登录口令，不要泄露。
   - Secret `TROJAN_PASSWORD`（可选）：不填则使用 UUID。
4. 绑定 KV（保存面板配置必需）：**Storage & Databases → KV → Create namespace** 建一个命名空间；回到 Worker → **Settings → Bindings → Add → KV namespace**，变量名填 **`KV`**，选择刚建的命名空间 → 重新 **Deploy**。
5. （推荐）**Settings → Domains & Routes** 绑定自己的自定义域名。
6. 打开 `https://<你的域名>/`，在登录卡输入 UUID 口令回车，进入管理面板；选好地区与协议、保存，再到「选择客户端」复制订阅地址导入客户端即可。

### 方式二：Wrangler 命令行

```bash
git clone https://github.com/lucas8864/CFPulse.git
cd CFPulse
npx wrangler kv namespace create KV
# 把返回的 id 填进 wrangler.toml 的 [[kv_namespaces]] 并取消注释
npx wrangler secret put UUID
npx wrangler deploy
```

## 可选环境变量

| 变量 | 说明 |
| --- | --- |
| `UUID` | 必填，登录口令与节点凭据，请用 Secret 保存 |
| `TROJAN_PASSWORD` | 可选，Trojan 密码，不填用 UUID |
| `WSPATH` | 可选，WebSocket 路径，建议改成随机路径 |
| `SUB_PATH` | 可选，公开订阅别名路径（需在面板开启公开别名） |
| `DOMAIN` | 可选，指定域名，不填自动用访问域名 |
| `PROXYIP` | 可选，预填 ProxyIP 列表 |
| `SOCKS5` | 可选，SOCKS5 兜底地址 |
| `SUB_TOKEN` | 可选，开启后订阅需带 token 参数 |

## 使用提示

- **先测原生域名节点，再测优选 IP**：原生节点是保底，优选 IP 的快慢取决于你的运营商和时段，在客户端测速后挑低延迟的用。
- **ECH 默认关闭**：不支持 ECH 的客户端开启后会连不上，确认客户端支持再在面板打开，并先用单个节点试。
- **xhttp 需要自定义域名**，并在 Cloudflare 开启 gRPC（HTTP/2）；不确定的话先用 VLESS / Trojan over WebSocket。
- **UDP 说明**：Workers 不支持出站 UDP，DNS 查询已自动兜底，网页浏览与视频播放不受影响；游戏、语音通话等纯 UDP 应用不适用。
- **保管好 UUID**：管理地址和订阅地址都含 UUID，等于管理员凭据，不要发给别人；怀疑泄露就换 UUID 并重新导入订阅。

## 相关链接

- 项目地址：[github.com/lucas8864/CFPulse](https://github.com/lucas8864/CFPulse)
- 博客：[www.sevblog.xyz](https://www.sevblog.xyz/)

## 免责声明

本项目仅供学习与技术研究使用。请遵守你所在国家或地区的法律法规，以及 Cloudflare 的服务条款；因使用本项目产生的任何后果由使用者自行承担。
