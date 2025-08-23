# Minecraft Agent 完整部署攻略

> 最后更新：2025年8月24日

本攻略将详细指导您完成 Project AIRI Minecraft Agent 的完整部署，从环境准备到实际运行，让您的 AI 机器人在 Minecraft 世界中智能互动。

## 📋 项目概述

AIRI Minecraft Agent 是一个基于大语言模型的智能 Minecraft 机器人，具备以下核心能力：

- 🗣️ **自然语言理解**：理解玩家的自然语言指令
- 🏃‍♂️ **智能导航**：先进的寻路和导航系统
- 🛠️ **世界交互**：破坏和放置方块，物品管理
- 🎯 **战斗能力**：PvP 和 PvE 战斗系统
- 🔄 **自动重连**：断线自动重连机制
- 📦 **库存管理**：智能物品管理
- 🤝 **玩家互动**：跟随玩家，响应指令
- 🌍 **世界探索**：地图探索和记忆

## 🎯 系统要求

### 基础环境要求

- **操作系统**：Windows 10+、macOS 10.15+、Linux (Ubuntu 20.04+)
- **Node.js**：23+ (必须，推荐使用最新 LTS 版本)
- **内存**：至少 4GB RAM (推荐 8GB+)
- **存储**：至少 2GB 可用空间
- **网络**：稳定的互联网连接 (用于 LLM API 调用)

### Minecraft 环境要求

- **Minecraft 服务器**：1.20+ 版本
- **服务器类型**：支持原版、Forge、Fabric、Paper 等
- **网络访问**：机器人需要能够连接到 Minecraft 服务器
- **权限**：确保机器人账号有基本的游戏权限

### LLM 服务要求

- **API 密钥**：OpenAI、Claude、Gemini 等任一 LLM 提供商的 API 密钥
- **网络访问**：能够访问 LLM API 服务
- **配额**：确保 API 有足够的调用配额

## 🚀 快速开始

### 第一步：环境准备

#### 1. 安装 Node.js

**Windows (使用 Scoop):**
```powershell
# 安装 Scoop (如果未安装)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

# 安装 Node.js
scoop install nodejs
```

**macOS (使用 Homebrew):**
```bash
# 安装 Homebrew (如果未安装)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 安装 Node.js
brew install node
```

**Linux (Ubuntu/Debian):**
```bash
# 使用 NodeSource 官方源
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
```

#### 2. 启用 pnpm

```bash
# 启用 corepack
corepack enable

# 准备 pnpm
corepack prepare pnpm@latest --activate

# 验证安装
pnpm --version
```

### 第二步：获取项目代码

#### 1. 克隆项目

```bash
# 克隆主仓库
git clone https://github.com/moeru-ai/airi.git
cd airi

# 或者克隆您的 fork
git clone https://github.com/YOUR_USERNAME/airi.git
cd airi
```

#### 2. 安装依赖

```bash
# 安装项目依赖
pnpm install

# 构建必要的包
pnpm run build:packages
```

### 第三步：配置 Minecraft Agent

#### 1. 进入 Minecraft 服务目录

```bash
cd services/minecraft
```

#### 2. 创建环境配置文件

```bash
# 创建环境配置文件
touch .env.local
```

#### 3. 配置环境变量

编辑 `.env.local` 文件，添加以下配置：

```env
# === LLM 配置 ===
# OpenAI 配置 (推荐)
OPENAI_API_KEY=sk-your-openai-api-key-here
OPENAI_API_BASEURL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o
OPENAI_REASONING_MODEL=o1-mini

# 或者使用其他 LLM 提供商
# ANTHROPIC_API_KEY=sk-ant-your-claude-key-here
# GOOGLE_API_KEY=your-gemini-key-here

# === Minecraft 服务器配置 ===
BOT_USERNAME=AIRI_Bot
BOT_HOSTNAME=localhost
BOT_PORT=25565
BOT_PASSWORD=
BOT_VERSION=1.20

# === AIRI 服务器配置 ===
AIRI_WS_BASEURL=ws://localhost:6121/ws
AIRI_CLIENT_NAME=minecraft-bot
```

### 第四步：启动 AIRI 服务器 (可选)

如果您想要完整的 AIRI 生态系统集成，需要启动 AIRI 服务器：

#### 1. 启动服务器运行时

```bash
# 在项目根目录
cd packages/server-runtime

# 启动开发服务器
pnpm dev

# 或者启动生产服务器
pnpm start
```

服务器将在 `ws://localhost:6121/ws` 启动 WebSocket 服务。

#### 2. 验证服务器状态

```bash
# 检查服务器是否正常运行
curl -I http://localhost:6121
```

### 第五步：准备 Minecraft 环境

#### 1. 启动 Minecraft 服务器

确保您有一个运行中的 Minecraft 服务器：

**本地测试服务器：**
```bash
# 下载 Minecraft 服务器 JAR 文件
wget https://piston-data.mojang.com/v1/objects/[hash]/server.jar

# 启动服务器
java -Xmx2G -Xms1G -jar server.jar nogui
```

**或者使用现有服务器：**
- 确保服务器版本为 1.20+
- 记录服务器 IP 地址和端口
- 确保机器人账号有连接权限

#### 2. 配置服务器设置

在 `server.properties` 中确保以下设置：

```properties
# 允许机器人连接
online-mode=false  # 如果使用离线模式
white-list=false   # 或者将机器人添加到白名单
```

### 第六步：启动 Minecraft Agent

#### 1. 启动开发模式

```bash
# 在 services/minecraft 目录下
pnpm dev
```

#### 2. 启动生产模式

```bash
# 在 services/minecraft 目录下
pnpm start
```

#### 3. 验证连接状态

查看控制台输出，确认：
- ✅ 环境变量加载成功
- ✅ LLM 服务连接正常
- ✅ AIRI 服务器连接成功 (如果启用)
- ✅ Minecraft 服务器连接成功
- ✅ 机器人成功进入游戏世界

## 🎮 使用指南

### 基础命令

机器人连接成功后，您可以在 Minecraft 聊天中使用以下命令：

#### 系统命令 (以 # 开头)

```
#help     - 显示帮助信息
#follow   - 让机器人跟随您
#stop     - 停止当前动作
#come     - 让机器人来到您的位置
#status   - 查看机器人状态
```

#### 自然语言指令

您也可以直接使用自然语言与机器人交流：

```
"帮我建造一个房子"
"去找一些钻石"
"帮我打这些怪物"
"收集附近的木头"
"跟我来"
"在这里等我"
```

### 高级功能

#### 1. 建造任务

```
"建造一个 5x5 的房子"
"用石头建一堵墙"
"挖一个地下室"
```

#### 2. 资源收集

```
"收集 64 个木头"
"挖一些铁矿"
"找到钻石"
"收集食物"
```

#### 3. 战斗协助

```
"保护我"
"攻击那个怪物"
"帮我清理这个区域"
```

#### 4. 探索任务

```
"探索这个洞穴"
"找到村庄"
"寻找遗迹"
```

## ⚙️ 高级配置

### LLM 提供商配置

#### OpenAI 配置

```env
OPENAI_API_KEY=sk-your-key-here
OPENAI_API_BASEURL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o
OPENAI_REASONING_MODEL=o1-mini
```

#### Anthropic Claude 配置

```env
ANTHROPIC_API_KEY=sk-ant-your-key-here
ANTHROPIC_MODEL=claude-3-5-sonnet-20241022
```

#### Google Gemini 配置

```env
GOOGLE_API_KEY=your-gemini-key-here
GOOGLE_MODEL=gemini-1.5-pro
```

#### 本地 LLM (Ollama) 配置

```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b
```

### 机器人行为配置

您可以通过修改配置文件来调整机器人行为：

#### 1. 编辑配置文件

```bash
# 编辑机器人配置
nano src/composables/config.ts
```

#### 2. 自定义机器人属性

```typescript
// 在 defaultConfig 中修改
const defaultConfig: Config = {
  bot: {
    username: 'YourBotName', // 机器人用户名
    host: 'your-server.com', // 服务器地址
    port: 25565, // 服务器端口
    password: 'server-password', // 服务器密码 (如果需要)
    version: '1.20.1', // Minecraft 版本
  },
  // ... 其他配置
}
```

### 性能优化配置

#### 1. 内存优化

```bash
# 设置 Node.js 内存限制
export NODE_OPTIONS="--max-old-space-size=4096"
```

#### 2. 网络优化

```env
# 在 .env.local 中添加
BOT_CONNECT_TIMEOUT=30000
BOT_RECONNECT_INTERVAL=5000
```

## 🔧 故障排除

### 常见问题及解决方案

#### 1. 连接问题

**问题：机器人无法连接到 Minecraft 服务器**

```bash
# 检查网络连接
ping your-minecraft-server.com

# 检查端口是否开放
telnet your-minecraft-server.com 25565

# 验证服务器版本兼容性
# 确保 BOT_VERSION 与服务器版本匹配
```

**解决方案：**
- 检查服务器地址和端口是否正确
- 确认服务器允许机器人连接
- 检查防火墙设置
- 验证 Minecraft 版本兼容性

#### 2. LLM API 问题

**问题：LLM API 调用失败**

```bash
# 测试 API 连接
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"gpt-3.5-turbo","messages":[{"role":"user","content":"test"}]}' \
     https://api.openai.com/v1/chat/completions
```

**解决方案：**
- 检查 API 密钥是否正确
- 确认 API 配额是否充足
- 检查网络是否能访问 LLM 服务
- 验证 API 基础 URL 是否正确

#### 3. 依赖问题

**问题：Node.js 依赖安装失败**

```bash
# 清理缓存
pnpm store prune
rm -rf node_modules

# 重新安装
pnpm install
```

**解决方案：**
- 确保 Node.js 版本为 23+
- 清理 pnpm 缓存
- 检查网络连接
- 使用 `--shamefully-hoist` 标志

#### 4. 权限问题

**问题：机器人在游戏中无法执行某些操作**

**解决方案：**
- 检查服务器权限设置
- 确认机器人不在受限区域
- 验证服务器插件配置
- 检查游戏模式设置

### 调试模式

#### 1. 启用详细日志

```bash
# 启用调试模式
DEBUG=* pnpm dev
```

#### 2. 查看特定模块日志

```bash
# 只查看机器人相关日志
DEBUG=bot:* pnpm dev

# 查看 LLM 相关日志
DEBUG=llm:* pnpm dev
```

#### 3. 保存日志到文件

```bash
# 将日志保存到文件
pnpm dev 2>&1 | tee minecraft-bot.log
```

## 📊 监控和维护

### 性能监控

#### 1. 系统资源监控

```bash
# 监控 CPU 和内存使用
top -p $(pgrep -f "minecraft")

# 监控网络连接
netstat -an | grep :25565
```

#### 2. 应用日志监控

```bash
# 实时查看日志
tail -f minecraft-bot.log

# 搜索错误日志
grep -i error minecraft-bot.log
```

### 定期维护

#### 1. 更新依赖

```bash
# 更新项目依赖
pnpm up

# 检查过时的依赖
pnpm outdated
```

#### 2. 清理缓存

```bash
# 清理 pnpm 缓存
pnpm store prune

# 清理构建缓存
rm -rf dist/ .turbo/
```

## 🚀 生产部署

### Docker 部署 (推荐)

#### 1. 创建 Dockerfile

```dockerfile
FROM node:23-alpine

WORKDIR /app

# 启用 corepack
RUN corepack enable

# 复制项目文件
COPY package.json pnpm-lock.yaml ./
COPY services/minecraft ./services/minecraft

# 安装依赖
RUN pnpm install --frozen-lockfile

# 构建应用
RUN pnpm build

# 启动应用
CMD ["pnpm", "start"]
```

#### 2. 创建 docker-compose.yml

```yaml
version: '3.8'

services:
  minecraft-bot:
    build: .
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - BOT_USERNAME=${BOT_USERNAME}
      - BOT_HOSTNAME=${BOT_HOSTNAME}
      - BOT_PORT=${BOT_PORT}
    restart: unless-stopped
    networks:
      - minecraft-network

networks:
  minecraft-network:
    driver: bridge
```

#### 3. 部署

```bash
# 构建并启动
docker-compose up -d

# 查看日志
docker-compose logs -f minecraft-bot
```

### 系统服务部署

#### 1. 创建 systemd 服务文件

```bash
sudo nano /etc/systemd/system/minecraft-bot.service
```

```ini
[Unit]
Description=AIRI Minecraft Bot
After=network.target

[Service]
Type=simple
User=minecraft-bot
WorkingDirectory=/opt/airi/services/minecraft
Environment=NODE_ENV=production
ExecStart=/usr/bin/pnpm start
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

#### 2. 启用服务

```bash
# 重载 systemd 配置
sudo systemctl daemon-reload

# 启用服务
sudo systemctl enable minecraft-bot

# 启动服务
sudo systemctl start minecraft-bot

# 查看状态
sudo systemctl status minecraft-bot
```

### 反向代理配置 (可选)

如果需要通过域名访问 AIRI 服务器：

#### Nginx 配置

```nginx
upstream airi_backend {
    server localhost:6121;
}

server {
    listen 80;
    server_name your-domain.com;

    location /ws {
        proxy_pass http://airi_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 🔐 安全最佳实践

### 1. API 密钥管理

```bash
# 使用环境变量而不是硬编码
export OPENAI_API_KEY="your-key-here"

# 或使用密钥管理服务
# AWS Secrets Manager, Azure Key Vault, etc.
```

### 2. 网络安全

```bash
# 限制网络访问
iptables -A INPUT -p tcp --dport 25565 -s trusted-ip -j ACCEPT
iptables -A INPUT -p tcp --dport 25565 -j DROP
```

### 3. 用户权限

```bash
# 创建专用用户
sudo useradd -r -s /bin/false minecraft-bot

# 设置文件权限
sudo chown -R minecraft-bot:minecraft-bot /opt/airi
sudo chmod 600 .env.local
```

## 📈 扩展和定制

### 自定义技能开发

#### 1. 创建新技能

```typescript
// src/skills/custom/my-skill.ts
import { BaseSkill } from '../base'

export class MyCustomSkill extends BaseSkill {
  name = 'my-custom-skill'
  description = '我的自定义技能'

  async execute(params: any) {
    // 实现您的自定义逻辑
    this.bot.chat('执行自定义技能')
  }
}
```

#### 2. 注册技能

```typescript
// src/skills/index.ts
import { MyCustomSkill } from './custom/my-skill'

export const skills = [
  // ... 现有技能
  MyCustomSkill,
]
```

### 插件开发

#### 1. 创建插件

```typescript
// src/plugins/my-plugin.ts
import { MineflayerPlugin } from '../libs/mineflayer'

export const MyPlugin: MineflayerPlugin = (bot) => {
  bot.on('chat', (username, message) => {
    if (message.includes('hello')) {
      bot.chat(`Hello ${username}!`)
    }
  })
}
```

#### 2. 加载插件

```typescript
// src/main.ts
import { MyPlugin } from './plugins/my-plugin'

const { bot } = await initBot({
  plugins: [
    // ... 现有插件
    wrapPlugin(MyPlugin),
  ],
})
```

## 🤝 社区和支持

### 获取帮助

- **GitHub Issues**: [https://github.com/moeru-ai/airi/issues](https://github.com/moeru-ai/airi/issues)
- **Discord 服务器**: [https://discord.gg/TgQ3Cu2F7A](https://discord.gg/TgQ3Cu2F7A)
- **文档站点**: [https://airi.moeru.ai](https://airi.moeru.ai)

### 贡献代码

1. Fork 项目仓库
2. 创建功能分支
3. 提交您的更改
4. 创建 Pull Request

### 报告问题

提交 Issue 时请包含：
- 操作系统和版本
- Node.js 版本
- 错误日志
- 复现步骤

## 📚 相关资源

### 官方文档

- [Project AIRI 主页](https://airi.moeru.ai)
- [完整部署攻略](./local-deployment.md)
- [API 文档](https://github.com/moeru-ai/airi/tree/main/docs)

### 技术参考

- [Mineflayer 文档](https://github.com/PrismarineJS/mineflayer)
- [Minecraft 协议文档](https://wiki.vg/Protocol)
- [OpenAI API 文档](https://platform.openai.com/docs)

### 社区项目

- [Mindcraft](https://github.com/kolbytn/mindcraft) - 类似的 Minecraft AI 项目
- [Mineflayer 插件](https://github.com/PrismarineJS/mineflayer/blob/master/docs/api.md#plugins)

## 🎉 结语

恭喜您成功部署了 AIRI Minecraft Agent！现在您拥有了一个智能的 Minecraft 伙伴，它可以：

- 理解您的自然语言指令
- 在游戏世界中自主行动
- 协助您完成各种任务
- 与您进行智能对话

随着您对系统的深入了解，您可以：
- 自定义机器人行为
- 开发新的技能和插件
- 集成更多 AI 服务
- 参与社区贡献

享受与您的 AI 伙伴在 Minecraft 世界中的冒险吧！

---

*本文档会持续更新，以反映项目的最新发展和改进。如果您发现任何问题或有改进建议，欢迎提交 Issue 或 Pull Request。*
