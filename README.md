# 璃瞳 (LumiIris Studio) — 测试版更新源仓库

本仓库为 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）的内部测试与灰度发版通道，独立于正式发布仓库 [SuRanHF/lumiiris-releases](https://github.com/SuRanHF/lumiiris-releases)。

## 当前最新测试版本

- **版本号**：**`v2.1.7`**（`versionCode = 40`）
- **构建包体**：`25,939,802` 字节（**`24.74 MB`**，R8 压缩与资源裁剪构建；签名证书与正式版一致，可直接覆盖升级安装）
- **发布时间**：`2026-12-14`
- **APK 校验（SHA-256）**：`4dda7d8fdda74be68768c44a2ca6eb0c4d9095b4e1f6dc5dacd28f56ca763c95`
- **直链下载**：
  - GitHub Release 页面：[LumiIris v2.1.7 (测试版)](https://github.com/SuRanHF/lumiiris-test-releases/releases/tag/v2.1.7)
  - GitHub 直链：[LumiIris-v2.1.7.apk](https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.7/LumiIris-v2.1.7.apk)
  - 国内镜像加速直链：[ghfast.top 加速下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-test-releases/releases/download/v2.1.7/LumiIris-v2.1.7.apk)

## v2.1.7 测试版核心更新（1 2 3 4 编号快速调序板 + 整款拖拽彻底修复）

1. **新增「1 2 3 4 编号快速调序板」（画布左上角 `123序` 或分组面板 `123 调序` 直达）**：
   - 4 列缩略图卡片清晰展示每组 / 每款的当前序号与移动前原序号，支持 **`按分组 (1 2 3 4)`** 与 **`按全部款式`** 自由切换。
   - **点选互换（默认）**：点 `1` 再点 `3` 秒变 `3 2 1 4`，大批量分组调序零拖拽负担。
   - **点选插队**：先点卡片再点目标编号，顺移插入到目标前面。
   - **依次点排**：按想要的新顺序依次点 `3 → 2 → 1 → 4`，卡片实时打上 `新1 / 新2 / 新3 / 新4` 徽标，一次排完一整批。
   - 支持置顶、前移/后移、一键反转与重置，确认后立刻按新序整齐重排 A4 画布、展示色卡与极速批量出图，完整接入撤销/重做。
2. **彻底修复画布「整款」拖拽排序 Bug**：
   - 修复「整款 + 插队」时拖到目标款上可能把目标款劈成两半的逻辑问题：向后拖自动整体落在目标款之后，向前拖自动整体落在目标款之前，绝不劈裂目标款。
   - 整款实时预览现已同时高亮全部落位虚线框，并在浮起胶囊右上角标出 `×2 / ×3` 份数徽标。
3. **完整保留画布 0.22 秒长按实时让位插队/互换、四套布局 1 键排好与 PC `v1.3.6` 全功能矩阵**。

## App 内直连测试更新方法

1. 打开手机上的 **璃瞳 (LumiIris Studio)** → 进入底部 **「设置」**（旧版名为「风格与推送」）页
2. 切换到 **「测试版通道」** 或填入 `https://github.com/SuRanHF/lumiiris-test-releases`
3. 点击 **保存配置** → 点击 **立即检查更新**，即可直接下载安装 `v2.1.7` 测试版 APK
