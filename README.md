# 我的项目总览

> 服务器: 阿里云 `43.103.50.34` | 宝塔面板 | Nginx 反向代理

---

## 项目列表

| # | 项目 | 域名 | 技术栈 | 端口 |
|---|------|------|--------|------|
| 1 | AI 图片生成 | - | ComfyUI + SDXL + MCP | 本地 :8188 |
| 2 | 飞书桥接 | - | cc-connect WebSocket | 本地 :9820 |
| 3 | NewAPI 中转站 | api.tongapi.top | Docker + NewAPI + Pay Bridge | :3001 |
| 4 | 自建中转站 | tongapi.top | Next.js 15 + Bun + SQLite | :3000 |
| 5 | CAD 绘图 | - | AutoCAD MCP + Python | 本地 |

---

## 各项目详情

### 飞书桥接
- **仓库**: [Tongtttt/feishu_bot](https://github.com/Tongtttt/feishu_bot)
- **功能**: 飞书 ↔ Claude Code WebSocket 桥接，手机端控制 AI
- **配置**: `~/.cc-connect/config.toml`，Web 管理 `:9820`
- **状态**: 已设 Windows 开机自启 + Claude Code SessionStart 自动检测

### NewAPI 中转站
- **仓库**: [Tongtttt/Tong-pay-bridge](https://github.com/Tongtttt/Tong-pay-bridge) (支付桥接部分)
- **功能**: 
  - Docker 部署 calciumion/new-api，上游接 DeepSeek / 硅基流动
  - 支付宝当面付 → Pay Bridge → NewAPI 充值链路
  - CC Switch 桌面端一键接入
- **修复记录**: thinking 参数剥离 (param_override)，EPay MD5 签名适配

### 自建中转站
- **仓库**: [Tongtttt/Tong-ai-relay](https://github.com/Tongtttt/Tong-ai-relay)
- **功能**: LLM 大模型中转站，兼容 OpenAI API 格式
- **支持模型**: DeepSeek / 智谱 GLM / 通义千问，随机负载均衡
- **管理面板**: `/admin` (API Key 管理、渠道管理、日志、Dashboard)

### CAD 绘图
- **仓库**: [Tongtttt/autocad-mcp](https://github.com/Tongtttt/autocad-mcp)
- **功能**: 通过 MCP 操控 AutoCAD 自动绘图
- **技术**: Python + LISP 通信，GBK 编码适配
- **产出**: 氯乙烯工厂总平面布置图等

---

## 服务器架构

```
用户 → Nginx (43.103.50.34)
       ├─ tongapi.top        → localhost:3000  (自建中转站 Next.js)
       ├─ api.tongapi.top    → localhost:3001  (NewAPI Docker)
       └─ api.tongapi.top/pay/* → localhost:3002  (Pay Bridge Flask)
```

---

## 本地环境

| 组件 | 路径 |
|------|------|
| Node.js | `E:\开源ai\node.js\` |
| Python | `C:\Users\ASUS\AppData\Local\Programs\Python\Python311\` |
| Git | `E:\开源ai\Git\` |
| ComfyUI | `E:\ComfyUI-Project\` |
| 自建中转站源码 | `C:\Users\ASUS\Tong-ai-relay\` |
| Pay Bridge 源码 | `C:\Users\ASUS\Tong-pay-bridge\` |
| CAD 项目 | `C:\Users\ASUS\autocad-mcp\` |

---

*最后更新: 2026-05-25*
