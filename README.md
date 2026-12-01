# antiBallsheet

原作者：**dphdmn**

- 在线游玩：<https://dphdmn.github.io/antiBallsheet/>
- 原作仓库：<https://github.com/dphdmn/antiBallsheet>

antiBallsheet 是一款反应力小游戏，在旧项目 [ballsheet](https://github.com/dphdmn/ballsheet) 的基础上改进而来。

## 与 ballsheet 的主要区别

- **简单速通**：在最短时间内收集固定数量的球，不使用复杂的压力公式。
- **自定义设置**：可按自己的习惯调整游戏选项。
- **更好的性能**：不再依赖 p5.js，也不再使用 canvas，运行更流畅。
- **干净的界面**：去掉复杂统计、多余控件和局内闪烁数字，保留清晰易读的界面。
- **交互图表**：使用 graph.js 提供更完整的成绩图表。
- **自定义样式**：颜色可自行调整；自定义光标颜色尚未实现，但可以把光标尺寸设为 0，改用系统默认光标。

## 关于 beta

游戏已接近第一个正式版本；正式发布前还需要一套稳定的 PB 历史系统。原作者的目标是：正式版发布后，后续更新不改变游戏核心玩法，旧 PB 在统计、视觉和自定义等改进中保持一致。

## 相关原作

- **ballsheet**：<https://github.com/dphdmn/ballsheet>
  原版反应力项目，antiBallsheet 的前身。

原作仓库未附 LICENSE；使用、再分发或商用前请先确认原作者授权。

## 本地定制改动（2026-12-01）

根目录的 `index.html` 是基于原作单文件入口的本地定制版。所有改动都在这一个文件内完成，玩法逻辑与 localStorage 数据结构未变。

### 视觉优化
- **首页精简**：空状态「最近记录」按内容收高；Hero 区隐去次要标签；宽屏顶栏收紧；普通菜单项提示语弱化。
- **全页面视觉**：说明文字提亮；数据页空状态增加留白；结算空图表加网格底纹；HUD 与模式抽屉的字距 / 光晕微调。
- **系统化优化**：四种模式强调色收敛为 CSS 变量；按钮按下反馈；图标线条风格统一；说明文字行高优化；支持 `prefers-reduced-motion`。

### 主题系统
- 保留原「午夜」深色配色为默认，新增纸张（浅色）、高对比、终端、暮色、暖砂、跟随系统，共七套预设。
- 设置 → 外观顶部可一键切换；切换会写入六个取色器颜色，之后仍可手动微调。
- 新增 `absTheme` 存储键；浅色主题自动调整文字与面板对比度，场地内部仍固定纯黑。
- 中英文案已同步；「跟随系统」会响应操作系统明暗偏好变化。
- 浅色对比度补丁：固定深色底上的 HUD 主页图标、暂停/结算主按钮、反应测试大字改用浅色文字，避免主题压暗 `--accent` 后深字配深底。
- 浅色全面适配：四种模式色新增压暗版 `--mode-*-ink`（原变量保留供场地/按钮背景使用），模式色文字统一改用压暗版；固定深底组件（字号预览、灵敏度结果卡、取色器缩略图）保持浅色文字；数据页弱化文字与主按钮按主题分别校正。

### 设置页内核
- `getSettings()` 改为纯读函数，持久化移到滑杆 input 事件，消除首页每 4.2 秒写盘。
- 全局设置读写加异常兜底：损坏 JSON 不再中断初始化，且会自动写回默认值修复存储。
- BallSheet 参数补齐与滑杆边界 / 步长一致的范围校验，消除存储值、界面显示、游戏运算三方不一致。
- `countGameRuns()` 修正 `GameStats_*` 局数统计（此前这部分恒为 0）。
- 默认值两处定义归一；主题色回退值从单一来源派生。

### 备份与验证
- 备份目录：`backups/`，每轮改动前都有快照；最近一份为 `index-20261201-0853-before-light-full-pass.html`。
- 截图脚本：`_shot/capture.py`（静态页）、`_shot/capture_ingame.py`（游戏内状态）、`_shot/capture_ingame_light.py`、`_shot/capture_light_pages.py`（浅色主题）。
- 行为验证脚本：`_shot/verify_settings.py`（持久化、异常兜底、范围校验、统计、主题色）、`_shot/verify_themes.py`（主题切换与持久化）、`_shot/verify_theme_en.py`（英文文案）、`_shot/verify_theme_home.py`（浅色首页与跟随系统）、`_shot/audit_light_contrast.py`（浅色 HUD/弹窗对比度）、`_shot/audit_all_light.py`（全页面 WCAG 对比度审计，结果写入 `_shot/audit-all-light.json`）、`_shot/verify_real_flow_colors.py`（真实流程下的按钮颜色）。

## v2 玻璃拟态版（独立目录）

`v2/` 是一个**全新视觉的独立站点**，根目录 `index.html` 未做任何改动。

- **玩法零改动**：`v2/index.html` 的全部 JS 与原 HTML 骨架（id / class / data-*）逐字保留，只在 `</head>` 前增加一行 `<link rel="stylesheet" href="glass.css">`。
- **视觉层**：`v2/glass.css` 是纯 CSS 覆盖层，把驾驶舱风格换成玻璃拟态——半透明磨砂面板、柔和光晕、大圆角、细腻描边；场地内部仍保持纯黑（玩法设计）。
- **主题精简**：由七套预设精简为深色 / 浅色两套，英文词条同步为 Dark / Light；主题切换机制、`absTheme` 存储键与取色器联动保持不变。
- **验证**：15 个 script 块语法检查通过；19 个页面 / 状态在浅色主题下的 WCAG 对比度审计归零（仅 Hero 渐变标题为 `background-clip:text` 已知误报）；截图与脚本在 `v2/_shot/`。

### 已知事项
- `gh-pages/index.html` 尚未同步本轮改动。
- 390px 窄屏顶栏按钮显示正常；此前记录的「裁切」是无头截图最小视口造成的伪影，不是页面缺陷。
- 未处理项（需产品决策）：读函数夹带迁移写操作、Schulte 的 trail/spin 存而不读、迁移标记按当前值判断、取色器用带空格的 caption 作存储键。
