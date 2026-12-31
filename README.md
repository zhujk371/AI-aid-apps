# 校园二手交易（campus-market）

仅限校园场景使用的轻量二手交易 PWA。前端 = Vite + React + TypeScript，后端 = Supabase（无自建服务器），最终会通过 Capacitor 封装成 Android APK。

产品需求见 [PRD.md](./PRD.md)，技术约束见 [ARCHITECTURE.md](./ARCHITECTURE.md)，执行步骤见 [WORKFLOW.md](./WORKFLOW.md)，审查闸门见 [REVIEW.md](./REVIEW.md)。

## 当前进度

- 阶段 1：工程初始化完成（Vite 8 + React 19 + TypeScript + Tailwind CSS 4 + Zustand + React Router + Supabase JS + vite-plugin-pwa）
- 阶段 2：PWA 与 Supabase 客户端配置完成
- 4.1 注册登录：完成（`/register`、`/login`、会话持久化、昵称敏感词过滤）
- 4.2 布局与路由：完成（底部导航 首页/求购/发布/消息/我的 + 登录守卫）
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
- 小积分：完成（初始 100，按时完成 +5，超时 -10，低于 60 不能发布和交易，流水可查）
- 假冒伪劣举报 + 封号：完成（详情页举报弹窗，`/admin/reports` 下架/封禁/解封）
- 私信联系：完成（商品详情「私信卖家」、求购帖「私信 TA」，`/messages` 会话列表 + 聊天）
- 求购广场：完成（`/wanted`，发布求购、按分类筛选、结束/重新开启/删除、私信发布者）
- 购物平台风格 UI：完成（橙红主色、首页横幅与搜索、商品卡片、5 项底部导航、桌面侧边栏）
- 演示数据：完成（18 件新商品、61 条评论、8 条求购帖、4 组私信情景、4 份复习资料，已写入真实 Supabase）
- 交易互评：完成（订单完成后买卖双方互评 1–5 星，4/5 星给被评价方加小积分，每笔订单每个方向只能评一次）
- 比价助手：完成（小积分达到 110 解锁，`/compare` 对比同类在售商品价格、最低价和卖家评分）
- 小积分改名：完成（全站用户可见的「信用分」统一改为「小积分」，数据库字段仍为 `credit_score`）
- 复习资料分享：完成（`/materials` 分享考试真题 / 复习笔记等图片资料，每份 +5 小积分）
- 资料抢先看：完成（发布后 12 小时内仅小积分 ≥110、作者本人和管理员可见，之后所有人可见）
- 高积分权益：完成（110 / 120 / 140 三档专属头衔；小积分 ≥110 的卖家商品在首页优先推荐）

## 演示数据（已写入 Supabase）

数据核对 23 项全部通过；所有演示商品均已审核为 `active`（在售），首页共显示 21 件（另含 1 件交易中商品）。

### 6 个演示账号

统一密码：`Campus2026!`（均为普通用户，初始小积分 100；测试后的当前积分见下方）

| 昵称 | 邮箱 | 主要情景 |
|---|---|---|
| 林小雨 | `linxiaoyu@campus.local` | 教材、生活用品卖家；有未读私信（avery 咨询高数） |
| 陈浩 | `chenhao@campus.local` | 数码卖家；有 2 条未读私信（iPad、键盘求购） |
| 周周 | `zhouzhou@campus.local` | 生活用品卖家；有一条已结束的求购帖 |
| 苏晴 | `suqing@campus.local` | 运动户外卖家 |
| 老吴 | `wu.lao@campus.local` | 其他分类卖家；主动联系求购者 |
| 唐糖 | `tangtang@campus.local` | 教材、数码、拍立得卖家；有未读私信（概率论求购） |

当前测试后状态（均来自真实的互评、资料分享与小积分流水，可在「我的」页查看）：

- 林小雨：110 分（银冠·校园尊享官），分享了 2 份复习资料，商品在首页优先推荐
- 唐糖：105 分，分享了 1 份复习资料
- 陈浩：105 分，通过页面上传分享了 1 份复习资料
- avery：111 分，评分 5.0（2 条）
- 测试同学851：114 分，评分 5.0（3 条）
- 周周、苏晴、老吴等仍为 100 分

### 数据内容

- **18 件新商品**：教材 4（高数、线代、四级真题、考研英语）、数码 4（iPad、降噪耳机、无线鼠标、智能手表）、生活用品 4（护眼台灯、电煮锅、加湿器、榨汁杯）、运动户外 3（自行车、羽毛球拍、瑜伽垫）、其他 3（吉他、登山包、拍立得）。
- **21 张商品图片**：来自 Unsplash / Pexels 免费图库，已转存到 Supabase Storage 的 `product-images` 桶，不依赖外链稳定加载。
- **61 条新评论**（加上旧商品共 64 条）：每条商品 2–4 条，模拟「同学问成色/价格/面交 → 卖家回复」的真实问答。
- **8 条求购帖**：教材 2、数码 1、生活用品 2（含 1 条已结束）、运动户外 1、其他 2；游客只能看到 7 条求购中。
- **4 组私信会话**：高数砍价约面交、iPad 验机咨询、求购键盘收到卖家自荐、求购概率论教材；共 16 条消息，每个会话保留 1 条未读给指定一方。
- **4 份复习资料**：2025 高等数学（上）期末试题回忆版（林小雨，2 图）、线性代数期末重点公式与题型笔记（林小雨）、大学英语四级听力高频词整理（唐糖）、高等数学第七版课后习题精选（陈浩，页面上传测试）。四份资料均获得 +5 小积分。

图片为免费图库示意图，仅用于测试展示；正式运营时替换为真实商品实拍。

## 交易互评与比价助手（需执行 SQL）

数据库升级脚本：`supabase/upgrade_rating_compare.sql`（在 Supabase SQL Editor 执行一次，幂等；依赖前面四个 SQL）。

### 交易互评

- 入口：`/orders` 的「我买到的 / 我卖出的」已完成的订单卡片上，点「评价卖家 / 评价买家」。
- 只有 `completed` 订单可以评价；买卖双方互评，每笔订单每个方向只能评价一次；1–5 星 + 0–300 字文字评价，提交后不可修改或删除。
- 小积分奖励（被评价方获得，上限 150）：收到 5 星好评 +3，收到 4 星好评 +2；3 星及以下不加分。
- 评分统计保存在 `profiles.rating_sum / rating_count`，评分明细保存在 `ratings` 表；评分明细只有评价双方和管理员可读。
- 展示位置：商品卡片显示卖家平均分（有评分时）；商品详情页显示平均分与评分条数；「我的」页显示自己收到的平均分和最近 5 条评价。
- 数据库通过 RLS「已完成订单双方才能评」策略 + 触发器双重校验，非订单当事人、未完成订单、重复评价都会被拦截。

### 比价助手

- 门槛：小积分达到 **110** 解锁（低于 60 不能交易，按时完成 +5，收到 4/5 星好评额外 +2/+3）。
- 入口：桌面端左侧导航「比价助手」、「我的」页卡片、商品详情页的「比价助手」面板。
- 页面 `/compare`：
  - 未达标显示解锁进度和提升方式；
  - 达标后可先搜索 / 按分类选择一件商品，再从商品详情进入 `/compare?product=商品ID`；
  - 展示同类在售商品数量、同类最低价、当前价格与最低价的差额，以及按价格从低到高的报价列表（含成色、卖家小积分、卖家评分和价格条）。
- 数据安全：前端只负责展示，实际查询由数据库函数 `get_price_comparison(p_product_id)` 完成；函数内部校验登录与小积分 ≥110，只返回同分类 `active` 商品（排除当前商品、已售出、交易中和被禁止的卖家），未登录或小积分不足直接拒绝。

## 复习资料、分享奖励与高积分权益（需执行 SQL）

数据库升级脚本：`supabase/upgrade_materials.sql`（在 Supabase SQL Editor 执行一次，幂等；依赖 `schema.sql`、`comments.sql`、`upgrade_features.sql`）。

### 复习资料分享 `/materials`

- 所有访客可浏览已公开资料；登录且未被封禁的同学可以分享。
- 每份资料需要：标题 1–60 字、课程 / 科目 1–30 字、类型（考试真题 / 复习笔记 / 课件资料 / 其他）、说明 ≤1000 字（选填）、1–3 张图片。
- 图片在浏览器压缩后上传到 `material-images` 公开存储桶；图片桶、表和权限都由 `supabase/upgrade_materials.sql` 创建。
- **分享奖励**：每成功分享 1 份资料 +5 小积分；按滚动 24 小时统计，最多奖励 3 份（最多 +15 / 24 小时）；之后仍可发布资料但本次 `points_awarded` 为 0。
- 奖励和 `points_awarded` 由数据库在写入时计算，资料写入失败时整个语句回滚，不会误发小积分。
- 本人或管理员可以删除资料，删除不会收回已获得的小积分；资料发布后不可编辑。
- 入口：桌面端左侧导航「复习资料」、首页横幅、「我的」页卡片。

### 12 小时抢先看（数据库 RLS 强制）

- 资料发布后的前 **12 小时**内，只有 **小积分 ≥110** 的同学、作者本人和管理员可以查看。
- 发布满 12 小时后，所有人（包括未登录访客）都可以查看。
- 低积分用户刷新 / 直接请求接口也拿不到新资料；不是前端隐藏，而是数据库 `study_materials` 的 SELECT 策略控制。
- 抢先看资格与比价助手、专属头衔、首页优先推荐统一使用 **小积分 ≥110** 这一门槛。

### 专属头衔与首页优先推荐

| 小积分 | 头衔 |
|---|---|
| ≥140 | 星耀·校园典藏家 |
| ≥120 | 金冠·校园严选官 |
| ≥110 | 银冠·校园尊享官 |

- 头衔展示在「我的」资料卡、商品卡片（紧凑徽章）、商品详情卖家栏、求购帖和复习资料作者处。
- 首页在售商品排序：小积分 ≥110 的卖家且状态为 `active` 的商品优先展示，同一优先级内按发布时间倒序；分类筛选和搜索也会优先展示这些卖家的商品。交易中的 `locked` 商品、待审核和已售出商品不会因此获得优先展示。
- 首页会提示「小积分 ≥110 的卖家商品会优先推荐展示」。

## 私信与求购（需执行 SQL）

数据库升级脚本：`supabase/upgrade_messaging_wanted.sql`（在 Supabase SQL Editor 执行一次，幂等，依赖前面三个 SQL）。

- **求购广场** `/wanted`：登录用户发布求购（标题 1–60 字、描述 ≤1000 字、分类、预算选填），可结束/重新开启/删除自己的求购；所有人可查看「求购中」的帖子，已结束的仅发布者本人与管理员可见；被封禁用户不能发布。
- **私信** `/messages`：商品详情点「私信卖家」或求购帖点「私信 TA」发起会话；同一对象同一发起人自动复用会话；双方可收发 1–1000 字消息，未读数量显示在会话列表，打开会话自动标记已读；消息每 5 秒、会话列表每 6 秒自动刷新。
- **权限**：会话与消息仅参与者（和管理员）可读；创建会话、确定对方、取标题图片由数据库 RPC `get_or_create_conversation` 完成（不能给自己发私信，已下架商品/已结束求购不能发起）；发送消息时校验发送者是会话参与方且未被封禁；消息无修改/删除策略。

## 功能升级（需执行 SQL）

数据库升级脚本：`supabase/upgrade_features.sql`（在 Supabase SQL Editor 执行一次，幂等）。

- **课程表**：`user_courses` 表，自己可读可写；`/courses` 支持粘贴文本（每行一门课，可带「周一 3-4 节」）或导入 `.ics` 日历；按课程名匹配 `category = '教材'` 的在售商品。
- **小积分**：`profiles.credit_score`（0–150，默认 100）+ `credit_logs` 流水。
  - 订单状态变为 `waiting_trade` 时写入 `deadline_at = now() + 7 天`（数据库计算）。
  - 买家确认完成时：未超时双方各 +5；已超时双方各 -10（`order_credit_events` 保证只计一次）。
  - 登录后前端调用 `process_overdue_orders()`，对超过截止时间仍未完成的 `waiting_trade` 订单双方各 -10（幂等）。
  - 低于 60 分：数据库触发器 / 策略阻止下单与发布商品，前端也会禁用按钮并提示。
  - `/me` 显示当前小积分、进度条、等级、最近 10 条小积分流水。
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
| 导航 | 左侧固定侧边栏（Logo、首页/求购广场/比价助手/复习资料/发布闲置/我的消息/教材推荐/收藏/我的、管理员入口、登录状态）；底部导航仅在 <1024px 显示 |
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
| `/wanted` | 求购广场 | 可看求购帖、发布求购、按分类筛选；登录后可私信发布者、管理自己的帖子 |
| `/messages` | 我的消息 | 需登录；会话列表 + 聊天窗口，带未读数与已读标记 |
| `/compare` | 比价助手 | 需登录且小积分 ≥110；选择或带入商品后，对比同类在售商品报价 |
| `/materials` | 复习资料 | 浏览 / 搜索 / 分享复习资料；新资料前 12 小时仅高积分、作者和管理员可见 |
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
