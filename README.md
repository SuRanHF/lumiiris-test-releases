# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.1.6`**（`versionCode = 39`）
- **构建包体**：`25,907,034` 字节（**`24.71 MB`**，R8 压缩与资源裁剪构建；签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-14`
- **APK 校验（SHA-256）**：`43e4b83e470c62469186d47e4d2d4922cec15822110c7e578516a6b8e80c521b`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.1.6 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.1.6)
  - GitHub 直链：[LumiIris-v2.1.6.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.6/LumiIris-v2.1.6.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.6/LumiIris-v2.1.6.apk)

## v2.1.6 测试版核心更新（iOS 相册级实时让位拖拽 + 单对/整款双开关重构）

1. **彻底重构画板长按拖拽排序引擎（`CanvasSlotReorderEngine`）**：
   - **更跟手的长按触发**：长按时长优化至 `0.22 秒`，并放宽指腹微抖容差（`1.35× touchSlop`），一按即震动吸起，浮起胶囊自动展示完整左右一对眼珠（单颗模式下为单颗圆形）。
   - **iOS 桌面 / 相册级实时让位预览（默认）**：拖动时画布上的眼珠按固定物理网格实时平滑让位，落点处只高亮精确单个目标槽位（彻底移除跨多行巨型框与抖动的横竖边缘线），松手前即可 100% 看到最终画面。
   - **画布左上角 1 点双切换胶囊**：
     - **`↳ 插队 / ⇄ 互换`**：插队仅顺移起点与终点之间的格子；互换仅精准对调两格，其余所有眼珠纹丝不动。
     - **`单对 / 整款`**：默认「单对（单颗）」所见即所得只动拖起的格子，绝不触发整页重算乱跳；切换「整款」则把该款式全部份数在固定网格内整体挪动/对调，并同步更新展示色卡与批量出图顺序。
   - **完整保留放大边缘自动平移、多页左右边缘悬停跨页翻页、一键撤销/重做与工程持久化**。
2. **包含全部 `v2.1.5` 与 `v2.1.3` 特性**：
   - 四套工作台布局（经典 / 方案 A / 方案 B / 方案 C）顶部/底部全部 1 键直达「排好」，以及完整 PC `v1.3.6` 1:1 功能矩阵。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「设置」**（旧版名为「风格与推送」）页
2. 切换到 **「测试版通道」** 或填入 `https://github.com/SuRanHF/lumiiris-test-releases`
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.1.6` 测试版 APK
