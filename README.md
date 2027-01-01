# CSV Lens · 表格透视

把 CSV / TSV 文件打开成表格的 Mira 插件（分类：`data`）：排序、搜索、**透视表**、**按列条件筛选**、列统计、图表（可导出 PNG）、编辑与保存版本。

## 三步使用

1. 安装：在 Mira 插件市场搜「表格透视 / CSV Lens」，或「从 Git 添加」填 `vfnanou/csv-lens`，或「从本地文件夹添加」选这个目录
2. 打开：在 Mira 里打开任意 `.csv` / `.tsv` 文件，查看器选「表格与图表」（文件标签页里可编辑，资料库里只读）
3. 使用：顶部切换 **数据 / 透视 / 图表 / 统计**；右上角「筛选」加条件，所有页签一起生效；透视表和表格都能一键「→ 输入框」交给智能体

## 功能

- **透视表（新）**：行按 1–2 列分组，可再按一列拆分成多列；值支持求和 / 计数 / 平均 / 最小 / 最大 / 去重计数（最多 3 个）；自动小计与总计；点表头排序；双击数字直接查看那一格的明细行；复制为 Markdown / TSV（粘贴到 Excel），或「→ 输入框」；20 万行也是瞬间出结果
- **条件筛选（新）**：每列可加 =、≠、包含、不包含、>、≥、<、≤、介于、为空 / 不为空、属于 / 不属于列表（从该列的值里勾选，带出现次数和搜索）；多个条件「满足全部 / 任一」；以标签（chip）显示，点开即改；同时作用于表格、透视、图表、统计与复制 / 导出；按文件名记住，下次打开自动恢复。数字按大小、日期（2026-01-31、2026/1/31、2026年1月31日）按先后比较
- **图表导出 PNG（新）**：「导出 ▾」复制为图片（直接粘贴到聊天 / 文档）、在编辑查看器里保存为 CSV 旁边的新 PNG 文件、下载 PNG，或复制图表数据（TSV）；图片带标题和筛选说明，跟随亮 / 暗主题
- **表格视图**：点列头排序（升序 / 降序 / 取消）、全文搜索过滤、行号列与表头固定；大表分页渲染，滚到底自动续载
- **键盘操作**：点选单元格后用方向键 / Tab / PageUp / PageDown / Home / End 移动，`Ctrl+C` 复制单元格（选中行号则复制整行），`/` 跳到搜索，`Esc` 取消选择；状态栏显示当前单元格的完整内容
- **列**：「列 ▾」里勾选显示 / 隐藏列；编辑模式下还能直接改列名、加列、删列
- **复制 / 导出（⋯ 菜单）**：把当前视图（按搜索、排序和显示的列）复制为 TSV（可直接粘贴到 Excel）、CSV 或 Markdown；编辑模式下可「导出当前视图为新文件」
- **右键菜单**：复制单元格 / 整行、筛选「等于 / 不等于 / ≥ / ≤ 此值」、搜索此值；列头右键可筛选此列、排序、按此列透视、隐藏；编辑模式下编辑、在上方 / 下方插入行、删除行
- **图表**：横向柱状图、折线图、环形图；按分类列统计行数，或对数值列求和 / 平均 / 最大 / 最小；有筛选或搜索时只统计匹配的行，悬停显示数值；颜色跟随 Mira 亮 / 暗主题
- **列统计**：每列类型、已填 / 空 / 唯一值、最小 / 最大 / 合计 / 平均 / 中位、高频值 Top 3；点列名回到表格并按它排序
- **编辑（`edit` 查看器）**：双击或 `Enter` / `F2` 编辑单元格（`Alt+Enter` 换行），直接打字即覆盖，`Delete` 清空；加行、插入行、删行；`Ctrl+Z` / `Ctrl+Y` 撤销重做；「保存」或 `Ctrl+S` 写回原文件（带 `baseHash` 冲突保护），「另存副本」写到同一文件夹的新文件
- **Markdown → 输入框**：把当前视图（最多 200 行、只含显示的列，附上筛选说明）转成 Markdown 表格，追加到会话输入框（不自动发送）
- **零外部依赖**：不联网、不跑本机程序，只申请 `artifact:read` + `artifact:write`

## 权限

| 权限 | 用途 |
|---|---|
| `artifact:read` | 读取打开的 CSV / TSV 文件 |
| `artifact:write` | 仅在 `edit` 查看器里、你点按钮时：保存版本、另存副本、导出当前视图、把图表保存为旁边的新 PNG 文件 |

筛选条件和透视布局存在本插件的个人存储（`space.storage`，`user` 范围，不需要权限），按文件名记住最近 80 个文件；不上传、不联网。

## 兼容

- 自动识别分隔符（`,` `;` Tab `|`，按前几十行哪种分得最整齐来判断），`.tsv` 固定用 Tab
- 处理带引号字段、`""` 转义、字段内换行、CRLF / LF / CR、UTF-8 BOM；保存时保留 BOM、换行符风格和文件末尾是否有换行
- 编码：UTF-8、UTF-16（带 BOM），以及 Excel 在中文 Windows 上常存的 GBK / GB18030；保存时按原编码写回（GBK 放不下的字符会改存为 UTF-8 带 BOM，并提示）
- 跟随 Mira 主题（亮 / 暗）与界面语言（中文 / English），窄宽度下工具栏自动换行
- 文件 ≤ 4 MB 走一次 `artifact.text()`；更大时并行分块读取（显示进度，上限 16 MB）。超过 16 MB 只载入前 16 MB 的完整行，此时编辑自动关闭，避免保存时截掉后面的数据
- 只在 `edit` 查看器且有写权限时提供编辑；Library 等 `view` 场景只读

## 更新 0.3.0

- **新增 透视表**：1–2 级行分组 + 可选按列拆分，求和 / 计数 / 平均 / 最小 / 最大 / 去重计数（最多 3 个值），小计与总计，表头排序，双击数字看明细，复制为 Markdown / TSV，「→ 输入框」；布局按文件名记住
- **新增 条件筛选**：按列加条件（= ≠ 包含 不包含 > ≥ < ≤ 介于 为空 不为空 属于列表 不属于列表），「满足全部 / 任一」，chips 显示、点开可改；作用于表格、透视、图表、统计和复制 / 导出；按文件名存进个人存储，下次打开自动恢复（列改名 / 删除时提示）
- **新增 图表导出 PNG**：复制为图片、编辑查看器里保存为 CSV 旁的新文件（先 `writeBegin` 再生成，重名自动换名）、下载 PNG、复制图表数据
- **改进**：右键「筛选：等于 / 不等于此值」替代原「按此值筛选」（搜索此值仍在）；列头右键菜单；首次打开的图表 / 透视默认选更合适的分组列和金额类数值列；筛选中新加的行不会被隐藏
- `engines` 设为 `>=0.0.931`；权限不变

## 更新 0.2.0

- **修复**：保存时先 `writeBegin` 再生成文件（大表也不会让点击过期）；点击过期（`needs_gesture`）时提示「再点一次保存」并给出按钮
- **修复**：冲突处理——保存冲突或有未保存改动时磁盘文件被改，横幅提供「仍然覆盖 / 另存副本 / 重新载入」；自己保存触发的变化不再误报；外部改动且没有未保存改动时自动重载并保留排序、搜索和滚动位置
- **修复**：编辑含换行的单元格不再丢换行（改用多行输入框，CRLF 单元格保持 CRLF）；正在编辑时也能直接点「保存」
- **修复**：分块读取按实际返回字节推进，避免短读导致数据错位；超过 16 MB 截断时只读，防止覆盖丢数据
- **修复**：GBK / UTF-16 文件不再乱码；分隔符识别更稳（不被正文里的逗号带偏）；`fillComposer` 失败时如实提示
- **暗色模式**：图表配色改用 Mira 注入的 `--viz-series-*`（亮 / 暗各有一套），环形图底环与坐标轴改由 CSS 着色；不再覆盖 Mira 设定的 `color-scheme`
- **新增**：单元格键盘导航与复制、右键菜单、撤销 / 重做、插入 / 删除行、列的显示隐藏与改名 / 增删、复制为 TSV / CSV / Markdown、导出当前视图为新文件、状态栏、搜索 / 图表 / 统计联动
- **界面**：统一按钮高度与悬停 / 焦点样式、空状态与载入进度、已改单元格标记、窄屏布局
- **性能**：更快的解析器、搜索文本缓存与输入防抖、统计按需计算、大表排序预取数值

## 安装 / 本地试用

```sh
P="C:/Users/<you>/.mirasim/bin/mirasim-publish"
$P plugin check <this dir>      # 校验清单 + 打包页面
$P plugin dev <this dir>        # 挂载到本机运行中的 Mira（改文件 0.3s 热重载）
$P plugin dev --off             # 卸载
$P plugin pack <this dir>       # 生成 dist-plugin/，在 Mira 里「从本地文件夹添加」
```

挂载后打开任意 `.csv` / `.tsv` 文件即可看到表格视图。

## English

CSV Lens opens `*.csv` / `*.tsv` files as a real table: sort, search, **pivot tables** (1–2 row levels, optional column split, sum / count / average / min / max / distinct, subtotals and totals, copy as Markdown / TSV, send to the composer), **column condition filters** (chips, AND / OR, remembered per file name, applied to table, pivot, charts and stats), column stats, charts with **PNG export** (copy, save next to the CSV, download), cell / row / column editing with undo, and versioned saves. No network; permissions `artifact:read` + `artifact:write` only.

**0.3.0**: pivot tables, condition filters, chart PNG export, header context menu, smarter default chart / pivot columns; `engines >=0.0.931`.

## 结构

```
plugin.json              # 清单：viewers(view/edit) + perms
pro.mira/ui/viewer.html  # 全部界面（单文件、无外部依赖、无 CDN）
pro.mira/assets/         # icon.png / cover.png
```

## 上架 Mira 插件市场

公开 GitHub 仓库（`plugin.json` 在仓库根）+ 仓库 topic `mira-plugin` + 与 `plugin.json` 中 `version` 一致的 tag，然后：

```sh
$P plugin submit
$P plugin status
```
