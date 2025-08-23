# Project AIRI 完整本地部署攻略

> 最后更新：2025年8月23日

本攻略将指导您完成 Project AIRI 的完整本地部署，包括所有组件和服务的配置。

## 项目概述

Project AIRI 是一个基于大语言模型的虚拟角色项目，采用现代化的技术栈构建：

- **前端技术栈**：Vue.js 3 + TypeScript + Vite + UnoCSS
- **桌面应用**：Tauri 2 + Rust
- **包管理**：pnpm workspace + turbo
- **数据库**：DuckDB WASM / PostgreSQL (pgvector)
- **AI 集成**：xsAI 框架，支持多种 LLM 提供商
- **服务集成**：Telegram Bot、Discord Bot、Minecraft Agent

## 系统要求

### 基础环境

- **操作系统**：Windows 10+、macOS 10.15+、Linux (Ubuntu 20.04+)
- **Node.js**：23+ (推荐使用最新 LTS 版本)
- **Rust**：1.85.0+ (仅桌面版需要)
- **内存**：至少 8GB RAM (推荐 16GB+)
- **存储**：至少 10GB 可用空间

### 开发工具

- **Git**：版本控制
- **pnpm**：包管理器 (通过 corepack 安装)
- **Docker**：用于数据库服务 (可选)

## 环境准备

### Windows 环境

1. **安装 Visual Studio**
   ```powershell
   # 下载并安装 Visual Studio Community
   # 确保安装 Windows SDK 和 C++ 构建工具
   ```

2. **安装包管理器**
   ```powershell
   # 安装 Scoop
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

   # 安装基础工具
   scoop install git nodejs rustup
   scoop install main/rust-msvc

   # 配置 Rust
   rustup toolchain install stable-x86_64-pc-windows-msvc
   rustup default stable-x86_64-pc-windows-msvc
   ```

3. **启用 pnpm**
   ```powershell
   corepack enable
   corepack prepare pnpm@latest --activate
   ```

### macOS 环境

1. **安装 Homebrew 和基础工具**
   ```bash
   # 安装 Homebrew (如果未安装)
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

   # 安装基础工具
   brew install git node
   ```

2. **启用 pnpm**
   ```bash
   corepack enable
   corepack prepare pnpm@latest --activate
   ```

3. **安装 Rust (桌面版需要)**
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   source ~/.cargo/env
   ```

### Linux 环境

1. **安装 Node.js**
   ```bash
   # Ubuntu/Debian
   curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
   sudo apt-get install -y nodejs

   # 或使用 NodeSource 官方脚本
   ```

2. **安装系统依赖**
   ```bash
   # Ubuntu/Debian
   sudo apt update
   sudo apt install -y \
     git \
     build-essential \
     libssl-dev \
     libglib2.0-dev \
     libgtk-3-dev \
     libjavascriptcoregtk-4.1-dev \
     libwebkit2gtk-4.1-dev
   ```

3. **启用 pnpm**
   ```bash
   corepack enable
   corepack prepare pnpm@latest --activate
   ```

4. **安装 Rust (桌面版需要)**
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   source ~/.cargo/env
   ```

## 项目克隆与初始化

### 1. 克隆项目

```bash
# 克隆主仓库
git clone https://github.com/moeru-ai/airi.git
cd airi

# 或者克隆您的 fork
git clone https://github.com/YOUR_USERNAME/airi.git
cd airi
```

### 2. 安装依赖

```bash
# 启用 corepack (如果未启用)
corepack enable

# 安装 Node.js 依赖
pnpm install

# 安装 Rust 依赖 (桌面版需要)
cargo fetch
```

### 3. 构建基础包

```bash
# 构建所有 packages
pnpm run build:packages
```

## 部署选项

Project AIRI 提供多种部署选项，您可以根据需求选择：

### 选项 1：Web 版本 (浏览器)

最简单的部署方式，适合快速体验和开发。

```bash
# 启动开发服务器
pnpm dev

# 或者明确启动 web 版本
pnpm dev:web
```

访问 `http://localhost:5173` 即可使用。

**生产构建：**
```bash
# 构建 Web 版本
pnpm build:web

# 预览构建结果
cd apps/stage-web
pnpm preview
```

### 选项 2：桌面版本 (Tauri)

提供原生桌面体验，支持系统级功能。

```bash
# 启动桌面版开发服务器
pnpm dev:tamagotchi
```

**生产构建：**
```bash
# 构建桌面应用
pnpm build:tamagotchi

# 构建但不打包 (用于调试)
cd apps/stage-tamagotchi
pnpm build:unpack
```

构建产物位置：
- **Windows**: `apps/stage-tamagotchi/src-tauri/target/release/bundle/nsis/`
- **macOS**: `apps/stage-tamagotchi/src-tauri/target/release/bundle/dmg/`
- **Linux**: `apps/stage-tamagotchi/src-tauri/target/release/bundle/appimage/`

### 选项 3：完整服务栈

包括所有后端服务和机器人集成。

## 服务配置

### Telegram Bot

1. **启动数据库服务**
   ```bash
   cd services/telegram-bot
   docker compose up -d
   ```

2. **配置环境变量**
   ```bash
   # 复制环境变量模板
   cp .env .env.local

   # 编辑配置文件
   nano .env.local
   ```

   需要配置的关键变量：
   ```env
   TELEGRAM_BOT_TOKEN=your_bot_token_here
   DATABASE_URL=postgresql://postgres:123456@localhost:5433/postgres
   OPENAI_API_KEY=your_openai_api_key_here
   # 或其他 LLM 提供商的配置
   ```

3. **数据库迁移**
   ```bash
   pnpm -F @proj-airi/telegram-bot db:generate
   pnpm -F @proj-airi/telegram-bot db:push
   ```

4. **启动服务**
   ```bash
   pnpm -F @proj-airi/telegram-bot start
   ```

### Discord Bot

1. **配置环境变量**
   ```bash
   cd services/discord-bot
   cp .env .env.local
   nano .env.local
   ```

   配置内容：
   ```env
   DISCORD_BOT_TOKEN=your_discord_bot_token
   DISCORD_CLIENT_ID=your_client_id
   OPENAI_API_KEY=your_openai_api_key
   ```

2. **启动服务**
   ```bash
   pnpm -F @proj-airi/discord-bot start
   ```

### Minecraft Agent

1. **准备 Minecraft 服务器**
   - 启动 Minecraft 客户端或服务器
   - 确保服务器允许机器人连接
   - 记录服务器地址和端口

2. **配置环境变量**
   ```bash
   cd services/minecraft
   cp .env .env.local
   nano .env.local
   ```

   配置内容：
   ```env
   MINECRAFT_HOST=localhost
   MINECRAFT_PORT=25565
   MINECRAFT_USERNAME=AIRI_Bot
   OPENAI_API_KEY=your_openai_api_key
   ```

3. **启动服务**
   ```bash
   pnpm -F @proj-airi/minecraft-bot start
   ```

## LLM 提供商配置

Project AIRI 支持多种 LLM 提供商，通过 xsAI 框架统一管理：

### 支持的提供商

- **OpenAI** / **Azure OpenAI**
- **Anthropic Claude**
- **Google Gemini**
- **OpenRouter**
- **本地部署**: Ollama, vLLM, SGLang
- **国内提供商**: DeepSeek, Qwen, 智谱, 月之暗面等

### 配置示例

在相应的 `.env.local` 文件中添加：

```env
# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_BASE_URL=https://api.openai.com/v1

# Anthropic Claude
ANTHROPIC_API_KEY=sk-ant-...

# Google Gemini
GOOGLE_API_KEY=AI...

# OpenRouter
OPENROUTER_API_KEY=sk-or-...

# Ollama (本地)
OLLAMA_BASE_URL=http://localhost:11434

# DeepSeek
DEEPSEEK_API_KEY=sk-...
```

## 文档站点

启动文档开发服务器：

```bash
pnpm dev:docs
```

访问 `http://localhost:5173` 查看文档。

**构建文档：**
```bash
cd docs
pnpm build
```

## 开发工具和脚本

### 有用的开发命令

```bash
# 同时启动所有应用的开发服务器
pnpm dev:apps

# 同时启动所有包的开发服务器
pnpm dev:packages

# 运行类型检查
pnpm typecheck

# 运行代码检查和修复
pnpm lint
pnpm lint:fix

# 运行 Rust 代码检查
pnpm lint:rust

# 运行测试
pnpm test
```

### 推荐的开发工具

安装 `@antfu/ni` 简化命令：

```bash
npm i -g @antfu/ni

# 之后可以使用
ni          # 代替 pnpm install
nr dev      # 代替 pnpm run dev
nr build    # 代替 pnpm run build
```

## 故障排除

### 常见问题

1. **Node.js 版本不兼容**
   ```bash
   # 检查版本
   node --version

   # 升级到 Node.js 23+
   # 使用 nvm 或包管理器升级
   ```

2. **pnpm 安装失败**
   ```bash
   # 清理缓存
   pnpm store prune

   # 重新安装
   rm -rf node_modules
   pnpm install
   ```

3. **Rust 编译错误**
   ```bash
   # 更新 Rust 工具链
   rustup update

   # 清理构建缓存
   cargo clean
   ```

4. **端口冲突**
   - Web 版本默认使用端口 5173
   - 文档站点默认使用端口 5173
   - 确保端口未被占用或修改配置

5. **权限问题 (Linux/macOS)**
   ```bash
   # 确保有执行权限
   chmod +x scripts/*

   # 使用 sudo 安装系统依赖
   sudo apt install ...
   ```

### 性能优化

1. **内存使用优化**
   ```bash
   # 限制 Node.js 内存使用
   export NODE_OPTIONS="--max-old-space-size=4096"
   ```

2. **构建优化**
   ```bash
   # 使用并行构建
   pnpm build --parallel

   # 跳过类型检查加速构建 (开发时)
   pnpm build --skip-typecheck
   ```

## 生产部署注意事项

### 安全配置

1. **环境变量管理**
   - 使用 `.env.local` 存储敏感信息
   - 不要将 API 密钥提交到版本控制
   - 生产环境使用环境变量或密钥管理服务

2. **网络安全**
   - 配置防火墙规则
   - 使用 HTTPS
   - 限制数据库访问

### 监控和日志

1. **应用监控**
   - Telegram Bot 服务包含 Grafana + Prometheus + Tempo 监控栈
   - 启动监控服务：`docker compose --profile monitoring up -d`

2. **日志管理**
   - 应用日志输出到控制台
   - 生产环境建议使用日志聚合服务

## 更新和维护

### 更新依赖

```bash
# 更新所有依赖
pnpm up

# 或使用项目提供的更新脚本
pnpm run up
```

### 版本发布

```bash
# 更新版本号
npx bumpp --no-commit --no-tag

# 手动更新 Cargo.toml 中的版本号
# 然后提交更改
```

## 社区和支持

- **GitHub Issues**: [https://github.com/moeru-ai/airi/issues](https://github.com/moeru-ai/airi/issues)
- **Discord 服务器**: [https://discord.gg/TgQ3Cu2F7A](https://discord.gg/TgQ3Cu2F7A)
- **文档站点**: [https://airi.moeru.ai](https://airi.moeru.ai)
- **贡献指南**: [CONTRIBUTING.md](https://github.com/moeru-ai/airi/blob/main/.github/CONTRIBUTING.md)

## 结语

Project AIRI 是一个复杂的多组件系统，本攻略涵盖了完整的本地部署流程。根据您的需求选择合适的部署选项：

- **快速体验**：选择 Web 版本
- **完整功能**：选择桌面版本
- **服务集成**：配置相应的 Bot 服务

如果在部署过程中遇到问题，请参考故障排除部分或在社区寻求帮助。

---

*本文档将持续更新，以反映项目的最新变化和改进。*
