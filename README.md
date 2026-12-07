# ObsidianSnippets

自用 Obsidian CSS 样式片段集合，均提供 **Style Settings** 插件可视化调节接口。

## 片段清单

### 1. `line-width-editor.css`（正文编辑区行宽调节）
- 调节 Obsidian 开启「缩减栏宽」后的正文栏宽参考值（默认 `1000px`）。
- 支持 Style Settings 接口：
  - `custom-line-width`：正文最大行宽（`500px`–`2000px`，默认 `1000px`）
  - `custom-line-width-full`：一键铺满当前编辑窗格（取消固定像素上限）

### 2. `table-typography-and-layout.css`（表格排版与宽屏优化）
- **双层宽度解耦**：渲染区域严格锁定在正文宽度内，表格本体可小于渲染区（紧凑自适应）或按滑块上限超出并在渲染区内横向滚动。
- **独立双向滚动与吸顶表头**：支持开启高度限制并固定首行表头（基于 `border-collapse: separate` 单线网格重建，避免缝隙与透字），同时约束 Live Preview 内置加行/加列按钮不撑出无用滚动条。
- **阅读态与编辑态排版统一**：统一表格内字体、行高、单元格内边距与聚焦外框隐藏。

## 使用方法

1. 将 `.css` 文件放入仓库的 `.obsidian/snippets/` 目录。
2. 在 Obsidian **设置 -> 外观 -> CSS 代码片段** 中启用对应片段。
3. 配合 **Style Settings** 社区插件可视化调节参数。
