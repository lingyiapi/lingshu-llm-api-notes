# Claude Code 接第三方 API：base_url 配置与 401/400 排障

Claude Code third-party API setup: ANTHROPIC_BASE_URL, settings.json, 401 and 400 fixes.

结论先行：Claude Code 接第三方端点只改两个变量，`ANTHROPIC_BASE_URL` 和鉴权 token。地址**不带 `/v1`**，因为它自己会往后拼 `/v1/messages`。先用 curl 验证链路，再写进用户级配置，不要一上来改配置文件对着客户端猜。

### 前提

端点必须提供 Anthropic 格式接口（能调 `/v1/messages`）。只有 OpenAI 格式的站，Claude Code 接不上，充值前先确认协议。灵枢两种格式都提供，本文以灵枢地址为例，换成任何兼容端点方法相同。

### 第一步：curl 最小验证

```bash
export ANTHROPIC_BASE_URL="https://ai.lingapp.io"
export ANTHROPIC_AUTH_TOKEN="sk-你的key"
curl "$ANTHROPIC_BASE_URL/v1/messages" \
-H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
-H "Content-Type: application/json" \
-H "anthropic-version: 2023-06-01" \
-d '{"model": "deepseek-v4.1-flash", "max_tokens": 1, "messages": [{"role": "user", "content": "hi"}]}'
```

`max_tokens` 给 1 就够，这一步只验证三件事：地址通不通、key 认不认、模型名对不对。

返回错误先看状态码，别急着改客户端配置。curl 都不通，客户端更不可能通。

### 第二步：写进用户级 settings.json

`~/.claude/settings.json`（Windows：`C:/Users/你的用户名/.claude/settings.json`），没有就新建：

```json
{
"env": {
"ANTHROPIC_BASE_URL": "https://ai.lingapp.io",
"ANTHROPIC_AUTH_TOKEN": "sk-你的key",
"ANTHROPIC_MODEL": "deepseek-v4.1-flash",
"ANTHROPIC_SMALL_FAST_MODEL": "deepseek-v4.1-flash"
}
}
```

为什么强调用户级：项目目录里的 `.claude/settings.json` 会随仓库提交，key 写进去等于把钥匙挂在仓库门口。用户级只在本机生效。

示例模型为 deepseek-v4.1-flash，后台小任务同样指向便宜快的模型即可。模型名以控制台模型页为准，复制不要手打；启动后也可以用 `/model` 切换。

### 第三步：验证生效

启动 `claude`，输入 `/status`，看 base URL 是不是你填的地址、凭据来源是不是 `ANTHROPIC_AUTH_TOKEN`。两个都对才算生效。注意凭据生效后请求按站方余额扣费，不再用 claude.ai 订阅额度。

### 排障

**401**：大概率 key 不对或放错请求头。`ANTHROPIC_AUTH_TOKEN` 发的是 `Authorization: Bearer` 头，有些端点只认 `x-api-key` 头，那就把变量换成 `ANTHROPIC_API_KEY`，值不变。两个头都 401，再查 key 本身抄错没有、余额还有没有。

**404**：先数拼出来的完整路径。base 带了 `/v1` 会拼成 `/v1/v1/messages`。Claude Code 的 base 永远不带 `/v1`。

**400，提示带 Extra inputs are not permitted**：多半是上游不接受 Claude Code 发的实验字段。加环境变量 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 让客户端别发那些字段，再重试。

**配置没生效**：`/status` 显示还是官方登录，先查 JSON 格式，再查文件位置。用户目录下还有一个名字很像的 `.claude.json`，不是同一个文件。

---

想先不接工具试模型：官网在线对话免费试 20 句 https://ai.lingapp.io/?aff=vrDV&src=github_doc_claude_code 。接入问题带报错原文来 Issues 或 TG @lingyilingshuapi，不要贴 key。
