# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.0.12`**（`versionCode = 32`）
- **构建包体**：`25,448,282` 字节（**`24.27 MB`**，首次启用 R8 压缩与资源裁剪，较 v2.0.11 的 `114.1 MB` 缩小 **78.7%**；V2 签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-06`
- **APK 校验（SHA-256）**：`9381d40e37941ca1a4f05f726060100eb1c08e41ff0e61222d5e077b8b769423`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.0.12 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.0.12)
  - GitHub 直链：[LumiIris-v2.0.12.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.0.12/LumiIris-v2.0.12.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.0.12/LumiIris-v2.0.12.apk)

## v2.0.12 测试版更新内容与重点验证清单

1. **PNG 多图自动拆分与配对重构**：
   - 新增外围 4 连通洪水填充背景分割，保留眼球内部白色高光不被拆裂；
   - 严格过滤底部/侧边悬浮零星碎块误吸，清理离群大小异常并补全同行孤立漏配；多图弹窗补充未自动配对数量提示。
2. **APK 大幅瘦身（R8 + 资源裁剪）**：
   - 剔除冗余图标库/未使用缩放依赖与 x86 模拟器架构，开启 Release R8 混淆与资源裁剪，请重点实测各模块与导出是否稳定。
3. **工作台效率四件套**：
   - 顶部栏 20 步 **撤销 / 重做**、多页整套 **批量导出全部 PNG 到相册**、**50mm 实寸防缩印打印校验尺**开关、以及衍生态弹窗 **「同款多尺寸」** 混排生成。
4. **更新网络与空间管理**：
   - GitHub 清单拉取优先走 `jsDelivr CDN` 并保留 Raw/API 回退；
   - 启动自动清理过期缓存；设置页新增空间占用分类统计、一键清缓存、已保存工程重命名/删除。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「风格与推送」**（设置）页
2. 在 **「更新与公告源地址」**（`Gitee / GitHub / version.json`）输入框填入：
   ```text
   https://github.com/SuRanHF/lumiiris-test-releases
   ```
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.0.12` 测试版 APK
4. 测试完成后可将更新源改回正式通道（`https://gitee.com/wanoujj/lumiiris-releases` 或 `https://github.com/SuRanHF/lumiiris-releases`）
