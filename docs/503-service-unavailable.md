# 503 Service temporarily unavailable 怎么办？重试多次还失败，先换模型别换 key

503 api_error troubleshooting: service temporarily unavailable, retry exhausted, switch model first.

503 的意思只有一个：服务端或上游暂时没接住你的请求。它和配置错误是两回事，查的方向完全不同。

先分清四个状态码：

- 401：key 或鉴权不对，查请求头和 key 本身。
- 404：地址或路径不对，查 base_url 带不带 `/v1`。
- 429：限流，请求太密，等一等或降并发。
- 503：服务端暂时不可用。改 key、改 base_url 通常没用，别在这上面浪费时间。

### 第一步：停手动重试

客户端已经自动重试多次还 503，说明不是一次网络抖动。再手动连点只会让排队更堵，也分不清是哪一次的报错。先停下来，做第二步。

### 第二步：只换模型名，其余不动

同一把 key、同一个地址，只把模型名换成另一个再发一条最小请求：

```bash
curl https://ai.lingapp.io/v1/chat/completions \
  -H "Authorization: Bearer $LINGSHU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "hi"}], "max_tokens": 1}'
```

结果分两种：

- 换了能通：原模型线路临时问题。先用能通的模型继续跑，过一段时间再切回去。
- 换了也不通：可能不止单个模型，记录下面三样找服务方查，不要继续盲重试。

### 第三步：找服务方时给三样

只说「用不了」查不了。给齐这三样，定位快得多：

1. 模型名（原样复制，不要手打）；
2. 报错时间，带时区；
3. 完整报错原文和用的工具名。

不要贴 key，不要贴完整配置文件截图。

### 计费

还没开始回复就失败的请求不扣费。已经开始生成后中断的，按实际用量算，有疑问带时间和模型名找服务方核。

---

本文由灵枢运营方维护。官网在线对话免费试 20 句 https://ai.lingapp.io/?aff=vrDV&src=github_doc_503 。问题带报错原文来 Issues 或 TG @lingyilingshuapi。
