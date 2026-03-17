# 统一认证网关 DEMO

当前主实现是 ASP.NET Core，解决方案文件是 [GatewayDemo.slnx](./GatewayDemo.slnx)。

## 当前能力

- `src/GatewayDemo`：统一认证网关
- `YARP` 反向代理，受保护地转发 `/proxy/{siteKey}/...`
- `EF Core` 存储层，默认 SQLite，可切 SQL Server
- 浏览器设备识别改成“服务端签发设备凭据”
- APP 设备接入支持 `Key + Timestamp + Nonce + BodyHash + HMACSHA256`，同时做一次性防重放
- 浏览器环境变化后会把设备打入 `Challenged`，要求重新审批
- 管理后台只在管理端口 `5051` 提供，不再暴露在公网入口
- 管理登录使用用户名 + 密码哈希，不再使用共享 PIN
- 容器编排中后端只在内部网络暴露，网关是宿主机唯一业务入口
- Data Protection key ring 单独持久化，容器重建后 APP 密钥不会因 key ring 丢失而整体失效
- 撤销设备放行时会同步废弃已签发的 APP 密钥

## 本地运行

需要两个终端。

终端 1：

```bash
dotnet run --project src/MockBusinessBackend
```

终端 2：

```bash
dotnet run --project src/GatewayDemo
```

访问地址：

- 网关入口：`http://localhost:5050/gateway`
- 代理入口：`http://localhost:5050/proxy/erp-main/portal`
- 管理后台：`http://localhost:5051/admin`

默认管理账号：

```text
username: gateway-admin
password: GatewayDemo!2026
```


## APP 设备密钥

管理后台可以为已放行设备签发 APP 密钥。APP 请求需要带这五个头：

- `X-Gateway-Device-Key`
- `X-Gateway-Device-Timestamp`
- `X-Gateway-Device-Nonce`
- `X-Gateway-Device-Body-SHA256`
- `X-Gateway-Device-Signature`

签名算法：

```text
bodyHash = Base64UrlEncode(SHA256(rawBodyBytes))
signature = HMACSHA256(secret, "{timestamp}\n{nonce}\n{METHOD}\n{path}{query}\n{bodyHash}")
```

同一个 nonce 只能成功使用一次；即使是空 body，也要传空内容的 `SHA-256` 摘要。页面会展示一组可直接参考的示例值。

## 容器方式

```bash
docker compose up --build
```

容器拓扑：

- 网关公网入口：`http://localhost:5050`
- 管理入口：`http://localhost:5051`，仅绑定宿主机 `127.0.0.1`
- `mock-backend` 不映射宿主机端口，只在内部 `backend` 网络可达
- 业务数据使用卷 `gateway-data`
- Data Protection key ring 使用卷 `gateway-keyring`

## 测试

运行：

```bash
dotnet test GatewayDemo.slnx
```

当前自动化测试覆盖：

- 公网入口不暴露 `/admin/login`
- 单站点审批后，浏览器设备和 APP 设备都能访问上游
- 同一设备可一次审批后跨 `erp-main` / `wms-east` 多站点访问
- 浏览器环境变化后进入 `Challenged`，重新审批后才能恢复访问
- 撤销放行后，旧 APP 密钥立即失效，重新审批也不会自动恢复旧密钥
- APP 请求的 nonce 不能重放，且请求体摘要必须和实际 body 一致

## 存储说明

默认开发存储是 SQLite。

如果切 SQL Server：

1. 修改 `src/GatewayDemo/appsettings.json`
2. 把 `Storage.Provider` 改成 `SqlServer`
3. 配置 `Storage.SqlServerConnectionString`
4. 参考 `sql/GatewayDemo.sql` 初始化正式库

## 目录

- `src/GatewayDemo/Program.cs`：网关入口、审批流程、代理路由、Data Protection 配置
- `src/GatewayDemo/Data/GatewayDbContext.cs`：EF Core 表结构
- `src/GatewayDemo/Services/DeviceCredentialService.cs`：浏览器 / APP 设备凭据签发与校验
- `src/GatewayDemo/Services/GatewayRepository.cs`：审批、授权、撤销与 APP 密钥废弃
- `src/GatewayDemo/Services/GatewayHtmlRenderer.cs`：网关和后台页面
- `src/MockBusinessBackend/Program.cs`：模拟后端业务站点
- `tests/GatewayDemo.Tests`：自动化集成测试
- `sql/GatewayDemo.sql`：SQL Server 建表脚本
