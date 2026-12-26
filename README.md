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
