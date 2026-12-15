# Nikon Slot Manager

[English](README.md) · **简体中文** · [在线使用 ↗](https://ycx81.github.io/nikon-slot-manager/)

---

面向支持扩展优化校准槽（`C-10`～`C-64` / `C32`，存储卡 `FWEXT/scXXXXXXXX.rec`，完整向后兼容旧版 `FENESTRA/` 存储卡）的尼康相机打造的单文件、全平台、零安装网页管理工具。

无需任何 USB 驱动、桥接程序或命令行：可直接点击 **[在线打开（GitHub Pages）↗](https://ycx81.github.io/nikon-slot-manager/)** 使用，也可下载单个文件 [`Nikon-Slot-Manager.html`](./Nikon-Slot-Manager.html) 在 **macOS / Windows / Linux** 本地离线打开（所有滤镜与存储卡读写 100% 在浏览器本地完成，不上传任何文件；自动匹配系统语言并支持右上角随时切换 **8 种语言**：`English / 简体中文 / 繁體中文 / 日本語 / 한국어 / Deutsch / Français / Español`）。

> **当前已实机验证机型**：Nikon Z8（`z8-extended` `C 4.71+` 使用 `FWEXT/`，同时兼容旧版固件 C 3.11 + Fenestra `slotcard.wlm` C32 / C64 的 `FENESTRA/`）。界面与数据结构按通用尼康机型设计，便于后续适配更多尼康机身。

![界面预览（中文）](assets/ui-zh.jpg)

## 核心特性

* **直连存储卡实时读写（零安装、零弹窗扫照片）**：使用 Chrome / Edge（在线打开或本地双击 `file://` 均可）点击右上角 **「📂 打开卡内 FWEXT」**，直接选中存储卡里的 **`FWEXT` 子文件夹**（旧版 **`FENESTRA`** 卡同样无缝自动识别并在顶部状态徽章显示实际目录名；若所选上级目录中同时存在两者，自动优先打开 `FWEXT/`），即可实时读取当前所有槽位，所有新增、替换、改名、换位、删除都会自动安全追加写入 `scXXXXXXXX.rec`（不扫描 `DCIM/` 照片目录）。
* **全平台离线兜底**：在 Safari、Firefox 或移动设备上打开时自动切换为只读加载（同时支持 `FWEXT/` 与旧版 `FENESTRA/`）+ 离线编排模式，编辑完成后点 **「💾 保存到存储卡 (.zip)」** 导出新增的 `scXXXXXXXX.rec`，复制到卡内 `FWEXT/`（旧版存储卡放入 `FENESTRA/`）即可生效。
* **一屏管理全部 55 个扩展槽（`C-10`～`C-64`）**：
  * 5 列紧凑胶囊矩阵，同屏查看全部照片 / 视频通道槽位，支持 **双通道同步** 或分通道独立管理，可切换 **C64 / C32** 容量上限。
  * **行内快捷操作**：设开机默认（`★`）、改名（`✎` 或直接双击名称，1–19 个 ASCII 字符）、拖拽卡片互换位置（或点击 `⇄` 移动/复制/互换）、清空/删除（`×`，自动写入同步索引，断电重启不复活）。
* **内置 39 款 MIT 开源胶片预设 + 批量导入 `.NP3` / `.cube` / `.zip` / 文件夹**：
  * 支持 **「⚡ 一键灌入 39 款」** 或 **「填入当前列表到空槽」**（自动跳过已有滤镜，保留原槽位），附带逐批写入进度动画与写卡状态提示。
  * 支持 **「＋ 批量导入 .NP3」**（多选文件）、**「📁 导入文件夹」**（递归读取文件夹内全部 `.NP3` / `.cube`）、以及直接将多个 `.NP3` / `.cube` / `.zip` 滤镜包或整个文件夹拖到左侧槽位面板任意空白处一键批量填入空槽（自动跳过 macOS `._*` 隐藏文件并按文件名自然排序；`.cube` 在浏览器本地通过 [`lut-to-np3 v1.3.4`](https://github.com/YCX81/lut-to-np3) 基于尼康标准（`SD`）基准自动拟合为 Flexible Color `0310` `.NP3`，同步补偿亮度曲线与 1.25× 色度）。
* **标准 `.NP3` 打包导出**：点击右下角 **「↓ 导出 .NP3」** 可将卡中已有或当前筛选的滤镜一键打包为标准 `NIKON/CUSTOMPC/PICCON01.NP3`～`PICCON99.NP3` + `SLOT-MAP.txt`，兼容尼康工坊（NX Studio）及支持 Flexible Color 的原厂尼康机身。
* **系统语言自动识别 & 8 国语言支持**：启动时自动匹配浏览器／系统语言（其他地区默认回退英文，支持随系统语言动态切换与 `?lang=` 指定），亦可随时在右上角菜单手动切换 **English / 简体中文 / 繁體中文 / 日本語 / 한국어 / Deutsch / Français / Español**。

## 使用方法

1. 在线打开 **[https://ycx81.github.io/nikon-slot-manager/](https://ycx81.github.io/nikon-slot-manager/)**，或下载 [`Nikon-Slot-Manager.html`](./Nikon-Slot-Manager.html) 用 Chrome / Edge 双击打开。
2. 将相机存储卡插入电脑读卡器，点击右上角 **「📂 打开卡内 FWEXT」**，**点进存储卡里的 `FWEXT` 文件夹后确认**（旧版 **`FENESTRA`** 卡同样直接兼容；请勿选整张存储卡根目录）。
3. 编排滤镜槽：
   * 保留原有滤镜并批量补齐：点右下角 **「填入当前列表到空槽」**；
   * 从 `C-10` 起一键覆盖灌入：点 **「⚡ 一键灌入 39 款」**；
   * 导入自定义风格：直接将 `.NP3` 或 `.cube` 文件拖入左侧任意槽位。
4. Chrome / Edge 直连模式下每次改动已自动落盘（顶部绿色徽章显示最新 `head` 代数）；安全弹出存储卡、插回相机开机，即可在照片／视频的「设定优化校准」中直接使用。

> **目录兼容性与双卡槽提示（如 Nikon Z8）**：
> * `z8-extended` `C 4.71+` 以 **`FWEXT/`** 作为标准扩展目录，同时完整兼容旧版 **`FENESTRA/`** 存储卡。本工具可直接打开任一目录；若同一上级目录中同时存在两者，默认优先加载 `FWEXT/`。
> * 若机身同时插着 CFexpress（A 槽）与 SD 卡（B 槽），且两张卡上都存在槽位目录（`FWEXT/` 或 `FENESTRA/`），相机开机时会优先加载 **A 槽（CFexpress）**；请对实际生效的那张卡进行编辑。

## 内置开源预设（39 款 · 全部 MIT 许可）

> 以上 39 款内置预设与拖拽导入 `.cube` 拟合均采用 [`lut-to-np3 v1.3.4`](https://github.com/YCX81/lut-to-np3) **尼康标准（`SD`）基准**（含 1.25× BT.601 色度补偿），确保实机反差、暗部层次与饱和度准确。

| 分类 | 预设列表 |
| :--- | :--- |
| **Fujifilm 开源模拟（4）** | PRO Neg. Hi、ACROS+R、ACROS+Ye、ACROS+G |
| **电影胶片与印片（5）** | Kodak Vision3 50D / 2383、Vision3 250D / 2383、Vision3 500T / 2383、CineStill 800T (5219)、Fuji Eterna Vivid / 3513 |
| **GRKit 同源配方（6）** | Kodak Aerocolor IV、Fuji Eterna 500T / 3523XD、Kodak Tri-X 400、Tri-X 红滤镜、Eastman Double-X 5222、Ilford HP5 Plus 400 |
| **经典胶卷精选（19）** | Portra 160、Portra 400、Portra 800、Gold 200、Ektar 100、Ektachrome E100D、Kodachrome 64、Fuji Pro 160C、Pro 400H、Fuji Pro 800Z、Provia 400X、Astia 100F、Velvia 50、Acros 100、Agfa Vista 200、Agfa Precisa 100、Kodak T-Max 400、Ilford Delta 100、Ilford XP2 |
| **油润浓郁精选（5）** | Kodak 2393 院线印片、Fuji Fortia SP 50、Kodak Portra 400 VC、Agfa Ultra 100、Superia X-TRA 400 |

### 更多厂商官方 LUT（可自行下载后直接拖入）

出于厂商授权条款限制，本公开版未内置富士官方与理光官方专有 LUT 文件；你可从以下官方页面自行获取后直接拖入本工具（或先用配套的 [`LUT → NP3`](https://ycx81.github.io/lut-to-np3/) 预览微调并导出 `.NP3` 后再拖入槽位）：

* **Fujifilm 官方 LUT 下载页**：https://www.fujifilm-x.com/global/support/download/lut/
* **Ricoh GR 图像控制官方说明**：https://www.ricoh-imaging.co.jp/english/products/gr-3/feature/03/

## 开源许可与致谢

本项目基于 **MIT License** 开源，并使用了以下 MIT 许可开源项目（完整许可文本亦内嵌于 `Nikon-Slot-Manager.html` 中的 `#third-party-license` 区块）：

* [`lut-to-np3`](https://github.com/YCX81/lut-to-np3) — 本地 `.cube` → Nikon Flexible Color `.NP3` 拟合引擎与离线模型。
* [`nikon-flexible-color-picture-control`](https://github.com/ssssota/nikon-flexible-color-picture-control) — Copyright (c) 2025 TOMIKAWA Sotaro (**MIT**)。
* [`spectral_film_lut`](https://github.com/JanLohse/spectral_film_lut) — Copyright (c) Jan Lohse (**MIT**)。
* [`GRKit`](https://github.com/ahonn/GRKit) — Copyright (c) ahonn (**MIT**)。
* [`t3mujinpack`](https://github.com/t3mujinpack/t3mujinpack) — Copyright (c) João Almeida (**MIT**)。
* [`Film-Luts`](https://github.com/YahiaAngelo/Film-Luts) — Copyright (c) Yahia Angelo (**MIT**)。
* [`derby-film`](https://github.com/joinfiber/derby-film) — Copyright (c) 2026 Derby contributors (**MIT**)。
