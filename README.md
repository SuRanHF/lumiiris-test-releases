# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.1.1`**（`versionCode = 34`）
- **构建包体**：`25,644,886` 字节（**`24.46 MB`**，R8 压缩与资源裁剪构建；签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-13`
- **APK 校验（SHA-256）**：`1f08a867131f9d61548bac07ebec7fdc03c1672a21656921b30fc59e3e3befd5`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.1.1 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.1.1)
  - GitHub 直链：[LumiIris-v2.1.1.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.1/LumiIris-v2.1.1.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.1/LumiIris-v2.1.1.apk)

## v2.1.1 测试版更新内容与重点验证清单

1. **工作台 UI 零功能丢失瘦身重构**：
   - 顶栏精简为「璃瞳」+ 统计副标题 + 右侧仅保留「撤销 / 重做 / 导出」，彻底解决窄屏标题与图标重叠问题；
   - 手机端双层厚重卡片条收拢为 **单行 46dp 资产条**（`+导入` / `眼珠库` / `分组(N)▾` / 圆形眼珠头像），大幅释放中央画布可视空间；
   - 新增 **素材分组与权重抽屉**（点击 `分组(N)▾` 或选中眼珠标签展开）与底部 **实时「快调」悬浮窗**（间距 / 同心眼底 / 色彩与单对铺满模式，滑动时画布实时可见）；
   - 底部 4 个主导航栏精简为 `排版 / 试戴 / 色卡 / 设置`，原有全部参数、4 套 UI 风格（极简果味 / MIUIX / 液态玻璃 / Material Expressive）及深浅主题 **100% 完整保留**。
2. **PC 端核心功能 1:1 复刻**：
   - **同心眼底垫片**：支持全局/按组/单颗独立覆盖、直径调节、垫片底色、外缘柔和暗角阴影及眼柄定位参考线；
   - **1:1 多图层真 RGB/CMYK PSD 导出**：支持导出符合真实毫米物理分辨率的多图层 PSD（含眼底独立图层、眼珠层、裁切辅助线层）以及真 CMYK/8 色彩模式；
   - **物理 DPI 1:1 原图尺寸**：导入 PNG/JPEG/PSD 自动解析 DPI 与物理毫米尺寸，支持单组或全部一键还原 1:1 原寸；
   - **页边距对齐与安全间距守护**：支持居中/靠边对齐以及防压边、防重叠底线保护。
3. **眼珠占比权重加减**：
   - 单颗与整组均支持 `±0.5×` 权重调节（`0.5×` ~ `5×`），铺满混排时自动按权重比例动态分配排布数量。
4. **眼珠分组与常驻眼珠库**：
   - 每次导入自动归组，支持分组重命名、整组暂停/恢复、整组改大小、整组眼底与一键存入眼珠库；
   - **常驻眼珠库**独立持久化存储，支持工作台收藏或直接导入图片，下次一键调入复用。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「设置」**（旧版名为「风格与推送」）页
2. 切换到 **「测试版通道」** 或在更新源输入框填入：
   ```text
   https://github.com/SuRanHF/lumiiris-test-releases
   ```
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.1.1` 测试版 APK
4. 测试完成后可随时切回正式通道（`https://gitee.com/wanoujj/lumiiris-releases` 或 `https://github.com/SuRanHF/lumiiris-releases`）
