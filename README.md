---
name: hermes-vision-module
description: Hermes Agent 的视觉分析模块架构、配置和调用链路。涵盖 vision_analyze、browser_vision 两个工具，以及火山引擎 ARK 端点的配置。
tags:
  - vision
  - multimodal
  - volcengine
  - ark
  - auxiliary
  - hermes
---

# Hermes Vision Module

## 概述

Hermes 的视觉能力由两个工具和一套路由层组成：

- **`vision_analyze`** — 从 URL 或本地路径分析图片
- **`browser_vision`** — 浏览器截图 + 调用 vision 分析

两者都经过同一个路由链路：`async_call_llm(task="vision")` → `resolve_vision_provider_client()` → 实际 API 调用。

## 配置

### config.yaml 中的 vision 段

```yaml
auxiliary:
  vision:
    model: <ARK_ENDPOINT_ID>              # 火山引擎 ARK 端点 ID
    base_url: https://ark.cn-beijing.volces.com/api/v3
    api_key: <ARK_API_KEY>                # 火山引擎 API Key（脱敏）
```

可选的额外参数：

```yaml
    timeout: 120       # API 调用超时（秒），默认 120
    temperature: 0.1   # 采样温度，默认 0.1
    download_timeout: 30  # 图片下载超时（秒），默认 30
```

### 环境变量覆盖

| 变量 | 作用 |
|------|------|
| `AUXILIARY_VISION_MODEL` | 覆盖 `browser_vision` 的模型 |
| `HERMES_VISION_DOWNLOAD_TIMEOUT` | 覆盖图片下载超时 |

## 架构与调用链

### vision_analyze_tool（vision_tools.py）

入口参数：

| 参数 | 类型 | 说明 |
|------|------|------|
| `image_url` | str | 图片 URL（http/https）或本地路径 |
| `user_prompt` | str | 分析提示词（由 model_tools.py 预格式化） |
| `model` | str | 可选，覆盖 vision 模型 |

流程：

1. **URL 校验** — `_validate_image_url()` 检查格式，`is_safe_url()` 防 SSRF
2. **下载或读取** — URL 下载到 `./temp_vision_images/`，本地文件直接读取
3. **MIME 检测** — `_detect_image_mime_type()` 魔数识别 png/jpeg/gif/bmp/webp/svg
4. **Base64 编码** — 转为 data URL，硬限制 20MB；超限自动 resize 到 ~5MB
5. **组装消息** — OpenAI 格式 `type: text` + `type: image_url`
6. **调用 API** — `async_call_llm(task="vision", ...)`
7. **失败重试** — 图片过大错误自动降分辨率重试；temperature 不支持时自动移除重试
8. **提取结果** — `extract_content_or_reasoning(response)`

硬限制：
- 下载文件 ≤ 50MB（`_VISION_MAX_DOWNLOAD_BYTES`）
- Base64 载荷 ≤ 20MB（`_MAX_BASE64_BYTES`），超限自动压缩至 5MB

### browser_vision（browser_tool.py）

1. 浏览器截图 → 保存到本地
2. 读取 `AUXILIARY_VISION_MODEL` 环境变量（可选覆盖模型）
3. 调用 `vision_analyze_tool(image_url=本地截图路径, user_prompt=...)`

### async_call_llm（auxiliary_client.py）

收到 `task="vision"` 后的路由逻辑：

1. `resolve_vision_provider_client()` 按优先级查找可用端点：
   - **最高优先级**：`auxiliary.vision.base_url` + `api_key` 的直接端点（即火山引擎 ARK）
   - **中间优先级**：用户主 provider（如果支持 vision）
   - **兜底**：OpenRouter → Nous Portal 自动检测
2. 如果直接端点失败但 provider 未显式指定，自动 fallback
3. 对 Anthropic 兼容端点自动转换图片消息格式

## 部署要求

### 直接端点模式（火山引擎 ARK）

需要提供的凭据：

```
auxiliary:
  vision:
    model: <ARK_ENDPOINT_ID>         # 火山引擎 AI 推理端点 ID
    base_url: https://ark.cn-beijing.volces.com/api/v3
    api_key: <ARK_API_KEY>           # 火山引擎 API Key
```

ARK 端点要求：
- 必须是**多模态模型**（如豆包视觉模型系列）
- 创建端点后在"推理"页面获取端点 ID

### 兜底模式（OpenRouter / Nous）

如果直接端点未配置，vision 路由至：
1. 用户主 provider（如 DeepSeek 本身不支持图像输入则跳过）
2. OpenRouter（收费，支持多种视觉模型）
3. Nous Portal（免费额度，支持 LLaVA 等）

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| `HTTP Error 401` | API Key 错误或过期 | 检查火山引擎 AK/SK，重新创建端点 |
| `Image too large` | 图片 > 20MB 或压缩后仍 > 5MB | 手动压缩图片再试 |
| `SSRF blocked` | 图片 URL 指向内网地址 | 使用公网 URL 或本地文件路径 |
| vision 调用超时 | 图片过大或网络慢 | 调大 `auxiliary.vision.timeout` |
| 乱码/错误分析 | 视觉模型不支持该语言 | 提示词中明确指定语言 |

## 验证

```bash
# 测试 vision 是否工作
hermes --eval '描述这张图' --attach /path/to/image.jpg

# 或者直接 curl 测试 ARK 端点（需替换 API Key 和 Endpoint ID）
curl -X POST https://ark.cn-beijing.volces.com/api/v3/chat/completions \
  -H "Authorization: Bearer <YOUR_ARK_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<YOUR_ENDPOINT_ID>",
    "messages": [{"role":"user","content":[{"type":"text","text":"描述这张图"},{"type":"image_url","image_url":{"url":"data:image/png;base64,..."}}]}]
  }'
```
