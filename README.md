# 溯光 · dsh-whale-gaze

给 DSH 一双常开的眼睛：接摄像头、整块屏幕或屏幕上的某个窗口，在本机看低分辨率小帧、跟着画面里的动静转眼神；值得注意的瞬间定格成一张照片，下一轮思考只多一行字。

## 它能做什么

- 用 ffmpeg 采集摄像头（dshow）、整屏（gdigrab desktop）或指定窗口（gdigrab title）。
- L0 看：默认 8 fps、64×36 的 RGB 小帧只在插件进程里做运动 / 肤色 / 亮度 / 场景变化感知，**0 token**，原始帧不进模型上下文。
- L1 记：每轮提示词注入一行 `视线：…`（只在有源运行时出现，空串不注入；不到 120 字符）。
- L2 定格：兴趣分过阈值（默认 55）或模型主动 `freeze` 时，把当前画面复制一张 JPEG 到 `inbox`，结果里给出图片附件；要不要细看由模型再调宿主内置的 `read_image`。
- 眼神跟随：取运动质心映射到 `[-1,1]`，EMA 平滑；可选驱动 VTube Studio 的眼球参数，同时把坐标写进 `gaze/gaze.json` 供别的皮套读取。
- 手动瞄准与调参：`aim` 锁定坐标或放开，`tune` 调幅度和偏移。

### 工具

| 工具 | 做什么 |
| --- | --- |
| `eye_see` | 单工具多动作：`status` 看源与状态、`start` / `stop` 开关源、`look` 取一行场景（可顺带定格）、`freeze` 立刻定格一张、`aim` 手动瞄准、`tune` 调眼神幅度与偏移。 |

## 装之前要知道

- **仅 Windows**：摄像头用 dshow，屏幕 / 窗口用 gdigrab；其它系统装上也拿不到帧。
- 需要本机 **ffmpeg / ffprobe**。默认从 PATH 找 `ffmpeg`；装在别处就在配置里写绝对路径 `ffmpegPath`。
- 装完需要**重启 DSH**，`eye_see` 才会出现。
- 定格的图通过 `attachments` 服务交回（DSH 默认挂载）；没有它时仍能看、能返回一行场景，只是没有图片附件。
- 摄像头是独占设备：别的程序占着时打不开；停源后 ffmpeg 要真的退出，否则下一次拿不到帧。
- 没有物体识别：只有运动、肤色、亮度、场景切换；不知道画面里「是谁 / 是什么」。
- 屏幕源默认整屏；只看某个窗口要 `kind=window` + `title`（窗口标题必须匹配）。

### 隐私边界（重要）

- **全程本机**：ffmpeg 读本机设备或屏幕，画面只在插件进程和本机磁盘之间流动；插件不发任何出网请求。
- **帧存在哪**：
  - 源在跑的时候，会持续把一张快照覆盖写到 `%USERPROFILE%\.dsh\whale-gaze\live\<源 id>\latest.jpg`（默认 6 fps 覆盖写，永远是同一张文件，不累积）；
  - 只有「定格」过的画面才会复制进 `%USERPROFILE%\.dsh\whale-gaze\inbox\`，按时间命名；inbox 默认最多留 200 张（`keep` 可调小），超了删最旧的；
  - 眼神坐标写在 `%USERPROFILE%\.dsh\whale-gaze\gaze\gaze.json`；插件日志在 `%USERPROFILE%\.dsh\whale-gaze\plugin.log`。
- **什么时候不拍**：
  - 默认 `autoStart: false`，装完不会自己开摄像头；不开源就一帧都不采。
  - 只有 `eye_see action=start`（或把 `autoStart` 改成 `true`）才开始；`eye_see action=stop` 立即关掉采集进程。
  - 只采画面，**不采麦克风、不录音、不读剪贴板、不记录键盘**。
  - 小帧只在内存里参与感知，不落盘、不进模型上下文；只有用户显式 start 的源才会被采集。
- VTube Studio 联动只连本机 `127.0.0.1:8001`，第一次连接要在 VTS 里点一次「允许」；没开 VTS 只显示 `vts unconnected`，不会报错。

## 和谁一起用

| 插件 | 为什么 |
| --- | --- |
| `dsh-whale-eyes` | eyes 用 UI Automation 读「在哪个应用」，gaze 用画面看「长什么样」；先结构后画面，省 token 也更准。 |
| `dsh-whale-sight` | 眼前发生的事交给 gaze 实时看，已经录成文件的长视频交给 sight 抽帧；两边都不会把整段画面塞进上下文。 |
| `dsh-whale-ears` | 语音说一句「看这边」，转成文字进会话后，模型直接 `eye_see action=freeze` 把当前画面定格下来。 |

## 需要额外装的软件

需要 **ffmpeg**（含 ffprobe），插件不捆绑它。

- 用途：采集摄像头 / 屏幕 / 窗口，并把快照编码成 JPEG。
- 官方下载页：<https://ffmpeg.org/download.html>（Windows 构建可选用 <https://www.gyan.dev/ffmpeg/builds/>）。
- 用 winget 安装：

```powershell
winget install Gyan.FFmpeg
```

- 装完新开一个终端，确认 `ffmpeg -version` 能跑；如果提示找不到，就在插件配置里把 `ffmpegPath` 写成 `ffmpeg.exe` 的绝对路径，然后重启 DSH。

## 安装

### 一键包（Windows）

1. 解压压缩包到任意目录；
2. 双击 `install.cmd`；
3. 想先看它要做什么，就在 PowerShell 里跑 `.\install.ps1 -DryRun`（不会改任何东西）。

脚本会找 `dsh` 命令、校验 SHA256、备份 profile 的 `package.json`，再装进 `desktop` profile。装完**重启 DSH**。

### npm

```powershell
dsh plugin --profile desktop add dsh-whale-gaze@0.2.1
```

## 卸载

```powershell
dsh plugin --profile desktop remove dsh-whale-gaze
```

卸载不会删除已经落盘的快照；要清干净就把 `%USERPROFILE%\.dsh\whale-gaze` 整个目录删掉。

## 许可

MIT © 2026 Lh1314-China
