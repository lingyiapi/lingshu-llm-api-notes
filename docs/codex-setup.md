# Codex 自定义 provider：config.toml 配置与 base_url 排障

Codex custom model provider setup: config.toml, base_url, wire_api responses.

结论先行：Codex 现在只走 Responses API，第三方端点必须能接 `/responses`。配置写在用户级 `~/.codex/config.toml`，key 放环境变量。灵枢的填法是**接口地址去掉 `v1`**，和多数 OpenAI 格式工具相反，这一点最容易抄错。

### 第一步：curl 最小验证

```bash
export LINGSHU_API_KEY="sk-你的key"
curl https://ai.lingapp.io/responses \
-H "Authorization: Bearer $LINGSHU_API_KEY" \
-H "Content-Type: application/json" \
-d '{"model": "deepseek-v4.1-flash", "input": "hi"}'
```

curl 通了再写配置。

### 第二步：写 config.toml

```toml
# ~/.codex/config.toml
model = "deepseek-v4.1-flash"
model_provider = "lingshu"

[model_providers.lingshu]
name = "Lingshu"
base_url = "https://ai.lingapp.io"
env_key = "LINGSHU_API_KEY"
wire_api = "responses"
```

三个规矩：

1. `model` 和 `model_provider` 必须写在任何表头之前。写到 `[model_providers...]` 下面就变成表里的字段，启动时要么报错，要么悄悄不生效、回落到官方登录。
2. provider 名字自己起，别用 `openai`、`ollama`、`lmstudio` 这几个内置保留名。
3. `env_key` 写的是环境变量的名字，不是 key 本身。key 放环境变量，配置文件被截图、同步、误提交时不带钥匙。

项目目录里的 `.codex/config.toml` 里 provider 相关字段会被忽略，配置必须放用户级。

### 第三步：验证

在设好 `LINGSHU_API_KEY` 的终端里启动 `codex`，发一条最小任务。能跑通且账单走站方余额，说明生效。

### 排障

**启动就报没登录**：多半 `model_provider` 写到了表头下面，或环境变量没在启动 Codex 的终端里设置。先查这两处。

**404**：数完整路径。灵枢填去掉 v1 的地址；把其他工具带 `/v1` 的填法抄过来就会拼错。

**401**：查环境变量里 key 对不对、变量名和 `env_key` 是否一致。

**接得上但工具调用不稳**：先确认端点对 Responses 的工具调用和流式返回支持到什么程度，用最小任务逐步加，不要一上来跑大工程。

---

想先不接工具试模型：官网在线对话免费试 20 句 https://ai.lingapp.io/?aff=vrDV&src=github_doc_codex 。接入问题带报错原文来 Issues 或 TG @lingyilingshuapi，不要贴 key。
