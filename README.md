<div align="center">

# MCP Suite

**自托管远程 MCP 网关合集 — 统一 OAuth 2.1、API Key 细粒度权限隔离与浅/深色 Web 控制台**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![MCP Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f766e.svg)](#统一架构)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%2B%20API%20Key-1d4ed8.svg)](#共同安全模型)

[WeKnora MCP](https://github.com/noaul/weknora-mcp) · [WPS MCP](https://github.com/noaul/wps-mcp) · [Cloud Mail MCP](https://github.com/noaul/cloud-mail-mcp)

</div>

---

**MCP Suite** 收录三套面向个人与自托管场景的远程 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 网关。三套网关彼此独立部署、独立维护，但在**认证授权、最小权限隔离、审计日志与管理控制台 UI** 上保持统一设计，可直接接入 ChatGPT 网页版、Claude、Gemini 网页版、Codex CLI、Cursor、LobeHub 及手机端 MCP 客户端。

## 项目总览

| 项目 | 接入服务 | 运行与部署形态 | 认证方式 | 细粒度权限与范围隔离 | 扩展能力 |
|---|---|---|---|---|---|
| **[weknora-mcp](https://github.com/noaul/weknora-mcp)** | 腾讯开源 [WeKnora](https://github.com/Tencent/WeKnora) 知识库 | Node.js / Fastify（独立 sidecar，不改官方镜像） | 内置 OAuth 2.1（授权码 + PKCE）+ Bearer API Key | 按能力授权 / 全权限；全部或指定知识库 allow-list；默认知识库；会话按创建者隔离 | 工具基线校验（上游新增或变更工具默认隐藏） |
| **[wps-mcp](https://github.com/noaul/wps-mcp)** | 个人 WPS / 金山文档云盘（基于官方 `kdocs-cli`） | Python / FastMCP + Docker | 内置 OAuth 2.1（DCR / CIMD / 预创建凭据）+ Bearer API Key / SSE | 按能力授权 / 全权限；**独立的只读目录与可写目录范围**；全局禁删/禁公开分享 | 网页端一键续期 WPS 授权、目录选择器、600+ `kdocs_call` 能力受控开放 |
| **[cloud-mail-mcp](https://github.com/noaul/cloud-mail-mcp)** | [Cloud Mail](https://github.com/noaul/cloud-mail) 自建域名邮箱 | Cloudflare Workers + D1 + KV（无需额外 VPS） | 内置 OAuth 2.1（DCR + PKCE）+ Bearer 令牌 + REST API Key | 读/建/管/发/删/附件独立授权；托管邮箱 / 指定邮箱 / 全部邮箱；每日建箱与发信配额 | 独立 **REST API (`/api/v1`)**、中英文验证码提取（可选 Workers AI）、前缀规则与分组筛选 |

## 统一架构

```mermaid
flowchart LR
  subgraph Clients["AI 与自动化客户端"]
    C1["ChatGPT / Claude / Gemini 网页版<br/>OAuth 2.1 + PKCE"]
    C2["Codex CLI / Cursor / LobeHub<br/>OAuth / Bearer API Key"]
    C3["手机自动化 / 脚本<br/>Bearer / REST API"]
  end

  subgraph Suite["MCP Suite（独立部署 · 统一安全与控制台体系）"]
    G1["weknora-mcp<br/>Node.js · /mcp + /mcp-console"]
    G2["wps-mcp<br/>Python · Docker · /mcp + /admin"]
    G3["cloud-mail-mcp<br/>Cloudflare Workers · /mcp + /api/v1"]
  end

  subgraph Upstream["上游服务（凭据仅留存在服务端）"]
    U1["WeKnora REST & 官方 MCP"]
    U2["kdocs-cli → 金山文档云盘"]
    U3["Cloud Mail Service Binding"]
  end

  C1 --> G1 & G2 & G3
  C2 --> G1 & G2 & G3
  C3 --> G3

  G1 --> U1
  G2 --> U2
  G3 --> U3
```

---

## 各网关介绍与控制台预览

> 以下截图支持 GitHub 浅色 / 深色模式自动切换，均使用示例数据生成。

### 1. [WeKnora MCP](https://github.com/noaul/weknora-mcp) — 知识库 OAuth 2.1 网关

为官方 `tencent-weknora-mcp` 提供独立的远程 OAuth 2.1 授权层与按客户端权限管控：

- **零侵入部署**：以 sidecar 形式运行在官方 WeKnora 之前，不改动官方前端、后端或容器镜像。
- **凭据级隔离**：ChatGPT、Claude、Gemini、API Key 各自按凭据单独管理能力开关（检索、会话、写入、知识库管理、Agent、模型、租户）与知识库 allow-list。
- **安全基线**：上游工具清单或 schema 变更时自动隐藏未审核工具，不影响既有安全工具使用。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/weknora-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/weknora-light.png" />
    <img alt="WeKnora MCP 管理控制台" src="docs/screenshots/weknora-light.png" width="100%" />
  </picture>
</p>

---

### 2. [WPS MCP](https://github.com/noaul/wps-mcp) — 个人 WPS / 金山文档远程网关

将官方 `kdocs-cli` 封装为可部署在自有域名上的远程 MCP 服务，支持文档读取、新建、编辑与受控高级调用：

- **独立读写目录边界**：每个 OAuth 客户端或 API Key 可分别指定可读目录与可写目录，与服务器全局根目录策略取交集。
- **网页端免命令行续期**：在控制台直接发起官方 `kdocs-cli` 浏览器授权并实时查看连接健康状态。
- **可检索审计日志**：记录工具调用方、工具名与关键参数元数据（自动脱敏 token，不落盘文档正文），支持按类型与关键字筛选。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/wps-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/wps-light.png" />
    <img alt="WPS MCP 管理控制台" src="docs/screenshots/wps-light.png" width="100%" />
  </picture>
</p>

---

### 3. [Cloud Mail MCP](https://github.com/noaul/cloud-mail-mcp) — Cloudflare Workers 邮箱 MCP + REST API 网关

基于 Cloudflare Workers、D1 与 KV 构建的无服务器邮箱网关，同时提供 MCP 与通用 REST API 两种接入模式：

- **多后缀建箱与筛选**：支持自定义前缀生成规则、固定开头、邮箱分组以及按创建来源/调用客户端筛选。
- **安全收发信**：支持直接发信与草稿管理、每日建箱/发信配额、5 分钟幂等去重；删除邮箱默认全局关闭。
- **独立 REST API 与验证码提取**：通过 `/api/v1` 面向脚本与手机自动化提供建箱、收信和验证码识别（默认规则提取，可选 Workers AI 补充），密钥级邮箱隔离。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/cloud-mail-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/cloud-mail-light.png" />
    <img alt="Cloud Mail MCP 管理控制台" src="docs/screenshots/cloud-mail-light.png" width="100%" />
  </picture>
</p>

---

## 共同安全模型

三套网关遵循一致的安全基线：

1. **上游密钥不出服务端**：WeKnora Tenant API Key、WPS `kdocs-cli` token 与 Cloud Mail 主账号会话均只保存在服务端，外部 AI 客户端仅持有网关签发的受限 OAuth Token 或 API Key。
2. **默认最小权限**：新创建的凭据默认只读或受限于新建资源范围，写操作、发信与高风险能力需在管理台逐项显式授予。
3. **一次性密钥展示**：API Key 与 Client Secret 仅在创建或轮换时显示一次，服务端只持久化哈希摘要，支持随时停用、轮换或撤销会话。
4. **管理控制台防护**：独立管理员会话（`HttpOnly` + `SameSite=Strict` Cookie）、写接口强校验 CSRF Token、严格 CSP 头与脱敏审计记录。

## 客户端接入速查

| 客户端 | 推荐认证方式 | 通用接入步骤 |
|---|---|---|
| **ChatGPT 网页版** | OAuth 2.1 | 设置 → 应用 / 连接器 → 填各网关 `https://<domain>/mcp`（支持预创建 Client ID/Secret 或 DCR） |
| **Claude 网页 / 桌面** | OAuth 2.1 | 设置 → Connectors → 添加自定义远程 MCP URL，按提示完成网关授权 |
| **Gemini 网页版** | OAuth 2.1 | Connected Apps → Connect to an MCP server → 填写 HTTPS MCP URL 与对应凭据 |
| **Codex CLI** | OAuth / Bearer | `codex mcp add <name> --url https://<domain>/mcp`（配合 OAuth 登录或 `bearer_token_env_var`） |
| **Cursor / LobeHub / 手机端** | Bearer API Key | 在对应控制台签发独立 Key，配置 Streamable HTTP 地址与 `Authorization: Bearer <key>` |

> 详细部署步骤、环境变量与客户端配置请查看各子仓库 README。

## License

[MIT](LICENSE) © 2026 noaul
