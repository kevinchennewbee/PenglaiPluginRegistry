# Penglai Plugin Registry

This is the signed public catalog used by [Penglai](https://github.com/kevinchennewbee/PenglaiAgent). It lets us publish a reviewed DSH plugin without asking every user to download a new desktop installer.

The current catalog is [`plugin-catalog-v1.000005`](https://github.com/kevinchennewbee/PenglaiPluginRegistry/releases/tag/plugin-catalog-v1.000005). It contains one extension: `@penglai/office-reader` 0.1.3 for official DeepSeek Harness 0.1.1-rc.2.

Penglai does not trust this branch as a download channel. The desktop client reads immutable GitHub Releases, verifies the catalog signature, verifies the package signature and SHA-256, then installs the plugin disabled. The user still decides whether to enable it.

## Office Reader 0.1.3

Office Reader extracts bounded text and cell values from DOCX, XLSX and PPTX through the official DSH filesystem service. It is read-only, does not run macros and does not use the network. The declared permission is `workspace.read`.

This small extension is separate from the built-in Penglai Office plugin in desktop 0.5.5. Built-in Penglai Office can create and edit documents. Office Reader is a portable catalog example for people who only want safe extraction.

The old `@penglai/plugin-pilot` package proved the release and rollback machinery in earlier catalog generations. It is no longer listed in the active catalog.

## Trust rules

- Catalog tags use `plugin-catalog-v1.NNNNNN` with a monotonically increasing six-digit sequence.
- A release contains `plugin-catalog-v1.json`, its detached signature, package archives, package signatures and `SHA256SUMS`.
- Every package targets `darwin-arm64`, `darwin-x64`, `win32-x64` or the portable `any` target.
- Clients choose their exact target first and `any` second. They never take the first array entry by accident.
- Remote plugins start with `defaultEnabled: false` and `nativeCode: false`.
- A bad signature, wrong SHA, mutable Release, wrong target or unsafe redirect stops the install.

Signing keys live outside this repository. API keys, tokens, user data and private signing material do not belong here.

<a id="中文"></a>

# 蓬莱插件目录

这是[蓬莱](https://github.com/kevinchennewbee/PenglaiAgent)使用的公开签名插件目录。经过审核的 DSH 插件可以在这里单独发布，用户不需要为了插件列表的变化重新下载桌面客户端。

当前目录是 [`plugin-catalog-v1.000005`](https://github.com/kevinchennewbee/PenglaiPluginRegistry/releases/tag/plugin-catalog-v1.000005)，里面只有一个扩展：适配官方 DeepSeek Harness 0.1.1-rc.2 的 `@penglai/office-reader` 0.1.3。

蓬莱不会把这个分支当成下载源。客户端只读取不可变的 GitHub Release，依次验证目录签名、插件签名和 SHA-256，然后以停用状态安装。要不要启用，仍由用户决定。

## Office Reader 0.1.3

Office Reader 通过官方 DSH 文件服务，从 DOCX、XLSX 和 PPTX 中提取有长度限制的文字与单元格内容。它只读，不执行宏，也不访问网络，声明的权限是 `workspace.read`。

它和 0.5.5 客户端内置的“蓬莱办公”不是一回事。蓬莱办公可以创建和编辑文档；Office Reader 是一个便携、只读的目录扩展示例。

旧的 `@penglai/plugin-pilot` 曾用于验证发布、安装、回滚和离线恢复。它仍留在历史 Release 中，但已经从当前插件中心下架。

## 信任规则

- 目录标签使用 `plugin-catalog-v1.NNNNNN`，六位序号只能递增。
- 每个 Release 都包含目录 JSON、分离签名、插件包、插件签名和 `SHA256SUMS`。
- 插件必须声明 `darwin-arm64`、`darwin-x64`、`win32-x64` 或便携的 `any`。
- 客户端先找当前平台的精确产物，再考虑 `any`，不会误拿数组第一项。
- 远程插件必须以 `defaultEnabled: false`、`nativeCode: false` 发布。
- 签名错误、SHA 不符、Release 可变、平台不匹配或重定向不安全，安装都会停止。

签名私钥放在仓库之外。API Key、Token、用户数据和私钥都不能提交到这里。
