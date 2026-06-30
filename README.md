---
tags:
  - 开源项目
  - 原创
  - Github
---

# AI 聊天助手 (AI Chat Assistant)

> 🧠 让 Obsidian 变身 AI 知识库对话助手 —— 基于 RAG 的智能问答，深度融合你的笔记内容。
![简单图床 - EasyImage](https://imagesync.yinp.site/i/2026/06/30/788143899_505a4f4f5dd443488f758864e6e3fb26.png)
[![Version](https://img.shields.io/badge/version-0.0.3-blue)](manifest.json)
[![Obsidian](https://img.shields.io/badge/Obsidian-%3E%3D0.15.0-7C3AED)](manifest.json)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## 📖 简介

**AI 聊天助手** 是一款 Obsidian 插件，在 Obsidian 内部提供一个完整的 AI 对话面板。它不仅支持与 AI 进行对话，更内置了 **RAG（检索增强生成）** 引擎，能够自动索引你的整个知识库（Vault），让 AI 的回答基于你的笔记内容，而非凭空生成。

无论是查询笔记中的知识点、总结某个文件夹下的内容、还是按标签检索相关笔记并提问，都只需在输入框中使用 `@` 即可完成。

---

## ✨ 功能特性

### 🤖 AI 对话
- 在 Obsidian 侧边栏中直接与 AI 对话，无需切换应用
- 支持 **流式输出**（Streaming），回答逐字呈现，体验流畅
- 兼容所有 OpenAI 接口格式的 API（OpenAI / 中转站 / 本地模型等）

### 🔍 RAG 知识库检索
- 自动对 Vault 中所有 Markdown 笔记建立 **向量索引**
- 启用语义搜索后，AI 回答会基于知识库中最相关的内容片段
- 可配置分块大小（Chunk Size）和返回数量（Top-K）
- 独立配置嵌入模型，与对话模型解耦

### 🏷️ @ 提及系统（@ Mentions）
在输入框中输入 `@` 即可精准引用特定上下文：

| 提及类型 | 格式 | 说明 |
|---------|------|------|
| `@笔记` | 输入笔记名 | 引用某个笔记的完整/部分内容 |
| `@文件夹` | 输入文件夹路径 | 引用整个文件夹下的所有笔记 |
| `@标签` | 输入标签名 | 引用带有特定标签的笔记集合 |
| `@知识库` | 输入关键词 | 全文语义搜索 |
| `@网页` | 输入搜索词 | 网页搜索（需额外配置） |

![简单图床 - EasyImage](https://imagesync.yinp.site/i/2026/06/30/ScreenShot_2026-06-30_144241_132.png)

### 🔄 模型切换
- 自动从 API 获取可用模型列表
- 通过下拉菜单自由切换对话模型
- 支持搜索/筛选模型名称

![简单图床 - EasyImage](https://imagesync.yinp.site/i/2026/06/30/ScreenShot_2026-06-30_144354_625.png)

### ⚡ 智能索引
- 插件启动后 **自动构建索引**
- 笔记 **修改 / 删除 / 创建** 时自动增量更新（5 秒防抖）
- 提供手动「重建知识库索引」命令

![简单图床 - EasyImage](https://imagesync.yinp.site/i/2026/06/30/ScreenShot_2026-06-30_144430_539.png)

---

## 📦 安装

### 前置要求
- Obsidian ≥ **0.15.0**

### 手动安装

1. 下载本仓库的 [最新 Release](https://github.com/your-username/obsidian-ai-chat/releases)
2. 解压后得到 `main.js`、`manifest.json`、`styles.css` 三个文件
3. 放入 Obsidian Vault 的插件目录：
   ```
   {你的Vault}/.obsidian/plugins/ai-chat/
   ```
4. 重启 Obsidian，在「设置 → 社区插件」中启用 **AI 聊天助手**

### 从源码构建

```bash
git clone https://github.com/xiaonanhai9855/obsidian-ai-chat.git
cd obsidian-ai-chat
npm install
npm run build
```

---

## ⚙️ 配置说明

打开 Obsidian「设置 → AI 聊天助手」，进行如下配置：

### 基础配置（对话模型）

| 配置项            | 说明           | 示例值                         |
| -------------- | ------------ | --------------------------- |
| `API Key`      | 对话模型的 API 密钥 | `sk-xxxxxxxx`               |
| `API Base URL` | API 端点地址     | `https://api.openai.com/v1` |
| `对话模型`         | 使用的模型名称      | `gpt-4o-mini`               |
| `Temperature`  | 生成随机性（0~2）   | `0.7`                       |
| `Max Tokens`   | 最大输出长度       | `2048`                      |

### 知识库配置（RAG 嵌入模型）

| 配置项            | 说明                        | 示例值                          |
| -------------- | ------------------------- | ---------------------------- |
| `嵌入模型 API Key` | 嵌入模型的 API 密钥（留空则复用对话 Key） | `sk-xxxxxxxx`                |
| `嵌入模型 API URL` | 嵌入 API 端点（留空则复用对话 URL）    | `https://api.openai.com/v1   |
| `嵌入模型`         | 嵌入模型名称                    | `Qwen/Qwen3-VL-Embedding-8B` |
| `启用语义搜索`       | 开启 RAG 检索增强               | `true`                       |
| `分块大小`         | 笔记分块字符数                   | `1000`                       |
| `Top-K`        | 返回最相关的片段数                 | `5`                          |

### 推荐配置方案

- **高质量 RAG**：对话模型用 `gpt-4o` / `claude`，嵌入模型用 `text-embedding-3-large`
- **免费 RAG**：对话模型用 `Qwen` / `DeepSeek`，嵌入模型用 `Qwen/Qwen3-VL-Embedding-8B`（SiliconFlow 提供免费额度）
- **纯对话（不建索引）**：关闭「启用语义搜索」即可

---

## 🧭 使用指南

### 打开聊天面板

- **方法一**：点击左侧 Ribbon 栏的 💬 图标
- **方法二**：使用命令面板（`Ctrl+P` / `Cmd+P`），搜索「打开 AI 聊天面板」

### 基础对话

直接在输入框中输入问题，按 `Enter` 或点击发送按钮，AI 将以流式方式逐字回复。

### @ 提及详解

#### 1. 引用笔记 — `@笔记`
```
@人工智能发展史 请总结这篇文章的核心要点
```
插件会搜索名为「人工智能发展史」的笔记，将其内容作为上下文发送给 AI。

#### 2. 引用文件夹 — `@文件夹`
```
@工作项目 我上周做了哪些事情？
```
插件会列出该文件夹下的所有笔记，并读取内容作为上下文。

#### 3. 引用标签 — `@标签`
```
@todo 我还有哪些待办事项没有完成？
```
列出所有带有 `#todo` 标签的笔记，并提取内容供 AI 分析。

#### 4. 搜索知识库 — `@知识库`
```
@项目复盘 总结项目中遇到的主要问题
```
对整个 Vault 进行语义搜索，找到与「项目复盘」最相关的内容。

#### 5. 网页搜索 — `@网页`
```
@最新 Obsidian 插件开发
```
（需额外配置搜索引擎 API）

### 切换模型

1. 点击聊天面板标题栏右侧的模型下拉按钮
2. 在弹出面板中可**搜索/筛选**模型
3. 点击目标模型即可切换

### 重建索引

如果觉得检索结果不够准确，可以手动重建：
- 打开命令面板（`Ctrl+P`），搜索「重建知识库索引」

---

## 🏗️ 项目架构

```
AI-chat/
├── manifest.json      # 插件元数据
├── data.json          # 用户配置（不纳入版本控制）
├── styles.css         # UI 样式表
└── main.js            # 插件主逻辑
```

### 核心模块

| 模块 | 功能 |
|------|------|
| **ChatView** | 聊天面板 UI，负责消息渲染、输入交互、@ 弹出菜单等 |
| **VaultIndexer** | 知识库索引器，读取所有 Markdown 文件并建立向量索引 |
| **RAGPipeline** | RAG 管道，接收查询 → 向量化 → 相似度搜索 → 返回 Top-K 片段 |
| **ContextBuilder** | 上下文构建器，解析 @ 提及 → 收集相关内容 → 组装 Prompt |
| **API 层** | 封装 `streamChat`、`testApiConnection`、`fetchModelList`、`getEmbedding` 等 |
| **SettingsTab** | Obsidian 设置面板，提供完整的可视化配置界面 |

### 数据流

```
用户输入（含 @ 提及）
    │
    ▼
ContextBuilder 解析 @ 引用
    │
    ├── @知识库 ──► RAGPipeline ──► VaultIndexer ──► 返回相关片段
    ├── @笔记   ──► 读取笔记内容
    ├── @文件夹 ──► 读取文件夹下笔记
    ├── @标签   ──► 按标签查找笔记
    └── @网页   ──► 外部搜索（可选）
    │
    ▼
组装 System Prompt + 上下文 + 用户问题
    │
    ▼
streamChat → 流式输出 AI 回复
```

---

## 🔧 开发

### 技术栈
- **TypeScript / JavaScript** — 插件主体
- **Obsidian API** — 插件框架
- **CSS** — 聊天 UI 样式
- **OpenAI 兼容 API** — AI 对话 & 嵌入模型

### 本地开发

```bash
# 克隆仓库
git clone https://github.com/xiaonanhai9855/obsidian-ai-chat.git
cd obsidian-ai-chat

# 安装依赖
npm install

# 开发模式（监听文件变化自动构建）
npm run dev

# 生产构建
npm run build
```

构建产物 `main.js` 和 `styles.css` 会自动输出到项目根目录，可直接复制到 Obsidian 插件目录进行调试。

### 本地调试

将本项目目录软链接或复制到测试 Vault 的插件目录下：

```
{测试Vault}/.obsidian/plugins/ai-chat/
```

重启 Obsidian 后，在「设置 → 社区插件」中启用即可。

---

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源，欢迎贡献代码和提交 Issue。

---

## 🙏 致谢

- [Obsidian](https://obsidian.md/) — 强大的知识管理平台
- Obsidian 社区 — 插件开发文档与技术支持

---

## ☎️ 联系

- GitHub Issues: [提交问题](https://github.com/your-username/obsidian-ai-chat/issues)
- 欢迎提 PR、Star ⭐、Fork 🍴

---

<p align="center">
  <sub>Made with ❤️ for the Obsidian community</sub>
</p>
