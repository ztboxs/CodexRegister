# 第二步：获取 DDG Token

> **请先完成 [第一步：搭建邮件收件服务](mail-inbox-guide.md)**，拿到收件地址后再进行本步骤。

DuckDuckGo Email Protection 可以生成无限量的 `xxx@duck.com` 一次性邮箱别名，所有收到的邮件会自动转发到你设置的收件地址。

本步骤的目标：
1. 启用 DDG Email Protection 并设置转发目标
2. 提取 Bearer Token
3. 填入 `config.json`

## 前置条件

- Chrome / Edge / Firefox 浏览器
- 第一步中拿到的**收件地址**（如 `inbox@your-domain.com` 或 `abc123@tempforward.com`）

---

## 2.1 安装 DuckDuckGo 浏览器扩展

### Chrome / Edge

访问 [DuckDuckGo Privacy Essentials](https://chrome.google.com/webstore/detail/duckduckgo-privacy-essent/bkdgflcldnnnapblkhphbgpggdiikppg)，点击「添加到 Chrome」。

### Firefox

访问 [DuckDuckGo Privacy Essentials - Firefox](https://addons.mozilla.org/firefox/addon/duckduckgo-for-firefox/)，点击「添加到 Firefox」。

---

## 2.2 启用 Email Protection 并设置转发目标

1. 点击浏览器右上角的 DuckDuckGo 扩展图标
2. 在弹出面板中找到 **Email Protection** 功能
3. 点击开启
4. 按提示输入**转发目标邮箱**

**「转发目标」填什么？**

填第一步中你从收件服务获得的**收件地址**：
- 如果用 **TempForward** → 填 TempForward 分配给你的地址（如 `abc123@tempforward.com`）
- 如果用 **Cloudflare Temp Mail** → 填你在该服务中创建的邮箱地址（如 `inbox@your-domain.com`）

设置完成后，所有发到 `xxx@duck.com` 别名的邮件都会转发到这个地址。

---

## 2.3 提取 Bearer Token

有多种方式，推荐方式一：

### 方式一：通过 Network 抓包（推荐）

1. 打开浏览器开发者工具（`F12` 或 `Cmd+Option+I`）
2. 切换到 **Network** 标签
3. 在 DuckDuckGo 扩展中点击 **Generate New Private Address**（生成新别名）
4. 在 Network 列表中找到发往 `https://quack.duckduckgo.com/api/email/addresses` 的 POST 请求
5. 点击该请求，在 **Headers** 中找到：
   ```
   Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
   ```
6. 复制 `Bearer ` 后面的字符串 → 这就是你的 DDG Token

### 方式二：通过 Local Storage

1. 打开开发者工具 → **Application** → **Local Storage**
2. 找到 DuckDuckGo 扩展的存储域
3. 查找包含 `token` 关键字的键值对

### 方式三：通过 DDG 网页

1. 访问 https://duckduckgo.com/email/ 并登录
2. 在开发者工具 Console 或 Application 面板中查找 token

---

## 2.4 验证 Token

在终端执行：

```bash
curl -X POST https://quack.duckduckgo.com/api/email/addresses \
  -H "Authorization: Bearer 你的TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

成功响应：
```json
{"address":"random-words-here"}
```

说明 Token 有效。

---

## 2.5 验证转发链路

建议在正式使用前测试一次完整的邮件转发链路：

1. 用上一步验证 Token 时生成的别名地址（如 `random-words-here@duck.com`）
2. 用其他邮箱向该地址发送一封测试邮件
3. 检查你的收件服务是否收到了这封邮件
4. 如果收到，说明 DDG 转发 → 收件服务 这条链路是通的

---

## 2.6 填写配置

将 Token 填入 `config.json`：

```json
{
  "ddgToken": "eyJhbGciOiJIUzI1NiJ9..."
}
```

---

## 配置完成检查

到这里，你的 `config.json` 应该已经有了完整的必填配置：

```json
{
  "ddgToken": "你的DDG_Token",
  "mailInboxUrl": "你的收件箱URL",
  "oauthClientId": "app_EMoamEEZ73f0CkXaXp7hrann",
  "oauthRedirectPort": 1455
}
```

其中 `oauthClientId` 和 `oauthRedirectPort` 保持默认即可。

现在可以回到 [README](../README.md) 按使用方法运行程序了。

---

## 常见问题

### Token 过期了怎么办？

DDG Token 有时效性，过期后重复步骤 2.3 提取新的 Token。

### 生成别名时报 401

Token 无效或已过期，需要重新获取。

### 生成别名时报 429

触发了 DDG 的频率限制，等待几分钟后重试。

### 转发链路不通（收不到测试邮件）

1. 确认 DDG Email Protection 处于激活状态
2. 确认转发目标邮箱地址填写正确
3. 检查收件服务是否正常运行
4. 邮件可能有延迟，等待几分钟后再检查
