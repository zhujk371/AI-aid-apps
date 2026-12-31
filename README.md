# 校园二手交易（campus-market）

仅限校园场景使用的轻量二手交易 PWA。前端 = Vite + React + TypeScript，后端 = Supabase（无自建服务器），最终会通过 Capacitor 封装成 Android APK。

产品需求见 [PRD.md](./PRD.md)，技术约束见 [ARCHITECTURE.md](./ARCHITECTURE.md)，执行步骤见 [WORKFLOW.md](./WORKFLOW.md)，审查闸门见 [REVIEW.md](./REVIEW.md)。

## 当前进度

- 阶段 1：工程初始化完成（Vite 8 + React 19 + TypeScript + Tailwind CSS 4 + Zustand + React Router + Supabase JS + vite-plugin-pwa）
- 阶段 2：PWA 与 Supabase 客户端配置完成
- 4.1 注册登录：完成（`/register`、`/login`、会话持久化、昵称敏感词过滤）
- 4.2 布局与路由：完成（底部导航 首页/发布/收藏/我的 + 登录守卫）
- 4.3 商品发布：完成（图片 Canvas 压缩 → Supabase Storage → products 表，标题/描述敏感词过滤）
- 4.4 分类搜索与详情：完成（首页 active+locked 倒序、分类筛选、关键词搜索只返回 active、详情页）
- 4.5 收藏：完成（详情页收藏/取消、`/favorites` 按收藏时间倒序、列表内取消）
- 4.6 订单状态流转：完成（下单锁商品 → 卖家接单 → 买家完成/取消，三层状态机防护）
- 4.7 管理员审核：完成（`/admin/review` 通过/驳回，仅管理员可见）
- G7 全量安全自查：通过（越权 / 状态机绕过 / 敏感词 / 375px 适配）
- 阶段 7 Capacitor：Android 平台已添加（`android/` 目录），`base: './'` + HashRouter 已配置
- 桌面端 UI 适配：完成（≥1024px 切换 PC 版式：左侧导航 + 宽屏多列）
- 商品评论：完成（详情页评论列表 + 发表 + 删除，敏感词/长度校验，RLS 保护）
- 课程表推荐教材：完成（`/courses`，粘贴 / .ics 导入课程，自动匹配在售二手教材）
- 信用分：完成（初始 100，按时完成 +5，超时 -10，低于 60 不能发布和交易，流水可查）
- 假冒伪劣举报 + 封号：完成（详情页举报弹窗，`/admin/reports` 下架/封禁/解封）

## 功能升级（需执行 SQL）

数据库升级脚本：`supabase/upgrade_features.sql`（在 Supabase SQL Editor 执行一次，幂等）。

- **课程表**：`user_courses` 表，自己可读可写；`/courses` 支持粘贴文本（每行一门课，可带「周一 3-4 节」）或导入 `.ics` 日历；按课程名匹配 `category = '教材'` 的在售商品。
- **信用分**：`profiles.credit_score`（0–150，默认 100）+ `credit_logs` 流水。
  - 订单状态变为 `waiting_trade` 时写入 `deadline_at = now() + 7 天`（数据库计算）。
  - 买家确认完成时：未超时双方各 +5；已超时双方各 -10（`order_credit_events` 保证只计一次）。
  - 登录后前端调用 `process_overdue_orders()`，对超过截止时间仍未完成的 `waiting_trade` 订单双方各 -10（幂等）。
  - 低于 60 分：数据库触发器 / 策略阻止下单与发布商品，前端也会禁用按钮并提示。
  - `/me` 显示当前信用分、进度条、等级、最近 10 条信用流水。
- **举报与封号**：`reports` 表（原因：假冒伪劣 / 描述不符 / 违禁品 / 其他，同一用户对同一商品只能举报一次）；商品详情页「举报该商品」弹窗。
  - 管理员 `/admin/reports`：查看待处理举报，可忽略、下架商品、封禁卖家（同时下架其在售/待审核商品）；可解封被禁账号。
  - 封禁账号：前端全局显示封禁页并禁止操作；数据库策略/触发器同时拦截发布、下单、评论、收藏、举报。
  - 封禁/解封通过 `admin_set_ban` RPC（内部校验管理员身份，且不能封禁管理员）。

## 商品评论

- 数据表：`public.comments`（`supabase/comments.sql`，需在 Supabase SQL Editor 执行一次）
- 谁能看：商品对当前用户可见时才能看到该商品的评论（`active/locked/sold` 公开；待审核/驳回仅作者与管理员）
- 谁能写：登录用户，只能以自己的身份、对可见商品发表 1–500 字评论；前端做敏感词与长度校验
- 谁能删：评论作者本人或管理员
- 入口：商品详情页底部「评论」区域（桌面端在两栏内容下方，手机端在页面底部）

## 桌面端适配

≥1024px 宽屏自动切换为 PC 版式，手机（含 APK）保持原来的窄屏布局：

| 区域 | 桌面端 |
|---|---|
| 导航 | 左侧固定侧边栏（Logo、首页/发布/收藏/我的、管理员入口、登录状态）；底部导航仅在 <1024px 显示 |
| 首页 | 最大 1152px 宽容器，商品 4 列网格，分类横向平铺 |
| 商品详情 | 左图右信息两栏，图片区吸顶 |
| 发布 | 表单 + 图片区两栏，提交按钮横跨底部 |
| 订单 / 收藏 / 我的发布 / 审核 | 双列卡片列表 |
| 登录 / 注册 | 左右分栏（左侧品牌介绍，右侧表单） |

## 页面路由

> 路由使用 **HashRouter**（URL 形如 `/#/product/xxx`）。原因：Capacitor 要求 `base: './'`（相对路径资源），
> 普通 BrowserRouter 在刷新深层页面时会把 `./assets/...` 解析到 `/product/assets/...` 导致白屏；
> HashRouter 的路由都在 `#` 后面，同一份构建产物在 WebView 和网页托管下刷新都正常。

## 页面路由

| 路径 | 页面 | 说明 |
|---|---|---|
| `/` | 首页 | 在售商品列表（`active` + `locked`），支持分类筛选和关键词搜索 |
| `/product/:id` | 商品详情 | 图片轮播、完整描述、卖家昵称、立即下单、收藏按钮 |
| `/orders` | 我的订单 | 需登录；「我买到的 / 我卖出的」两个 Tab，按状态给出可执行动作 |
| `/publish` | 发布商品 | 需登录；标题/描述/分类/价格/成色 + 1–3 张图片 |
| `/favorites` | 我的收藏 | 需登录；按收藏时间倒序，可取消收藏 |
| `/me` | 我的 | 资料卡 + 订单/审核入口 + 我的发布列表（含审核状态、驳回原因）+ 退出登录 |
| `/admin/review` | 商品审核 | 仅管理员；查看待审核商品，通过或驳回（可填原因） |
| `/login` | 登录 | 邮箱 + 密码；登录后回到原来想访问的页面 |
| `/register` | 注册 | 邮箱 + 昵称（选填）+ 密码；昵称含敏感词会被拦截 |

## 订单状态机（三层防护）

| 层 | 位置 | 作用 |
|---|---|---|
| 前端 | `nextActions(order, userId)`（[orders.ts](src/lib/orders.ts)） | 按「我是买家/卖家 + 订单状态」返回可点按钮，非法动作根本不渲染 |
| 数据库策略 | RLS `order parties update status` | `USING` 限制谁能动哪一行，`WITH CHECK` 限制改完必须是合法目标状态 |
| 数据库触发器 | `orders_before_update` / `orders_before_insert` / `orders_after_update` | 校验完整转移矩阵、打时间戳、写状态流水、联动商品状态（locked/sold/active） |

状态流转与商品联动：

```
active --下单--> locked    订单 waiting_confirm
waiting_confirm --卖家确认--> waiting_trade
waiting_confirm --买家/卖家取消--> cancelled  商品 locked → active
waiting_trade   --买家确认完成--> completed   商品 locked → sold
completed / cancelled 为终态，不再可改
```

## G7 安全自查结果

接口层（直接打 REST，绕过前端按钮）24 项、前端 14 项，全部通过：

| 检查 | 结果 |
|---|---|
| 未登录 / 非当事人读订单 | 返回 0 条 |
| 普通用户读他人待审核商品 | 返回 0 行 |
| 篡改他人商品状态 | 0 行生效，状态不变 |
| 修改自己的 `role` 为 admin | HTTP 403（列级权限只授予 nickname） |
| 修改他人昵称 | 0 行生效 |
| 插入 `active` 商品绕过审核 | HTTP 403（RLS 只允许 pending_review） |
| 删除他人商品 / 他人图片 | 0 行生效 / HTTP 400 |
| 以他人身份下单 | HTTP 400/403，未生成订单 |
| `waiting_confirm → completed`（跳过接单） | HTTP 400，状态不变 |
| `waiting_trade → cancelled` | HTTP 400，状态不变 |
| 终态订单再修改 | 0 行生效，状态不变 |
| 标题 / 描述敏感词 | 前端提交前拦截，数据库无新增行 |
| 13 个页面 375px 横向溢出 | 无（`scrollWidth = 375`） |
| 所有按钮触控高度 | ≥ 44px |

**已知残余风险（沿用了 schema.sql 的设计，未改动数据库）**：

1. 敏感词只在**前端**拦截，直接用脚本调 REST 仍可写入敏感词商品（PRD P0-7 只要求提交前检测）。
   如需数据库兜底，可在 `products` 上加一个 `before insert` 触发器做关键词校验。
2. Storage 策略允许**任意已登录用户**往 `product-images` 上传文件（有 5MB 和 MIME 限制），
   理论上可被刷存储；如需收紧，可限制路径前缀必须是 `auth.uid()`。

## Capacitor / Android

```bash
npm run android:sync   # 构建 web 产物并同步进 android/
npm run android:open   # 用 Android Studio 打开 android/ 目录
```

- `capacitor.config.ts`：`appId: com.campus.market`、`appName: 校园二手交易`、`webDir: dist`、`androidScheme: https`
- `vite.config.ts`：`base: './'`（REVIEW A1），并忽略 `android/` 的 HMR
- `android/` 由 `npx cap add android` 生成，`AndroidManifest.xml` 已带 `INTERNET` 权限

### 怎么编译 APK

这台电脑目前**只装了 JDK 21，没有 Android Studio / Android SDK / adb**，所以需要先装工具：

1. 下载安装 **Android Studio**（自带 SDK 和 JDK）：https://developer.android.com/studio
   安装时勾选 Android SDK、Android SDK Platform-Tools、Android SDK Build-Tools。
2. 打开 Android Studio → **Open** → 选择项目里的 `android` 目录（不是项目根目录）。
3. 首次会提示 Gradle Sync，等它下载完依赖（第一次可能 5–10 分钟）。
   如果提示 SDK 路径缺失，按提示点 `Install missing SDK package`，或接受默认 SDK 位置。
4. 菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**。
5. 编译完成后点右下角弹窗的 `locate`，APK 在：
   `android/app/build/outputs/apk/debug/app-debug.apk`
6. 传到手机安装即可（需允许"安装未知来源应用"）；或手机开 USB 调试后执行
   `adb install android/app/build/outputs/apk/debug/app-debug.apk`。

发布版（正式签名）：
**Build → Generate Signed Bundle / APK → APK → Create new keystore** → 填密码和别名 → 选 `release` → Finish，
产物在 `android/app/build/outputs/apk/release/app-release.apk`。

> 每次改完代码，先 `npm run android:sync`，再在 Android Studio 里重新 Build APK。

## 完整测试流程（审核 → 首页 → 搜索 → 收藏 → 订单）

1. **发布**：用普通账号发一件商品，状态为「待审核」。
2. **审核**：退出，用 `admin@campus.local` 登录 → 「我的」→「商品审核」→ 点「通过」，商品立刻上架（点「驳回」可以填原因，发布者会在「我的发布」看到）。
3. **首页可见**：回首页，商品出现在列表最前面（按发布时间倒序），分类正确。
4. **搜索可见**：搜索标题里的关键词能搜到；搜索结果只包含 `active` 商品（`locked` 的交易中商品不会出现在搜索结果里）。
5. **详情**：点卡片进详情，图片可左右滑动、描述/卖家昵称/价格完整。
6. **收藏**：点「收藏商品」→ 底部「收藏」出现该商品；再点「取消收藏」→ 从列表消失，刷新保持。
7. **下单**：用**另一个账号**打开这件商品 →「立即下单」→ 首页该商品变「交易中」、搜索搜不到。
8. **卖家接单**：卖家登录 →「我的」→「我的订单」→「我卖出的」→「确认接单」→ 状态变「待交易」。
9. **买家完成**：买家 →「我买到的」→「确认完成」→ 状态「已完成」，商品变「已售出」并从首页消失。
10. **取消**：另一件商品下单后，在「我卖出的」里点「取消订单」并填原因 → 状态「已取消」，商品恢复「在售」并回到首页、能被搜到。
11. **权限反证**：未登录时「发布/收藏/我的」会跳登录页；普通账号访问 `/admin/review` 会被送回首页；未登录直接打开待审核商品的详情链接看不到内容。

## 怎么测商品发布

1. 登录后点底部「发布」。
2. 直接点「提交审核」→ 应逐项提示"请填写标题 / 请选择分类 / 至少上传 1 张图片"等。
3. 标题或描述里写「代考」或「作弊」→ 提交被拦截，提示具体命中的词。
4. 选 1–3 张手机照片 → 预览出现；图片会在浏览器里先压缩到最长边 1200px、JPEG 质量 0.8 再上传。
5. 填完整后提交 → 跳转「我的」，顶部提示"已提交，等待管理员审核"，列表状态为「待审核」。
6. 此时首页/搜索看不到这件商品（数据库 RLS 只让作者和管理员读到待审核商品）。

## 测试账号与当前数据

| 邮箱 | 密码 | 昵称 | 角色 |
|---|---|---|---|
| `admin@campus.local` | `ProbePass123!` | admin | **管理员** |
| `qa10250851@campus.local` | `Campus2026!` | 测试同学851 | 普通用户 |
| `averylongemailprefixusedtotesttruncation@campus.local` | `Campus2026!` | averylongemailprefixused | 普通用户 |

> 管理员密码是排错时创建账号用的临时密码，改密码要写 bcrypt 哈希，不能用明文直接改：
>
> ```sql
> update auth.users
>    set encrypted_password = crypt('你的新密码', gen_salt('bf'))
>  where email = 'admin@campus.local';
> ```
>
> 直接 `update auth.users set encrypted_password = '明文'` 是无效的（GoTrue 存的是哈希，登录会一直失败）。

当前商品数据（都在 `qa...` 账号名下）：

| 商品 | 状态 | 说明 |
|---|---|---|
| 我的世界服务器op | `sold` 已售出 | G7 状态机自查时走完「下单 → 接单 → 完成」 |
| 九成新机械键盘 | `sold` 已售出 | 订单完成后自动变 sold |
| 高等数学 第七版 教材 | `rejected` 已驳回 | 测试驳回流程，原因「测试驳回：图片与描述不符」 |
| G7 自查测试商品 | `sold` 已售出 | G7 安全自查用，用于验证状态机绕过被拒绝 |

另有一个 G7 自查时创建的非当事人账号 `security.923889@campus.local`（密码 `Campus2026!`），用于验证"看不到别人的订单/待审核商品"。

当前订单数据（买家 = `avery...`，卖家 = `qa...`）：

| 商品 | 订单状态 | 关键时间 | 说明 |
|---|---|---|---|
| 九成新机械键盘 | `completed` 已完成 | 下单 → 接单 → 完成 | 商品已变 `sold` |
| 我的世界服务器op | `cancelled` 已取消 | 下单 → 取消 | 原因「测试取消：临时不需要了」，商品已恢复 `active` |

`order_status_logs` 里能查到完整状态流水（首条 `null → waiting_confirm`，由触发器写入）。

需要清理测试数据时，在 Supabase Dashboard 删除商品行，或在 Storage 的 `product-images` 桶里删掉对应图片。

## 部署到 Vercel（手机体验保底）

配置已经准备好（[vercel.json](vercel.json)、[DEPLOY.md](DEPLOY.md)、`package.json` 的 `engines`），
你只需要在网页上完成 GitHub 与 Vercel 的操作，步骤见 [DEPLOY.md](DEPLOY.md)。

要点：

- 构建命令 `npm run build`，输出 `dist`，Node 22，框架自动识别为 Vite
- 环境变量只有两个：`VITE_SUPABASE_URL`、`VITE_SUPABASE_ANON_KEY`（值同 `.env.local`）
- 路由是 HashRouter（`/#/product/xxx`），所以不需要任何 rewrite 规则
- 部署后用手机浏览器打开 Vercel 域名即可；HTTPS 下可以「添加到主屏幕」当 PWA 用

## 怎么把项目跑起来

**最简单的方式：双击项目根目录的 `start-dev.cmd`**，等出现 `Local: http://127.0.0.1:5173/` 后，在浏览器打开这个地址。

也可以用命令行（在项目根目录）：

```bash
npm run dev       # 开发服务器，改代码即时生效
npm run build     # 生产构建，同时生成 PWA 的 Service Worker
npm run preview   # 预览生产构建（验证 PWA 安装/离线能力）
npm run lint      # 代码检查
```

> 这台电脑原本没有安装 Node.js，项目内置了一份免安装版 Node 在 `.tools/node`，
> `start-dev.cmd` 会自动使用它，不需要管理员权限，也不会改动系统环境变量。

## 目录说明

```
├── public/
│   ├── favicon.svg          站点图标
│   └── icons/192.png        PWA 图标（192）
│       icons/512.png        PWA 图标（512，同时也是 maskable 图标）
├── src/
│   ├── components/          通用 UI + 布局
│   │   ├── AppLayout.tsx    带底部导航的页面外壳
│   │   ├── BottomNav.tsx    首页 / 发布 / 收藏 / 我的
│   │   ├── ProductCard.tsx  首页商品卡片
│   │   ├── OrderStatusBadge.tsx 订单状态徽章
│   │   ├── RequireAuth.tsx  未登录跳登录页，登录后回原页面
│   │   ├── RequireAdmin.tsx 非管理员访问后台会被送回首页
│   │   ├── AuthShell.tsx    登录注册页外壳
│   │   ├── FormField.tsx    输入框
│   │   └── StatusBadge.tsx  商品状态徽章
│   ├── data/
│   │   └── sensitive-words.json   本地敏感词库
│   ├── lib/
│   │   ├── supabase.ts      Supabase 客户端（唯一实例）
│   │   ├── sensitiveWords.ts 敏感词检测（含空格/零宽字符绕过防护）
│   │   ├── authErrors.ts   Supabase 英文报错 → 中文提示
│   │   ├── imageCompression.ts Canvas 压缩（最长边 1200px / 质量 0.8）
│   │   ├── products.ts      商品查询（首页/搜索/详情/我的发布/审核列表）
│   │   ├── favorites.ts     收藏的增删查
│   │   ├── orders.ts        订单查询、下单、改状态、nextActions 前端状态机
│   │   ├── admin.ts         审核通过 / 驳回
│   │   └── format.ts        价格与时间格式化
│   ├── pages/              Home / Login / Register / Publish / ProductDetail / Orders / Favorites / Me / AdminReview
│   ├── store/
│   │   └── auth.ts         登录状态（Zustand）：会话、资料、注册/登录/退出
│   ├── App.tsx              路由表 + 启动时恢复会话
│   ├── main.tsx             入口，已挂载 BrowserRouter
│   ├── index.css            Tailwind 引入 + 品牌色 + 全局基础样式
│   └── vite-env.d.ts        环境变量类型声明
├── supabase/schema.sql      数据库建表脚本
├── .env.local               Supabase 环境变量（不要提交到 Git）
├── vite.config.ts           Vite + Tailwind + PWA（manifest/workbox）配置
└── start-dev.cmd            一键启动开发服务器
```

## 环境变量

`.env.local`（已在 `.gitignore` 中，不会被提交）：

```
VITE_SUPABASE_URL=https://<项目ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon key>
```

注意 `VITE_SUPABASE_URL` 只填到 `.supabase.co`，**不要**带 `/rest/v1/` 后缀（`src/lib/supabase.ts` 里也做了自动纠正，但保持干净更省事）。改完 `.env.local` 必须重启开发服务器才会生效。

## PWA 说明

- `manifest` 定义在 `vite.config.ts`，字段严格按 ARCHITECTURE 第 2 节：`display: standalone`、`theme_color: #1677ff`、192 / 512 / 512-maskable 三个图标。
- 开发模式（`npm run dev`）默认**不注册** Service Worker，避免缓存导致改代码后看不到更新。
- 想验证“安装到主屏幕 / 离线打开”：先 `npm run build`，再 `npm run preview`，用 4173 端口访问。
