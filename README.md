# Undermind client identity for lyq2004

本仓库只公开 Undermind OAuth 客户端身份说明，不包含账号登录凭据、论文、研究资料或本地认证缓存。它不是 Undermind 官方客户端，也不提供免费或免登录的文献服务。

## 目的

通过官方支持的 Client ID Metadata Document（CIMD）方式识别应用，不需邮件人工登记。公开身份 URL 本身不授予账号访问权限，每个用户仍须在 Undermind 浏览器登录并授权。

## 文件

- [undermind-client.json](undermind-client.json)：应用身份、OAuth 回调与协议字段。
- [.nojekyll](.nojekyll)：让 GitHub Pages 原样提供静态文件。
- [.gitignore](.gitignore)：只允许本仓库明确的公开文件被正常加入 Git。

## 部署

将仓库保持公开。在 GitHub 仓库 Settings → Pages 中选择 Deploy from a branch，分支 main，目录 / (root)，保存并等待部署完成。

预期公开 URL：

~~~text
https://lyq2004.github.io/undermind-client/undermind-client.json
~~~

必须直接返回 JSON，不能要求登录、不能是 GitHub HTML 预览页。JSON 中 client_id 应与这个最终 URL 精确一致。如果账号已有自定义 Pages 域名且请求发生重定向，需按最终实际托管 URL 同步修改身份与本机配置。

本仓库创建/推送成功不等于 Pages 已部署，也不等于 Undermind 账号已连接。

## 本机 skill 配置

本仓库只负责公开身份；可执行 skill 框架需已安装到本机。Windows CMD 示例：

~~~bat
set "UM=%USERPROFILE%\.agents\skills\undermind-research\undermind.cmd"
"%UM%" configure --client-id "https://lyq2004.github.io/undermind-client/undermind-client.json" --port 3334
"%UM%" login --open
"%UM%" status
"%UM%" list-tools
~~~

login 时保持终端开启，在浏览器中自行登录并授权。不要将密码、authorization code、access token 或 refresh token 发给 AI 或提交到 GitHub。

status 的 authenticated=true 只表示本地保存过 token；list-tools 真正返回官方工具列表，才证明账号与服务连通。首次连接只做只读验收，不启动搜索或上传。

## 后续使用

在 DSH 中要求：使用 undermind-research skill，先检查连接，再围绕指定问题检索；仅普通检索，不启动深度搜索，不上传或修改云端资料。

本地框架默认关闭研究/深度搜索/写入类别；这些操作需按用户任务明确授权。复制本仓库或 skill 不会复制用户授权。授权失效时由用户重新运行 login --open。

## 安全与限制

- 公共文件中的 localhost 回调是浏览器返回本机的地址，不是对外开放的账号服务。
- 不发布 token、cookie、密码、客户端秘密或本地状态文件。
- 不冒用 codex/cursor 等其他应用的预登记身份。
- 公开身份已托管、OAuth 已登录、真实工具已返回，三个状态应分开验收。
- 独立 API key / service account 不是 Undermind MCP 的当前访问模式。

官方依据：[MCP integration reference](https://www.undermind.ai/mcp/reference)、[OAuth discovery](https://api.undermind.ai/.well-known/oauth-authorization-server)。
