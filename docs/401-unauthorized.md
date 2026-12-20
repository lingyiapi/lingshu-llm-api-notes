# API 401 Unauthorized 自救：key、请求头、地址三层分清

401 invalid api key troubleshooting for OpenAI-compatible and Anthropic-format endpoints.

401 的意思只有一个：服务器不认你的鉴权。但不认的原因有三层，顺序查错就会对着正确的 key 查半天。

### 第一步：先用 curl 复现，不要在客户端里猜

把客户端配置原样搬到 curl 发最小请求（OpenAI 格式示例）：

```bash
curl https://ai.lingapp.io/v1/chat/completions \
-H "Authorization: Bearer $LINGSHU_API_KEY" \
-H "Content-Type: application/json" \
-d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "hi"}], "max_tokens": 1}'
```

curl 能复现 401，问题在下面三层；curl 通而客户端 401，问题在客户端配置没生效或变量没传进去。

### 第二层：key 本身

- 复制时带了空格、换行或引号。重新从控制台复制，粘贴后检查首尾。
- key 已删除、禁用，或用的是另一家站的 key。
- 余额为零时有些站也回 401 或 402，先看一眼余额再怀疑 key。
- 环境变量改了但终端没重开，客户端读的还是旧值。

### 第三层：请求头放错

- OpenAI 格式认 `Authorization: Bearer <key>`。
- Anthropic 格式有两种头：`Authorization: Bearer` 和 `x-api-key`，各站认的不一样。Claude Code 里对应 `ANTHROPIC_AUTH_TOKEN`（Bearer）和 `ANTHROPIC_API_KEY`（x-api-key）两个变量，401 时换另一个试，值不变。
- 两个头都写、或把 key 写进 URL 参数，都可能被拒。只留一种。

### 第四层：地址和格式对不上

- Anthropic 格式的 key 打到 OpenAI 格式路径（或反过来），有些站回的也是 401 而不是 404。
- base_url 带不带 `/v1` 填反：OpenAI 格式带 `/v1`，Anthropic 格式（Claude Code）不带，Codex 接灵枢去掉 `v1`。对照 README 的 Base URL 表数一遍完整路径。
- 模型名写错通常是 400 或 404，但也有站回 401。模型 ID 从控制台复制，不要手打。

### 还不行

把这四样发给支持：工具名、完整请求路径（不要带 key）、状态码、报错原文。不要贴 key，不要贴完整配置文件截图。

---

官网在线对话免费试 20 句 https://ai.lingapp.io/?aff=vrDV&src=github_doc_401 。问题带报错原文来 Issues 或 TG @lingyilingshuapi。
