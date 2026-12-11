# 剧院满场座席核对与本地预留台

React 19 + TypeScript + Vite 交付的剧院座席核对 / 本地预留平板工作台。两层共 **9120** 座（楼下、楼上各 38 排 × 120 座），支持拖图平移、点选连座、键盘逐座移动、跳到指定排、跨层切换、跨过道拒绝、轮椅位与登记陪同位成对预留/退回、普通连座整组确认/退回，以及关页重开后的归属恢复（浏览器 `localStorage`，纯本地、无后端、无登录）。

本仓库在复现附件（`/task-input/fixture.zip` 中的基线工程）的 DOM 契约上重写了渲染与交互层，修复了基线“拖到看台边缘顿住”和“切楼后点到上一层同号座”两个问题，并满足题目给出的 768×640 Chromium + 4 倍 CPU 降速验收预算。

---

## 1. 本地启动命令

### 方式 A：开发模式（热更新）

```bash
npm install        # 已配置 npmmirror 源；本机 node_modules 已安装
npm run dev        # Vite dev server，固定 http://127.0.0.1:8765
```

### 方式 B：构建 + 静态托管（验收 / 交付的标准方式）

```bash
npm run build                 # 产物在 dist/（base ./，可放任意静态路径/子目录）
npm run preview               # 等价于 vite preview --host 127.0.0.1 --port 8765
# 或使用题目附件 README 中的方式：
python3 -m http.server 8765 --bind 127.0.0.1 --directory dist
# 或仓库自带的零依赖静态服务器：
node tests/serve-dist.cjs 8765
```

打开 <http://127.0.0.1:8765/> 即可使用。`dist/` 为纯静态文件，也可直接托管到任意静态主机 / 对象存储 / Nginx。

### 方式 C：Docker Compose 一键启动

```bash
docker compose up --build      # 构建多阶段镜像（node:22-alpine 构建 → nginx:1.27-alpine 托管）
# 打开 http://127.0.0.1:8765/
docker compose down
```

- `Dockerfile`：多阶段构建，构建期 `npm ci && npm run build`，运行期用 `nginx.conf` 监听 **8765** 并托管 `dist`，带健康检查与 assets 长缓存。
- `docker-compose.yml`：映射 `8765:8765`，`restart: unless-stopped`，无数据库/外部依赖（数据在浏览器本地）。
- 说明：当前构建容器内没有 docker 运行时（无 `docker` CLI / `/var/run/docker.sock`），因此**镜像构建未在本环境实际执行**；Dockerfile/compose/nginx 配置已按标准多阶段写法提供，在有 Docker 的环境可直接 `docker compose up --build`。本仓库的功能与性能验收全部用 `dist` 静态产物 + Playwright 完成（见第 4 节）。

---

## 2. 测试账号与数据说明

- **本项目是纯前端本地工具，没有登录、没有测试账号、没有后端服务**，因此不存在账号密码。
- 预留数据保存在浏览器 `localStorage`，键名与复现附件完全一致：`theatre-reserved`，值为座位键字符串数组，座位键格式 `` `${level}:${row}:${col}` ``（`level` 0=楼下 / 1=楼上；`row`、`col` 为 0 基下标；界面排号/座号从 1 开始）。例如 `["0:3:4","0:3:5","1:19:10"]`。
- **新会话 / 独立浏览器存储**：冷开即为“满场样本”——两层 9120 个座位全部在模型中（首屏只挂载视口窗口内的座位），无预置订单。
- **重开核对**：使用同一浏览器资料（同一 profile）重新打开页面，`theatre-reserved` 中的预留会恢复，棕色 `sold` 标志按楼层归属显示；换浏览器/清存储则不保留（这是“本地预留台”的预期语义）。
- 验收脚本使用 `launchPersistentContext` + 临时 user-data-dir：两轮操作在同一个冷开资料内完成，随后关闭并用同一目录重开核对。

### 场地规则（与题目一致）

| 项 | 楼下（level=0） | 楼上（level=1） |
| --- | --- | --- |
| 排数 × 每排座数 | 38 × 120 | 38 × 120 |
| 过道位置（显示座号之间） | 60 与 61 之间（0 基 col 59 / 60） | 47 与 48 之间（0 基 col 46 / 47） |
| 轮椅位 W | 第 4 排第 5 号（row=3,col=4） | 第 7 排第 5 号（row=6,col=4） |
| 登记陪同位 | 同排第 6 号（row=3,col=5，虚线浅蓝 + 圆点） | 同排第 6 号（row=6,col=5） |

- 连座判定：同层、同排、列差 1 **且**在同一过道段；过道两侧即使号码连续（楼下 60/61、楼上 47/48）也拒绝并入同一组，`#result` 给出“跨过道拒绝”说明。
- 轮椅位与陪同位始终**成对**加入选中、成对写入、成对退回（点 W 或陪同任一 seat 都操作整对）。
- 普通连续座按整组确认；`退回高亮整组`（`#release`）按焦点座推导其所在连续段一次性退回；预留面板每个分组也有独立“退回”按钮。

---

## 3. 操作方式

- **拖图**：在座席图内按住拖动（鼠标/触摸均可，`touch-action:none` + 窗口级指针监听），位移直接写 `#seat-layer` 的 `transform`（合成层平移），边缘按内容边界夹紧，松手即停在最终位置；拖动距离超过 5px 时吞掉随后的 click，不会误选座位。
- **点选**：点击任意座位按钮切换选择；已预留（棕色）座不可再选，只更新焦点并提示。
- **键盘**：先聚焦座席图（`#map` 有 `tabindex="0"`）。`←/→/↑/↓` 逐座移动（出视口时最小滚动跟随），`Home/End` 到本行首/末座，`PageUp/PageDown` 按视口行数翻排，`Enter/Space` 选择焦点座；焦点座有深色描边 + 黄色光晕，且 `document.activeElement` 与 `[data-focused]`/`.focused` 同步落点。
- **跳转按钮**（沿用附件 ID）：`#ground` 楼下、`#balcony` 楼上（切楼后画面与焦点原子复位到该层首排，杜绝串层命中）、`#centre` 到过道左侧末座、`#wheel` 到轮椅位、`#last` 跳到末排末座；`#row-jump` 输入 1–38 排号 + `#row-jump-btn`（或输入框内回车）跳到指定排并保持当前座号。
- **确认/退回**：`#reserve` 确认整组预留；`#release` 退回当前高亮所在整组；`#clear-selection` 清空未确认选择；`#result` 为 `role="status"` 消息条；`#picked` 实时列出选中键。

---

## 4. 验证方式与实测结果（均为本机实际执行）

### 4.1 自动化验收脚本（推荐复现）

```bash
npm run build
npm run acceptance
# 或对接已运行的交付（如 docker compose / npm run preview 后）：
BASE_URL=http://127.0.0.1:8765 npm run acceptance
```

`tests/acceptance.cjs` 使用项目内 Playwright 1.65.1 启动 Chromium（本机缓存 `chromium-1255`），固定 **768×640 视口**并通过 CDP `Emulation.setCPUThrottlingRate=4` 施加四倍 CPU 降速；脚本会自动在随机空闲端口启动 `tests/serve-dist.cjs` 托管 `dist`，产出：

- `tests/results/acceptance-report.json`（完整结构化记录）
- `tests/results/acceptance-report.md`（人读报告；另存一份到 [`docs/acceptance-report.md`](docs/acceptance-report.md)）
- `tests/results/shot-*.png`（关键阶段截图）

脚本完整覆盖题目协议：冷开首个可选画面等待；同一冷开资料的两轮——R1 邻座连续点选且跨越一个视野边界（含 40 次、约 25ms 间隔拖动的刷新间隔 p95 与终点结算）、R2 楼下首排 → 楼上末排 → 立即返回（各次跳转等待、渲染/完整入窗/额外准备座位数、每轮参与显示的座位数）；两轮各自的拖动预算与切楼 450ms 预算；穷尽命中扫描（每个完整入窗座位 `elementFromPoint` 必须命中自身）；跨过道拒绝（两层各一次）；轮椅对成对预留/退回；键盘落点（坐标读数 / `.focused` / `activeElement` 三方一致）与指定排跳转；同资料关闭重开后的跨楼层同号归属。

**最后一次按 README 命令链（`npm run build && npm run acceptance` 后的同一份 `dist`，bundle `index-C0Ghpkwv.js`；验收脚本修正计数后再跑 `npm run acceptance`）的结果：34/34 检查全部通过（退出码 0），人读记录见 [`docs/acceptance-report.md`](docs/acceptance-report.md)。** 该次关键实测（768×640、CDP 4× CPU 降速）：

| 指标 | 实测 | 预算 | 结论 |
| --- | --- | --- | --- |
| 冷开 goto→首个可选画面（墙钟） | 600ms（轮询命中 376ms） | 仅记录 | — |
| 默认视图穷尽命中 | **493/493** 完整入窗座位全部命中自身 | 100% | ✅ |
| 冷开标志分辨 | 491 普通 + 1 个 `W` 轮椅 + 1 个虚线陪同 | 可分辨 | ✅ |
| R1 拖动有效刷新间隔 p95 / max | **84.3ms / 84.7ms**（派发中位约 58ms） | p95 ≤ 150ms | ✅ |
| R2 纵向拖动 p95 / max | **83.9ms / 100.4ms** | p95 ≤ 150ms | ✅ |
| 拖动结束落点 | 期望平移 (500,0) / (0,380)，实际矩阵一致且静止 | 落到最终位置 | ✅ |
| R1 邻座轮参与座图显示 | 峰值挂载 700 座；本轮累计出现过 1200 个座位键（含两次切楼）；跨边界连座为第 13 排 48–56 号共 9 座 | 记录 | ✅ |
| R1 切楼可选等待 | 216ms（去楼上）/ 149ms（回楼下） | ≤ 450ms | ✅ |
| R2 三次跳转等待 | 147ms（切楼上首排）/ 230ms（到楼上末排末座）/ 184ms（返回楼下首排） | 切楼 ≤ 450ms | ✅ |
| R2 远跳轮参与座图显示 | 每次跳转 DOM 挂载 640 座（完整入窗 493 + overscan/边缘 147）；本轮累计出现 2464 个座位键 | 记录 | — |
| 最终返回画面前额外准备座位 | 147（640 − 493） | 记录 | — |
| 过道视野穷尽命中（楼下 60/61、楼上 47/48） | 476/476、476/476 | 100% | ✅ |
| 跨楼层同号重开归属 | 6 个键（`0:19:10-12`、`1:19:10-12`）重开后均在，棕标各归其层（重开墙钟 724ms） | 正确 | ✅ |
| 全程 console error / pageerror | 0 | 0 | ✅ |

多次完整 `dist` 验收（同一交付、不同运行时刻的宿主负载波动）中，拖动 p95 落在约 **67–106ms**、切楼目标可选等待多数在 **119–340ms**（含 Playwright 点击开销的噪声运行），均满足 150ms / 450ms 预算；用 25ms 精确 in-page 派发节奏的独立探针测得拖动 p95 约 **50ms**。开发服务器（`npm run dev`，React 开发构建 + 按需转译）在 4× 降速下不代表验收产物，预算会偏紧；**验收一律以 `npm run build` 的 `dist` / Docker 产物为准**，这也与复现附件 README 的准备方式一致。

### 4.2 手动验证路径（与题目叙述对应）

1. `npm run build && node tests/serve-dist.cjs 8765`，Chromium 以 768×640 打开 <http://127.0.0.1:8765/>，DevTools 里对页面设 4× CPU 降速（或用脚本 CDP）。
2. 从图内右上向左按住拖 40 步左右：平移跟手、边缘不顿、松手停在终点；用 DevTools Performance/帧或脚本采样 `#seat-layer` 的 transform 变化间隔。
3. 点 `到过道`：楼下应停在 60/61 号过道附近；连点 60 号再点 61 号，出现“跨过道拒绝”，61 号不进入 `#picked`。切到楼上再点 `到过道`，过道在 47/48 之间，位置与楼下明显不同。
4. 点 `到轮椅位`：W（蓝）与旁边虚线陪同 6 号同时变黄选中；`确认预留` 后两者同时变棕；点回 W 后 `退回高亮整组`，两席同时恢复。
5. 键盘聚焦座席图，方向键逐座移动，观察 `#coordinates`（`层 · 行(0基) · 列(0基)`）与焦点环；在“指定排”输入 38 回车，跳到末排；按 End 到 120 号。
6. 点 `楼上` → `跳到末排`，确认 `#coordinates` 为 `1 · 37 · 119` 且末排末座可点；立即点 `楼下`，画面回到首排首座。
7. 预留若干座位后关闭标签页，用同一浏览器资料重开：棕色标志与分组记录仍在；切到另一层核对同号座位归属正确。

---

## 5. 对外验收脚本对接契约

为兼容题目复现附件的自动化验收，本实现保留并扩展了基线 DOM 契约：

- 控件 ID：`#ground`、`#balcony`、`#centre`、`#wheel`、`#last`、`#reserve`、`#release`（另增 `#clear-selection`、`#row-jump`、`#row-jump-btn`）。
- 座席图：`#map`（`tabindex="0"`、`aria-label="座席图"`、`overflow:hidden`、`touch-action:none`）；变换层 `#seat-layer`（transform 平移）。
- 座位：每个已挂载座位是真实 `<button>`，带 `data-seat="level:row:col"`、`data-level/data-row/data-col/data-kind`、`aria-label="第R排N号"`（R/N 从 1 开始）、`aria-pressed`；类名含 `seat` 及状态类 `wheel`（W 文本）、`companion`、`sold`（已预留棕）、`selected`、`focused`。
- 读数：`#coordinates` 文本 `level · focusRow · focusCol`（0 基）；`#window` 为视口滚动格数；`#picked` 为选中键 `、` 连接；`#result` 为消息。
- 存储：`localStorage['theatre-reserved']` = 座位键 JSON 数组（与基线同键同格式）。
- 页面还暴露 `window.__SEAT_DESK__`（`telemetry.stats` 实时渲染/完整入窗/额外准备计数、`telemetry.geometry` 几何函数与常量、`getReserved/getSelection/getFocus`），供验收脚本读取，不影响业务。

性能实现要点：

1. **虚拟窗口**：只挂载视口 + 2 格 overscan 内的座位（768×640 下约 640 个按钮，而不是 9120/4560 个），所有完整入窗座位均为可命中的真实按钮；窗口范围由几何函数 `xOf/yOf`（含两层不同过道偏移）推导。
2. **拖动零 React 渲染**：pointermove 中只做数值夹紧与 `layer.style.transform` 直写（`translate3d` + `will-change:transform` + `contain:paint` 合成层）；虚拟窗口提交节流到 80ms 且松手立即提交；`SeatButton` 经 `React.memo` 包裹，已挂载座位在拖动中不重渲染。
3. **切楼原子化**：楼层为单一状态，`#seat-layer` 以 `key=level` 原子换层，切楼即复位视口/焦点，所有选择与键都带当前层前缀，根除“点到上一层同号座”。
4. **计数不触发布局**：渲染数/完整入窗数由几何关系计算，避免拖动帧对数百按钮 `getBoundingClientRect` 强制同步布局。

---

## 6. 目录结构

```
.
├── Dockerfile              # 多阶段构建：node:22-alpine 构建 → nginx:1.27-alpine 托管
├── docker-compose.yml      # 一键启动，端口 8765
├── nginx.conf              # 静态托管 / assets 缓存 / SPA 兜底 / gzip
├── index.html
├── vite.config.ts          # base './'，dev/preview 固定 127.0.0.1:8765
├── tsconfig.json
├── package.json
├── .npmrc                  # npmmirror 源
├── src
│   ├── main.tsx
│   ├── App.tsx            # 状态、规则接线、 desk UI、持久化、__SEAT_DESK__
│   ├── style.css          # 紧凑 768×640 布局与全部状态标志样式
│   ├── telemetry.ts       # 验收遥测（实时计数/跳转记录/几何常量）
│   ├── model/theatre.ts   # 9120 座模型、过道/连座/轮椅对/分组/存储纯函数
│   └── components/SeatMap.tsx  # 虚拟窗口、拖拽、键盘、焦点、命中
├── tests
│   ├── acceptance.cjs      # 题目协议的 Playwright 验收（34 项检查 + 指标报告）
│   ├── serve-dist.cjs      # 零依赖 dist 静态服务器
│   └── results/            # 运行产物（报告 JSON/MD、截图；已 gitignore）
└── docs/acceptance-report.md  # 最近一次 34/34 验收的人读报告
```

## 7. 运行环境

- 已验证：Node v22.14.0 / npm 10.9.2、TypeScript 5.9、Vite 6.3.5、React 19.1、Playwright 1.65.1 + Chromium 1255（本机缓存）。
- 运行时约束按任务环境使用 `/opt/node-22/bin/node`；pip/数据库/Redis 等本项目均不需要（纯前端 + 浏览器存储）。
