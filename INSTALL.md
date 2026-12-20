# 安装 SPEED 0.6.1

[返回游戏主页](README.md)　·　[查看发布页](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.6.1)　·　[文件校验值](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/SHA256SUMS.txt)

[Windows 更新](#patch)　·　[Windows 新装和修复](#windows)　·　[Mac](#mac)　·　[联机](#lan)　·　[常见问题](#help)

<a id="files"></a>
## Windows 文件清单

Windows 10 或 11，64 位，显卡需要支持 DirectX 12 和 Shader Model 6。请先退出游戏，包括窗口模式。建议新建一个空的下载文件夹，存放本次安装文件。

| 文件，点击下载 | 完整 0.5.1 用户 | 新装或修复 |
| --- | :---: | :---: |
| [Speed_0.6.1_Win64_Setup.exe](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/Speed_0.6.1_Win64_Setup.exe) | ✓ | ✓ |
| [Speed_0.6.1_Win64_Update.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/Speed_0.6.1_Win64_Update.001) | ✓ | ✓ |
| [Speed_0.6.1_Win64_Update.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/Speed_0.6.1_Win64_Update.002) | ✓ | ✓ |
| [Speed_0.6.1_Win64_Base.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/Speed_0.6.1_Win64_Base.001) | | ✓ |
| [Speed_0.6.1_Win64_Base.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/Speed_0.6.1_Win64_Base.002) | | ✓ |
| 总计 | 2.38 GiB | 5.11 GiB |

**把所需文件放在一起，保留原名，直接运行安装器。** 安装器自己读取分卷。无需解压、拼接或安装 7-Zip。浏览器若在文件名后加了 `(1)`，请核对下载是否完整再恢复原名。

<a id="patch"></a>
## 已经安装 0.5.1，如何更新

1. 保留旧游戏。使用原来安装时的 Windows 账户。只有旧版下载包、已卸载、从其他版本升级或希望整包修复，请按下方完整安装流程操作。
2. 下载[表格](#files)前三项，安装器和两卷 Update。用同一发布页的清单[核对文件](#verify)。
3. 双击 `Speed_0.6.1_Win64_Setup.exe`。识别到完整旧版后，窗口会显示“差分更新”。核对最终路径和剩余空间，选择“更新游戏”。
4. 如需换盘，点“更改位置”，选择目标文件夹。例如选择 `D:\Games`，游戏放在 `D:\Games\Speed`。确认“安装并迁移”后，安装器会先验证新位置的文件，再移除原位置的游戏文件。
5. 完成后从开始菜单或桌面启动 SPEED。旧版个人记录会保留，第二版使用独立的 Stage06 档案。进入主页，能看到赛道导览和车辆乱斗等新内容。

如果提示没有可复用的安装，保留前三个文件，再补两卷 Base 即可。旧版游戏文件有修改或不完整时也请使用五个文件。

<a id="windows"></a>
## Windows 首次安装、修复与换盘

1. 下载[表格](#files)全部五个文件，放在同一文件夹。[核对 SHA-256](#verify) 后双击安装器。
2. 直接安装到当前账户的默认位置，或点“更改位置”选 D、E、F 等本地盘。建议选择空的游戏目录，避免系统和程序目录。窗口会列出最终路径、可用空间和所需空间，下载文件另占空间。
3. 选“安装游戏”。修复同一版本请选择“修复游戏”。如要迁移，确认原位置和新位置后选择“安装并迁移”。修复也需要容纳一套临时游戏文件。
4. 完成后点击“启动 SPEED”。首次加载会校验文件并准备赛道资源。全屏显示异常时，在开始菜单选择“SPEED · 窗口模式”。
5. 在游戏主页选择练习。推荐先保留新手模式，选澜湾港、晴天，按住 W 或右扳机。方向辅助和制动辅助会帮你熟悉赛道。Esc 暂停，选择设置即可调转向。
6. 卸载时使用 Windows 设置中的“应用”。个人数据保留在 `%LOCALAPPDATA%\HMH\Speed\Saved\Stage06`。安装到其他盘也能沿用同一账户的设置。

<a id="mac"></a>
## Mac 完整版 · Intel 与 Apple 芯片测试版

面向 macOS 12 及以上并支持 Metal 的 Mac。Intel 和 Apple 芯片使用同一份原生双架构程序。Mac 端采用 SDL 3 与 Metal，使用共用的游戏模拟和资源，菜单与光影表现和 Windows 有差别。

1. 下载 [Speed_0.6.1_macOS_Universal.zip](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/Speed_0.6.1_macOS_Universal.zip)（1.86 GiB），只需要这一个游戏文件。建议保留原 ZIP 供校验。
2. [核对 SHA-256](#verify) 后用访达双击解压。请在 Mac 上解压，以保留可执行权限和框架链接。
3. 将解压出的整个 `Speed.app` 拖到“应用程序”或其他可写入的本地文件夹。保留旁边的“开始游戏.txt”供查阅。
4. 打开 Speed.app。主页选择“自由练习”，方向键调整，回车确认，Esc 返回。首次进入赛道需要准备着色器。如遇卡顿可在驾驶设置里选择“流畅”。
5. 驾驶设置与车漆位于 `~/Library/Application Support/Speed/WorldSeries`。访达按 ⇧⌘G 可以前往该文件夹。

**签名和测试范围**　本版本使用本地临时签名，尚无 Apple 开发者 ID 签名与公证。已检查两个架构、签名覆盖、ZIP 内容和权限，未在真实 Mac 上完成启动与驾驶测试。如果系统阻止打开，请保留安全设置，参考 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。若提示已损坏或存在风险，请停止运行并核对来源和校验值。

<a id="verify"></a>
## 如何核对下载文件

请使用同版本的 [SHA256SUMS.txt](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/SHA256SUMS.txt)。将文件名对应的 64 位校验值与本机结果比较，字母大小写不影响结果。发现不一致时请停止安装，重新下载对应文件。Windows 安装程序尚无 Authenticode 发行者证书，请核对发布来源。

在 Windows 下载文件夹的地址栏输入 `powershell` 并按回车，运行以下命令。每个文件的完整路径和校验值会分行显示。参阅 [Microsoft 文件校验说明](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.utility/get-filehash)。

```powershell
Get-ChildItem -File -Filter 'Speed_0.6.1_Win64_*' | Get-FileHash -Algorithm SHA256 | Format-List Path,Hash
```

Mac 如将 ZIP 存在“下载”，在终端运行以下命令。其他位置可先键入 `shasum -a 256 `，再把 ZIP 从访达拖进终端并回车。

```sh
shasum -a 256 "$HOME/Downloads/Speed_0.6.1_macOS_Universal.zip"
```

<a id="lan"></a>
## 在同一个局域网一起玩

1. 每个人都安装 0.6.1，连接到同一可信局域网。支持 2 至 6 位真人，电脑补齐 11 个车位。Windows 主页按 N 或右肩键，Mac 选择“局域网比赛”。
2. 房主选择玩法、车型组别、赛道、天气与距离，创建房间。把游戏显示的局域网 IPv4 地址和六位房间码告诉同场朋友。
3. 其他玩家选“加入房间”。Windows 可按 Tab 切换。填入地址并确认，再填房间码并确认。方程式只允许同一组别。车辆乱斗可用左右切换超跑，Q / E 或肩键调整配色。
4. 选好驾驶模式后按回车就绪。所有人就绪后房主再按回车发车。Tab 可取消就绪。联机中打开菜单时比赛继续，电脑暂时代驾。
5. 两种休闲玩法都可申请集体回溯，Windows 按 Insert，Mac 按 R。其他人用同样的键同意。8 秒内全票通过后回到申请前约 10 秒，倒数 3 秒恢复驾驶。投票期间比赛继续，超时、掉线或已有车手冲线时无法执行。积分赛不允许回溯。

只在可信的专用网络允许本地游戏通信。房主使用 TCP 37496，无需公网端口映射。此版无互联网匹配和房主迁移。掉线时游戏会尝试重连，房主离开后本场结束。不同电脑之间的稳定性仍待更多实机验证。

<a id="help"></a>
## 常见问题

| 现象 | 处理方式 |
| --- | --- |
| 找不到分卷 | 核对文件名、大小、所在目录和校验值。首次安装要五个文件。旧版 7z 分卷仅供安装 0.5.1。 |
| 空间不足或安装目录不可用 | 选“更改位置”，换到空间充足、能写入的本地文件夹。安装器会显示最终路径。 |
| 手柄操作重复或乱跳 | 退出额外的手柄映射程序，重新连接一个手柄。DualSense 可优先使用 USB 数据线。 |
| 转向太快或视角颠倒 | 驾驶设置中恢复新手推荐，继续向左拖动转向滑杆。手柄设置中将上下视角设为正常。 |
| 选错玩法 | 休闲模式下才有车辆乱斗。要体验旗号与进站，可玩积分赛或休闲常规竞速。 |
| 搜不到房间 | 直接输入房主局域网地址与房间码，确认版本一致，排查访客网络隔离和本地网络权限。 |
| 只下载到说明文件 | 在 [Releases](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.6.1) 选游戏文件。Source code 仅包含仓库页面和图片。 |

[离线预览和图文驾驶指南](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.1/Speed_0.6.1_Preview.zip) 可单独下载。完整解压，保留两个网页和 Media 文件夹的相对位置，再双击“实机预览”或“驾驶指南”网页。这个包不含游戏程序。

<details>
<summary>查看旧版 0.5.1 说明与原始校验值</summary>

[0.5.1 发布页](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.5.1) 的两卷 7z 需放在一起，用 7-Zip 从第 1 卷提取。原版安装程序共 3,116,475,789 字节，SHA-256 如下。

```text
8bf1cabe90724e9f49bbe05602314c51bae45e9abec65ba76902bdcacb9e4e17
```

</details>
