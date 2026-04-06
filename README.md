# Codex 远程注册机

基于 Browserbase 远程浏览器服务和 DDG 邮箱别名服务的 Codex Token 自动注册工具。

## 功能特点

- 🌐 **远程浏览器**: 使用 Browserbase 提供的远程浏览器服务，无需本地浏览器，不会被风控
- 📧 **DDG 邮箱别名**: 使用 DuckDuckGo 的邮箱别名服务生成临时邮箱
- 🔄 **两阶段注册**:
  - 第一阶段：ChatGPT 账户注册
  - 第二阶段：Codex OAuth 授权

## 环境要求

- Node.js 18+
- 有效的 DDG Token
- 可访问的邮箱收件箱 URL

## 安装

```bash
npm install
```

## 配置

编辑 `config.json` 文件，填入必要参数：

```json
{
  "ddgToken": "your_ddg_token_here",
  "mailInboxUrl": "https://your-mail-inbox-url.com",
  "oauthClientId": "app_EMoamEEZ73f0CkXaXp7hrann",
  "oauthRedirectPort": 1455
}
```

### 配置项说明

| 字段 | 说明 | 必填 |
|------|------|------|
| `ddgToken` | DDG 邮箱别名服务的 Bearer Token | ✅ |
| `mailInboxUrl` | 邮件收件箱服务 URL，支持 TempForward API 模式和 Web Inbox 模式 | ✅ |
| `oauthClientId` | OAuth 客户端 ID（Codex CLI 官方 ID） | ❌ 默认即可 |
| `oauthRedirectPort` | OAuth 回调端口（仅用于 URL 匹配，不实际监听） | ❌ 默认 1455 |

### 配置教程（按顺序操作）

1. **[第一步：搭建邮件收件服务](docs/mail-inbox-guide.md)** — 获取收件地址和 `mailInboxUrl`
2. **[第二步：获取 DDG Token](docs/ddg-token-guide.md)** — 用第一步的收件地址配置 DDG 转发，然后提取 Token

> 必须先完成第一步再做第二步，因为配置 DDG 转发目标时需要填入第一步获得的收件地址。

---

## 使用方法

### 单次注册

```bash
node index.js 1
```

### 批量注册

```bash
node index.js 5  # 注册 5 个账户
```

## 工作流程

### 第一阶段：ChatGPT 注册

1. 生成 DDG 邮箱别名
2. 创建 Browserbase 会话，发送 Agent 任务到远程浏览器
3. **三路并行监控**：
   - **CDP URL 监控**：跟踪页面跳转，检测注册完成（about-you → chatgpt.com）或 add-phone 拒绝
   - **登录表单预填**（CDP）：每 3 秒检测登录页，自动填入邮箱/密码并点击 Continue
   - **验证码获取+注入**（事件驱动）：检测到 `email-verification` 页面时，从 TempForward API 获取最新验证码，通过 CDP `Runtime.evaluate` 注入输入框
4. **about-you 视觉提示**：检测到个人信息页面时，CDP 在页面顶部注入黄色提示横幅，引导 Agent 填写姓名和生日
5. **完成检测**：看到 about-you 后再出现 chatgpt.com 即判定注册完成，不依赖 Agent 导航到特定页面

### 第二阶段：Codex OAuth

1. 生成 PKCE 参数和 OAuth 授权链接
2. 创建新的 Browserbase 会话，发送 Agent 任务
3. 同样三路并行：登录预填 + 验证码注入 + URL 监控
4. 检测 localhost 回调 URL，提取授权码
5. 用授权码换取 Token 并保存

### 容错机制

| 异常情况 | 处理方式 |
|---------|---------|
| add-phone 页面 | `rejectMatcher` 立即终止，放弃当前注册，重新开始 |
| 验证码获取超时 | 继续等待下一次 email-verification 触发 |
| CDP 验证码注入失败 | 检查是否仍在验证页，是则发 Agent 回退指令 |
| WebSocket 断开 | 自动清理旧连接并重连 |
| 邮件服务不是 tempforward | 自动降级，由 Agent 访问 mailInboxUrl 读取验证码 |

### 邮件服务兼容性

- **tempforward.com**（`?t=` 参数）：启用本地 API 轮询 + CDP 验证码注入（推荐，成功率最高）
- **其他服务**（如 workers.dev）：自动降级为 Agent 视觉读取验证码模式

## 输出文件

Token 文件保存在 `tokens/` 目录下，格式如下：

```json
{
  "access_token": "eyJ...",
  "account_id": "xxx",
  "disabled": false,
  "email": "xxx@duck.com",
  "expired": "2026-03-31T00:00:00+08:00",
  "id_token": "eyJ...",
  "last_refresh": "2026-03-31T00:00:00+08:00",
  "refresh_token": "xxx",
  "type": "codex"
}
```

## 故障排除

### DDG 邮箱生成失败

1. 检查 DDG Token 是否有效
2. 确认 Token 未过期
3. 尝试重新获取 Token

```bash
# 测试 Token
curl -X POST https://quack.duckduckgo.com/api/email/addresses \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### 邮箱验证码获取失败

1. 确保 `mailInboxUrl` 可以被 Browserbase 访问
2. 检查 JWT/Token 是否有效（未过期）
3. 确认邮箱地址与发送验证码的地址一致
4. 如果使用 tempforward.com：检查日志中是否出现"本地验证码获取不可用"，若出现则 URL 格式不对
5. 如果使用其他邮件服务：验证码由 Agent 视觉读取，成功率较低属正常

### Browserbase 连接失败 / ECONNRESET

Browserbase 服务使用的是公开的 Gemini 浏览器服务。CDP WebSocket 需要通过 HTTP 代理：
1. 检查网络连接和代理设置（`http_proxy` / `https_proxy` 环境变量）
2. 确认 `gemini.browserbase.com` 和 `connect.browserbase.com` 域名可访问
3. 如果持续出现 `ECONNRESET`，确认本地代理（如 Clash）正在运行

### OAuth 授权失败

1. 确认 `oauthClientId` 正确
2. 检查本地端口 `oauthRedirectPort` 未被占用
3. 查看终端输出的错误信息

## 注意事项

- ⚠️ DDG Token 具有时效性，过期后需要重新获取
- ⚠️ 请合理使用，避免频繁注册触发风控

## 许可证

ISC
