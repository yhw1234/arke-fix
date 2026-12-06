# Arke-fix — 修改说明 / CHANGES

本仓库是 [Arke](https://github.com/Koimsurai/Arke) 的二次修改版。Arke 原作者为
Koimsurai，以 **AGPL-3.0** 许可开源；本修改版保留原 LICENSE，按 AGPL-3.0 同样以
开源方式发布，不构成侵权。

---

## 修改内容（相对上游 Arke v0.11.2）

### 1. 文件操作执行模式：并发 / 队列（需求 1）

**问题**：同时开始多份复制 / 移动 / 删除时，上游一律并发跑所有任务。复制大文件到
同一块机械硬盘时并发会来回寻道，整体反而更慢。

**修改**：新增一个用户可选的执行模式设置。

- 新增枚举 `OpQueueMode`（`settings.rs`）：
  - `Concurrent`（默认）—— 任务并排跑，互不等待；
  - `Queue` —— 同一块物理硬盘上的任务一个接一个跑，不同硬盘仍并排。
- `explorer/ops.rs` 的 `serialize` 字段改为从 `settings.op_queue_mode` 读取，
  而不是写死「同盘才串行」。
- 设置页「文件」卡片（`settings_panel/files.rs`）加了一个三选一 / 二选一的选择器，
  标题与说明走 i18n（`op_queue_mode` / `op_queue_mode_desc` /
  `op_queue_concurrent` / `op_queue_queue` 键，中英文都已补齐）。
- 反序列化走 `lenient::op_queue_mode`，老配置文件里没有这一项也不报错，回落默认。

改动文件：
- `crates/app/src/settings.rs`
- `crates/app/src/explorer/ops.rs`
- `crates/app/src/workspace/settings_panel/files.rs`
- `crates/app/locales/app.yml`（i18n）

### 2. 收藏夹位置：侧边栏 / 顶部横排（需求 2）

**问题**：上游收藏夹固定在左侧边栏。想快速切换文件夹时，侧边栏磁贴需要鼠标
移动到最左侧，路径较长。

**修改**：新增一个收藏夹显示位置设置，可把收藏铺到窗口顶部横排。

- 新增枚举 `FavoritesPosition`（`settings.rs`）：
  - `Sidebar`（默认）—— 跟上游一样在左侧边栏；
  - `Top` —— 在窗口顶部画一条横排磁贴行。
- `workspace/render.rs` 新增 `render_favorites_top_bar(...)`：在 `Top` 模式下，
  于标签栏上方画出横排收藏磁贴；每个磁贴显示图标 + 名称，点击打开该文件夹，
  当前路径高亮（signal 色），带 tooltip，横向可滚动，左缩进避开侧边栏宽度。
- `workspace/sidebar/favorites.rs` 的 `render_pins` 在 `Top` 模式下不再在侧边栏
  重复画磁贴（避免两处同时出现）。
- 设置页「外观」卡片（`settings_panel/appearance.rs`）加了位置选择器，
  侧边栏选项计数从 5 增到 6；i18n 补了 `favorites_position` 等键。
- 反序列化走 `lenient::favorites_position`，老配置兼容。

改动文件：
- `crates/app/src/settings.rs`
- `crates/app/src/workspace/render.rs`
- `crates/app/src/workspace/sidebar/favorites.rs`
- `crates/app/src/workspace/settings_panel/appearance.rs`
- `crates/app/locales/app.yml`（i18n）

> 顶部横排是**轻量实现**：图标 + 名称 + 点击打开 + 当前高亮 + tooltip。侧边栏磁贴
> 的拖拽重排、拖放钉住、glide 高亮等高级交互在顶部横排暂未实现。

---

## 构建方法

```bash
# 工具链：Rust stable (x86_64-pc-windows-msvc)
# 首次编译需联网拉依赖；依赖已在 Cargo.lock 固定
cargo build --release -p arke-app --bin arke
```

产物：`target/release/arke.exe`（约 48 MB，静态 CRT，无需 VC++ 运行库）。

## 与上游同步

上游地址：`https://github.com/Koimsurai/Arke`
（上游的 CI workflow 文件已从本仓库跟踪中移除，原因见下。）

## 许可

- 上游 Arke：AGPL-3.0（原作者 Koimsurai）
- 本修改版：同样 AGPL-3.0，保留原 LICENSE 文件
