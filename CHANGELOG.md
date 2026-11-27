# Changelog

本文件格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.1.3] - 2026-11-27

按独立可访问性审查的复核意见，修掉 v1.1.2 中「看似补上、实际不生效」的三处：

- **toast 播报不可靠**：原实现每次都新建空 live-region 节点后立即写文本、且超时 `remove()`
  节点，辅助技术常把它当作区域初始内容而不播报。改为**常驻一个空 `role=status` 节点**，
  首次写入延后一帧（等 AT 注册完成），超时只清空文本 / 隐藏、绝不移除节点。
- **「正在删除…」状态同理**：把 `busy && <div role=status>` 改成常驻节点、仅内容随 busy 变化
  （CSS 用 `:empty{display:none}` 消掉空闲时的空白）。
- **关闭后焦点丢失**：触发元素（侧边栏菜单项）在删除成功后往往已被卸载，捕获到的
  `activeElement` 常是 `body` → 焦点丢在 body。卸载时改判 `isConnected`，失效则回退到仍在
  文档中的稳定容器。
- **删除中焦点无主**：`busy` 会把「取消 / 删除」按钮置为 disabled，焦点可能落到 body。
  新增 effect 在 busy 变化时把焦点移到仍可聚焦的 `×` 或对话框容器；Tab 焦点陷阱改用
  `items.indexOf(active) === -1` 判定（不再用 `contains`，避免把 `tabIndex=-1` 的容器当合法焦点）。

## [1.1.2] - 2026-11-27

### 修复

- 补齐确认对话框的**键盘与焦点可访问性**（`aria-modal` 之前只是声明，Tab 会跑到背景）：
  - 打开时把焦点移入对话框，默认落在「取消」按钮上，避免回车误触删除；
  - `Tab` / `Shift+Tab` 在对话框内可聚焦元素之间循环（焦点陷阱），焦点意外跑到背景时自动拉回；
  - `Escape` 关闭时 `preventDefault` + `stopPropagation`，不再连带触发宿主快捷键；删除进行中（`busy`）忽略 Escape；
  - 关闭 / 卸载时把焦点还给打开对话框前聚焦的元素（该元素可能已被卸载，已做保护）。
- toast 补 `role="status"` / `aria-live="polite"` / `aria-atomic="true"`，屏幕阅读器现在会播报删除结果。

## [1.1.1] - 2026-11-27

主题修复维护分支（基于上游 [Sakurasign/dsh-session-delete](https://github.com/Sakurasign/dsh-session-delete) v1.1.0）。

### 修复

- 修复界面**不随系统 / DSH 深色·浅色模式切换**的问题。原实现使用了并不存在的主题 token
  `--dsw-alias-bg-page`、`--dsw-alias-line-regular`，并在 `var()` 里写了硬编码浅色回退值
  （`#fff`、`#1f1f1f`、`rgba(0,0,0,.06)` 等）；token 缺失时回退到写死的浅色，深色模式下
  对话框、遮罩、分隔线、按钮、toast 仍是一片浅色。
- 全部颜色改用宿主真实存在、且在 `:root` / `body[data-ds-dark-theme]` 两套定义里自动换值的
  `--dsw-alias-*` token：`bg-layer-1`、`bg-mask-1`、`bg-mask-2`、`bg-overlay`、`border-l2/l3/l4`、
  `interactive-bg-hover`、`interactive-bg-hover-danger`、`label-primary/secondary/on-color`、
  `state-error-primary/secondary`、`toast-label`。
- 去掉所有 `var(token, #hardcoded)` 形式的硬编码回退，避免出现"token 改名就退化成固定色"。
- toast 改用宿主配套的 `--dsw-alias-toast-bg` + `--dsw-alias-toast-label`；原 `--dsw-alias-bg-overlay`
  在浅色下是浅灰，配白字对比度仅约 1.18:1、几乎不可读。
- 危险按钮 hover 不再用实心红底 + 白字（约 3.29:1，低于 WCAG AA），改为保持半透明红底 +
  红字、仅用 `--dsw-alias-state-error-secondary` 描边强化悬停层次。
- 对话框加 `border-l2` 描边（深色下与宿主浮层一致）；`position:relative` 在 CSS 与内联双重声明，
  确保关闭按钮的绝对定位锚定正确。

## [1.1.0] - 2026-11-04

首个公开发布版本。

### 新增

- 会话行菜单「删除会话」：确认后彻底删除该会话（含全部子智能体会话）的日志目录、投影缓存与工作区记账。
- 会话行右键菜单：捕获阶段拦截 `contextmenu`，转发为一次对行尾省略号按钮的点击，复用宿主原生菜单。
- 删除当前会话后自动跳转：在主视图原工作区新开空会话，聊天框不再挂在已删记录上。
- 附带 CLI（`bin/dsh-session-delete.js`）：默认预演，`--apply` 才动手，动手前备份 `workspace.json`。
- HTTP 路由鉴权：仅接受 POST，且仅接受同源或回环请求。
- 46 项单测，覆盖路径编码、删除流水线、HTTP 闸门与 CLI。
- `npm run check`：语法检查 + 清单自检 + 隐私/密钥扫描。

### 设计取舍

- **零外部依赖。** 宿主侧只碰 Cordis 服务对象，不 import 官方 npm 包，因此 profile 解析不到官方 `node_modules` 时依然可用。
- **软取服务。** `sessionPersistence`、`sessions`、`agents`、`workspaceRegistry` 取不到就跳过对应步骤，不让整条路由挂掉。
- **不碰附件仓库。** `attachments/` 是内容寻址存储，同一份附件可能被别的会话引用。
- **只清空目录。** 删除后仅回收变空的项目目录，还有内容的目录一律不动。

[1.1.0]: https://github.com/DreamStars168/dsh-session-delete/releases/tag/v1.1.0
