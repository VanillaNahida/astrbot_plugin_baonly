# 更新日志

本插件全部版本的更新记录，格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。历史版本已折叠，点击版本号即可展开查看。

## v2.1.3 - 2026-12-04

### 新增

- 新增配置项 `detail_render_base64`（默认开启）：渲染详情卡片前先把远程图片下载并内嵌为 base64，避免渲染后端因网络或反爬导致图片加载失败

## v2.1.2 - 2026-11-14

### 新增

- 新增独立指令 `/蔚蓝档案ONLY`，发送与 `/baonly help` 相同的帮助图片，渲染失败时自动回退文本输出
- 帮助卡片与 README 命令列表同步补充该指令

<details>
<summary>v2.1.1 - 2026-10-16</summary>

### 新增

- 新增 `/baonly help` 命令，将使用方法渲染为命令表格图片发送，渲染失败时回退文本
- 新增配置项 `detail_render_retry`，可设置详情渲染重试次数，`auto` 模式下失败自动回退
- 新增测试用配置项 `disable_group_push`，开启后仅向私聊推送活动变更

### 变更

- 插件重构为 `modules/` 分包结构，拆分 API、卡片、推送、订阅、渲染、截图、LLM 工具等模块
- 所有接口端点迁移至 `www.baonly.cn`，并新增统一的标准时间格式化工具
- 统一截图与详情卡片的页脚版本信息展示
- 大部分指令增加成员权限限制，订阅相关指令保留管理员权限
- 推送逻辑改为仅处理 WebSocket 下发的活动变更，并采用 Git Diff 风格更新文案
- 卡片模板、样式与脚本资源迁移至 `data/` 目录，重做帮助与详情卡片视觉

### 修复

- 修复截图留白、页脚版本展示不一致等问题
- 调整活动备注的换行格式

</details>

<details>
<summary>v2.1.0 - 2026-09-21</summary>

### 新增

- 新增 `/baonly status` 命令，查看推送连接状态（连接时长 / API Key 有效性 / 最近推送）
- 新增展会详情卡片图片渲染，支持 `detail_image_enabled`、`detail_render_mode` 配置
- 新增 `baonly_event_image` LLM 工具，可按活动 ID 生成并发送详情卡片图片
- 查询支持大区（region）、运营标记、距离排序等多维参数
- 活动列表每页最大条数提升至 500
- 导出更多活动查询参数与详情字段
- 订阅与推送支持多平台实例 ID 作为会话标识前缀，新增本地缓存对比增量推送

### 变更

- `/baonly detail` 支持按标题 / 主办方 / 城市 / 场馆等关键词检索，并默认发送图文详情
- 推送内容显示活动运营标记

### 修复

- 修复订阅去重逻辑，优化订阅与取消订阅流程

</details>

<details>
<summary>v2.0.0 - 2026-09-16</summary>

### 新增

- 新增基于 WebSocket 的活动变更订阅推送能力
- 新增 WebUI 订阅管理页面，以及 `/baonly sub`、`/baonly unsub`、`/baonly list` 指令
- 注册展会查询、详情查询等 LLM 工具
- 支持自定义 User-Agent、HTTP 代理等运行配置

### 变更

- 全面迁移至 `beta.baonly.cn`
- 重构 API 调用逻辑，完善命令行与 LLM 工具支持

</details>

<details>
<summary>v1.0.1 - 2026-09-15</summary>

### 变更

- 更新插件元数据版本号至 v1.0.1

</details>

<details>
<summary>v1.0.0 - 2026-09-15</summary>

### 新增

- 首次发布
- `/bao` 与 `/baonly page` 指令，使用 Playwright 截图 Baonly 网页活动列表，支持指定每页数量（4 / 6 / 10 / 20 / 23 / 50）
- 支持配置 User-Agent、HTTP 代理认证与截图前额外等待时间
- 注册 `baonly_query` LLM 工具，支持按活动状态、城市等条件查询展会

</details>
