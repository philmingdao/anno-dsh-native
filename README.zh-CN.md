![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a> · <a href="README.th.md">ไทย</a>
</p>

# Anno for DeepSeek Harness（原生版）

`@philmingdao/anno-dsh-native` 是 [Anno 主项目](https://github.com/philmingdao/anno)面向 DeepSeek Harness 的独立原生实现。Anno 主仓库负责共享 MCP、宿主无关的 Skill 与跨 Agent 分发；本仓库独立负责 DeepSeek 专用实现、兼容性、版本发布和支持周期。

该插件在 Harness 进程内运行本地审阅服务、磁盘会话存储和六个 `html_review_*` 工具，不经过 MCP 层，不启动子 `npx` 进程，也不需要单独启动服务。

## 使用 DeepSeek Harness 开发

本插件本身通过 DeepSeek Harness 开发与验证。它直接使用 DSH 的 Cordis profile 组合、工具注册表、系统提示扩展、fiber 生命周期和 `agent.followup` 交付机制，而不是把 Harness 当成通用 MCP 客户端。仓库已添加 [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic，可被 DSH 插件发现工具直接检索。

## 主要能力

- 仅监听 `127.0.0.1` 的本地 HTTP 审阅服务
- 永不覆盖源文件；输出采用 `-reviewed.html`、`-reviewed-v2.html` 等版本命名
- 持久化会话默认存储在 `~/.anno/sessions`
- 原生注册六个 `html_review_*` 模型工具
- 审阅提交后通过 `agent.followup` 回到发起会话

## 运行要求

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 或更高版本

## 安装

在 npm scoped package 正式发布前，直接从 GitHub 安装当前仓库：

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

从本地源码安装：

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## 使用

让 Harness 打开或审阅一个 HTML 文件。插件会调用 `html_review_start_session` 并打开本地审阅地址。用户点击“提交给 Agent”后，完整评注会回到原 Agent 会话；Agent 随后领取 handoff、生成并注册经过验证的独立 HTML 文件。

## 架构

```text
DSH profile
  -> @philmingdao/anno-dsh-native
    -> anno-core.js（本地服务与持久化会话）
    -> index.js（DSH 工具、提示词与 agent.followup）
```

## 卸载

```sh
dsh plugin --profile web remove @philmingdao/anno-dsh-native
```

已有的本地审阅会话不会被删除。

## 相关项目

- [Anno](https://github.com/philmingdao/anno)：主项目、共享 MCP 服务、Skill 与其他 Agent 工具集成
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)：本插件所使用的原生 Agent 运行时与插件系统

## 许可证

MIT
