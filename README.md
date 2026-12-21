# 灵枢 Lingshu API 接入与排障手册

**Claude Code、Codex、Cursor 接第三方 LLM API 的配置与排障，一把 key 用多模型。**
OpenAI-compatible + Anthropic format. One key, many models.

- 官网与注册：https://ai.lingapp.io/?aff=vrDV&src=github_readme （在线对话可免费试 20 句，不用写代码）
- Telegram：@lingyilingshuapi https://t.me/lingyilingshuapi
- 模型 ID 以控制台模型页为准，复制使用，不要手打。

## 30 秒快速开始

先把 key 和模型 ID 放进环境变量，不要写进代码仓库：

```bash
export LINGSHU_API_KEY="sk-你的key"
export LINGSHU_MODEL="deepseek-v4.1-flash"  # 示例，以控制台模型页为准
```

### curl（OpenAI 格式）

```bash
curl https://ai.lingapp.io/v1/chat/completions \
  -H "Authorization: Bearer $LINGSHU_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\": \"$LINGSHU_MODEL\", \"messages\": [{\"role\": \"user\", \"content\": \"用一句话介绍你自己\"}]}"
```

### Python（OpenAI SDK）

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://ai.lingapp.io/v1",
    api_key=os.environ["LINGSHU_API_KEY"],
)
resp = client.chat.completions.create(
    model=os.environ["LINGSHU_MODEL"],
    messages=[{"role": "user", "content": "用一句话介绍你自己"}],
)
print(resp.choices[0].message.content)
```

### Node.js（fetch，无依赖）

```js
const resp = await fetch("https://ai.lingapp.io/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.LINGSHU_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: process.env.LINGSHU_MODEL,
    messages: [{ role: "user", content: "用一句话介绍你自己" }],
  }),
});
console.log(await resp.json());
```

## Base URL 对照表（最容易填错的地方）

| 格式 / 工具 | Base URL 填法 | 说明 |
|---|---|---|
| OpenAI 格式（Cursor、Cherry Studio、SillyTavern、通用 SDK） | `https://ai.lingapp.io/v1` | 带 `/v1`，不要再追加 `/chat/completions` |
| Anthropic 格式（Claude Code） | `https://ai.lingapp.io` | 不带 `/v1`，客户端自己拼 `/v1/messages` |
| Codex | `https://ai.lingapp.io` | 接口地址去掉 `v1`，见 Codex 接入 doc |

填反的典型症状：404，或对着不存在的路径查半天 key。先数一遍拼出来的完整路径再排障。

## 工具接入

- [Claude Code 接第三方 API：配置与 401/400 排障](docs/claude-code-setup.md)
- [Codex 自定义 provider：config.toml 配置与排障](docs/codex-setup.md)
- Cursor / Cherry Studio 配置合集（筹备中）
- SillyTavern 酒馆 API 怎么填（筹备中）

## 报错自救

- [401 Unauthorized：先分清是 key、请求头还是地址](docs/401-unauthorized.md)
- [429 Too Many Requests：限流与 agent 重试烧 token](docs/429-too-many-requests.md)
- [503 Service temporarily unavailable：重试多次还失败，先换模型别换 key](docs/503-service-unavailable.md)
- [缓存命中了为什么还按全价收](docs/cache-full-price.md)
- [聊得好好的 AI 突然拒答：其实是三种不同的原因](docs/refusal-three-causes.md)
- [DataInspectionFailed 是咋回事：文字没到模型就被拦了](docs/datainspectionfailed.md)
- base_url 带不带 /v1：404 怎么分（筹备中）
- 上下文被截断、agent 反复重读文件（筹备中）

## FAQ

**一把 key 能用哪些模型？**
DeepSeek、GLM、Kimi、Qwen、MiniMax 等多模型同一把 key，改模型名就换模型。具体模型 ID 和上下文长度以控制台模型页为准。

**原来的代码要改多少？**
OpenAI 格式的代码只改三处：base_url、api_key、model。Anthropic 格式同理，注意 base_url 不带 `/v1`。

**不写代码能先试吗？**
注册后在官网「在线对话」里直接试，免费 20 句。试顺了再接工具。

**报错了先查什么？**
先用 curl 发一条最小请求。curl 不通，客户端更不可能通。按状态码分：401 查 key 和请求头，404 查 base_url 拼法，429 查并发与重试，400 查参数和模型名。详见报错自救各篇。

**提问去哪？**
本仓库 Issues 或 Telegram @lingyilingshuapi。提问请附工具名和报错原文，**不要贴你的 API key**。

---

灵枢 Lingshu 是灵世界 Ling World 的 AI 模型 API 服务。本仓库由运营方维护，配置方法对兼容端点通用，换成你自己的地址和 key 同样适用。
