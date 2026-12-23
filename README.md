# CFPulse — Cloudflare Worker 订阅管理

当前版本 **v1.0.0**，登录卡底部只显示一处「CFPULSE v1.0.0」，状态接口与响应头 `x-cfpulse-version` 同步。

VLESS / Trojan over WebSocket 与 xhttp 直接跑在 Cloudflare Workers 上，无源站、无容器。
界面为全息 HUD 风格（深空黑底、青色细线发光边框、切角面板），管理页左侧固定导航栏与内容卡片共用同一套序号与标题（01 选择客户端 → 02 系统状态 → 03 延迟测试 → 04 配置管理 → 05 优选订阅生成 → 06 内置优选类型 → 07 优选 IP 筛选设置 → 08 高级控制 → 09 ProxyIP 中转 → 10 ECH 加密客户端握手 → 11 自定义设置 → 12 网络测试 → 13 当前路径配置，点击平滑滚动，进阶卡自动切进阶模式并展开；窄屏 ≤1100px 左栏变顶部横向滑动栏），内容单列排布，08–13 仅进阶模式显示；右上角 FX 开关控制页面特效（粒子星网、流星、鼠标光晕、光标彩虹彗星拖尾（移动时渐变发光带+火花，停下约0.7秒消散）与点击脉冲火花，管理页与登录页共用；OFF 立即停动画并隐藏画布，localStorage 持久化，系统减少动态效果时自动不播放），中/فارسی/English 三语切换（波斯语自动 RTL）。全局字体分三层适配 HUD：中文界面优先 HarmonyOS Sans SC / PingFang SC / Microsoft YaHei UI / Noto Sans SC，CFPulse 与数字标题用系统展示字体，代码、地址与状态数据用 Cascadia Code / JetBrains Mono / SF Mono 等宽字体；不加载外部网络字体，Windows、macOS、Android 与 iOS 均自动匹配本机字体。

登录入口 `https://<你的域名>/`：单张品牌卡（CFPulse、SYSTEM ONLINE、波形，底部一处版本号），卡内有暗号提示语，口令输入框与「开门」按钮就在同一卡内，输入口令回车验证通过跳管理界面；输错页面提示不跳转。登录地址等同管理员凭据，不要泄露。注意：面板里设置了首页伪装 URL 时，根路径显示伪装页，登录入口让位，此时直接访问管理路径。

## 功能

- **双模式面板**：标准模式（常用项）/ 进阶模式（ProxyIP、ECH、汇聚源、自定义设置），右上角切换，Ctrl+S 保存，页面底部固定保存/刷新/重置栏（不浮动）。
- **多协议**：VLESS 与 Trojan 可同时启用，订阅同时生成两种节点；Trojan 密码可在面板设置（留空保持现有，未设置时用 UUID），密码不回显。两种协议共用同一 WS 路径，服务端按首包自动识别。
- **xhttp**：面板勾选后订阅同时生成 xhttp 节点（VLESS，Trojan 开启时也有），服务端实现 packet-up（GET 下载流 + POST 序号分包重组）、stream-up（GET 下载 + POST 流式上传）、stream-one（单 POST 请求双向）三种模式，session/seq 支持路径与 `?x_session=&x_seq=` / `X-Session`/`X-Seq` 头两种放置。**需绑定自定义域名并在 Cloudflare 开启 gRPC（HTTP/2）**，同类 xhttp 传输要求。注意：packet-up/stream-up 会话存在 Worker isolate 内存，上传/下载被路由到不同 isolate 时可能失败，stream-one 单请求最稳；uplink 数据放 header/cookie 的放置方式不支持（默认 body 放置支持）。Surge/Loon/Quantumult X 不支持 xhttp，订阅自动跳过 xhttp 节点。
- **可用优先的默认值（已修复订阅不通）**：地区默认「官方直连」、订阅名 `CFPulse`、刷新间隔 3 小时、**ECH 默认关闭**（不支持 ECH 的客户端开着会握手失败、节点全不通，确认支持再在面板开）、**原生域名节点默认开启**（保底节点，先测它再测优选 IP）、订阅默认隐藏 `/<UUID>/sub`，旧公开 `/sub` 默认关闭（面板可开公开别名，慎开）。旧版保存过的 KV 配置会自动迁移到这组安全默认；在新面板保存一次后，以你自己的开关为准。
- **ProxyIP 预设**：默认预填 10 个地区预设（HK/TW/JP/SG/US/KR/DE/SE/NL/GB，`proxyip.<地区>.cmliussss.net:443`），状态卡显示预设数、智能就近首选、同地区可用数；第三方中转可用性不保证，面板一键测试，不想用就清空列表或关模式。
- **bestcf 预填**：汇聚源默认预填港/日/新分地区源（天诚/天诚2/S5公益/Gslege）+ bestcf 多地区列表 + CloudFlareYes + IPDB；299 个优选名额按配额分配：香港约60、日本约81、新加坡约60、台湾/韩国各约30，其余地区填剩余，池不足时自动让位，地区备注在源内，指定地区时按备注筛选；裸域名行默认 443，逗号分隔列表也识别。
- **内置优选四开关**：原生地址 / 优选域名 / 优选 IP / 自定义优选独立开关，默认开/开/开/开（原生域名节点保底）。优选域名取汇聚源中的域名型条目，优选 IP 取 IP 型条目。
- **筛选复选框**：IP 版本 IPv4/IPv6、运营商移动/联通/电信均为复选框（全选=不限），复选框操作。
- **系统状态细节**：检测方式（官方直连/指定地区）、智能就近地区与首选 ProxyIP、同地区 ProxyIP/优选可用数量、选择逻辑（同地区 → 邻近 → 其他）、ECH 启用状态与配置长度、访问 IP 所在国家/城市。
- **ProxyIP 中转**：直连失败自动重试 ProxyIP（最多试 3 个），或强制全走；列表每行 `host[:端口]#地区备注`，端口默认 443。地区匹配策略：同地区 → 邻近地区 → 其他。面板可一键测试可用性（TCP 连通）。
  - 原理：ProxyIP 是不在 Cloudflare 边缘的第三方服务器，靠 TLS SNI 知道目标，字节原样透传。**只有 TLS 流量能走 ProxyIP**，明文流量没有 SNI，中转不知道去哪；中转方能看到访问目标，请用自建或可信的，公共 ProxyIP 经常失效。
  - **SOCKS5 兜底**：可选填 `host:port` 或 `socks5://user:pass@host:port`；仅在降级控制 qj 开启时按「直连失败→SOCKS5→ProxyIP fallback」使用，明文流量靠它。
- **高级控制 ae/rm/qj/dkby/yxby**（配置管理下方「高级控制」卡，保存生效，卡内实时显示当前配置行）：
  - `ae` 允许API管理，默认关闭；开启后 `POST /<UUID>/api/ae/preferred` 可动态添加优选 IP（Body `{"ip":"1.2.3.4","port":443,"remark":"HK 香港"}` 或 `{"items":[...]}`），写入自定义优选并立即下发。⚠️ 仅需要时开启。
  - `rm` 地区匹配，默认启用；关闭后优选不按地区配额/窄化（纯延迟/端口排序），ProxyIP 按列表顺序。
  - `qj` 降级控制，默认不启用；启用时 CF直连失败→SOCKS5连接→fallback地址（ProxyIP）；不启用时直连失败只重试 ProxyIP。
  - `dkby` TLS控制，默认仅TLS节点；只生成 TLS 端口节点（443/2053/2083/2087/2096/8443），不生成 80 等非TLS节点；关闭后自定义非TLS端口按 `security=none` 下发。
  - `yxby` 优选控制，默认启用优选；关闭优选时只使用原生地址，不生成优选IP/域名/自定义节点。
  - 当前配置行格式：`当前配置: ae: no rm: yes qj: no dkby: yes yxby: yes ech: no ev: yes et: no ex: no ena: yes epd: yes epi: yes egi: yes ipv4: yes ipv6: yes ispMobile: yes ispUnicom: yes ispTelecom: yes`，随面板开关实时变化；状态接口 `status.currentConfig` 与订阅响应头 `x-cfpulse-controls` 同步。
- **ECH**：开启后订阅注入 ECH（外层域名默认 `cloudflare-ech.com`，DoH 可改），面板可检测 ECH 配置是否取到及长度，订阅响应头带 `x-ech-status`。需要客户端支持 ECH（新版 Xray / Mihomo / sing-box），不支持的客户端开启可能连不上；指纹保持 chrome，不要 randomized。
- **优选汇聚**：四种模式——自定义汇聚（内置源 + 多个汇聚源并行抓取、去重，源支持 IP 列表和订阅链接，`sub://` 前缀可写可不写）、生成器（仅内置源）、随机官方（Cloudflare 官方 CIDR 随机生成）、关闭。面板可看每个源的条数/新增/失败原因。
- **地区选择**：自动（按访问国家）或指定 HK/TW/JP/SG/US/KR/DE/SE/NL/FI/GB，优选节点与 ProxyIP 都优先同地区；源里没有地区备注时不硬过滤，避免订阅为空。
- **延迟测试**：状态区一键在当前浏览器对下发节点逐个 HTTPS 连接计时（原生 + HK/JP/SG 各最多 15 个，未保存配置也可测），按地区汇总最快/中位。测的是本地到优选 IP 的连接快慢；IP 节点证书名不匹配会在握手后被拒绝，计时含 TCP+TLS，同口径可比。服务端无法测：Workers 出站连接不允许连 Cloudflare 地址。
- **ALPN / DoH 字段**：配置管理可设 ALPN（空/h3/h2/http/1.1 及组合，默认 http/1.1，xhttp 固定 h2）与 DoH/customDNS（UDP DNS 转发与 ECH 查询共用，保存同步）；配置摘要行同步显示 alpn/doh/fx。
- **流媒体 / AI 测试**：一键测 Google、YouTube、Netflix、Disney+、HBO Max、GitHub、ChatGPT、Gemini、Claude 的可达性、HTTP 状态与延迟；另有 1MB 下载测速（浏览器到 Worker）。
  - 注意：测试从 **Worker 出口**发起，反映本 Worker 所在地区可达性，**不等于客户端经节点后的解锁结果**。
- **多客户端**：面板 10 个客户端按钮（Clash/Stash/Surge/sing-box/Loon/Quantumult X/v2ray/v2rayNG/Nekoray/Shadowrocket）一键复制对应格式订阅；订阅地址 `?client=clash|singbox|surge|qx|base64` 可覆盖，Clash/sing-box/Surge 等也会按 UA 自动识别。
- **筛选与设置**：IP 版本、运营商包含/排除、端口筛选、刷新间隔、节点名前缀、首页伪装、订阅/WS 路径、`/sub` 别名、系统状态（colo、地区、ProxyIP 首选、ECH 状态、优选池大小）。配置存 KV，保存立即生效，重置回环境变量默认。

## 部署

1. Cloudflare 控制台 → Workers & Pages → Create Worker → Edit code 粘贴 `worker.js` 全文 → Deploy。
2. Settings → Variables and Secrets：
   - Secret `UUID`（必填，随机 UUID）
   - Secret `TROJAN_PASSWORD`（可选，不填用 UUID）
   - Plaintext 可选：`WSPATH`、`SUB_PATH`（建议随机路径）、`DOMAIN`、`PROXYIP`（单行或多行）、`SOCKS5`
   - Secret `SUB_TOKEN`（可选，订阅需带 token 参数）
3. 绑定 KV（保存配置必需）：Storage & Databases → KV → Create namespace → Worker Settings → Bindings → Add KV namespace，变量名填 **`KV`** → 重新 Deploy。
   wrangler：`npx wrangler kv namespace create KV`，把 id 填进 `wrangler.toml` 的 `[[kv_namespaces]]` 并取消注释，再 `npx wrangler deploy`。
4. 推荐绑自定义域名（Settings → Domains & Routes）。
5. 打开 `https://<域名>/` 输入口令登录进面板（也可直接 `https://<域名>/<UUID>`）：选地区、开协议、填 ProxyIP、保存；复制订阅导入客户端测速并打开网页验证。

## 限制（先说清）

- **UDP**：Workers 无出站 UDP。VLESS/Trojan 的 UDP 仅 DNS（53）经 DoH 兜底，安卓全局 VPN 下 DNS 正常；QUIC/游戏/WireGuard/语音等其他 UDP 拒绝，网页回落 TCP。完整 UDP 用容器版。
- **xhttp**：已实现三种模式（见上），但未做真实 Cloudflare + 真机客户端验证；packet-up/stream-up 跨 isolate 会话风险存在，stream-one 最稳。
- **ProxyIP**：只透传 TLS；直连失败判定是“上游空关闭”，若目标服务器长时间不回数据，首包等待最长 6 秒后按已连接处理。ProxyIP 可用性测试只测 TCP 连通，不保证 SNI 转发质量。
- **ECH**：取决于客户端与网络是否支持，开启前先用单个节点试；取不到 ECH 配置时订阅仍带参数，状态可在面板/响应头查看。
- 出站 TCP 到 Cloudflare 自家 IP 段被运行时拦截（这正是 ProxyIP 要绕的），25 端口被封。
- 管理地址含 UUID 等于管理员凭据；Trojan 密码与 SOCKS5 凭据存 KV（明文），KV 权限即配置权限，泄露就换 UUID/密码并重新导入订阅。
- 真实 UUID/密码只放 Secret 或面板，不要写进代码提交 GitHub。

## 验证状态

本地模拟运行时 40 项测试通过（面板/登录版本与暗号提示、汇聚与地区筛选、双协议与 xhttp、ProxyIP/SOCKS5 兜底、ECH 注入、客户端格式、配置迁移、隐藏订阅、节点计数、ae/rm/qj/dkby/yxby 控制与当前配置等）。
已实测部署：workers.dev / 自定义域名根路径为「星门守夜人 · 报暗号开门」登录卡（底部 CFPULSE v1.0.0 + 暗号提示），`/<UUID>/sub` 返回隐藏订阅节点、旧 `/sub` 关闭；普通 WS 消息分开发 VLESS 头 + HTTP 请求，收到 VLESS 响应头且上游返回 HTTP 200。
未验证：xhttp 真机客户端（需自定义域名+gRPC）、真实 ProxyIP 预设转发质量、ECH 真机握手、安卓真机。优选 IP 低延迟取决于运营商与时段，导入后在客户端测速筛选。
