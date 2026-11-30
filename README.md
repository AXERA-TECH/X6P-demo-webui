# X6P Demo Web UI — 开发者使用与配置说明

面向开发者的轻量 Web UI，浏览器直连 AXERA Model Manager 与 llama-server runtime，提供 1/2 路流式对话、图片/音频输入、实时资源监控和模型运行状态。

- 产物：`index.html` + `assets/logo260100.png`（零依赖、无需构建）
- 接口依据：`../ax-model-manager/docs/third-party-ui-integration.md`
- 用户操作说明见 [USER_GUIDE.md](USER_GUIDE.md)

## 1. 架构与依赖

```text
Browser (index.html)
  ├── AXERA Model Manager :18090   # 鉴权、模型列表、启动/停止、配置、资源、job 日志
  └── llama-server :18080-18089    # 直连推理，不使用 Manager token
```

前端没有后端代理：Manager token 只发给 Manager，聊天请求直接发往 `http://<board-ip>:<job.port>`。

依赖的 Manager/runtime 能力：

- Manager `enable_control=true`：启动/停止模型、修改 `max_running_models`
- Manager `allowed_origins` 包含页面来源
- 模型 `ready_to_start=true`
- 浏览器支持 `fetch` 流式读取、`ReadableStream`、`AbortController`

### 1.1 板端模型注意事项

- **每个模型目录下必须存在 `model.json`**。Manager 不会执行模型包里的 `run.sh`，只按 manifest 启动；缺失且没有用户覆盖 manifest 时，只会生成 draft/inferred manifest，需要确认后才能启动。
- `model.json` 的编写方法参考 `../ax-model-manager/docs/USER_GUIDE.md` 的「模型包目录规范」，至少包含 `artifacts`、`capabilities`、`max_context`、`profiles.default` 等字段。
- **支持图片的模型必须在 `profiles.default` 中配置 `image_max_tokens`**，这些 AXERA 模型通常使用 `768`。否则 Manager 不会传 `--image-max-tokens`，llama-server 可能按过大的图像 patch 数编码，并报 `failed to process mtmd chunk`。
- `768` 对应 AXERA ViT 的 3072 patch 上限；不要盲目调大（如 1024/4096），否则可能再次超限。
- 若板端存在用户覆盖 manifest（`<data_dir>/models/<模型目录名>.json`），它优先于包内 `model.json`；修改后需要刷新配置，或通过 Manager profile 更新并重启模型。

示例：

```json
{
  "profiles": {
    "default": {
      "context": 16384,
      "batch": 4096,
      "ubatch": 4096,
      "image_max_tokens": 768
    }
  }
}
```

## 2. 部署与启动

### 2.1 静态服务

```bash
cd demo-webui
python3 -m http.server 9000
```

浏览器访问 `http://<PC-IP>:9000/`。服务只负责提供静态文件，不代理 API。`assets/` 目录需与 `index.html` 一起部署。

### 2.2 Manager CORS

编辑 `/etc/axera/model-manager/config.json`：

```json
"allowed_origins": ["http://<PC-IP>:9000"]
```

重启 `axera-model-manager.service` 后生效。不要用 `file://` 打开页面（Origin 为 `null`）。

### 2.3 Manager 配置项（与 Demo 相关）

| 字段 | 说明 |
|---|---|
| `model_root` | 模型包根目录 |
| `manager_port` | 默认 `18090` |
| `llama_port_min/max` | 默认 `18080-18089` |
| `max_running_models` | 不同模型的最大并行数，默认 1 |
| `read_only` / `enable_control` | 只读/控制开关；启动、停止、改配置需要 control |
| `allowed_origins` | 允许直连的页面来源 |
| `process_backend` | `fake-subprocess`（开发）或 `systemd`（生产） |
| `data_dir` | job 日志、审计和用户 manifest 覆盖文件目录 |
| `auth_token` | Manager Bearer token；可信网络可留空 |
| `min_free_cmm_mb` / `min_os_available_mb` / `max_npu_temp_c` | 启动前资源检查阈值 |

页面不读取 `/api/v1/config` 做展示；仅在选择 1/2 路并发时通过 `PUT /api/v1/config` 修改 `max_running_models`。

### 2.4 模型包要求

- Manager 能识别模型并返回 `ready_to_start=true`
- `model.json` 的 `artifacts.binary/model/mmproj/chat_template/kernels` 路径有效
- profile 中的 `context/batch/ubatch/cache_ram/ctxcp/mtp` 与 runtime 兼容
- 需要 MTP 时，模型包 kernels 必须包含 draft/verify 核（Qwen3.5-2B 使用 `kernels_mtp`，并通过 `artifacts.kernels` 指定）
- `batch` 至少为 2；当前 runtime 的启动 warmup 会处理至少 2 个 token

## 3. 登录与会话

- 字段：板端地址（可省略端口，自动补 `18090`）、API Key（可空）、保存 7 天
- 连接流程：`GET /health` → `GET /api/v1/models` → 每秒轮询 `GET /api/v1/resources`
- 有未过期凭据时自动登录；401 会清除失效凭据；网络失败保留凭据并提示
- 退出登录清除本地凭据并返回登录页

本地存储：

| Key | 内容 |
|---|---|
| `x6-demo-webui-v1` | `{host, count}` |
| `x6-demo-session-v1` | `{host, token, expiresAt}`，有效期 7 天 |

勾选保存后 token 保存在浏览器 localStorage，建议仅在可信网络使用。

## 4. 界面配置

### 4.1 工具栏

- `batch` 由模型 profile 决定，页面不提供设置；start 请求不携带 `batch`。
- 并发 `1 / 2`：
  - 点击后先发送 `PUT /api/v1/config {"max_running_models": n}`
  - 成功才切换面板；失败保持原路数并显示原因/详细日志
  - 从 2 降到 1 时，如果仍有 2 个模型运行，Manager 返回 409，页面提示先停止模型
- 「全部发送」：发送所有有内容的面板
- 「全部停止」：仅中断浏览器端流式请求，不停止板端模型

### 4.2 对话面板

- 模型选择：切换模型不会停止原模型
- 模型信息：
  - 默认输出：`defaults.max_output_tokens`，缺失按 4096（显示为 4K）
  - 上下文：`max_context`
  - 投机解码：勾选后启动传 `mtp=true`，否则 `mtp=false`；不探测模型支持
- `启动模型`：启动当前选中的模型，不发送对话消息；使用当前投机解码勾选状态。模型已运行/启动中/停止中时禁用。
- 停止模型：位于「清空」左侧
  - 优先停止本面板最近使用的运行模型
  - 否则停止当前选择或唯一运行的模型
  - 多个运行模型时弹出选择框
  - slot busy 时二次确认，确认后以 `force=true` 重试
- 清空：清空当前面板消息、附件、指标，不停止模型
- 2 路时对话 2 默认选择与对话 1 不同的模型；只有一个可用模型时相同

### 4.3 输入与消息

- Enter 发送，Shift+Enter 换行
- 图片：多图上传/粘贴，单张 ≤20 MB；仅当所选模型 `capabilities` 含 `image` 时按钮可用，粘贴/选择时也会再次校验
- 音频：单个上传，≤50 MB；仅当所选模型 `capabilities` 含 `audio` 时按钮可用，选择时也会再次校验
- 历史消息不设条数上限，仅保存在页面内存，刷新即丢失
- 用户消息不显示角色标签；助手显示「助手」
- Markdown：粗体、列表、表格、代码块；代码块可复制，图片可放大

## 5. 推理流程

### 5.1 自动启动

除首次发送自动启动外，也可以点击面板右上角的「启动模型」预先启动当前选中模型。

首次发送时：
1. 重新拉取 `GET /api/v1/models`
2. 如模型 `stopping`，最多等待 60 秒
3. 模型未运行时调用：

```json
POST /api/v1/models/{id}/start
{
  "profile": "default",
  "mtp": false
}
```

- profile 优先 `default`，否则取第一个
- `batch/ubatch` 使用模型 profile 的值；start 请求不携带
- `mtp` 始终携带布尔值
- 轮询 `GET /api/v1/jobs/{job_id}`，直到 `running`，上限 900 秒
- runtime model id 优先 `job.runtime_models[0]`，否则读取 `GET /v1/models`

### 5.2 聊天请求

```http
POST http://<board-ip>:<job.port>/v1/chat/completions
{
  "model": "<runtime-model-id>",
  "messages": [...历史消息 + 当前用户消息...],
  "stream": true,
  "stream_options": {"include_usage": true},
  "max_tokens": 4096
}
```

- 不发送 `temperature`，使用 runtime/profile 默认采样
- `max_tokens` 取模型默认输出，缺失为 4096
- 图片以 `image_url` data URL；音频以 `input_audio` base64 发送
- 同一模型多面板会在 llama-server 内排队（`-np 1`）
- 不同模型并行需要 `max_running_models ≥ 2`，且满足资源阈值

### 5.3 停止模型

```json
POST /api/v1/models/{id}/stop
{"mode": "block", "timeout_seconds": 15, "force": false}
```

- 409 slot busy → 二次确认后 `force: true`
- 停止 job 轮询上限 120 秒
- 完成后刷新模型列表与按钮状态

## 6. 指标

每次回答后显示一行（全部同色）：

`TTFT  TPOT  in/out tok  Decode  ViT  E2E`

| 指标 | 来源/公式 |
|---|---|
| TTFT | 请求发出到首个输出片段 |
| TPOT | `timings.predicted_per_token_ms`；缺失时按片段间隔估算 |
| in/out | `usage.prompt_tokens` / `usage.completion_tokens`；缺失时估算 |
| Decode | 优先服务端 `timings.predicted_ms`，并扣除已计入 TTFT 的首 token；缺失时 `(输出 token − 1) × TPOT` |
| ViT | E2E − Decode − TTFT；无图片输入时直接显示 `0 ms`；有图时负值显示 `≈0 ms`，小于 1 ms 保留两位小数 |
| E2E | 请求发出到流结束 |

页面不再展示 Prefill、Decode t/s、Cache tok、并发等详细指标。

## 7. 右侧资源与模型列表

- 资源每秒刷新 `GET /api/v1/resources`：CPU、NPU、OS 内存、CMM 内存、DDR 带宽
- 展示占用条、最近 60 次采样趋势、峰值；不可用显示 `N/A`
- 模型列表展示全部模型：
  - 名称、状态/端口、ID、capabilities
  - `starting/loading/running` 高亮；`stopping` 橙色；其余“未运行”
  - 标题显示 `运行中 N / 共 M`
  - 随模型列表刷新更新，非独立轮询

## 8. 错误处理

可见文案只包含原因与操作指引；接口原始信息进入「详细日志」：

- 原始错误、HTTP 状态、接口返回 JSON
- `failure_code`、`job_id`
- llama-server 日志（内联最后 80 行；弹窗与复制为完整 500 行）

常见映射：

| 条件 | 原因/指引 |
|---|---|
| 401 | 鉴权失败，检查 API Key |
| 404 control disabled | Manager 未开启控制，启用 `enable_control` |
| 409 model limit | 模型数量已达上限，停止模型释放名额 |
| 409 slot busy | 模型正在处理请求，可确认后强制停止 |
| 409 active runtime count | 运行模型数大于目标上限，先停止模型再切换并发 |
| 网络/跨域 | 检查地址、端口、`allowed_origins`、runtime CORS |
| `runtime_exited` | 进程就绪前退出：检查 MTP、kernels/模型、内存 |
| `get_sub_batch` + `n=2` | 通常是 batch=1：检查模型 profile 的 batch 是否 ≥2 并重启 |

模型启动失败或推理请求失败时自动调用：

```http
GET /api/v1/jobs/{job_id}/logs?lines=500
```

## 9. 接口清单

Manager（除 `/health` 外带 Bearer token）：

```text
GET  /health
GET  /api/v1/models
GET  /api/v1/resources
PUT  /api/v1/config                 # {"max_running_models": 1|2}
POST /api/v1/models/{id}/start
POST /api/v1/models/{id}/stop
GET  /api/v1/jobs/{id}
GET  /api/v1/jobs/{id}/logs?lines=500
```

Runtime（直连，不带 Manager token）：

```text
GET  /v1/models
POST /v1/chat/completions
```

### 调试示例

```bash
TOKEN='<manager-token>'
BOARD='<board-ip>'

curl -s -H "Authorization: Bearer $TOKEN" "http://$BOARD:18090/api/v1/models"
curl -s -H "Authorization: Bearer $TOKEN" -X PUT "http://$BOARD:18090/api/v1/config" \
  -H 'Content-Type: application/json' -d '{"max_running_models":2}'
curl -s -H "Authorization: Bearer $TOKEN" -X POST \
  "http://$BOARD:18090/api/v1/models/<model-id>/start" \
  -H 'Content-Type: application/json' -d '{"profile":"default","mtp":false}'
```

## 10. 开发与验证

- 静态文件结构，修改后至少做内联 JS 语法检查：

```bash
python3 - <<'PY'
import re
html = open('index.html', encoding='utf-8').read()
js = re.search(r'<script>(.*)</script>', html, re.S).group(1)
open('/tmp/demo-webui-check.js', 'w', encoding='utf-8').write(js)
PY
node --check /tmp/demo-webui-check.js
```

联调建议：

- 浏览器 DevTools → Network 查看 Manager/runtime 请求与 SSE 流
- 启动失败先看错误框「详细日志」
- CORS 问题检查 Manager `allowed_origins` 与 runtime 端口
- 模型状态异常可用 `GET /api/v1/runtimes`、`GET /api/v1/dashboard` 辅助排查

## 11. 已知限制

- 同一模型不支持并行解码，多请求排队
- 不同模型并行受 `max_running_models` 和板端资源限制
- UI 不探测模型是否支持 MTP
- 对话历史不持久化，刷新即丢失；不按 token 自动裁剪
- 模型列表非独立轮询，外部启停需刷新页面/重新登录或触发模型列表加载
- 默认输出上限固定为模型值或 4096，不提供手动设置
- 不包含模型管理、任务、诊断、工具、设置页
- 不提供 `force` 启动超限模型的入口
- 模型已在运行时，MTP 修改需停止后重新启动；batch 通过模型 profile 配置
