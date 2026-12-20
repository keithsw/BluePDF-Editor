<p align="center">
  <img src="./docs/icon.png" width="112" height="112" alt="BluePDF 编辑器 图标" />
</p>

<h1 align="center">BluePDF 编辑器</h1>

<p align="center">
  <strong>专为 Apple Silicon Mac 打造的原生轻快 PDF 编辑工具</strong><br/>
  像素级原位改字 · 红线可视拆页 · 框选条码与边框 · 图片无损精修 · 离线 Vision OCR
</p>

<p align="center">
  <a href="https://github.com/keithsw/BluePDF-Editor/releases/latest">
    <img src="https://img.shields.io/github/v/release/keithsw/BluePDF-Editor?style=for-the-badge&color=2563eb&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC" alt="最新版本" />
  </a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B-1d4ed8?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 13.0+" />
  <img src="https://img.shields.io/badge/Apple%20Silicon-M1%20%7C%20M2%20%7C%20M3%20%7C%20M4-0f172a?style=for-the-badge" alt="Apple Silicon" />
  <img src="https://img.shields.io/badge/%E7%BA%AF%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-%E5%85%8D%E8%B4%B9%E6%97%A0%E5%B9%BF%E5%91%8A-059669?style=for-the-badge" alt="纯本地离线 免费无广告" />
</p>

<p align="center">
  <a href="https://github.com/keithsw/BluePDF-Editor/releases/latest"><strong>⬇️ 前往 Releases 下载最新安装包 (.dmg)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/keithsw/BluePDF-Editor/issues">🐛 反馈问题 / 提建议</a>
</p>

---

<p align="center">
  <img src="./docs/preview.png" width="840" alt="BluePDF 编辑器 界面预览" />
</p>

## 核心特性

- **原位富文本改字（所见即所得）**
  - 点击文字直接原位编辑，点击空白处新增文字；编辑前后字号、字重与基线严格一致。
  - 支持单段文字内混合字号、颜色、加粗与字体切换；内置苹方、微软雅黑、宋体、黑体、楷体、仿宋与 Arial 真 TrueType 字库，跨 Mac / Windows 打开不乱码、不缺字。
- **框选矢量条码、二维码与边框**
  - 空白处按住鼠标拖框即可选中任意区域的文字、图片、一维条码、二维码及表格边框，自由拖动位置、四角等比缩放或四边拉伸，并支持 `⌘Z` 逐步撤销。
- **图片编辑与无损一键恢复原图**
  - `⌘V` 直接粘贴剪贴板图片进当前页并立即可调；支持旋转/翻转、去白边、圆角/圆形裁切、黑白增强/灰度/反色/加边框/透明度调节，以及一键 **「恢复原图」** 和批量提取 PDF 全部图片。
- **页面高效管理（高频面单 / 办公利器）**
  - **可视化红线拆分页面**：拖拉红线实时预览拆分块，一键输出多页。
  - **框选裁剪页面 & 无损调整尺寸**：支持常用纸张与自定义毫米尺寸（如 A4、`100×100mm`、`70×40mm` 等）。
  - **多页拖拽合并、排序、全选右键批处理**，以及可实时预览压缩后体积的 PDF 压缩。
- **原生体验与离线隐私**
  - 原生 Apple Silicon（ARM64）架构，4K Retina 超清渲染、丝滑连续滚动、离线 Apple Vision OCR 识字、支持中文原生打印预览。
  - **100% 本地离线处理**，不上传任何 PDF 文件、无广告、无账号登录弹窗。
- **内置在线一键升级**
  - 软件已内置自动更新源，点击左上角菜单栏 **「BluePDF 编辑器 → 检查更新…」** 或窗口右下角版本号即可一键下载、SHA-256 校验并自动替换重启升级。

---

## 下载与安装

### 系统要求
- **芯片**：Apple Silicon（M1 / M2 / M3 / M4 系列 Mac）
- **系统**：macOS 13.0 Ventura 及以上（支持 macOS 13 / 14 / 15 / 26+）

### 安装步骤
1. 前往 [**Releases 页面**](https://github.com/keithsw/BluePDF-Editor/releases/latest) 下载 `BluePDF-Editor-x.x.x-arm64.dmg`。
2. 双击打开 `.dmg`，将 **`BluePDF 编辑器.app`** 拖入右侧 **`Applications（应用程序）`** 文件夹。
3. 从「应用程序」打开 **BluePDF 编辑器**。

> [!TIP]
> **首次打开若系统提示「无法验证开发者」或「已损坏，无法打开」：**
> 这是未购买 Apple 付费开发者证书的免费软件在 macOS 上的常见安全提示，只需解除一次隔离标记即可正常使用（后续在软件内一键升级不会再提示）：
> - **方式一（最简单）**：直接双击 `.dmg` 里附带的 **`首次打开若被拦截请点我.command`**（若脚本被拦截，按住 `Control` 键右键点它 → 选择「打开」）。
> - **方式二（终端一行命令）**：打开「终端」粘贴执行：
>   ```zsh
>   xattr -dr com.apple.quarantine "/Applications/BluePDF 编辑器.app"
>   ```

---

## 在线升级

- 打开软件后点击左上角菜单栏 **「BluePDF 编辑器 → 检查更新…」**，或点击窗口右下角版本号（如 `v1.0.0`）。
- 检测到新版本后点击 **「立即下载并升级」**，应用会自动完成下载、SHA-256 完整性校验、覆盖安装与重启。

---

## 隐私与许可说明

- 本软件为免费分发版本，所有文档解析、编辑、OCR 识别均在用户本机离线完成，不收集任何个人数据或文档内容。
- 如在使用中遇到任何 Bug 或有新功能建议，欢迎在 [Issues](https://github.com/keithsw/BluePDF-Editor/issues) 中留言反馈。
