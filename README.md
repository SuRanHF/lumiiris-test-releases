# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.1.2`**（`versionCode = 35`）
- **构建包体**：`25,726,810` 字节（**`24.53 MB`**，R8 压缩与资源裁剪构建；签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-13`
- **APK 校验（SHA-256）**：`1575022b2a0dd8fb734213d908fcf45553972d3d858dff3758c73a94f993d4a0`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.1.2 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.1.2)
  - GitHub 直链：[LumiIris-v2.1.2.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.2/LumiIris-v2.1.2.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.2/LumiIris-v2.1.2.apk)

## v2.1.2 测试版核心更新（四版布局真机实时切换）

1. **软件内四套工作台布局一键实时切换（无需重启、不丢数据、100% 零功能丢失）**：
   - 在工作台顶部左上角点击 **`方案B ▾`**（或进入 **「设置」页顶部 → 工作台布局方案**）可随时切换：
     - **经典原版 (v2.1.0)**：双行可折叠卡片素材条 + 画布底部悬浮「参数调节 / 一键排好」胶囊 + 底部 4-Tab。
     - **方案 A · 极简画布优先**：极简单行顶栏 + **单层 5 键统一工具坞**（`分组 / 眼珠库 / 权重占比 / 眼底间距 / 更多工坊`），约 81% 超大 A4 画布，点「更多工坊」直达试戴室、色卡图、完整参数与设置。
     - **方案 B · 轻量分舱工坊（默认）**：单行圆形眼珠头像条 + 画布底部选中眼珠微控条与实时 **「快调」浮层** + 底部 4-Tab。
     - **方案 C · 暗房精密仪**：Halide 风格等宽 `DPI / PCS / sRGB-CMYK` 顶部状态栏 + 毫米刻度条 + **底部零弹窗硬件精密控制台**（直接拨控权重 / 间距 / 同心眼底）。
   - 四套布局全部完整保留 4 套外观风格（极简果味 / MIUIX / 液态玻璃 / Material Expressive）、浅色/暗房主题与所有导出和编辑功能。
2. **包含全部 `v2.1.0` PC 端 1:1 复刻功能**：
   - 同心眼底垫片（全局/整组/单颗覆盖、柔和暗角阴影、眼柄定位参考线）；
   - 真 1:1 多图层 RGB/CMYK 8-bit PSD 导出；
   - PNG/JPEG/PSD 物理 DPI 自动识别与 1:1 原图尺寸一键还原；
   - 页边距对齐、安全间距守护、单颗/整组 `±0.5×` 占比权重、眼珠分组管理与独立持久化常驻眼珠库。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「设置」**（旧版名为「风格与推送」）页
2. 切换到 **「测试版通道」** 或填入 `https://github.com/SuRanHF/lumiiris-test-releases`
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.1.2` 测试版 APK
