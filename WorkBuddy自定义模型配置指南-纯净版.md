# WorkBuddy 自定义模型配置指南

> 适用端点：复旦 CFFF Token 平台 `http://console.cfff.fudan.edu.cn/token/v1`（OpenAI 兼容接口）
> 可用模型以平台模型列表为准（当前含 `qwen3.8-27b`、`glm-5.3-flash`、`deepseek-v4-flash`）

## 一、3 步配置

1. 打开 WorkBuddy → 左下角头像 → **设置（Settings）→ 模型（Models）→ 自定义模型 → 添加模型**
2. 按下表填写

| 字段 | 填写内容 | 说明 |
|---|---|---|
| Model ID | 平台模型列表中的名称，如 `qwen3.8-27b` | 必须与平台列表**完全一致**，差一个字符就 403 |
| Endpoint / URL | `http://console.cfff.fudan.edu.cn/token/v1` | 见下方"关键坑①"，两种模式填法不同 |
| API Key | `sk-` 开头的密钥 | 在平台控制台获取，**不要发到聊天、群或截图里** |
| 协议 (api) | `openai-completions` | 该端点只走 chat/completions，选这个 |
| 输入选项（maxInputTokens） | **128k（131072）** | 下拉选 **128k**；决定上下文窗口，选小了长对话会被截断或报 token 超限（见坑③） |
| 支持图片 | 按需勾选 | 纯文本部署的模型**不要勾**（发图会一直转圈不报错） |

3. 点 **测试连接** → 通过后保存。模型会出现在对话顶部模型选择器的 **Custom** 分区，选中即可用。

> 提示：在界面添加/修改模型后如果没生效，**重启一次 WorkBuddy** 再测试。

## 二、三个关键坑（高频失败原因）

### 坑①：URL 填法和"自定义协议"开关是绑定的

WorkBuddy 的逻辑：开了"自定义协议（Custom Protocol）"就**原样使用你填的 URL**，不补任何路径；不开才自动追加 `/chat/completions`。

| 模式 | URL 应该填 | 实际请求地址 |
|---|---|---|
| 不勾自定义协议（推荐） | `http://console.cfff.fudan.edu.cn/token/v1` | 自动拼成 `.../v1/chat/completions` ✅ |
| 勾了自定义协议 | `http://console.cfff.fudan.edu.cn/token/v1/chat/completions` | 原样使用 ✅ |

**最常见的失败原因**：勾了自定义协议但 URL 停在 `/v1` → 请求打到不存在的路径 → **404 连接失败**。

### 坑②：模型名以平台列表为准，不要凭记忆填

例如平台提供的是 `glm-5.3-flash`，填成 `glm-3.5-flash` 会返回 **403 key_model_access_denied**（报错提示 "model name is invalid"，很容易误以为是 key 的问题）。

核对方法（浏览器打开或命令行执行）：

```
curl -H "Authorization: Bearer 你的sk密钥" http://console.cfff.fudan.edu.cn/token/v1/models
```

### 坑③：输入选项要选 128k，否则长对话直接超限

自定义模型里有个 **输入选项（maxInputTokens / 最大输入 token）**，必须选 **128k（131072）**。该端点上下文上限约 128k（实测平台报 `132096`），选小了长对话 input + 预留输出会顶爆上限。

- 现象：长对话进行到一定程度报 `litellm.BadRequestError: Requested token count exceeds the model's maximum context length` —— 例如"输入 35862 + 输出预留 128000 = 163862 > 132096"。
- 修法：
  1. 输入选项固定选 **128k（131072）**，别留默认小值（如 8192 / 4096）。
  2. 若仍超限，说明是 **输出预留（`max_tokens`）过大** 叠加所致——把 `max_tokens` 从 128000 调小到实际需要（如 16000～32000），给输入留空间。
- 注意：**输入上限选 128k** 和 **输出 `max_tokens` 别顶满 128k** 是两回事，前者要选满、后者要留余量，别混淆。

## 三、故障速查表

| 报错 | 原因 | 修法 |
|---|---|---|
| 404 Not Found | URL 路径和协议模式搭配错误（见坑①） | 改 URL 或关掉自定义协议 |
| 403 key_model_access_denied | 模型名写错（见坑②），**不是** key 的问题 | 按 /models 列表改正 Model ID |
| 400 + reasoning 相关 | 传了服务端不认的推理档位（如 `high`/`max`） | 该平台只认 `xhigh` / `medium` / `low` |
| 400 `BadRequestError` token 超限 | 输入选项没选 128k，或 `max_tokens` 顶满 128k（见坑③） | 输入选项选 **128k（131072）**；`max_tokens` 调小留余量 |
| 503 No available prefill workers | **平台端**推理节点故障，与你的配置无关 | 等一会再试；持续失败联系平台管理员 |
| 发图后一直转圈不报错 | 该模型部署是纯文本，不处理图片（请求挂死） | 取消该模型的"支持图片"勾选，改发给支持视觉的模型 |

## 四、命令行自测（可选，30 秒确认配置对不对）

```bash
curl -s http://console.cfff.fudan.edu.cn/token/v1/chat/completions \
  -H "Authorization: Bearer 你的sk密钥" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3.8-27b","messages":[{"role":"user","content":"Reply with OK."}],"max_tokens":1,"stream":true}'
```

返回 `data: {"object":"chat.completion.chunk",...}` 即配置正确；返回 `404` / `403` 按上表对照。

---

*安全提醒：API Key 等同于账号权限，只填在 WorkBuddy 设置界面或本机环境变量中，不要写入共享文档、聊天记录或代码仓库。*
