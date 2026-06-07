# 短剧业务系统

面向短剧出海、内容付费、广告投放和私有化运营场景的短剧业务模块。系统以 Java 后端和 Vue 管理端为基础，围绕短剧应用、内容、多语言、播放授权、匿名身份、邮箱账号、金币解锁、订阅权益、支付渠道、广告服务端回传、邮件召回、运营统计等能力构建，适合接入现有 SaaS 平台或作为独立短剧业务域演进。

本项目重点不是只做一个短剧列表和播放页，而是按真实短剧业务链路设计用户身份、权益、支付、归因和后台运营边界。内容接口只返回元数据，播放地址统一通过授权接口返回；匿名用户、邮箱账号和设备身份分层管理；金币、订阅、单集解锁、订单和广告回传都使用结构化数据，避免用本地缓存、订单备注或日志内容拼接业务状态。

## 项目定位

- **短剧 SaaS 业务模块**：适合多应用、多租户、多语言、多支付渠道的短剧内容运营。
- **内容付费闭环**：覆盖免费试看、单集金币解锁、充值订单、订阅权益、支付成功权益发放。
- **出海投放友好**：支持落地页访问、归因触点、爬虫识别、Facebook CAPI 服务端回传和投放统计。
- **身份安全分层**：区分匿名应用用户、邮箱账号、设备身份和账号合并记录，降低清缓存、换设备和广告访问造成的串用户风险。
- **后台审计优先**：订单、支付、金币、邮箱、广告、统计等后台入口以只读查询和导出为主，减少未完整联调前的误操作。
- **规范化重构**：新业务统一使用 `drama_*` 表、`com.jeeflock.module.drama` 包、结构化字段、枚举和北京时间字段。

## 技术栈

| 层级 | 技术 |
| --- | --- |
| 后端语言 | JDK 17 |
| 服务框架 | Spring Boot, Yudao Boot 2.6.0-SNAPSHOT 依赖体系 |
| 数据访问 | MyBatis Plus, MySQL |
| 定时任务 | Quartz, TenantJob |
| 支付集成 | xxx-module-pay, PayClientFactory, 微信支付, 支付宝, Airwallex, Antom, Useepay, Apple IAP, Google Play |
| 广告回传 | facebook-java-business-sdk, Facebook CAPI |
| 后台管理端 | Vue 3, TypeScript, Element Plus, Vite |
| 测试 | Maven Surefire, JUnit, Mockito |
| 部署依赖 | MySQL, Redis, Yudao 基础模块, 支付渠道后台配置 |

## 核心能力

### 应用与内容

- 短剧应用管理，支持应用编码、域名、默认语言、默认时区和支付应用关联。
- 应用语言配置，保证每个应用最多一个默认语言，并同步回写应用主表。
- 分类、标签、短剧、剧集、短剧翻译、剧集翻译等内容基础配置。
- 短剧和剧集发布、下架状态收口到服务端方法。
- App 端内容接口只读取已发布内容，列表和详情不直接返回播放地址。
- 多语言内容按独立翻译表管理，不使用 JSON 字段承载语言包。

### 用户与访问策略

- App 端身份初始化按 `appId + deviceKeyHash` 复用设备身份和应用用户。
- 匿名应用用户、邮箱账号、设备身份、账号合并记录分层建模。
- 邮箱登录链路使用邮箱 hash、邮箱密文和令牌 hash，不在 URL 或本地缓存中暴露原始账号标识。
- 短剧访问策略复用系统设置 `login_config`，支持匿名完整使用、匿名试看且关键操作登录、必须登录使用。
- 观看、收藏、解锁、下单、订阅等用户动作统一通过访问守卫服务校验。
- 爬虫访问只标记访问和规则命中，不创建应用用户、不计入激活注册和观看统计。

### 播放授权与权益

- 播放地址统一由剧集播放授权接口返回。
- 免费集、有效订阅、单集已解锁三类权益结构化判断。
- 单集解锁写入 `drama_episode_unlock`，不从订单备注或日志中反查权益。
- 金币扣减使用条件更新，要求余额足够后才扣减，降低并发重复扣费风险。
- 金币充值、解锁扣减、退款和账号合并等资产变化统一写入 `drama_coin_ledger`。
- 订阅状态读取应用用户订阅字段和订阅记录，IAP 真实验签仍需结合生产配置继续联调。

### 支付与订单

- App 下单由服务端生成待支付订单和支付会话。
- 支付渠道启用校验按租户、应用和渠道执行，避免客户端传入未配置渠道。
- `drama_app.pay_app_id` 关联 xxx 支付应用，`drama_pay_channel_mapping` 维护短剧支付渠道到 xxx PayChannel 的映射。
- 支付发起通过 `DramaPayClientSpi` 委派 xxx `PayClientFactory` 和真实 `PayClient`。
- 已支付订单轮询任务从 xxx PayOrder 同步成功订单，并按订单号幂等处理。
- 支付成功处理校验租户、应用、支付渠道和实际支付金额，满足条件后才流转订单状态并发放权益。

### 投放、邮件与统计

- 落地页访问先写 `drama_landing_visit`，真实业务动作再创建或绑定应用用户。
- 归因触点记录投放平台、来源、广告维度、`fbp/fbc` 等字段。
- 广告服务端回传队列按业务事件幂等创建，Facebook CAPI 发送由 Quartz 任务扫描待发送记录。
- 广告平台配置结构化保存 Pixel、令牌引用、测试事件码、CAPI 开关和重试参数。
- 邮箱模板按 `app_id + template_code + language_code` 管理，发送记录只展示邮箱 hash。
- 用户日统计和订单日统计读取聚合表，后台不实时扫描明细大表。

## 总体架构

```text
运营后台
  Vue3 Admin
    |
    | Admin API
    v
Drama Server
  应用、内容、多语言、用户身份、访问策略、播放授权
  订单、金币、订阅、支付会话、渠道映射、投放回传、邮件、统计
    |
    | Mapper / Service / Job
    v
MySQL
  drama_* 业务表、字典、菜单、Quartz 任务

App / H5 / 落地页
    |
    | App API
    v
Drama Server
  身份初始化、内容列表、播放授权、观看收藏、单集解锁、下单
    |
    | 支付发起 / 订单轮询 / 回调处理
    v
Yudao Pay Module
  PayApp、PayChannel、PayOrder、PayClientFactory
    |
    v
微信 / 支付宝 / Airwallex / Antom / Useepay / Apple / Google

投放与运营链路
  Landing Visit -> Marketing Touch -> Order Paid -> CAPI Callback Queue -> Facebook CAPI
```

### 总体架构图

![img1.png](imgs/img1.png)

### 模块分层图

![img2.png](imgs/img2.png)

## 模块说明

| 模块 | 职责 |
| --- | --- |
| `jeeflock-module-drama-api` | 短剧业务枚举、错误码、公共 API 依赖与跨模块基础定义 |
| `jeeflock-module-drama-server` | 短剧核心业务服务，包含 Admin API、App API、Service、Mapper、Job 和支付 SPI |
| `jeeflock-module-drama-start` | 短剧服务启动入口与运行配置 |
| `jeeflock-module-drama-admin/web` | Vue3 管理端页面，覆盖应用、内容、用户、订单、支付、邮件、投放、订阅、统计 |
| `sql/drama_phase1_core.sql` | 短剧第一阶段核心业务表 |
| `sql/drama_dict.sql` | 后台字典类型和值 |
| `sql/drama_menu.sql` | 后台菜单与按钮权限 |
| `sql/drama_job.sql` | 短剧 Quartz 任务初始化 |
| `doc/` | 开发规范、开发计划、部署联调配置和版本更新记录 |

## 关键业务链路

### 播放授权链路

```text
1. App/H5 调用身份初始化接口，按设备 hash 创建或复用匿名应用用户。
2. 客户端读取短剧列表、详情和剧集列表，只获得内容元数据。
3. 用户进入播放页后调用剧集播放授权接口。
4. 服务端校验应用、短剧、剧集发布状态和访问策略。
5. 服务端判断剧集是否免费、用户订阅是否有效、单集是否已解锁。
6. 权益满足时返回播放地址；权益不足时返回未解锁状态。
7. 用户触发解锁时，服务端校验登录要求、余额和剧集状态。
8. 金币扣减成功后写入金币流水和单集解锁记录。
9. 用户再次请求播放授权，服务端返回播放地址。
```

### 播放授权链路

![img3.png](imgs/img3.png)

### 支付订单链路

```text
1. 用户选择金币包或订阅商品，App 调用下单接口。
2. 服务端按商品配置重新生成金额、币种、金币数或订阅天数。
3. 服务端校验访问策略、支付渠道启用状态和应用支付配置。
4. 服务端创建或复用待支付订单，并生成支付会话。
5. DramaPayClientSpi 根据渠道映射找到 xxx PayChannel 和 PayClient。
6. xxx PayClient 发起真实渠道支付，返回跳转地址、表单或 SDK 参数。
7. 支付成功后通过回调或轮询同步 xxx PayOrder 状态。
8. 订单服务校验租户、应用、渠道和实际支付金额。
9. 订单状态从 WAIT_PAY 流转到 PAID，并发放金币或订阅权益。
10. 服务端按最新归因触点生成广告回传队列任务。
```

### 支付订单链路

![img4.png](imgs/img4.png)

### 投放回传链路

```text
1. 广告落地页访问先写入 landing visit。
2. 爬虫规则按 IP CIDR、User-Agent、ASN、Header、Referer 识别访问类型。
3. 真实用户发生观看、收藏、下单、支付等动作时创建或绑定应用用户。
4. 服务端记录归因触点，保留平台、来源、广告组、广告、fbp、fbc 等结构化字段。
5. 订单支付成功后按业务事件创建广告回传任务。
6. Quartz 任务扫描待发送或到期重试记录。
7. Facebook CAPI 发送器读取平台配置，发送服务端事件。
8. 回传成功、失败待重试或跳过都会结构化回写状态。
```

### 投放归因与服务端回传

![img5.png](imgs/img5.png)

## 管理端能力

后台管理端围绕“配置可控、查询可追踪、写操作谨慎开放”设计：

- 应用配置：短剧应用、应用语言、默认语言、域名、支付应用关联。
- 内容管理：分类、标签、短剧、剧集、短剧翻译、剧集翻译、发布上下架。
- 用户管理：应用用户、邮箱账号、设备身份、账号合并记录、观看记录、收藏记录。
- 权益与资产：单集解锁记录、金币流水、订阅商品、订阅记录、订阅事件。
- 订单支付：订单查询、支付会话、渠道映射和 xxx 支付应用联动配置。
- 投放回传：广告平台配置、落地页访问、爬虫规则、归因触点、广告回传记录。
- 邮件管理：邮件模板、邮件发送记录、邮箱链接令牌、退订配置。
- 统计分析：用户日统计、订单日统计，按应用、日期、国家、语言、渠道、币种查询。

### 后台界面展示

![img6.png](imgs/img6.png)

## 数据设计亮点

- **身份分层**：匿名应用用户、邮箱账号、设备身份和账号合并记录分别建模。
- **内容元数据和播放地址分离**：列表和详情只返回元数据，播放 URL 由授权接口在校验后返回。
- **权益结构化**：订阅权益、单集解锁、金币流水、订单状态都使用专表和明确枚举。
- **支付渠道映射**：短剧业务渠道通过映射表关联 xxx PayChannel，业务侧不直接保存真实密钥。
- **投放访问先落日志**：广告访问不立即创建用户，爬虫访问不计入核心业务指标。
- **邮箱隐私保护**：后台展示邮箱 hash，令牌只保存 hash，不暴露明文邮箱和 raw token。
- **北京时间字段**：短剧业务表使用 `cn_create_time/cn_update_time` 或明确北京时间字段。
- **字典与枚举同步**：Java 枚举、SQL 字典和前端 `DICT_TYPE` 保持同一业务口径。

### 数据模型关系图

![img7.png](imgs/img7.png)

## 部署与联调

### 基础环境

- JDK 17+
- Maven 3.8+
- Node.js 18+ 和 pnpm
- MySQL 8+
- Redis
- Yudao 基础模块和支付模块

### SQL 初始化

按发布环境选择执行：

```bash
sql/drama_phase1_core.sql
sql/drama_dict.sql
sql/drama_menu.sql
sql/drama_login_config_template.sql
sql/drama_job.sql
```

已上线环境应优先使用对应增量脚本，例如：

```bash
sql/drama_product_increment.sql
sql/drama_subscription_increment.sql
sql/drama_pay_channel_mapping_increment.sql
sql/drama_payment_session_increment.sql
sql/drama_daily_stat_job_increment.sql
```

### 支付联调

- 每个短剧应用需要在 `drama_app.pay_app_id` 关联 xxx `PayApp.id`。
- 每个 `(appId, paymentProvider)` 需要配置一条 `drama_pay_channel_mapping`，映射到 xxx `PayChannel.id`。
- xxx PayChannel 后台配置真实渠道参数，业务侧只通过 `PayClientFactory` 获取真实客户端。
- 生产支付必须完成渠道回调、轮询、实际金额校验、订单幂等和权益发放联调。
- Apple IAP 和 Google Play 需要结合生产证书、服务账号、通知链路继续完成真实验签。

### 部署拓扑图

![img8.png](imgs/img8.png)

## 本地开发参考

### 后端编译

```bash
mvn -pl jeeflock-module-drama-api,jeeflock-module-drama-server,jeeflock-module-drama-start -am -DskipTests compile
```

### 指定单测

```bash
mvn -pl jeeflock-module-drama-server -am -DskipTests=false -Dtest=DramaOrderServiceImplTest test
```

### 管理端开发

```bash
cd jeeflock-module-drama-admin/web
pnpm install
pnpm dev
```

### 管理端检查

```bash
cd jeeflock-module-drama-admin/web
pnpm exec eslint src/views/drama src/api/drama
```

## 当前重点

- 渠道支付真实联调：按真实 xxx PayChannel 配置完成微信、支付宝、Airwallex、Antom、Useepay 等渠道发起和回调。
- IAP 真实验签：补齐 Apple App Store Server API / Google Play Publisher API 的生产验签链路。
- 订阅 UI 闭环：补 App/H5 端订阅购买、续订、取消、退款、争议状态展示。
- 运营配置闭环：继续完善访问策略、支付渠道、爬虫规则、投放平台、统计看板等后台配置体验。
- 旧业务清理：持续清理 `card/recycle/mall` 残留，确保新短剧业务只依赖结构化 `drama_*` 数据。

## 联系我们

![qrcode_jeeflock.jpg](imgs/qrcode_jeeflock.jpg)