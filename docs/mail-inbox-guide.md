# 第一步：搭建邮件收件服务

> **请先完成本教程**，再进行 [第二步：获取 DDG Token](ddg-token-guide.md)。
> 因为配置 DDG 转发目标时需要用到本步骤中获得的收件地址。

## 什么是 mailInboxUrl？

`mailInboxUrl` 是一个**可以在浏览器中查看邮件的网页地址**。

注册流程中，OpenAI 会发送验证码邮件。程序需要通过某种方式读取到验证码。`mailInboxUrl` 就是告诉程序「去哪里读邮件」。

## 邮件是怎么流转的？

```
OpenAI 发送验证码邮件
       ↓
xxx@duck.com（DDG 生成的一次性别名）
       ↓
DDG Email Protection 自动转发
       ↓
你的「收件服务」的邮箱地址  ← 在第二步中设置
       ↓
收件服务存储邮件，提供 Web 界面 / API 查看
       ↓
程序通过 mailInboxUrl 读取验证码
```

本步骤的目标：搭建「收件服务」，拿到两样东西：
1. **收件地址**（一个邮箱地址，如 `inbox@your-domain.com`）→ 留到第二步配置 DDG 转发目标
2. **mailInboxUrl**（一个网页 URL）→ 填入 `config.json`

## 两种模式

程序根据 `mailInboxUrl` 的域名自动选择工作模式：

| 模式 | 判断条件 | 验证码获取方式 | 可靠性 |
|------|---------|--------------|--------|
| **TempForward API 模式** | URL 域名包含 `tempforward.com` | 程序调 API 轮询验证码，通过 CDP 注入页面 | **高** |
| **Web Inbox 模式** | 其他任何 URL | Agent 在远程浏览器中打开页面截图识别 | 中等 |

---

## 方案一：使用 Cloudflare 临时邮箱

这是当前项目默认使用的方案。使用 Cloudflare Workers 部署的开源临时邮箱服务。

### 快速上手：使用公开实例

有公开的 Cloudflare Temp Mail 实例可以直接用，例如 [mail.awsl.uk](https://mail.awsl.uk/)：

1. 打开 https://mail.awsl.uk/
2. 页面会分配一个临时邮箱地址（如 `abc123@awsl.uk`）
3. 记下这个**收件地址**（第二步要用）
4. 复制浏览器地址栏中的完整 URL（通常包含自动登录的 JWT 参数）
5. 这个 URL 就是你的 **`mailInboxUrl`**

> ⚠️ 公开实例可能不稳定，也有隐私风险。建议自建。

### 推荐做法：自己部署

1. 访问 [dreamhunter2333/cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email)
2. 按项目 README 部署到你的 Cloudflare Workers（需要你有域名和 Cloudflare 账号）
3. 在 Cloudflare 中配置邮件路由，让发到你域名的邮件进入 Worker
4. 访问部署好的 Worker 域名
5. 创建一个邮箱（如 `inbox@your-domain.com`）
6. 记下这个**收件地址**
7. 复制页面提供的「自动登录链接」（带 JWT 的 URL）
8. 这个 URL 就是你的 **`mailInboxUrl`**

### 配置示例

```json
{
  "mailInboxUrl": "https://your-worker.workers.dev/#/inbox?jwt=eyJhbGciOi..."
}
```

### 工作方式

此方案使用 **Web Inbox 模式**。需要验证码时，Agent 在远程浏览器中打开 `mailInboxUrl`，截图识别验证码后填入。

---

## 方案二：使用 TempForward（更高效）

TempForward.com 提供带 API 的临时邮件服务，程序直接通过 API 轮询验证码。

### 搭建步骤

1. 访问 [TempForward.com](https://tempforward.com)
2. 创建一个临时邮箱
3. 创建完成后，浏览器地址栏的 URL 或页面中会包含一个带 `t=` 参数的链接（如 `https://tempforward.com/inbox?t=xxxx`）。这个 `t` 参数就是你的 API Token
4. 同时，页面上会显示分配给你的**收件地址**（如 `abc123@tempforward.com`）→ 记下来，第二步要用
5. 复制浏览器地址栏中带 `t=` 参数的完整 URL → 这就是你的 **`mailInboxUrl`**

> 如果页面上没有直接显示带 `t=` 的 URL，可以查看浏览器地址栏，或者在页面中寻找「API Token」「Access Token」等字样。程序需要的是一个 `https://tempforward.com/...?t=TOKEN` 格式的 URL，其中 TOKEN 用于调用 `https://tempforward.com/api/tempmail/inbox?token=TOKEN` 接口。

### 配置示例

```json
{
  "mailInboxUrl": "https://tempforward.com/inbox?t=你的API_TOKEN"
}
```

### 工作方式

此方案使用 **TempForward API 模式**：
1. 程序检测到浏览器进入 `email-verification` 页面
2. 自动调用 API 轮询收件箱
3. 从 `noreply@tm.openai.com` 的邮件标题中提取 6 位验证码
4. 通过 CDP 直接注入到页面输入框并自动提交

---

## 两种方案对比

| | TempForward | Cloudflare Temp Mail |
|---|---|---|
| 验证码获取 | API 轮询，程序直接控制 | Agent 截图视觉识别 |
| 速度 | 快（秒级） | 慢（依赖 Agent 操作） |
| 成功率 | 高 | 中等 |
| 需要自建 | 不需要 | 推荐自建 |
| 隐私性 | 较好 | 自建好，公开实例差 |

---

## 完成本步骤后

你应该拿到了：
- ✅ 一个**收件地址**（邮箱地址）
- ✅ 一个 **`mailInboxUrl`**（网页 URL）

将 `mailInboxUrl` 填入 `config.json`，然后前往 [第二步：获取 DDG Token](ddg-token-guide.md)。

---

## 常见问题

### 收不到验证码邮件

1. 先确认 DDG 转发链路正常（参考第二步教程中的验证方法）
2. 检查收件服务是否正常运行
3. OpenAI 验证码发件人是 `noreply@tm.openai.com`，确认未被过滤

### TempForward 日志显示「本地验证码获取不可用」

`mailInboxUrl` 域名不包含 `tempforward.com`，程序无法识别为 TempForward 模式。检查 URL 是否正确。

### Agent 无法识别验证码（Web Inbox 模式）

1. 确保 `mailInboxUrl` 打开后无需登录即可看到邮件
2. 如果用自动登录链接（JWT），确认未过期
3. 考虑切换到 TempForward 方案
