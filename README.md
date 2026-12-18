# Chan Ops 业务系统模板

可复制的新业务系统骨架，消费 `chan-ops-sso` 提供的统一登录与令牌能力。本模板不实现用户、角色、菜单或项目管理。

## 快速复制

```powershell
Copy-Item -Recurse chan-ops-platform-template my-business-system
cd my-business-system
Copy-Item backend/configs/config.example.yaml backend/config.yaml
```

后端本地运行：`cd backend` 后复制 `configs/config.example.yaml` 为 `config.yaml`，先构建再运行：

```powershell
Copy-Item configs/config.example.yaml config.yaml
go build -o chan-ops-platform-template.exe ./cmd/server
.\chan-ops-platform-template.exe
```

前端：`cd frontend; npm install; npm run dev`，Vite 开发服务器监听 `:18085`；后端监听 `:18084`。

数据库初始化脚本位于 `migrations/001_init.sql`，会创建 `business_db1` 和 `business_db2`。配置使用 `mysql.business`、`mysql.business_auxiliary`、`redis.business` 和 `redis.business_auxiliary` section；复制模板后请按实际业务名称修改 section、数据库名和迁移脚本。

## 配置边界

后端和前端配置统一写入 YAML。后端 confidential client 的 `client_secret` 只保存在服务端 `backend/config.yaml`，前端 public client 使用 PKCE，不保存 client secret。

## SSO 流程

1. 前端生成 PKCE verifier/challenge 与随机 state，跳转 chan-ops-sso authorize。
2. callback 页面校验 state 后，将 authorization code 交给后端的受保护交换接口（推荐 BFF），或按部署约定由后端完成交换。
3. 后端通过 SSO client 接口校验 issuer、签名、受众、过期时间和 nonce，并建立会话。
4. 每个业务 API 由认证中间件取得已验证 claims；业务代码使用权限校验器检查 permission。禁止信任请求头中的用户名。

代码中标记了 `TODO(security)` 的位置，接入真实 SDK/网关前不得视为完成。

## 业务开发边界

模板提供 HTTP 入口、配置、健康检查、SSO 接口、通用布局、路由和权限占位。业务团队负责领域模块、数据访问、业务权限声明和页面；认证中心管理功能不应复制到本项目。

## 检查

```powershell
go test ./...
npm run type-check
npm run build
```
