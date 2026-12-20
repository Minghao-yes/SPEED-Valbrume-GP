# SPEED · 世界大奖赛

**0.6.2**　｜　Created by HMH　｜　简体中文　｜　Windows 与 Mac　｜　单机和 2 至 6 人局域网

[更新与安装教程](INSTALL.md)　·　[驾驶模式和比赛玩法](MODES.md)　·　[把换挡设在 ABXY](MODES.md#pad)　·　[自动更新原理](#auto)　·　[本次发布](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.6.2)

## 已经装过游戏，选一条补丁直升 0.6.2

**先退出游戏，保留原安装和存档。** 第一版可直接更新，不必先装第二版。旧版本都要手动更新这一次，以后启动游戏会自动检查新版。

| 你现在的版本 | 下载这一行的全部文件 | 合计 | 教程 |
| --- | --- | ---: | --- |
| **Windows 第一版 0.5.1** | [安装器](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Setup.exe) · [Update.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Update.001) · [Update.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Update.002) | 2.56 GB | [安装步骤](INSTALL.md#patch) |
| **Windows 第二版 0.6.1** | [安装器](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Setup.exe) · [From061.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_From061.001) | 170.5 MB | [安装步骤](INSTALL.md#patch) |
| **Mac 第二版 0.6.1** | [更新助手 ZIP](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_macOS_From061.zip) | 2.75 MB | [安装步骤](INSTALL.md#macpatch) |

Windows 每行的文件全部下载到同一个空文件夹，保留原名，直接双击 **Setup.exe** 结尾的文件，不用解压分卷。Mac 下载本行 ZIP 后在访达解压，打开 **Speed Update.app** 并选择原版 **Speed.app**。

[怎么查版本和核对文件](INSTALL.md)　·　[存档在哪](INSTALL.md#saves)　·　[校验清单](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/SHA256SUMS.txt)

### 第一次玩、重装或修复

| 系统 | 新装或修复需要的文件 | 合计 | 教程 |
| --- | --- | ---: | --- |
| **Windows 10 / 11 x64** | [安装器](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Setup.exe) · [Update.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Update.001) · [Update.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Update.002) · [Base.001](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Base.001) · [Base.002](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_Win64_Base.002) | 5.49 GB | [安装步骤](INSTALL.md#windows) |
| **Mac · Intel / Apple 芯片** | [完整 ZIP](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/Speed_0.6.2_macOS_Universal.zip) | 2.00 GB | [安装步骤](INSTALL.md#mac) |

Mac 游戏和更新助手均为临时签名的双架构测试版，未经 Apple 公证，尚未在 Mac 真机验证。请阅读[兼容性与签名说明](INSTALL.md#macnotice)。GitHub 自动提供的 Source code 压缩包里只有文档和图片。

<a id="auto"></a>
## 这次装好，以后怎么收到新版

以后不用反复来 GitHub 看有没有新版、自己判断该下载哪些分卷。启动 SPEED 就会检查，有新版本才询问是否更新。弹窗里会列出版本号、更新内容和下载大小。点 **现在更新**，游戏会下载安装并重新启动。想先跑一场就点 **继续游戏**。

| 时机 | 游戏会做什么 |
| --- | --- |
| 启动时 | 通过 HTTPS 读取本项目 GitHub Releases 最新正式版的 `update.json`，先验签，再在本机比较版本号。检查时无需登录，也不上传存档或按键设置。 |
| 发现新版本 | Windows 按当前版本选择匹配的补丁，无匹配时选择完整包。Mac 自动更新使用完整应用。玩家确认后才下载游戏文件。 |
| 下载完成 | 逐个核对文件长度和 SHA-256，再检查安装内容。先准备好新版文件，再替换旧版，个人存档留在用户目录。 |
| 断网、超时、地址打不开或校验失败 | 会弹出中文提示，说明发生了什么。点“继续游戏”即可。**离线不影响已安装版本的单机游玩。** 下次正常启动再检查。 |

更新跟着本仓库的正式发布走。每次发布时，开发者会把游戏文件和签名清单一起放到 GitHub Releases 并设为最新正式版。只改网页、上传草稿或发布预览版不会触发游戏更新。玩家不需要手动下载或打开 `update.json`。

[自动更新操作和失败处理](INSTALL.md#auto)

## 这次改了什么

### 自己选升挡和降挡键

打开 **设置 → 手柄和按键 → 手柄按键**。在改键页手柄按 **Y** 就是 **A 升挡、X 降挡**。也可以逐项选择，确认后直接按想用的键。A、B、X、Y 均可。已占用的键会和原键交换，菜单操作不变。设置升降挡会自动打开手动换挡。

| A 升挡、X 降挡 | 也可以 B 升挡、Y 降挡 |
| --- | --- |
| ![手柄面键换挡预设](shots/pad-ax.png) | ![自定义升降挡示例](shots/pad-by.png) |

[查看图文操作和恢复默认的方法](MODES.md#pad)

<a id="camera"></a>
### 棱锋 R 的车载高位视角

旧机位落在了封闭车顶下面。现在会按车身类型安排高位镜头，保留车头作参照。复查了 6 辆开轮方程式、6 辆凌霄 X1 和 3 辆超跑的高位视野。Windows 回头看时也调整了尾翼附近的机位。

| 调整前，车顶遮住前方 | 0.6.2，同一位置看清发车直道 |
| --- | --- |
| ![旧版棱锋 R 高位视角，车顶遮挡](shots/high-before.png) | ![新版棱锋 R 高位视角，前路清晰](shots/high-after.png) |

### 纯模拟更适合键盘和手柄

以前按键给油和转向来得太快，后轮在加速或重刹时容易失去侧向抓地，车尾一滑就会越转越快。新版让转向和油门更渐进，调整前后制动力分配和后轮抓地，甩尾过大时减缓车身旋转。自己控制方向、刹车和挡位的乐趣还在。雨天猛踩油门或重刹仍会打滑、锁轮。

| 想怎么开 | 选择 |
| --- | --- |
| 先熟悉赛道 | **新手**，转向和刹车有辅助，默认自动挡，按住 W 或右扳机就能出发。 |
| 自己控制方向和刹车 | **标准**，保留防抱死与牵引控制，可自行选择换挡方式。 |
| 多练一点手动操作 | **纯模拟**，默认手动挡、关闭参考线，不提供自动转向、自动刹车、防抱死和牵引控制。也可以单独调整为自定组合。 |

第一次推荐 **练习 → 澜湾港 → 干地**。怕忙不过来，先用标准模式练换挡。键盘用短按修方向，手柄从 20% 转向灵敏度起步。已有个人设置会保留。

[选一种驾驶方式，练好第一个弯](MODES.md#driving)

## 选一场比赛

| 玩法 | 车型和规则 | 回溯 |
| --- | --- | --- |
| 练习 | 熟悉路线、比较个人最好成绩，也能练进站和弯道 | 可重练 |
| 积分赛 | 同组方程式，车损、旗号和进站，单场前十计分 | 关闭 |
| 休闲赛 · 常规竞速 | 同组方程式，保留正赛规则，不计分 | 开放 |
| 休闲赛 · 车辆乱斗 | 流萤 GT、曜澜 V12、棱锋 R 同场。可碰撞，无车损、进站、换胎和旗号，不计分 | 开放 |

**开超跑**选“正赛 → 休闲赛 → 车辆乱斗”。**和朋友一起比赛**时，所有人安装同一版本，接入同一可信局域网。Windows 主页按 N，Mac 选择局域网比赛。房主开房，朋友通过局域网地址和六位房间码加入。电脑补齐 11 辆车，休闲赛可全员投票回溯。

[练习与正赛详细规则](MODES.md#race)　·　[开房、加入与掉线处理](INSTALL.md#lan)

![车辆乱斗的同机测试房间，实际请以房主显示的地址和房间码为准](shots/room.jpg)

## 赛道与赛车图鉴

![云栖徽州实机画面，雨中进入水墨路段](shots/ink.jpg)

| 雨线山谷 · 5.993 km | 澜湾港 · 5.169 km | 云栖徽州 · 6.827 km |
| --- | --- | --- |
| ![山谷赛道](shots/valley.jpg) | ![海桥和灯塔](shots/harbour.jpg) | ![徽州山水与建筑](shots/village.jpg) |
| 林间长弯，雨天留心低洼处的积水 | 越过海桥，提前为七号弯的出弯加速找位置 | 穿行石坊和临水村落，过坡顶时稳住车身 |

选站时可以看实机导览和弯道图。云栖徽州有多段画风切换，山石、建筑、车漆和雨滴逐渐入画。水墨效果只改变呈现方式。

### 选车与调校

两类方程式各有六支车队，开轮方程式和凌霄 X1 各自同组比赛。X1 带有主动气动部件和能量管理。车库可环视赛车，固定参照后切换车队，通过实测雷达图比较直道、弯速与制动表现。底板离地高度、俯仰、侧滑和前车尾流都会影响下压力。

| 开轮方程式 · 两队实测对比 | 凌霄 X1 · 六项性能雷达图 |
| --- | --- |
| ![开轮方程式的赛道实测数据](shots/garage.jpg) | ![凌霄 X1 的雷达图，浅黄线代表对照车队](shots/radar.jpg) |

Windows 车库按 **Tab** 固定参照，用左右方向键换车，按 **F** 在雷达图和实测数据间切换。图上越靠外表现越好。看数字时，制动距离和加速用时越小越好。

| 流萤 GT | 曜澜 V12 | 棱锋 R |
| --- | --- | --- |
| ![流萤 GT](shots/luce.jpg) | ![曜澜 V12](shots/mare.jpg) | ![棱锋 R](shots/vector.jpg) |
| 圆润的拱顶和收尾，V8 | 长车头、后移座舱和侧排气，V12 | 前移座舱、楔形侧面和高尾翼，V10 |

三款超跑各有自己的方向盘、车漆与花纹选择。转向时车身会逐步侧倾。纯模拟下大油门出弯可能让后轮失去抓地力，试着回收油门，轻微反打来恢复方向。

<details>
<summary>从超跑驾驶舱驶入水墨世界</summary>

![弯道参考线和超跑方向盘，云栖徽州驾驶舱视角](shots/cockpit.jpg)

</details>

## 测试范围与反馈

- Windows 使用第一版和第二版发布包分别安装旧游戏，再只用对应补丁升级。两条路径和全新安装得到相同的文件清单。检查了设置、键位、车漆、练习和计时记录，以及补丁损坏时的旧版保护。
- 手柄使用模拟输入和虚拟设备测试。真实手感、蓝牙稳定性和跨电脑联机表现仍待更多玩家验证。Windows 版使用 Unreal Engine，Mac 版使用 SDL 与 Metal，两端共享比赛模拟、赛道和赛车模型，菜单与光影有差别。
- Mac 的应用包已做双架构和资源检查，增量重建结果与完整应用内容一致。更新助手的系统授权、原位替换、游戏启动与 Metal 画面仍需真机验证。

遇到问题时请附系统、显卡或芯片型号、游戏版本、手柄和连接方式、赛道、天气、机位和复现步骤。截图前请遮挡个人路径、网络地址与房间码。

[重要文件校验值](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.6.2/SHA256SUMS.txt)　·　[第二版和旧版离线预览](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.6.1)　·　[第一版](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.5.1)

游戏免费供个人安装游玩。赛道、车队、车手和赛事均为游戏设定。第三方素材署名和使用条款随游戏提供，第三方许可授予的权利不受影响。
