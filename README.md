# ProPOV

ProPOV 是面向 Valorant（无畏契约）玩家的本地对局学习库，应用和 OCR 在本机运行，支持订阅 Twitch 频道和 B 站合集或系列、在线观看回放、自动分局、按需保存单局以及记录学习笔记。

## v1.0.3 候选版进展

此版本正在测试，尚未正式发布。当前可下载的版本以发布页为准。

- 核验 B 站长回放时，处理任务页会显示当前分 P 和片内时间。达到单轮取样上限后，任务可在剩余预算内自动继续。
- 旧任务因取样达到上限而暂停时，可点击“继续核验”，沿用已有进度。
- 改进部分回放缺少预览图时的处理，减少把单回合胜负误判为整局结束的情况。
- 对于只有赛事转播、没有主播本人游戏画面的回放，分析完成后可能没有候选对局。需要保存的片段仍可手动标记。

## 核心功能

- **对局资料库**支持按地图、角色、补丁、段位和日期筛选，搜索选手或学习笔记，随时补充标签与笔记。
- **回放订阅**自动发现 Twitch 频道和 B 站合集、系列的新回放。也可以手动导入回放链接或本地视频。
- **先看后存**支持在线观看并收录单局的起止位置，按需保存 Twitch 单局或从本地视频切片。
- **自动分局与本地 OCR**识别对局边界、地图和角色，校验竞技模式，按需补查 KDA（击杀、死亡、助攻）。收录前可人工核对。
- **本地存储与缓存**可在偏好设置中调整存储上限，在回放详情中管理分析缓存。

## Windows 绿色便携版快速开始

1. 需要 Windows 10/11 x64 和 Microsoft Edge WebView2 Runtime。[下载 WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
2. 从 [ProPOV 发布页](https://github.com/TTTianyue/ProPOV/releases) 下载 `ProPOV-v*-win64-portable.zip`，解压到任意可写目录。
3. 双击 `ProPOV.exe` 启动。未签名的安装包首次运行时可能触发 Windows SmartScreen 提示，选择“更多信息 → 仍要运行”即可。可选双击 `CreateDesktopShortcut.cmd`，在桌面生成快捷方式。

数据默认保存在解压目录的 `data/`。退出时在系统托盘选择「退出 ProPOV」，或双击 `Stop.cmd`。

## 快速使用指南

1. **添加关注或导入回放**
   - 在「快速观看」点击 **关注主播**，或在「回放与订阅」点击 **添加关注**。请粘贴完整的 Twitch 主播主页链接（`https://www.twitch.tv/频道名`，也可带 `/videos`）或 B 站合集、系列链接（`https://space.bilibili.com/UID/lists/列表ID?type=season` 或 `?type=series`）。
   - 点击 **导入回放**，填写 Twitch 单条回放链接（`https://www.twitch.tv/videos/回放ID`）、B 站单条视频链接（多 P 视频请保留 `?p=数字`）或本机视频完整路径（推荐 H.264 / AAC 的 MP4）。
2. **自动分局与核对收录**：开启自动准备后，后台会在「处理任务」中识别每局的选人起点、结算终点、地图、角色及竞技模式，并按需补查 KDA。点击候选即可预览并核对标签，确认后点击 **快速收录** 或在详情中点击 **收录对局，不下载**（仅记录位置，不占本地硬盘）。
3. **按需保存单局**：对值得离线保留的 Twitch 对局或本地视频，可在对局卡片或播放弹窗点击 **保存单局**（或 **保存单局到本地**），按实际可用画质切出单局文件。
4. **筛选复盘与记笔记**：在「快速观看」按地图、角色、补丁、段位和日期组合筛选，按 `/` 快速聚焦搜索选手或笔记，按 `Esc` 关闭弹窗。打开对局即可在播放器下方编写学习笔记或加入 **收藏夹**（笔记存入本地数据库，收藏与观看进度保存在当前浏览器缓存）。

## 可选的 NVIDIA GPU OCR 加速

完全退出 ProPOV，在解压目录打开 PowerShell，运行以下命令。首次安装需下载约 1.6 GB 的 NVIDIA 运行库到 `.runtime\ocr-gpu`。

```powershell
powershell -ExecutionPolicy Bypass -File .\InstallGpuOcr.ps1
```

默认按清华源 → 阿里云 → PyPI 官方源的顺序自动选择首个可连接的源。要手动选择，在命令末尾加上 `-Mirror tsinghua`、`-Mirror aliyun` 或 `-Mirror official`。自定义 HTTPS 镜像可用 `-IndexUrl https://example.com/simple/`，请替换为实际地址。

OCR 默认优先使用 GPU，运行库缺失或 GPU 初始化、识别失败时会回退到 CPU。要固定使用 CPU，在启动前设置 `$env:PROPOV_OCR_DEVICE = 'cpu'`。

## 数据、备份与常用配置

| 默认路径 | 内容 |
| --- | --- |
| `data/library.sqlite3` | 对局、标签、学习笔记、订阅和任务记录 |
| `data/sources/` | 下载的回放和续传文件 |
| `data/clips/`、`data/thumbs/` | 已保存的单局和封面 |
| `data/analysis/`、`data/analysis-cache/` | 识别证据和可重用的分析缓存 |
| `data/logs/` | 启动与处理日志 |

默认端口为 `8865`。可在启动前设置 `PROPOV_PORT` 更改端口，或用 `PROPOV_DATA` 指定数据目录。停止自定义实例时使用相同的设置。

应用管理的媒体和分析文件默认限额为 80 GB，同时预留 5 GB 磁盘空闲空间。达到限制时会阻止新的写入任务，可在偏好设置中调整限额或清理缓存。备份时先完全退出 ProPOV，再复制整个 `data/`（或自定义数据目录）。引用的外部本地视频需要另行备份。

## 当前范围、已知限制与隐私边界

- 服务仅监听 `127.0.0.1`，不读取浏览器登录态，不上传视频。在线观看和订阅检查需要访问来源平台。
- B 站回放可在线观看，单局本地保存暂缓。仅收录在线位置的对局仍依赖原回放可用。
- Twitch 和 B 站使用公开适配器及 `yt-dlp` 获取回放或媒体。平台调整、访问限制和回放过期都可能影响可用性。
- 实验性段位识别结果仅供人工核对。

## 免责声明与使用协议

ProPOV 仅用于个人本地学习和回放整理，与 Riot Games、Twitch 或 Bilibili 无官方关联。使用回放时请遵守平台规则及内容权利人的授权范围。

ProPOV 是闭源免费软件，授权个人在本机非商业使用，软件按现状提供。完整使用条款与第三方开源组件说明见 [LICENSE](LICENSE)。

Python、FastAPI、React、yt-dlp、imageio-ffmpeg、FFmpeg、RapidOCR、ONNX Runtime、pywebview 和 pystray 等组件分别适用各自的开源许可。分发 FFmpeg 时，应按所用二进制的构建配置核对适用的 LGPL 或 GPL，以及许可声明和源码分发义务。[FFmpeg 官方许可说明](https://www.ffmpeg.org/legal.html)
