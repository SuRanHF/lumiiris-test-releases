# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.1.8`**（`versionCode = 41`）
- **构建包体**：`25,972,570` 字节（**`24.77 MB`**，R8 压缩与资源裁剪构建；签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-14`
- **APK 校验（SHA-256）**：`f5e4c254a6ae726134d1a26a1f60dc7eb2ebcac9b2e825299a4a72a580c7b01e`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.1.8 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.1.8)
  - GitHub 直链：[LumiIris-v2.1.8.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.8/LumiIris-v2.1.8.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.8/LumiIris-v2.1.8.apk)

## v2.1.8 测试版核心更新（导入自动分组与颜色分组 1:1 对齐 PC EXE）

1. **导入自动分组 1:1 对齐 PC EXE（修复 1 张多眼大图炸成 32 组）**：
   - 修正 `designGroupKey` 优先级与 PC `PrintLayoutEngine` 严格一致：`importGroupId` 优先于 `psdGroupId`；单张多对大图拆分后所有对眼共用同一 `psdGroupId`，不再拆碎为几十个独立分组。
   - 批量导入多张眼珠图片升级为单次原子写入（单次撤销快照 + 单次重排 + 立即落盘），避免中途反复闪跳。
2. **多眼拆图内置外环同色系自动识别与重排**：
   - 将 PC 端外环虹膜 LAB/HSV 颜色指纹算法下沉至纯 Kotlin `:core:model`，并在 `EyeAutoSplitAnalyzer` 1:1 复刻 `AnalyzeAndGroupPairColorFamilies`（Pass 1 纵向 2×2 素眼+桃心变体成组 + Pass 2 横向相邻同色对聚类 + 重排）。
   - 确认拆图导入时直接自动打好 `colorFamilyId / colorFamilyName / colorFamilyHex`，无需手动二次归组。
3. **排版引擎颜色分组逻辑 1:1 对齐 PC EXE**：
   - 新增同直径跨组同色自动并组（`mergeGroupsLinkedByColorFamily`），保护已有 2 款以上同色团的分组不被误合并。
   - 修复单/多素材色块排版丢弃颜色簇排序的缺陷；分区色块与上下分区支持同色紧贴 + 异色宽过道（列簇与行簇双路径完整对齐）。
   - 混排模式（`MIXED_BATCH`）新增按 `色组@直径` 聚合与交错入队，同色款自动排在一起。
4. **分组面板新增手动同色组管理**：
   - 新增「绑同色组」多选绑定模式，可任选 2 款及以上眼珠一键绑定同色组；点击色标胶囊即可「仅解绑此款」或「拆开整个色组」。
   - 移除单款眼珠或整组时自动清理落单的 1 款孤立色组，与 PC 端体验完全一致。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「设置」**（旧版名为「风格与推送」）页
2. 切换到 **「测试版通道」** 或填入 `https://github.com/SuRanHF/lumiiris-test-releases`
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.1.8` 测试版 APK
