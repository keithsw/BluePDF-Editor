<p align="center">
  <img src="./docs/icon.png" width="112" height="112" alt="BluePDF 编辑器 图标" />
</p>

<h1 align="center">BluePDF 编辑器</h1>

<p align="center">
  <strong>专为 Apple Silicon Mac 打造的原生轻快 PDF 编辑工具</strong><br/>
  像素级原位改字 · 粘贴即调图片 · 红线可视拆页 · 框选裁剪 · 无损调尺寸 · 离线 Vision OCR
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
  <a href="#功能动画演示">🎬 功能演示</a>
  &nbsp;·&nbsp;
  <a href="#下载与安装">📦 安装说明</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/keithsw/BluePDF-Editor/issues">🐛 反馈问题</a>
  &nbsp;·&nbsp;
  <a href="#sponsor">☕ 请喝咖啡</a>
</p>

---

## 功能动画演示

### 1. 编辑内容（原位富文本改字 · 局部变色不跳动）
点击文字即可原位修改，编辑前后字号、字重、基线严格 1:1 保持一致；框选局部文字可单独改色/改字号/加粗，并自动嵌入真 TrueType 中文字库，跨 Mac / Windows 打开不乱码。

<p align="center">
  <img src="./docs/demo-edit-text.gif" width="820" alt="原位富文本改字演示" />
</p>

### 2. 直接复制粘贴图片（`⌘C / ⌘V` · 拖动缩放 · 一键滤镜与恢复原图）
支持直接 `⌘V` 粘贴剪贴板图片到当前 PDF 页面并立即可调；按住拖动位置、拖四角等比缩放、拖四边自由拉伸，右侧栏支持透明度、旋转翻转、去白边、圆角及一键 **「恢复原图」**。

<p align="center">
  <img src="./docs/demo-copy-paste.gif" width="820" alt="直接粘贴复制与编辑图片演示" />
</p>

### 3. 拆分页面（可视化红线切割 · 一键一页变多页）
支持一键上下/左右对半或四宫格切割，也可直接用鼠标拖动分割线精准对齐留白，重构干净物理页面，特别适合面单、箱唛、双联单拆分打印。

<p align="center">
  <img src="./docs/demo-split-page.gif" width="820" alt="可视化红线拆分页面演示" />
</p>

### 4. 裁剪页面（鼠标直接框选 · 一键自动去白边）
像截图一样直接在预览页上拖拉框选保留区域，实时显示裁切后精确毫米尺寸，支持一键自动识别并去除多余白边。

<p align="center">
  <img src="./docs/demo-crop-page.gif" width="820" alt="框选裁剪页面演示" />
</p>

### 5. 调整页面大小（常用面单/标准纸张预设 · 无损等比缩放）
内置 A4、快递面单（`100×150mm`）、箱唛方标（`100×100mm`）、亚马逊 `4×6 in`、FNSKU（`70×40mm`）及自定义尺寸，右侧实时预览缩放比例，调整后文字与条码无损清晰不缺字。

<p align="center">
  <img src="./docs/demo-resize-page.gif" width="820" alt="无损调整页面大小演示" />
</p>

---

## 更多实用特性

- **框选矢量条码、二维码与表格边框**：空白处拉框即可选中页面中任意文字、图片、条码与边框，自由移动和缩放，支持 `⌘Z` 逐步撤销。
- **多页高效管理**：缩略图 `⌘A` 全选右键批处理、跨文档拖入合并、自由拖拽排序、键盘 `Delete` 删页、实时预览压缩后体积的 PDF 压缩。
- **离线 Apple Vision OCR & 中文原生打印**：100% 本地离线文字识别，不上传任何文件；原生中文打印预览不倒置。
- **内置在线一键升级**：菜单栏点击 **「BluePDF 编辑器 → 检查更新…」** 或右下角版本号，自动下载、SHA-256 校验并重启升级。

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
> 这是未购买 Apple 付费开发者证书的免费软件在 macOS 上的常见安全提示，只需放行一次即可永久正常使用（后续在软件内一键升级不会再提示），任选以下一种方式：
> - **方式一（最直观 · 无需敲命令）**：先点提示框的「完成」关闭它 → 打开 Mac **「系统设置 → 隐私与安全性」** → 滑到页面最下方找到 *“已阻止使用 BluePDF 编辑器”* → 点击 **「仍要打开」** 并输入开机密码即可。
> - **方式二（一键放行脚本）**：直接双击 `.dmg` 里附带的 **`首次打开若被拦截请点我.command`**（若脚本也被拦截，按住 `Control` 键右键点它 → 选择「打开」）。
> - **方式三（终端一行命令）**：打开「终端」粘贴执行：
>   ```zsh
>   xattr -dr com.apple.quarantine "/Applications/BluePDF 编辑器.app"
>   ```

---

## 隐私与反馈

- 本软件为免费分发版本，所有文档解析、编辑、OCR 识别均在用户本机离线完成，**不上传文档、不收集个人数据、无广告、无账号登录弹窗**。
- 使用中遇到任何问题或想要新功能，欢迎在 [Issues](https://github.com/keithsw/BluePDF-Editor/issues) 留言反馈！

---

<a id="sponsor"></a>

## 请作者喝杯咖啡 ☕

**BluePDF 编辑器**完全免费、离线纯净且无广告。如果它帮你省下了不少改字、拆单和排版的时间，欢迎微信扫下方赞赏码请作者喝杯咖啡，你的支持将直接化作持续打磨与升级的动力！

<p align="center">
  <img src="./docs/sponsor-wechat.png" width="230" alt="微信赞赏码 - 请作者喝杯咖啡" />
</p>
<p align="center"><sub>微信扫一扫赞赏 · 感谢支持</sub></p>
