# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.1.5`**（`versionCode = 38`）
- **构建包体**：`25,907,034` 字节（**`24.71 MB`**，R8 压缩与资源裁剪构建；签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-14`
- **APK 校验（SHA-256）**：`4c4b58e891c25c030fcbae17584628dd5670c2b724341faa4a3bd96e431a70ee`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.1.5 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.1.5)
  - GitHub 直链：[LumiIris-v2.1.5.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.5/LumiIris-v2.1.5.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.5/LumiIris-v2.1.5.apk)

## v2.1.5 测试版核心更新（画板长按拖拽互换/插队 + 全四版一键排好）

1. **画板长按拖拽快速调序（全 4 套工作台布局通用）**：
   - **零冲突手势**：普通单指滑动=拖画布、双指=缩放、点选后轻拖=单颗坐标毫米微调、**长按任意眼珠 0.3 秒震动浮起=进入拖拽调序**（浮起缩略图在指尖上方 `54dp`，不遮挡视线）。
   - **中心互换 + 边缘插队双判定**：落到目标眼珠中心显示高亮双环与 `⇄` 徽标（对调两者）；偏左/右或上/下边缘显示荧光插队光柱 `┃ / ━`（顺移插入），顶部悬浮胶囊实时显示动作提示，松手立即生效并同步记入撤销/重做、展示色卡与批量出图顺序。
   - **同组调款式 / 跨组调分组分区**：同组内拖动调换该组内两款顺序（若与「同色系自动归组」冲突会自动解除该组色系锁定以确保所见即所得）；跨组拖动直接互换/插队整个分组分区。
   - **放大自动平移 + 多页边缘悬停翻页**：画布放大时靠近屏幕边缘自动 60fps 平滑平移；多页排版时靠近最左/最右边缘悬停 `0.55s` 自动翻页并支持跨页互换/插队。
2. **全四套工作台布局 1 键「排好」直达与顶部栏单行精调**：
   - 在 **方案 A（极简画布优先）** 与 **方案 C（暗房精密仪）** 顶部栏「导出」左侧补回「排好」按钮，并精调窄屏间距与 `maxLines = 1 / softWrap = false` 杜绝文字换行，连同经典原版与方案 B，四套方案全部支持 1 键一键排好。
3. **包含全部 `v2.1.3` PC `v1.3.6` 1:1 功能对齐能力**：
   - 极速批量多尺寸出图、多组左右分栏、独立组权重、6 方位分区文字标签、Photoshop 双三次锐化缩放、2400 DPI 上限、外环虹膜同色系自动归组、智能导出命名、内嵌 ICC 解析、可移植 `.lumiiris` 工程包与 6 套自定义强调色板。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「设置」**（旧版名为「风格与推送」）页
2. 切换到 **「测试版通道」** 或填入 `https://github.com/SuRanHF/lumiiris-test-releases`
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.1.5` 测试版 APK
