# CLAUDE.md

本文件为 Claude Code（claude.ai/code）在此仓库中工作时提供指导。

## 需要保留并遵循的现有规则

这个仓库原本已经有一份有价值的项目约定，以下内容尤其重要：

- 这是一个基于 Go 和 React 的 AI API 网关/代理项目，对接多个上游提供商，并提供统一接口。
- 后端业务代码中的 JSON 编解码必须通过 `common/json.go` 中的辅助函数完成，不要直接调用 `encoding/json` 的 marshal/unmarshal。
- 数据库相关改动必须同时兼容 SQLite、MySQL 和 PostgreSQL。
- 前端包管理和脚本优先使用 `bun`。
- 新增 relay channel 时，需要确认是否支持 `StreamOptions`；若支持，记得更新 `streamSupportedChannels`。
- 不要修改或删除与 new-api 或 QuantumNous 相关的受保护项目/组织标识。
- 对于需要保留显式 `0` / `false` 值的上游请求 DTO，可选标量字段应使用带 `omitempty` 的指针类型。

## 常用命令

### 后端
- 本地运行后端：
  - `go run main.go`
- 运行全部 Go 测试：
  - `go test ./...`
- 运行单个 Go 测试：
  - `go test ./path/to/package -run TestName`

### 前端（`web/`）
- 安装依赖：
  - `bun install`
- 启动 Vite 开发服务器：
  - `bun run dev`
- 构建前端：
  - `bun run build`
- 检查格式：
  - `bun run lint`
- 自动修复格式：
  - `bun run lint:fix`
- 运行 eslint：
  - `bun run eslint`
- 自动修复 eslint 问题：
  - `bun run eslint:fix`
- i18n 工具：
  - `bun run i18n:extract`
  - `bun run i18n:status`
  - `bun run i18n:sync`
  - `bun run i18n:lint`

### Makefile 快捷命令
- 带版本/env 参数构建前端：
  - `make build-frontend`
- 启动后端：
  - `make start-backend`
- 构建前端并启动后端：
  - `make all`

### Docker / 本地环境
- 启动文档中的本地栈：
  - `docker-compose up -d`
- 本地环境变量说明可查看：
  - `.env.example`
  - `docker-compose.yml`

### Electron 应用
- 桌面端脚本位于 `electron/package.json`，使用 npm，例如：
  - `npm run start-app`
  - `npm run dev-app`
  - `npm run build`

## 高层架构

后端整体采用分层结构：

- `router/` → HTTP 路由注册
- `controller/` → 请求处理器与 relay 入口
- `service/` → 业务逻辑、计费、额度、后台任务
- `model/` → GORM 模型、数据库访问、缓存/配置加载

前端位于 `web/`，技术栈为 React 18 + Vite + Semi UI。

## 后端启动流程与请求链路

### 启动流程
后端入口是 `main.go`。

`InitResources()` 的初始化顺序很重要：
- 加载 `.env`
- 在 `common` 中初始化环境变量和配置
- 初始化日志
- 初始化比率、模型定价等设置
- 初始化 HTTP 客户端和 token encoder
- 初始化主数据库和日志数据库
- 执行 setup 检查并加载 option map
- 初始化 Redis 与系统监控
- 初始化后端 i18n
- 从数据库加载自定义 OAuth provider

之后，`main()` 会启动后台同步/更新任务，创建 Gin 服务，挂载中间件，配置 cookie session，并注册各类路由。

关键参考：
- `main.go:43`
- `main.go:242`
- `router/main.go:16`

### 路由总装配
顶层路由在 `router.SetRouter()` 中组装，包含：
- API 路由
- dashboard 路由
- relay 路由
- video 路由
- 内嵌前端路由；如果配置了 `FRONTEND_BASE_URL`，则改为跳转到外部前端

关键参考：
- `router/main.go:16`

### 常规 API 调用链
典型后端调用路径为：
- 在 `router/` 中注册路由
- 在 `controller/` 中处理请求
- 在 `service/` 中实现业务逻辑
- 在 `model/` 中完成持久化和缓存访问

### Relay / 代理调用链
relay 是这个仓库最核心的子系统。

典型请求流程：
1. 请求进入 `router/relay-router.go` 中定义的 relay 路由。
2. 中间件依次处理 CORS、解压、请求体清理、统计、鉴权和限流。
3. `middleware.Distribute()` 负责选择目标 channel/provider，并把路由元信息写入 Gin context。
4. `controller.Relay()` 负责解析请求、执行定价与预扣费逻辑，并根据格式分发到对应的 relay 处理流程。
5. `relay/` 根据 provider 选择 `relay/channel/*` 下的具体 adaptor。
6. 上游响应完成后，再进行计费/额度结算。

关键参考：
- `router/relay-router.go:13`
- `controller/relay.go`
- `middleware/distributor.go`
- `relay/relay_adaptor.go`
- `relay/channel/adapter.go`
- `relay/common/relay_info.go`

## 主要子系统

### Relay adaptor 与格式转换
`relay/` 是整个代理链路与格式转换的核心。

重点目录：
- `relay/channel/` — 各 provider 的 adaptor 实现
- `relay/common/` — relay 共享元数据、计费辅助、override 逻辑
- `relay/helper/` — relay 相关辅助工具

这一层负责处理 OpenAI-compatible、Claude、Gemini、Responses、audio、image、rerank、realtime、Midjourney、Suno，以及 task-style provider 等多种协议和能力。

### 设置与动态配置
本项目的配置不只是静态环境变量。

配置来源分散在：
- `common/` 中的 env 加载
- `model.InitOptionMap()` 加载的数据库 option
- `model.SyncOptions()` 的周期性同步
- `setting/` 下的结构化设置模块

很多功能修改都需要同时检查 env 配置和数据库中的动态 option 状态。

### 计费、额度与限流
用量统计和额度处理是请求链路中的核心逻辑。

优先查看：
- `service/billing_session.go`
- `service/quota.go`
- `relay/common/billing.go`
- `middleware/model-rate-limit.go`
- `middleware/rate-limit.go`

relay 请求通常会先估算 usage、预扣额度、调用上游，再根据实际结果做结算或退款。

### 鉴权与 Session
系统里主要有两套鉴权方式：
- 面向 Web 的 browser/session 鉴权，基于 Gin session
- 面向 API/relay 请求的 token 鉴权

优先查看：
- `main.go` 中的 session middleware 配置
- `middleware/` 中的鉴权中间件
- `controller/user.go` 中的登录/session 流程
- `controller/oauth.go` 和 `oauth/` 中的 OAuth 实现

自定义 OAuth provider 会在启动时从数据库中加载。

### 缓存
仓库使用 Redis + 内存缓存的组合方案。

重点位置：
- 启动阶段的 `common.InitRedisClient()`
- `pkg/cachex/` 中的混合缓存抽象
- `model/` 中与 user/channel/option 相关的缓存逻辑

### 后台任务
`main.go` 会启动多类周期任务，包括：
- option 同步
- channel cache 同步
- quota/dashboard 数据更新
- channel 自动测试 / 自动更新
- 上游模型更新任务
- Codex 凭证刷新
- 订阅额度重置

如果要排查后台任务行为，通常先从 `main.go` 开始，再追踪到 `controller/` 和 `service/` 中对应任务的实现。

## 重要目录

- `common/` — 通用工具、env/config 辅助、JSON 包装、Redis、监控、限流辅助
- `constant/` — channel 类型、API 类型、context key、task platform 等常量
- `controller/` — HTTP handler 和 relay 入口
- `dto/` — 请求/响应 DTO；涉及上游可选字段时注意指针语义
- `i18n/` — 后端国际化
- `middleware/` — 鉴权、日志、分发、CORS、限流、请求处理
- `model/` — GORM 模型、数据库初始化、option、缓存、setup 检查
- `oauth/` — 内置和数据库加载的自定义 OAuth provider
- `pkg/cachex/` — 混合缓存抽象
- `pkg/ionet/` — 部署 / 模型托管相关内部逻辑
- `relay/` — provider adaptor、请求转换、relay 执行链路
- `router/` — 路由注册
- `service/` — 计费、额度、后台任务、provider 无关的业务逻辑
- `setting/` — 各类结构化设置模块（ratio、operation、performance、system 等）
- `types/` — relay / request 相关类型定义
- `web/` — React 前端

## 前端架构

### 启动入口与全局 Provider
前端从 `web/src/index.jsx` 启动，并在根节点包裹了：
- `StatusProvider`
- `UserProvider`
- `BrowserRouter`
- `ThemeProvider`
- `SemiLocaleWrapper`

关键参考：
- `web/src/index.jsx:20`

### 路由与布局结构
`web/src/App.jsx` 中定义了主路由表。

需要注意的模式：
- `PrivateRoute` 用于保护登录用户可见的路由
- `AdminRoute` 用于保护管理员路由
- `SetupCheck` 会在系统未完成初始化时跳转到 `/setup`
- 一些公开页面采用 lazy load

关键参考：
- `web/src/App.jsx:64`
- `web/src/components/layout/SetupCheck.js`
- `web/src/helpers/auth.jsx`

### Layout 行为
`PageLayout` 是整个前端应用的外壳，负责：
- 加载 `/api/status`
- 从 localStorage 恢复用户信息
- 同步语言偏好
- 控制 header/sidebar 的显示逻辑
- 根据 status 配置设置页面标题和 favicon

关键参考：
- `web/src/components/layout/PageLayout.jsx`

### 前端 API 访问方式
共享的 Axios 实例位于 `web/src/helpers/api.js`。

需要注意的行为：
- 可通过 `VITE_REACT_APP_SERVER_URL` 指定 base URL
- 会从 localStorage 中读取用户信息并附带 `New-API-User` header
- 默认禁用缓存
- 默认会对进行中的 GET 请求做去重，除非显式关闭
- 全局响应拦截器会统一弹出错误，除非设置了 `skipErrorHandler`

关键参考：
- `web/src/helpers/api.js:29`

### 前端目录职责
- `web/src/components/` — 可复用 UI 组件与功能组件
- `web/src/pages/` — 路由级页面
- `web/src/context/` — 全局状态 Provider
- `web/src/hooks/` — 复用逻辑与布局相关 Hook
- `web/src/helpers/` — 通用辅助函数、auth、API 封装、工具函数
- `web/src/services/` — 较复杂前端流程的 service 模块
- `web/src/i18n/` — i18next 初始化与语言文件
- `web/src/constants/` — 前端常量

## i18n 规则

### 后端
- 后端 i18n 位于 `i18n/`
- 使用 `go-i18n`
- 当前语言：`en`、`zh`

### 前端
- 前端 i18n 位于 `web/src/i18n/`
- 使用 `i18next`、`react-i18next` 和浏览器语言检测
- 翻译文件位于 `web/src/i18n/locales/`，为扁平 JSON
- key 使用中文源文案
- 组件中通过 `t('中文key')` 调用
- Semi UI 的 locale 会与 i18n 状态同步

## 修改代码时必须注意的约定

### JSON 处理
业务代码中应使用 `common.Marshal`、`common.Unmarshal`、`common.UnmarshalJsonStr`、`common.DecodeJson` 等辅助函数，不要直接调用 `encoding/json` 的 marshal/unmarshal。

### 跨数据库兼容性
所有数据库相关改动都必须兼容：
- SQLite
- MySQL
- PostgreSQL

优先使用 GORM 抽象。如果必须写 raw SQL，先查看 `model/main.go` 中已有的兼容性辅助变量与数据库分支逻辑，再做修改。

### Relay DTO 的零值保留
对于“从客户端 JSON 解析后，再转发给上游”的请求 DTO，如果某个可选标量字段需要保留显式传入的 `0`、`0.0` 或 `false`，应使用带 `omitempty` 的指针字段。

### 前端包管理器
处理 `web/` 目录时优先使用 Bun，除非任务明确与 Electron 应用相关。

### 动态 UI 配置
很多前端导航和页面行为不是写死的，而是由 `/api/status` 与用户设置动态驱动。修改导航、页面显隐或权限相关逻辑前，先确认是否存在 status 配置控制。

## 建议优先查看的文件

- `main.go`
- `router/main.go`
- `router/relay-router.go`
- `controller/relay.go`
- `middleware/distributor.go`
- `relay/relay_adaptor.go`
- `relay/channel/adapter.go`
- `model/option.go`
- `service/billing_session.go`
- `service/quota.go`
- `web/src/index.jsx`
- `web/src/App.jsx`
- `web/src/components/layout/PageLayout.jsx`
- `web/src/helpers/api.js`
- `.env.example`
- `docker-compose.yml`
- `web/package.json`
- `Makefile`
