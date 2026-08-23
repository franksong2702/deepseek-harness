# Agent Note：可恢复的 profile 组合包启动

状态：提案

[English](2026-08-23-recoverable-profile-bundle-startup.md) | 中文

## 问题

Host 与浏览器目前都把启动判定为 Loader 的全有或全无结果。一个树外组合包若不再适配已安装的 DSH 版本，其 Host row 或 client row 可能拒绝；同一个全局判定随即阻止 Web 应用外壳挂载。用户主动升级 DSH 后，这一问题尤其严重：用户只有在新运行时启动时才发现不兼容，而失败的插件还会连同用于诊断或移除它的设置页和插件管理界面一起阻断。

若把第一方包视为必需、第三方包视为可选，就会编码发布者特权，而不是部署意图。自定义 profile 可能依赖外部身份验证或存储组合包，随附功能也可能被有意移除。因此策略应归 profile 组合所有；它本来就负责选择组合包层及其顺序。

## Proposal

`dsh.profile.bundles` 继续作为唯一的有序层列表。其可选子集 `recoverableBundles` 决定失败处理。显式列表具有最终权威；旧 profile 若省略该字段，由依赖管理的组合包默认 recoverable，安装自有组合包仍为 required。`dsh plugin add` 新安装的树外组合包会加入该子集。组合包不能自行声明 recoverable 或 required。recoverable 名称若不在有序列表中，则属于无效配置，并在配置树启动前明确失败。

Host 启动把每个组合包 patch 层作为根 Include 的一次独立更新来应用。Include 与 Loader 已经以事务方式协调更新。Required 层拒绝会沿用现有 fail-loud 路径并释放根上下文；recoverable 层拒绝则保留前一棵已提交树，记录结构化组合包故障，再继续应用后续层。实时用户 patch 重组只使用已接受的组合包 patch，因此被隔离的层不会在下一次文件变更时被悄悄重试。

已接受组合包插入的 row 会携带由 profile 决定的启动来源信息。Host 的 client module 组合器只把 recoverable 标记投影到 `window.__DSH_BOOT__`；字段缺失仍表示 required。浏览器启动会隔离这些已标记 row 的导入失败、激活失败或依赖等待故障，通过 `AppWebEntry.faults()` 与控制台记录，然后挂载必需的 UI renderer。Required client row 保持现有的全有或全无判定。

这仍然遵守 “everything is a plugin”：应用外壳、Loader、图组合器、UI renderer、功能包与恢复行为仍是插件，或位于插件之上的组合机制。这里区分的不是插件与 core，而是组装该应用的 profile 所选择的 required 与 recoverable 成员。

## 原型证据

Host 测试会挂载一个 required 基础层，尝试一个插件先注册 disposer 再抛错的 recoverable 层，然后挂载后续 required 层。测试验证失败 row 已消失、disposer 已执行、两个 required 服务均保持 active，且故障记录指明组合包。配套测试验证 required 拒绝会释放此前的树。浏览器测试验证 recoverable client apply 失败后仍会调用 `uiRenderer.mount`，而未标记失败仍保留启动页的致命状态。Manifest 与 Node half 测试还会验证 wire 字段及其 Host 到浏览器的投影。

## Acceptance criteria

- Recoverable Host 层拒绝会恢复上一棵树、执行失败插件清理、记录组合包故障，并允许后续 required 层激活。
- Required Host 层拒绝仍然致命，并释放此前激活的全部层。
- Recoverable client row 失败会记录诊断并继续挂载 required UI renderer；未标记 row 失败仍然致命。
- 被拒绝层不会进入实时用户 patch 重组；策略字段缺失时默认 required。

## Risks

逐层启动比一次扁平挂载执行更多 Loader 协调，启动开销与生命周期事件量会随组合包数量增加。存入 Loader options 的 row 来源信息会被通用配置工具看到，因此必须保持可序列化。Recoverable provider 若被 required consumer 依赖，实际上仍不可缺少；此时 consumer 会保持致命，这是正确结果，但可能产生两条诊断。HMR 期间的策略漂移不得在新浏览器图组合前擦除 recoverable 标记。

## 暂缓工作

此原型不定义产品内恢复中心、跨重启持久化、自动兼容性预检或升级回滚。它只标记组合包插入的 row；正式设计还必须定义 recoverable 层修改早先 required 层所引入 row 时的所有权。Client 隔离只作用于一次浏览器启动，不会卸载同一组合包中健康的 Host half。故障 schema 与用户操作应在该字段成为稳定公开 profile 格式前完成设计。

## 考虑过的替代方案

- **捕获每个插件错误并继续：** 否决，因为 required provider 可能让消费者永久等待，并产生具有误导性的半成品应用。
- **让每个插件自行声明可选：** 否决，因为不能让失败包决定当前部署是否依赖它。
- **硬编码官方包为 required：** 否决，因为发布者身份不能表达 profile 意图，也与开放组合矛盾。
- **整棵树挂载后再禁用失败 row：** 否决，因为一个组合包 patch 可能修改多个 row；回滚单位必须是层事务。
