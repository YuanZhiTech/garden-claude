# 🌸 garden-claude

> 给 Claude Code 套上一个漂亮的中文 Web 界面。打开浏览器就能用。

![screenshot](https://agent-garden.com/images/garden-code-01.png)

## 这是什么？

`garden-claude` 是一个轻量的 Web 界面包装器，让 Claude Code 从黑窗口变成浏览器里的对话界面。

**它不是一个独立产品**，它需要配合 Claude Code CLI 使用。底层走的仍然是 Claude Code 的引擎（通过 `@anthropic-ai/claude-agent-sdk` 通信）。

## 快速开始

```bash
# 1. 确保已安装 Node.js 和 Claude Code
npm install -g @anthropic-ai/claude-code

# 2. 下载本项目
git clone https://github.com/YuanZhiTech/garden-claude.git
cd garden-claude

# 3. 安装依赖
npm install

# 4. 配置你的 API Key（支持 Anthropic 或 DeepSeek）
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your-api-key
export ANTHROPIC_MODEL=deepseek-v4-flash

# 5. 启动
node garden-claude.js
```

浏览器打开 `http://localhost:3458` 即可使用。

## 功能

- ✅ 全中文 Web 界面
- ✅ 会话管理（新建、恢复、重命名）
- ✅ Skills 面板（自定义命令）
- ✅ MCP 服务器管理
- ✅ 多模型切换
- ✅ 权限审批界面

## 项目结构

```
garden-claude/
├── garden-claude.js      # 主入口
├── server/               # 后端服务
│   ├── index.js          # HTTP + WebSocket 服务
│   ├── ws-handler.js     # WebSocket 消息处理
│   └── claude-service.js # Claude Code SDK 封装
├── frontend/             # 完整版前端
│   ├── index.html
│   ├── app.js
│   └── style.css
└── frontend-lite/        # 精简版前端（无 Skills/MCP 面板）
```

## 协议

MIT License

---

**完整产品（含一键安装 + 远程协助）：👉 [Agent 花园·Code](https://agent-garden.com/product/)**

**了解 Agent 花园的故事：👉 [agent-garden.com](https://agent-garden.com)**
