```markdown
# MiniApp CDP MCP

微信小程序远程调试 MCP 服务器，让 AI 编码助手能够通过 Chrome DevTools Protocol (CDP) 调试和分析运行中的微信小程序（支持微信开发者工具或本地开启调试端口的客户端）中的 JavaScript 代码。

## 功能特点

- **多目标调试**: 支持在 `AppService`（逻辑层）和 `WebView`（渲染层）目标之间无缝切换
- **网络调试**: 捕获、监控和过滤小程序发起的 XHR/Fetch 请求
- **断点调试**: 设置/移除代码断点和 XHR 断点，支持在构建后的代码中定位执行位置
- **执行控制**: 暂停/恢复执行，单步调试（over/into/out）并返回源码上下文
- **脚本检查**: 列出所有加载的 JS 脚本，搜索代码，获取/导出源码
- **运行时检查**: 在断点处求值表达式，检查调用栈和作用域变量
- **WebSocket 调试**: 监控 WebSocket 连接和消息流

## 系统要求

- [Python](https://www.python.org/) 3.11 或更新版本
- [uv](https://docs.astral.sh/uv/)（Python 包和环境管理器）
- 运行中的微信开发者工具（开启调试端口）或已开启远程调试端口的小程序客户端

## 前置准备 1：开启小程序调试端口

使用本 MCP 前，需确保小程序运行时已开启 CDP 远程调试端口（通常为 `62000` 端口）。

## 前置准备 2：安装 uv

**macOS / Linux:**
```bash
curl -LsSf [https://astral.sh/uv/install.sh](https://astral.sh/uv/install.sh) | sh
```

**Windows:**
```powershell
powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"
```

## 快速开始（uvx 零安装）

在 AI 助手的 MCP 配置文件中添加：

```json
{
  "mcpServers": {
    "miniapp-cdp": {
      "command": "uvx",
      "args": ["--from", "miniapp-cdp", "miniapp-cdp-mcp"]
    }
  }
}
```

### Cursor 配置方式

进入 `Cursor Settings` -> `Features` -> `MCP` -> `Add new MCP server`：
- **Type**: `command`
- **Name**: `miniapp-cdp`
- **Command**: `uvx --from miniapp-cdp miniapp-cdp-mcp`

## 本地安装（可选）

```bash
git clone [https://github.com/yourusername/miniapp-cdp-py.git](https://github.com/yourusername/miniapp-cdp-py.git)
cd miniapp-cdp-py
uv sync
```

然后在 MCP 配置中使用本地运行方式：

```json
{
  "mcpServers": {
    "miniapp-cdp": {
      "command": "uv",
      "args": ["run", "run_mcp_server.py"],
      "cwd": "/你的路径/miniapp-cdp-py"
    }
  }
}
```

## 工具列表

### 目标与上下文管理

| 工具 | 描述 |
| :--- | :--- |
| `list_targets` | 列出调试器中所有可用的目标（AppService 线程、WebView 线程等） |
| `switch_target` | 切换 CDP 连接到不同的目标线程 |

### 网络与 WebSocket

| 工具 | 描述 |
| :--- | :--- |
| `list_network_requests` | 列出小程序网络请求（支持分页），或获取单条详情 |
| `get_request_initiator` | 获取发起网络请求的 JavaScript 调用栈 |
| `get_response_body` | 获取网络请求的完整响应体 |
| `get_websocket_messages` | 列出 WebSocket 连接或获取消息详情 |

### 脚本检查

| 工具 | 描述 |
| :--- | :--- |
| `list_scripts` | 列出当前页面加载的所有 JavaScript 脚本 |
| `get_script_source` | 获取脚本源码片段，支持行范围或字符偏移 |
| `save_script_source` | 保存脚本源码到本地文件以便离线查看 |
| `search_in_sources` | 在所有脚本中搜索字符串或正则表达式 |

### 断点与执行控制

| 工具 | 描述 |
| :--- | :--- |
| `set_breakpoint_on_text` | 通过搜索代码文本自动设置断点 |
| `break_on_xhr` | 按 URL 模式设置 XHR/Fetch 断点 |
| `remove_breakpoints` | 移除指定的断点，或通过 `clear_all=True` 清空断点 |
| `list_breakpoints` | 列出所有活动断点 |
| `get_paused_info` | 获取暂停状态、调用栈和作用域变量 |
| `resume_execution` | 恢复代码执行 |
| `step` | 单步调试（over/into/out），返回位置和源码上下文 |

### 表达式求值

| 工具 | 描述 |
| :--- | :--- |
| `evaluate_script` | 在当前上下文中执行 JavaScript 表达式 |

## 许可证

MIT License
```
