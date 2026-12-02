# 天天Tien Studio

> **专为直播翻唱、录音棚与现场练歌打造的 Windows 专业三轨分轨监听 & Studio Pro 联动工作室**

[![Download Latest](https://img.shields.io/github/v/release/life0129/TienStudio?label=Download%20Latest&style=for-the-badge&color=18181B)](https://github.com/life0129/TienStudio/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-09090B?style=for-the-badge)

---

### 界面预览

![天天Tien Studio 主界面](./preview_main.png)

![天天Tien Studio 同步歌词提词与进度条](./preview_lyrics.png)

---

### 核心功能亮点

- **48kHz / 24-bit 三轨同步混音、局部精修与三合一导出**
  - 独立控制 **INST（伴奏）/ LV（主唱）/ BV（和声）**，支持一键 `M` 静音、`S` 独奏、主唱 **25% 伴唱音量** 快捷切换。
  - 波形框选支持**左右边界手柄拖动精调**、**选区整体等长平移**与**单击试听保活选区**，主界面与 `1x–32x` 精细裁切窗统一支持非破坏性局部裁切与多步撤销/重做。
  - 一键 **「导出音频」**：按当前 Mute/Solo、单轨音量与局部切口三合一混音，并自动标准化至 **`-20.0 LUFS`** 导出 `48kHz / 24-bit` 无损 WAV（自动按是否保留和声命名）。
- **Studio Pro / Studio One 零延迟实时联动**
  - 切歌自动同步工程 **BPM（含 Delay 速度）** 与 **Auto-Tune 调式**，支持软件内直控 **Retune Speed**、**混响 VCA 推子**与人声轨道切换，Studio One 挂后台就行。
  - 安装包内置离线 **`loopMIDI`** 安装程序与全盘符 **Studio Pro 64 位控制面** 自动配置，开箱即用。
- **实时高保真升降调 & `-20 LUFS` 响度标准化**
  - 滚轮即可实时无断流升降调（±12 半音），自动联动更新当前有效调式；按当前激活轨道组合精准标准化到 **`-20.0 LUFS`**，消除歌单音量忽大忽小。
- **同步提词本 & 置顶悬浮提词窗**
  - 支持音频**内嵌歌词自动提取**（MP3 / FLAC / M4A / WAV 拖入即自动分离导出 `.lrc` 并导入歌单）；支持独立可置顶桌面提词窗（弹出模态窗自动让出层级防遮挡）与底部悬停预览进度条。
- **高效歌单管理 & NCM / AI 分轨工作流**
  - 支持 **同一歌手多艺名合并搜索**（如 `PG ONE / PGONE / PG / PaceMak1r / 万磁王` 搜任意一个即出全部）、`.ncm` 无损自动转码，以及任意盘符/便携版 **Pymss Studio** 自动探测与无损合并工作流。
  - 内置独立 **「Demo 试听」专区**（自动分流 Studio Pro 导出的 Mixdown / 成品、支持 ★ 收藏归档与一键清理废稿）及 **「待学」歌单** 分组管理。

---

### 下载与安装

前往 **[Releases 页面](https://github.com/life0129/TienStudio/releases/latest)** 下载最新版本（无需配置 Python 环境）：
- **推荐下载安装包**（带 `Setup` 字样的 `.exe`）：图形化安装向导，内置离线 `loopMIDI` 安装程序，自动创建快捷方式、无损合并 Pymss 工作流并配置 Studio Pro 控制面。
- **免安装单文件版**（直接双击运行即可）。

---

### 试用与授权说明

- **免费试用**：首次安装赠送 **3 天完整功能免费体验**（到期后自动锁定，所有歌单、歌词与设置均完整保留）。
- **授权套餐**：
  - **月卡**：`¥30`
  - **季卡**：`¥88`
  - **年卡**：`¥328`
  - **永久版**：`¥999`
- **获取解锁 / 续费**：请联系作者微信 **`Oscar20080129`**（仅支持远程协助安装与解锁）。
