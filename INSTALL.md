# 安装和更新 SPEED 0.6.2

[返回主页](README.md)　·　[下载页](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.6.2)　·　[模式和操作](MODES.md)　·　[校验清单](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/SHA256SUMS.txt)

[Windows 更新](#patch)　·　[Windows 新装和修复](#windows)　·　[Mac 更新](#macpatch)　·　[Mac 新装](#mac)　·　[自动更新](#auto)　·　[存档](#saves)　·　[校验](#verify)　·　[联机](#lan)　·　[常见问题](#help)

> **已装旧版先保留游戏，退出后再更新。** 第一版和第二版各有一条直达 0.6.2 的路径，选一条即可。0.5.1 和 0.6.1 还没有内置更新功能，这次需要手动安装一次。以后打开 0.6.2 就会自动检查。

## 先确认自己用哪一版

| 当前情况 | 跳到这里 | 本次下载 |
| --- | --- | ---: |
| Windows 第一版 0.5.1 已安装 | [安装器和两卷 Update](#patch) | 2.56 GB |
| Windows 第二版 0.6.1 已安装 | [安装器和一卷 From061](#patch) | 170.5 MB |
| Windows 首次安装、修复、安装过其他版本或缺少原文件 | [安装器和四个分卷](#windows) | 5.49 GB |
| Mac 第二版 0.6.1 的 Speed.app 仍在 | [Mac 更新助手](#macpatch) | 2.75 MB |
| Mac 首次安装、重装或没有原应用 | [完整应用](#mac) | 2.00 GB |

Windows 可在“设置 → 应用 → 已安装的应用”里查找 SPEED，也可以右键安装目录内的 `Game\Speed.exe`，打开“属性 → 详细信息”查看产品版本。Mac 在访达选中 `Speed.app`，按 ⌘I 查看版本。第一版只发布过 Windows 版。

只有旧安装包、尚未安装的 Windows 玩家可以直接下完整版。如果手头已经有完整旧安装包，也可以先正常安装旧版，再运行对应补丁。只把旧压缩包放在补丁旁边无法提供补丁需要的原文件。

<a id="files"></a>
## Windows 文件清单

使用 64 位 Windows 10 或 11，显卡需支持 DirectX 12 和 Shader Model 6。先在“下载”里新建一个空文件夹，同一列所有带 ✓ 的文件都放到这里。安装位置需额外留出约 6 GB，建议至少 7 GB。如果下载和安装在同一个盘，先把下载大小也加进去。

| 点击文件名下载 | 从第一版 0.5.1 | 从第二版 0.6.1 | 全新安装或修复 |
| --- | :---: | :---: | :---: |
| [Speed_0.6.2_Win64_Setup.exe](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Setup.exe) | ✓ | ✓ | ✓ |
| [Speed_0.6.2_Win64_From061.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_From061.001) | | ✓ | |
| [Speed_0.6.2_Win64_Update.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Update.001) | ✓ | | ✓ |
| [Speed_0.6.2_Win64_Update.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Update.002) | ✓ | | ✓ |
| [Speed_0.6.2_Win64_Base.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Base.001) | | | ✓ |
| [Speed_0.6.2_Win64_Base.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Base.002) | | | ✓ |
| 共计 | 3 个 | 2 个 | 5 个 |

保留完整文件名，**双击 Setup.exe 结尾的文件**。安装器会读取同目录的分卷。无需手动解压、合并分卷或安装 7-Zip。浏览器若加了 `(1)`，请先核对文件大小和[校验值](#verify)，再恢复原名。

<a id="patch"></a>
### Windows 旧版直升

1. 退出游戏和其他安装窗口，登录当初安装时使用的 Windows 账户。先看[存档位置](#saves)，需要备份时复制整个 Saved 文件夹。请保留原安装目录。
2. 按[清单](#files)选一列。**第一版**选 Setup.exe、Update.001、Update.002。**第二版**选 Setup.exe、From061.001。不要混用旧发布页的文件。
3. [核对下载文件](#verify)后双击 `Speed_0.6.2_Win64_Setup.exe`。窗口应显示“差分更新”。核对原安装位置、剩余空间，点“更新游戏”。
4. 等待文件复核、写入和更新完成。若要换盘，点“更改位置”，选择新的空目录。选择 `D:\Games` 后会安装至 `D:\Games\Speed`，核对新旧位置再点“安装并迁移”。
5. 选择“启动 SPEED”。打开设置，检查原有转向灵敏度、按键和车漆，进入“手柄和按键”确认能看到“手柄按键”。更新测试中，两版都可直接到 0.6.2。

如果提示补丁不匹配，先检查版本和账户。仍未识别时，新建空目录，使用完整版那一列的五个文件。第一版玩家可沿用已下载的本版 Update 两卷，第二版的 From061 不能代替 Update。

<a id="windows"></a>
### Windows 首次安装、修复与换盘

1. 下载[完整安装列](#files)的 Setup.exe、Update 两卷、Base 两卷。将五个文件放在一起并[核对校验值](#verify)。
2. 双击安装器。可用默认位置，或点“更改位置”选其他可写入的本地盘。确认窗口中的最终路径和所需空间。
3. 点“安装游戏”。游戏损坏时在原目录点“修复游戏”。已安装并希望换盘时选择“安装并迁移”。修复和更新都要先存放一套新文件。
4. 安装完成后点“启动 SPEED”。以后从开始菜单或桌面启动。全屏显示异常可选开始菜单中的“SPEED · 窗口模式”。
5. 第一次推荐在主页选练习，选择澜湾港、干地、新手、全自动。按住 W 或右扳机出发，按 Esc 暂停。想换手柄按键可看[图文操作](MODES.md#pad)。
6. 卸载请用 Windows 设置中的“应用”。正常存放在用户目录的设置和记录会保留。

<a id="macpatch"></a>
## Mac 第二版更新

适用于保留了原版 0.6.1 `Speed.app` 的 Intel 和 Apple 芯片用户。完整更新需要在原应用旁边写入一个新应用，请留出至少 4 GB 空间。如果应用在只读磁盘映像中，先把它复制到可写的本地文件夹。

1. 完全退出 SPEED。先查看[签名和测试范围](#macnotice)，下载 [Speed_0.6.2_macOS_From061.zip](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_macOS_From061.zip)（2.75 MB）。
2. [核对校验值](#verify)，在 Mac 访达双击解压，打开 **Speed Update.app**。选择“选择旧版”，再选原来的 **Speed.app**。不要选择更新助手本身。
3. 等待完成提示。助手会校验原应用，用五个更新文件和原有资源重建新版，复核完整应用后在原位置替换。旧版将留在旁边的 `Speed 0.6.1 Backup.app`。已有同名备份时请先移到别处。
4. 在访达选中原位置的 `Speed.app`，按 ⌘I 确认版本号为 0.6.2，再打开游戏。检查车漆和设置。若补丁校验失败请保留旧应用，改用下方完整包。

<a id="mac"></a>
## Mac 完整安装和覆盖升级

适用于 macOS 12 及以上并支持 Metal 的 Mac。Intel 与 Apple 芯片共用一个双架构 ZIP。建议解压前预留至少 7 GB 可用空间。

1. 下载 [Speed_0.6.2_macOS_Universal.zip](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_macOS_Universal.zip)（2.00 GB），仅需这一个文件。检查[校验值](#verify)。
2. 在 Mac 访达双击 ZIP 解压，保留可执行权限和框架链接。若浏览器已自动解压，先确认下载来源和文件完整。
3. 将整个 **Speed.app** 拖入“应用程序”或自己可写入的本地文件夹。覆盖升级前先退出旧游戏，将旧应用移到备份目录。保留旁边的“开始游戏.txt”供查阅。
4. 打开 Speed.app。主页选自由练习，方向键选择、回车确认、Esc 返回。首次进入赛道会准备图形资源。如遇卡顿可在驾驶设置把画质调到“流畅”。
5. 启动后核对个人设置。两版共用同一用户目录。若想恢复旧应用，请退出游戏后从备份位置取回，保留用户资源库中的设置。

<a id="macnotice"></a>
**Mac 签名和测试范围**　游戏与更新助手均为测试版，使用临时签名，没有 Apple Developer ID 签名和公证。已核对双架构、程序签名覆盖、文件内容、权限和框架链接，并使用旧版应用文件重建新版。尚未在 Mac 真机验证启动、系统授权、替换及 Metal 渲染。若系统拦截，请保留安全设置并参阅 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。若系统提示损坏或风险，请停止运行并核对来源及校验值。

<a id="auto"></a>
## 以后怎么更新

从 0.6.2 起，正常启动时就能发现新版，不用再来网页查版本、找分卷、判断补丁能不能用。无需登录 GitHub、手动打开 `update.json` 或安装后台服务。

### 为什么能自动发现新版

开发者把新版游戏文件、对应补丁和一份签名清单放到同一个 GitHub Release，并将它设为最新正式版。游戏每次都访问同一个[最新清单地址](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/latest/download/update.json)，GitHub 会将访问指向当时的最新正式版。草稿和普通网页修改不会触发更新。

游戏先用内置公钥验证清单签名，再在本机比较版本号。版本相同或更旧时直接进入游戏。版本更新时，游戏根据系统和当前版本选择文件，列出这次的改动和总下载大小。检查只需读取一份小清单，不需要上传个人记录。下载前验证的是清单来源，下载后还要核对每份文件的内容是否和清单一致。

### 弹窗出现后怎么选

1. 有新版时，弹窗显示当前版本、目标版本、更新内容和下载大小。点“现在更新”才开始下载。想先玩就点“继续游戏”。
2. Windows 会优先选择对应版本的补丁，缺少匹配路线时选择完整包。Mac 会下载完整应用。检查和下载阶段可以取消，安装期间请等到游戏重新打开。
3. 下载后会核验签名、文件长度和 SHA-256，再检查安装内容。**断网、超时、地址打不开或校验失败都会弹窗提示。离线不影响当前版本的单机游玩。** 点“继续游戏”即可进入原版，下次正常启动会再次检查。
4. 如果网络恢复后仍无法更新，可按上面的手动步骤安装。原版游戏本身缺文件或被修改时，需要用完整版修复。局域网比赛仍需互通的本地网络与相同版本。

<a id="saves"></a>
## 存档和设置在哪里

| 平台 | 如何找到 |
| --- | --- |
| Windows | 按 Win + R，粘贴 `%LOCALAPPDATA%\HMH\Speed\Saved` 并回车。先退出游戏再备份整个文件夹。 |
| Mac | 在访达按 ⇧⌘G，粘贴 `~/Library/Application Support/Speed/WorldSeries` 并回车，备份整个文件夹。 |

Windows 第一版的 `Stage05` 原件保持不变。安装时将可兼容的驾驶设置、键盘映射、计时、练习和遥测记录复制到 `Stage06`。第一版的山谷纪录归入雨线山谷、原开轮组别和对应车队。若两版都玩过，已有的同名文件优先保留第二版内容。第二版直接沿用 `Stage06`。个人文件不要放进游戏的 `Game` 目录。

请使用同一系统账户，在同一赛道、组别、车队、天气和辅助档位下查看记录。回溯只保留当前比赛内的一段时间，退出比赛后不能接续未完成的比赛。

<a id="verify"></a>
## 如何核对下载文件

下载同一发布页的 [SHA256SUMS.txt](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/SHA256SUMS.txt)，将文件名对应的 64 位校验值和本机计算结果逐项比较，字母大小写不影响结果。不同就停止安装，重新下载对应文件。Windows 安装器没有 Authenticode 发行者证书，请核对来源。

在 Windows 下载文件夹的地址栏输入 `powershell` 并回车，运行下面的命令。参阅 [Microsoft 文件校验说明](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.utility/get-filehash)。

```powershell
Get-ChildItem -File -Filter 'Speed_0.6.2_Win64_*' | Get-FileHash -Algorithm SHA256 | Format-List Path,Hash
```

在 Mac 打开终端，运行下面的命令。若文件在其他位置，可先键入 `shasum -a 256 `，把 ZIP 拖进终端并回车。

```sh
shasum -a 256 "$HOME"/Downloads/Speed_0.6.2_macOS_*.zip
```

<a id="lan"></a>
## 在同一个局域网一起玩

1. 每个人都安装 0.6.2，连接到同一可信局域网。支持 2 至 6 位真人，电脑补齐 11 个车位。Windows 主页按 N 或右肩键，Mac 选择“局域网比赛”。
2. 房主选择玩法、车型组别、赛道、天气与距离，创建房间。把游戏显示的局域网 IPv4 地址和六位房间码告诉同场朋友。
3. 其他玩家选“加入房间”。Windows 可按 Tab 切换。填入地址并确认，再填房间码并确认。方程式只允许同一组别。车辆乱斗可用左右切换超跑，Q / E 或肩键调整配色。
4. 选好驾驶模式后按回车就绪。所有人就绪后房主再按回车发车。Tab 可取消就绪。联机中打开菜单时比赛继续，电脑暂时代驾。
5. 两种休闲玩法都可申请集体回溯，Windows 按 Insert，Mac 按 R。其他人用同样的键同意。8 秒内全票通过后回到申请前约 10 秒，倒数 3 秒恢复驾驶。投票期间比赛继续，超时、掉线或已有车手冲线时无法执行。积分赛不允许回溯。

只在可信的专用网络允许本地游戏通信。房主使用 TCP 37496，无需公网端口映射。此版无互联网匹配和房主迁移。掉线时游戏会尝试重连，房主离开后本场结束。不同电脑之间的稳定性仍待更多实机验证。

<a id="help"></a>
## 常见问题

| 遇到的情况 | 建议 |
| --- | --- |
| 文件名相同却找不到分卷 | 打开文件扩展名显示，检查后缀与浏览器自动添加的空格或 `(1)`。旧版 .7z.001 无法和本次分卷混用。 |
| 原版已改动、选错补丁或文件校验失败 | 停止安装，保留旧游戏，核对下载清单。无法恢复原文件时改用完整安装列。 |
| 空间足够仍写入失败 | 先关闭游戏和其他安装窗口，检查原位置和临时文件所在盘是否都有空间。选择可写入的本地目录。 |
| 自动更新提示服务不可用 | 选择“继续游戏”，网络恢复后重启。GitHub 暂时访问不了也能离线单机。 |
| 找不到改键或按了没反应 | 确认运行的是 0.6.2，退出其他映射软件。进入手柄按键页，先选动作并确认，再按新键。 |
| 换挡失败 | 查看变速箱是否为手动。降挡转速过高会被保护机制拒绝，减速后重新按一次。 |
| 转向太快或观察颠倒 | 可把转向灵敏度调到 20%，检查上下观察方向和左右手布局。 |
| 只下载到文档 | 打开[发布页](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.6.2)，下载上表中的游戏文件。Source code 压缩包只有仓库页面与图片。 |

[返回主页](README.md)　·　[查看模式、手柄和练习教程](MODES.md)
