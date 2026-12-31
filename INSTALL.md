# 安装和更新 SPEED 0.7.1

[返回主页](README.md)　·　[Windows](#windows)　·　[Mac](#mac)　·　[存档](#saves)　·　[联网检查](#auto)

<a id="auto"></a>
## 已安装 0.6.2 的玩家

启动原来安装的游戏，等它读完 [GitHub 签名清单](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/latest/download/update.json)。有更高版本时，先核对弹窗中的版本号和下载量。选择「现在更新」后，游戏自动下载、校验、安装并重新启动。选择「继续游戏」可暂缓本次更新。断网时可离线游玩。

启动器先用内置公钥验证清单，再核对每个文件的字节数和 SHA-256。Windows 0.6.2 用专用差分包，Mac 用完整应用。无需下载 JSON 或登录 GitHub。更早版本需要先手动升级，独立试玩包不会覆盖正式安装。

<a id="patch"></a>
<a id="files"></a>
## Windows 手动下载清单

只下载对应一列中打勾的文件，放到同一个空文件夹。保留原名与分卷编号。不要双击或解压数字分卷。下载中断、文件被改名或误下 Source code 时，请返回[正式发布页](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.7.1)核对。

| 文件 | 字节 | 0.6.2 升级 | 0.5.1 升级 | 新装、修复或 0.6.1 |
| --- | ---: | :---: | :---: | :---: |
| [Speed_0.7.1_Win64_Setup.exe](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_Setup.exe) | 321,536 | ✓ | ✓ | ✓ |
| [Speed_0.7.1_Win64_From062.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_From062.001) | 1,750,061,384 | ✓ | — | — |
| [Speed_0.7.1_Win64_From062.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_From062.002) | 1,271,452,046 | ✓ | — | — |
| [Speed_0.7.1_Win64_Update.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_Update.001) | 1,750,054,888 | — | ✓ | ✓ |
| [Speed_0.7.1_Win64_Update.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_Update.002) | 1,750,000,000 | — | ✓ | ✓ |
| [Speed_0.7.1_Win64_Update.003](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_Update.003) | 1,750,000,000 | — | ✓ | ✓ |
| [Speed_0.7.1_Win64_Update.004](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_Update.004) | 157,952,491 | — | ✓ | ✓ |
| [Speed_0.7.1_Win64_Base.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_Base.001) | 1,750,000,000 | — | — | ✓ |
| [Speed_0.7.1_Win64_Base.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_Win64_Base.002) | 1,181,333,600 | — | — | ✓ |
| 合计 | | 3.02 GB | 5.41 GB | 8.34 GB |

<a id="windows"></a>
### 安装、修复与换盘

1. 关闭游戏，备份[个人资料](#saves)，按上表下载并[核对校验值](#verify)。
2. 双击 `Speed_0.7.1_Win64_Setup.exe`，按安装器提示操作。既有安装请确认显示的是原安装位置。目标盘建议至少预留 9 GB 暂存空间，自动更新还需在系统盘留出补丁下载空间。如果旧目录正被占用，退出游戏和打开该目录的程序后重试，或用安装器的「安装并迁移」选择新的空目录。
3. 需要修复时使用完整安装列。在原目录选「修复游戏」，换盘时用「安装并迁移」。安装时请勿删除原目录。
4. 从开始菜单或桌面打开游戏。全屏显示异常时选「SPEED · 窗口模式」。推荐从休闲赛选站，再选玩法与车辆。

<a id="mac"></a>
## Mac 维护版

下载 [Speed_0.7.1_macOS_Universal.zip](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/Speed_0.7.1_macOS_Universal.zip)。保留原三站和用户设置，更新电脑车手及宿敌记录。新增的三条赛道、风洞和电影导演目前在 Windows 桌面版提供。

Intel 和 Apple 芯片使用同一 ZIP。退出游戏后用访达解压，保留权限和框架链接。将旧应用移入备份目录，再把完整的 Speed.app 拖入可写的应用目录。原有存档保留在用户资源库。此版本未获 Apple 公证，尚未完成 Mac 真机启动和 Metal 画面验证。如系统提示损坏或风险，请停止运行并核对来源。

<a id="saves"></a>
## 存档和设置

| 平台 | 退出游戏后备份整个目录 |
| --- | --- |
| Windows 正式版 | `%LOCALAPPDATA%\HMH\Speed\Saved` |
| Mac | `~/Library/Application Support/Speed/WorldSeries` |

Windows 旧版 Stage05 保留原件，兼容记录会补入 Stage06，已有记录优先。0.6.x 直接沿用 Stage06。宿敌、调校与影子圈保存在 Stage06 下的 Series07。导出视频位于 Series07 下的 Studio/Exports。不要把个人资料放进 Game 目录。
 
<a id="verify"></a>
## 如何核对下载文件

下载同一发布页的 [SHA256SUMS.txt](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.7.1/SHA256SUMS.txt)，将文件名对应的 64 位校验值和本机计算结果逐项比较，字母大小写不影响结果。不同就停止安装，重新下载对应文件。Windows 安装器没有 Authenticode 发行者证书，请核对来源。

在 Windows 下载文件夹的地址栏输入 `powershell` 并回车，运行下面的命令。参阅 [Microsoft 文件校验说明](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.utility/get-filehash)。

```powershell
Get-ChildItem -File -Filter 'Speed_0.7.1_Win64_*' | Get-FileHash -Algorithm SHA256 | Format-List Path,Hash
```

在 Mac 打开终端，运行下面的命令。若文件在其他位置，可先键入 `shasum -a 256 `，把 ZIP 拖进终端并回车。

```sh
shasum -a 256 "$HOME"/Downloads/Speed_0.7.1_macOS_*.zip
```

<a id="lan"></a>
## 在同一个局域网一起玩

1. 电脑端请使用同版并选择各自支持的赛道，建议同平台组队。所有人安装 0.7.1，连接到同一可信局域网。支持 2 至 6 位真人，电脑补齐 11 个车位。Windows 主页按 N 或右肩键，Mac 选择“局域网比赛”。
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
| 找不到改键或按了没反应 | 确认运行的是 0.7.1，退出其他映射软件。进入手柄按键页，先选动作并确认，再按新键。 |
| 换挡失败 | 查看变速箱是否为手动。降挡转速过高会被保护机制拒绝，减速后重新按一次。 |
| 转向太快或观察颠倒 | 可把转向灵敏度调到 20%，检查上下观察方向和左右手布局。 |
| 只下载到文档 | 打开[发布页](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.7.1)，下载上表中的游戏文件。Source code 压缩包只有仓库页面与图片。 |

[返回主页](README.md)　·　[查看模式、手柄和练习教程](MODES.md)
