# MCP Suite

四个可独立部署的远程 MCP 网关，统一采用与 Mail Hub MCP 一致的悬浮毛玻璃控制台界面（支持浅色/深色模式、8 种主题色与毛玻璃开关）以及 OAuth 2.1 动态注册 + PKCE S256 与按设备独立密钥双轨授权。每套服务有自己的授权和数据范围，可单独接入，也可同时连接到一个 AI 客户端。这个仓库集中维护接入说明、权限对照和界面截图，代码与部署脚本保留在各项目仓库中。

| 网关与安装说明 | 适合的任务 | 运行环境 | 控制台 |
| --- | --- | --- | --- |
| [Mail Hub MCP](https://github.com/noaul/cloud-mail-mcp#readme) | 自建邮箱、Gmail、Foxmail、验证码、格式化邮件 | Workers、D1、KV，可连接两台 DaMail | `/` |
| [WeKnora MCP](https://github.com/noaul/weknora-mcp#readme) | 查知识库、搜索文档、按应用限制访问范围 | Node.js、WeKnora、官方 MCP | `/mcp-console/` |
| [WPS MCP](https://github.com/noaul/wps-mcp#readme) | 搜索个人云盘、读取文档、修改表格 | Docker、Python、官方 kdocs-cli | `/admin` |
| [ImgBed MCP](https://github.com/noaul/imgbed-mcp#readme) | 图片检索、直链、上传下载、标签与移动 | Workers、Node.js 或本机 stdio | `/admin`（Node.js） |

## 首次接入

1. 选一个项目，按对应 README 配置上游服务与 HTTPS。下文的 `mcp.example.org` 代表所选网关的域名。多个网关建议分别使用不同的子域名。
2. 检查服务的健康端点。Mail Hub 使用 `/health`，WPS 和 ImgBed 使用 `/healthz`，WeKnora 可通过控制台查看网关状态。在公网访问 `/mcp` 时，未登录返回 401 是预期行为。
3. 在客户端填写 `https://mcp.example.org/mcp`，传输选 Streamable HTTP。控制台和 MCP 入口使用不同路径。
4. 首次连接只授予读取权限。列出可用工具，检查账号、目录或知识库边界，再按任务增加写入权限。每台设备使用独立授权。

### ChatGPT 网页版

在允许添加自定义 MCP 的工作区中打开应用设置，新建远程连接，选择 OAuth。使用支持动态注册的网关时，留空可选的 Client ID 与 Client Secret。转到网关页面后核对域名、客户端名称与回调地址，再登录授权。只有网关管理员需要配置上游服务。

- 首次接入 Mail Hub 时先登录自建邮箱主账号。自建邮箱与第三方邮箱分开授权。
- WeKnora 使用网关管理员登录。新接入的客户端默认只读指定知识库。
- WPS 需要先在控制台完成金山账号授权。客户端连接时登录 WPS MCP 网关。
- ImgBed 使用 Node.js 或 Docker 部署，先配置 HTTPS 和独立管理员密码。OAuth 默认只读，可按需勾选写权限。小米手机等客户端可在「客户端授权」生成独立 API Key。
- 若工作区不允许添加自定义应用，需由工作区管理员开放对应功能。不要把网关管理员密码、上游 Token 或登录 Cookie 粘贴到对话里。

### 其他客户端

配置了兼容回调地址且支持远程 OAuth 的网关可通过 Codex CLI 接入。将名称和域名替换为实际部署值。

```sh
codex mcp add mail-hub --url https://mcp.example.org/mcp
codex mcp login mail-hub
```

支持自定义请求头的客户端也可以使用专属密钥。将 `Authorization` 设为 `Bearer <网关签发的密钥>`。Mail Hub 的 REST API Key 只能访问 `/api/v1`，不适用于 `/mcp`。

## Mail Hub MCP

自建邮箱可以按域名和前缀批量创建，支持分组、筛选和批量管理。国内、海外的 DaMail 分别保管第三方账号。打开「客户端授权」后可单独选择邮箱、附件、整理和草稿权限。原有客户端不会自动获得第三方邮箱权限。

在「草稿与发件」中可写邮件、按邮箱设置签名、编辑自建草稿，并切换手机和电脑预览。MCP 与 REST 发信共用日常、商务、学术和通知四套模板，可单独设置字体、字号和行距。

自建邮箱可用 `email_draft` 创建以下草稿。在「草稿与发件」检查 HTML 预览和纯文本版本。只有明确要求发出时才调用 `email_compose` 或提交自建邮箱草稿。第三方邮箱提交草稿后进入 DaMail 网页审批。

```json
{
  "action": "create",
  "accountId": 1,
  "to": ["reader@example.org"],
  "subject": "项目进展",
  "heading": "本周计划",
  "template": "business",
  "headingFontSize": 24,
  "bodyFontSize": 18,
  "html": "<p>周三完成<strong>接口联调</strong>。</p>"
}
```

修改自建草稿时，给 `email_draft` 传 `action: "update"`、草稿 ID、最新 `revision` 和需要更改的字段。第三方使用 `external_email_draft`，支持相同的富文本模板。修改第三方草稿的样式时要附上完整正文。详见[排版与签名说明](https://github.com/noaul/cloud-mail-mcp#写信排版与签名)。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/mail-hub-dark.png">
  <img alt="Mail Hub MCP 控制台，示例数据" src="docs/screenshots/mail-hub-light.png">
</picture>

## WeKnora MCP

控制台布局与外观面板已对齐 Mail Hub MCP，可在「客户端授权」中按客户端限制可访问的知识库和工具，同时管理 OAuth 授权与固定 Bearer Token。动态注册支持 PKCE S256 并在网页登录页核对权限后放行，旧应用可继续使用预创建的凭据。检查接入效果时，先要求客户端列出允许访问的知识库，再用一条无敏感信息的查询验证范围。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/weknora-dark.png">
  <img alt="WeKnora MCP 控制台，示例数据" src="docs/screenshots/weknora-light.png">
</picture>

## WPS MCP

控制台布局、外观面板与授权页已对齐 Mail Hub MCP，分别配置可读目录和可写目录，并在「客户端授权」中集中管理 OAuth 2.1 动态注册客户端与按设备签发的静态密钥。建议先用专门的测试文件夹验证读写边界。即使客户端具有写权限，删除与公开分享仍受全局开关限制。容器更新前备份数据目录与环境配置，保留官方 CLI 的登录态。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/wps-dark.png">
  <img alt="WPS MCP 控制台，示例数据" src="docs/screenshots/wps-light.png">
</picture>

## ImgBed MCP

Node.js 和 Docker 版本的管理台与授权确认页已对齐 Mail Hub MCP，支持 OAuth 2.1 动态注册和 PKCE S256。在 `/admin` 复制地址、调整外观或检测图床连接，在「客户端授权」管理 OAuth 授权和各设备的 API Key，在「访问范围」查看可用目录和工具。Workers 版本使用独立 Bearer Key。已有公开列表的上游可显式开启只读模式，原图床的公开范围不变。私有图床应使用专用令牌。首次配置建议仅授予图床的 `list` 和网关的 `read`，再设置目录前缀。用 `imgbed_list` 列出目录，用 `imgbed_link` 生成 Markdown 链接，用 `imgbed_download` 获取图片。上传、标签和移动单独启用。读取本机文件仅支持本机 stdio。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/imgbed-dark.png">
  <img alt="ImgBed MCP 控制台，示例数据" src="docs/screenshots/imgbed-light.png">
</picture>

## 故障排查

| 现象 | 检查位置 |
| --- | --- |
| 客户端没有跳转到登录页 | 核对 HTTPS 地址、OAuth 选项、反代的 `/.well-known/` 路由和授权服务器元数据 |
| 回调失败 | 核对回调地址、发行者和资源 URL，检查反向代理是否保留 Host 与 HTTPS 协议 |
| 能连接但看不到工具 | 检查客户端权限、授权范围、上游连接和客户端缓存，重新获取工具列表 |
| 发信结果为 unknown | 先查看已发送记录，避免自动重试造成重复投递 |
| 应用停用或设备遗失 | 在对应控制台撤销授权或密钥，检查日志并验证旧凭据已失效 |

## License

[MIT](LICENSE)
