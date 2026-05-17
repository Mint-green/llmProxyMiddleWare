# image-preprocessor

Claude Code 的反向代理。在请求发出前拦截图片，调用 VLM 生成文字描述替换原始图片，再转发给不支持多模态的后端 LLM。

## 为什么需要这个

使用 mimo-v2.5-pro 作为 Claude Code 后端时，发送包含图片的请求会报错：

```
There's an issue with the selected model (mimo-v2.5-pro).
It may not exist or you may not have access to it. Run /model to pick a different model.
```

实际原因是 mimo 网关返回了 **404 No endpoints found that support image input**，Claude Code 将其包装成了上述误导性提示。通过代理拦截分析确认：

| 测试 | 结果 |
|-----|------|
| 纯文本请求 → mimo-v2.5-pro | 200 OK |
| 包含图片 → mimo-v2.5-pro | 404 "No endpoints found that support image input" |
| MiniMax VLM API 识别图片 | 200 OK，返回正确描述 |

**根因**：mimo 网关会扫描**所有 messages 中的所有 image block**，即使图片在历史消息中也会被拦截。代理的策略是：

- 最新消息的图片 → 调 VLM 生成描述替换（保留语义）
- 历史消息的图片 → 替换为占位标记（绕过检测）

## 工作原理

```
Claude Code → proxy(:8765) → 上游 LLM (mimo/DeepSeek/...)
                │
                ├─ POST /v1/messages → 拦截处理
                │    ├─ 提取用户问题文本
                │    ├─ 扫描所有 messages 中的 image blocks
                │    ├─ 最新消息图片 → 并发调 VLM（带用户问题上下文）
                │    ├─ 历史消息图片 → 标记替换
                │    └─ 重新序列化 → 转发
                └─ 其他请求 → 透明转发
```

VLM 调用时会将用户的问题一并发送。例如用户问"这段代码有什么问题"，VLM 会针对代码截图回答具体问题，而不只是泛泛描述图片内容。

### 图片处理策略

| 位置 | 处理方式 |
|-----|---------|
| 最新 user 消息 | 调 VLM → `[VLM图片理解] <描述>\n原图路径：xxx` |
| 历史消息 | `[Proxy处理]为避免模型服务拒绝服务，已替换掉图片，原图路径：xxx` |

### VLM 线路

支持两条 VLM 线路，通过 `VLM_PROVIDER` 或 `--vlm-provider` 切换：

| 线路 | 协议 | 说明 |
|-----|------|------|
| `minimax`（默认） | MiniMax 私有 API | 稳定，适合日常使用 |
| `mimo` | Anthropic 兼容 | mimo-v2.5 多模态，备选线路 |

## 快速开始

```bash
# 安装依赖
pip install aiohttp

# 启动代理（默认 MiniMax VLM + mimo 上游）
python image_preprocessor.py

# 使用 mimo VLM 线路
python image_preprocessor.py --vlm-provider mimo
```

**配置 VLM API Key**：编辑 `image_preprocessor.py` 文件头部，根据你选择的线路填入对应的 Key（两者选一即可）：

```python
# 使用 minimax 线路时，填这个
MINIMAX_VLM_KEY = "你的 MiniMax API key"

# 使用 mimo 线路时，填这个
MIMO_VLM_KEY = "你的 Mimo API key"
```

切换线路时同时修改 `VLM_PROVIDER`（或启动时传 `--vlm-provider mimo`），未使用的线路 Key 无需填写。

然后配置 Claude Code 连接代理，在项目目录下创建 `.claude/settings.json`：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8765",
    "ANTHROPIC_AUTH_TOKEN": "你的 mimo API key",
    "ANTHROPIC_MODEL": "mimo-v2.5-pro"
  }
}
```

启动 claude 即可正常使用图片功能。

## 使用方式

### 启动参数

```bash
# 指定上游和端口
python image_preprocessor.py --upstream https://api.deepseek.com/anthropic --port 8765

# 关闭历史图片处理（仅替换最新消息的图片）
python image_preprocessor.py --no-strip-history

# 替换黑白名单
python image_preprocessor.py --blacklist "mimo-v2.5-pro" --whitelist "claude-opus-4,claude-sonnet-4"

# 追加黑白名单（在代码定义基础上追加）
python image_preprocessor.py --add-blacklist "deepseek-" --add-whitelist "gpt-4o"
```

### 配置 Claude Code

Claude Code 的环境变量优先从项目级 `.claude/settings.json` 读取，终端 `export` 不生效：

```
你的项目/
├── .claude/
│   └── settings.json
├── src/
└── ...
```

**mimo 通过代理：**

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8765",
    "ANTHROPIC_AUTH_TOKEN": "你的 mimo API key",
    "ANTHROPIC_MODEL": "mimo-v2.5-pro",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "mimo-v2.5",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "mimo-v2-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "mimo-v2.5-pro",
    "ANTHROPIC_REASONING_MODEL": "mimo-v2.5-pro"
  }
}
```

**DeepSeek 直连（不经代理）：**

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "sk-xxx",
    "ANTHROPIC_MODEL": "deepseek-v4-pro"
  }
}
```

### 多项目并行

每个项目目录可以有独立的 `.claude/settings.json`，互不影响：

```bash
# 终端1：项目A → mimo（通过代理）
cd D:\Projects\projectA && claude

# 终端2：项目B → DeepSeek（直连）
cd D:\Projects\projectB && claude
```

### 链式模式（保留 claude-tap trace）

```bash
# 终端1：claude-tap → 上游 LLM
python -m claude_tap --tap-no-launch --tap-port 8766 \
  --tap-target https://api.deepseek.com/anthropic \
  --tap-output-dir ./traces

# 终端2：preprocessor → claude-tap
python image_preprocessor.py --upstream http://127.0.0.1:8766 --port 8765

# 终端3：Claude Code → preprocessor
export ANTHROPIC_BASE_URL="http://127.0.0.1:8765"
claude
```

## 配置参考

### 代码内置变量（文件头部）

| 变量 | 默认值 | 说明 |
|-----|-------|------|
| `VLM_PROVIDER` | `"minimax"` | VLM 线路：`"minimax"` 或 `"mimo"` |
| `MINIMAX_VLM_URL` | `https://api.minimaxi.com/v1/coding_plan/vlm` | MiniMax VLM API 地址 |
| `MINIMAX_VLM_KEY` | （已内置） | MiniMax VLM API 密钥 |
| `MIMO_VLM_URL` | `https://token-plan-sgp.xiaomimimo.com/anthropic/v1/messages` | Mimo VLM API 地址 |
| `MIMO_VLM_KEY` | （已内置） | Mimo VLM API 密钥 |
| `MIMO_VLM_MODEL` | `"mimo-v2.5"` | Mimo VLM 模型名 |
| `PORT` | `8765` | 代理监听端口 |
| `UPSTREAM_URL` | `https://token-plan-sgp.xiaomimimo.com/anthropic` | 上游 LLM 地址 |
| `BLACKLIST_MODELS` | `["mimo-v2.5-pro"]` | 黑名单（强制处理图片） |
| `WHITELIST_MODELS` | `["claude-opus-4", "claude-sonnet-4", "claude-haiku-4"]` | 白名单（直接放通） |
| `STRIP_HISTORY_IMAGES` | `True` | 是否处理历史消息中的图片 |

### CLI 参数

| 参数 | 说明 |
|-----|------|
| `--port PORT` | 监听端口 |
| `--upstream URL` | 上游 LLM 地址 |
| `--vlm-provider {minimax,mimo}` | VLM 线路选择 |
| `--vlm-url URL` | 自定义 VLM API 地址（覆盖线路默认值） |
| `--vlm-key KEY` | 自定义 VLM API 密钥（覆盖线路默认值） |
| `--no-strip-history` | 不处理历史消息中的图片 |
| `--blacklist "m1,m2"` | 替换黑名单列表 |
| `--whitelist "m1,m2"` | 替换白名单列表 |
| `--add-blacklist "m1"` | 追加到黑名单 |
| `--add-whitelist "m1"` | 追加到白名单 |

### 模型黑白名单

```
黑名单（强制处理） > 白名单（放通） > 默认处理
```

支持前缀匹配（`mimo-`）和正则匹配（`/^mimo-v2\.5/`）。

### API Key

代理**不存储**上游 LLM 的 API key。转发时直接使用原始请求中的 `Authorization` / `x-api-key` headers。
