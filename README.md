# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.1.3`**（`versionCode = 36`）
- **构建包体**：`25,874,266` 字节（**`24.68 MB`**，R8 压缩与资源裁剪构建；签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-13`
- **APK 校验（SHA-256）**：`ad0a22c489e22f66b8c11dd0a2461be6ff9cc37ed824e4cfb2d600782a7c5841`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.1.3 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.1.3)
  - GitHub 直链：[LumiIris-v2.1.3.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.3/LumiIris-v2.1.3.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.3/LumiIris-v2.1.3.apk)

## v2.1.3 测试版核心更新（完整 1:1 对齐 PC v1.3.6）

1. **极速批量多尺寸出图（1:1 复刻 PC `QuickBatchExportPlanner`）**：
   - 内置 `13 / 12 / 10 / 7+8 / 4+5` 常见规格，支持 `7(+2)+8(-1)` 快捷语法、多套自定义预设持久化、单任务上下/左右分栏覆写，一键连续批量导出 `PSD / PNG / PDF`。
2. **多组左右分栏 + 独立组权重 + 6 方位分区文字标签**：
   - 新增 `GroupSplitDirection.LEFT_RIGHT` 左右横向多组切分；组权重（`groupLayoutWeight`）与单颗权重解耦乘算，支持 `0.2×~5.0×` 宽幅权重。
   - 新增 6 方位分区文字标签（自动防重叠 + 毫米级 X/Y 手动微调），实时同步显示在画布预览以及导出的 PNG / PDF / 多图层 PSD 中。
3. **Photoshop 级双三次锐化缩放 + 2400 DPI 上限**：
   - 移植 PC `PhotoshopResampler`（分离式 Keys 双三次锐化 `a=-0.75` 降采样 / `a=-0.5` 升采样 + 预乘 Alpha 防黑边局部极值钳制），边缘清晰无光晕暗边。
   - 导出分辨率上限提升至 `2400 DPI`（带防 OOM 内存保护）。
4. **外环虹膜同色系自动归组 + 智能导出命名 + 内嵌 ICC 解析**：
   - 移植 PC `EyeColorFamilyMatcher`（12×12 外环虹膜指纹，避开中心瞳孔贴图干扰 + 完全连接并查集聚类），自动把同色系眼珠归组并连续排布。
   - 移植 PC `ExportFileNameBuilder`（支持 `{group}-{size}-{tag}` / `{preset}` / `{dpi}` / `{date}` 等占位符模板与实时预览）。
   - 自动提取 PNG `iCCP` / JPEG `APP2` / PSD `0x040F` 内嵌 ICC 色彩配置；设置页新增「导入默认使用 1:1 原图物理尺寸」开关。
5. **可移植 `.lumiiris` 工程包 + 6 套自定义主题强调色板**：
   - 支持一键打包导出/导入 `.lumiiris` ZIP 工程包（自包含 `project.json`、全部眼珠原图与 ICC 文件，跨设备无断链）。
   - 设置页新增 6 套精选自定义强调色板，完整叠加兼容 4 套外观风格与 4 套工作台布局实时切换，100% 保留 2.5D 试戴室、50mm 真尺等全部安卓端独有能力。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「设置」**（旧版名为「风格与推送」）页
2. 切换到 **「测试版通道」** 或填入 `https://github.com/SuRanHF/lumiiris-test-releases`
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.1.3` 测试版 APK
