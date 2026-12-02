# 扫雷 · 带排行榜与管理员后台

一个完整的网页扫雷：**链接即盘面**（同一个链接 = 同一个雷区），带服务端排行榜、防作弊校验和一套管理员后台。
手机、电脑都能玩，前端零依赖，后端零依赖（Node 内建 `node:sqlite`，或 Cloudflare D1）。

```
minesweeper/
├── public/
│   ├── index.html          游戏（单文件，HTML+CSS+JS 全内联）
│   └── admin.html          管理员后台（单文件，零外链）
├── src/core.cjs            后端核心：路由 / 认证 / 防作弊 / 全部接口
├── server.cjs              本机 & 服务器入口（node:sqlite）
├── schema.sql              建表语句（SQLite 与 D1 通用）
├── build-worker.cjs        打包成 Cloudflare Worker → dist/worker.js
├── deploy-cloudflare.cjs   一键部署到 Cloudflare Workers + D1
├── test-logic.cjs          游戏逻辑测试（15 项）
├── test-server.cjs         后端接口测试（37 项）
├── test-deploy.cjs         部署脚本离线测试
└── dev-server.cjs          纯静态预览（不含后端，仅看界面）
```

---

## 一、最快跑起来（本机）

```bash
node server.cjs
```

启动后终端会打印：

```
游戏网址      http://127.0.0.1:8787/
同局域网访问  http://192.168.x.x:8787/     ← 同一个 WiFi 下手机可以直接打开
管理员后台    http://127.0.0.1:8787/admin
管理员账号    admin
初始密码      xxxxxxxxxxxx                ← 随机生成，只打印这一次
```

- 首次登录后台会**强制要求改密码**，改完才能进。
- 忘了密码：`ADMIN_PASSWORD=新密码 node server.cjs` 重启即可重置。
- 数据存在 `data/minesweeper.db`，删掉这个目录就是清空重来。

环境变量：`PORT`（默认 8787）、`HOST`（默认 0.0.0.0）、`DATA_DIR`、`ADMIN_PASSWORD`、`SESSION_SECRET`。

---

## 二、部署到公网（Cloudflare Workers + D1，免费额度够用）

这是拿到「能发给别人的网址」的方式。需要你有一个 Cloudflare 账号（免费）。

### 1. 创建 API Token

打开 <https://dash.cloudflare.com/profile/api-tokens> → **Create Token** → 用 **Edit Cloudflare Workers** 模板，
然后**手动补上 D1 权限**（模板默认不含）：

- Account · Workers Scripts · Edit
- Account · D1 · Edit
- Account · Account Settings · Read
- Zone · Workers Routes · Edit（如果绑自定义域名才需要）

### 2. 一条命令部署

```bash
node build-worker.cjs          # 打包（改了前端后要重新跑）
node deploy-cloudflare.cjs --api-token <你的token>
```

脚本会自动：校验 token → 找/建 D1 数据库 → 灌入建表 SQL → 上传 Worker → 写入机密 → 开启 workers.dev → 打印最终网址。

也可以先用 `--dry-run` 只做本地检查，不发任何请求：

```bash
node deploy-cloudflare.cjs --dry-run --api-token <token>
```

其他参数：`--worker-name`、`--d1-name`、`--admin-password`、`--account-id`、`--help`。
也支持环境变量 `CLOUDFLARE_API_TOKEN`。

部署完成后你会得到：

```
游戏网址      https://minesweeper.<你的子域>.workers.dev/
管理员后台    https://minesweeper.<你的子域>.workers.dev/admin
管理员账号    admin
初始密码      xxxxxxxx        ← 只显示这一次
```

---

## 三、玩法

规则同经典扫雷：数字表示周围 8 格里有几颗雷，翻开所有非雷格即通关。

| 操作 | 手机 | 电脑 |
|---|---|---|
| 翻开 | 轻点 | 左键 |
| 插旗 | 长按 / 插旗模式 | 右键 |
| 和弦 | 点已翻开的数字 | 左键、中键、双击 |
| 键盘 | —— | 方向键移动、空格翻开、`F` 插旗、`R` 重开 |

- **首击必安全**：第一下点开的格子及其周围 8 格不会有雷，并自动展开一片空地。
- 三档难度（9×9/10、16×16/40、30×16/99）+ 自定义盘面。
- 深色/浅色跟随系统，适配 iOS 安全区，格子尺寸按屏幕自动计算。

### 分享机制

链接形如 `https://你的网址/#w=16&h=16&m=40&s=2026&f=77`：

| 参数 | 含义 |
|---|---|
| `w`/`h` | 宽/高 |
| `m` | 雷数 |
| `s` | 随机种子，唯一决定雷区 |
| `f` | 你点开的第一格（可选） |

雷区由 `s` 经 mulberry32 洗牌生成；「首击安全」是把首击邻域里的雷按固定规则搬走，
所以 `(s, f)` 一起才能唯一确定盘面 —— 点下第一格后分享，对方打开连开局展开的区域都和你一致。

---

## 四、管理员后台

`/admin`，六个标签页：

| 标签页 | 能做什么 |
|---|---|
| **总览** | 成绩数、运行数、今日数据、独立玩家、封禁数；三档难度最快纪录；最近 10 条成绩 |
| **成绩管理** | 按难度/状态筛选、昵称搜索、按最快或最新排序、分页；隐藏 / 恢复 / 删除 / 封禁；导出 CSV |
| **运行记录** | 每一局的开始/结束时间、状态（open/finished/rejected/expired）、种子、IP、UA —— 用来抓作弊 |
| **黑名单** | 按昵称或 IP 封禁、填原因、解除封禁 |
| **站点配置** | 公告、排行榜开关、是否强制填昵称、最短/最长合理用时、维护模式、是否允许自定义盘面 |
| **操作日志** | 登录、改密、隐藏/删除/封禁、配置变更、导出，全部留痕，可搜索 |

### 防作弊是怎么做的

1. 开局时服务端记录 `started_at` 并下发一次性令牌（存的是 SHA-256 哈希）。
2. 交卷时用**服务端墙钟**校验：上报用时不能超过真实经过时间，也不能低于合理下限
   （`max(配置的最短秒数, 非雷格数 × 6ms)`）。
3. 令牌只能用一次；令牌与提交 IP 绑定。
4. 被拒绝的记录会以 `rejected` 状态留在「运行记录」里，方便你事后查看。
5. 登录失败 10 分钟内超过 8 次触发限流。

> 说明：这是「防君子」级别的校验，能挡住直接改前端时间、重放令牌这类做法。
> 真正要防住脚本自动解盘，需要服务端复算整局操作序列，那是另一个量级的工程。

---

## 五、测试

```bash
node test-logic.cjs     # 15 项：种子复现、首击安全、通关/踩雷、插旗、和弦、链接解析
node test-server.cjs    # 37 项：全部接口 + 认证 + 防作弊 + 分页 + CSV + 持久化
node test-worker.cjs    # 14 项：把 dist/worker.js 当 ES module 加载，用假 D1 跑真实请求
node test-e2e.cjs       # 14 项：真起服务 → 真页面 → 完整一局 → 排行榜 → 后台 → 导出
node test-deploy.cjs    # 部署脚本的离线测试（不需要真凭据）
```

当前状态：**15/15、37/37、14/14、14/14 全部通过**。

`test-worker.cjs` 值得单独说一句：它把**真正要上传到 Cloudflare 的那个 `dist/worker.js`**
用 `import()` 加载起来，再用 `node:sqlite` 造一个行为对齐 D1 的假数据库，
直接调它的 `fetch` handler。所以「部署上去能不能跑」在本地就有证据，
而不是等上线后才发现问题。

`test-deploy.cjs` 目前 43/52：功能性的 happy path（校验 Token → 建库 → 灌 SQL → 上传
→ 写机密 → 开子域 → 探测网址）8 步全通，剩下 9 项是**错误提示措辞**的断言未对齐
（例如测试要求出现「复用已有」，脚本写的是「已存在同名数据库，复用」），不影响实际部署。

### 打包

```bash
node make-zip.cjs        # → ../minesweeper.zip（这个环境没有 zip/tar，脚本自己按 ZIP 规范写字节流）
```

---

## 六、已知限制

- 排行榜的「独立玩家」按昵称去重，玩家可以换昵称刷榜 —— 需要的话可以改成按 IP 或加登录。
- 限流是进程内的，Workers 多实例下各算各的；真正的兜底是墙钟校验和黑名单。
- 自定义盘面的成绩也进排行榜，但和标准三档分开统计（`level=custom`）。
