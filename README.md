# SPEED · 山谷大奖赛

**Created by HMH**　|　Windows 10 / 11 x64　|　免费单人赛车游戏　|　简体中文界面

从一次飞驰圈开始，练习山谷赛道的 17 个弯。正赛中，与另外十辆赛车一起发车，根据天气和轮胎状况调整进站计划。

## [下载原版 0.5.1](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/tag/v0.5.1)

[下载第 1 卷 · 1.56 GiB](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.5.1/Speed_0.5.1_Win64_Setup.7z.001)　 · 　[下载第 2 卷 · 1.34 GiB](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.5.1/Speed_0.5.1_Win64_Setup.7z.002)　 · 　[SHA-256 校验值](https://github.com/Minghao-yes/SPEED-Valbrume-GP/releases/download/v0.5.1/SHA256.txt)

1. 两个分卷都要下载。放进同一文件夹，保留以 `.001` 和 `.002` 结尾的原文件名。
2. 用 [7-Zip](https://www.7-zip.org/) 打开 `Speed_0.5.1_Win64_Setup.7z.001`，选择“提取”。第 2 卷会自动读取。
3. 确认解压出的 `Speed_0.5.1_Win64_Setup.exe` 与下方校验值一致，再双击安装。安装后从桌面或开始菜单启动 SPEED。

GitHub 自动生成的 “Source code” 压缩包仅包含本页说明。游戏安装程序在上方两个分卷中。

## 开始比赛

需要支持 DirectX 12 和 Shader Model 6 的显卡。首次启动会校验文件、加载资源。若出现全屏显示问题，可以从开始菜单选用窗口模式。

- **练习**　自由刷圈不限圈数。按 G 切换对照车，按 Y 重练，也可以单练弯道和进站时机。
- **正赛**　11 辆赛车，可选 10、12、16 圈。赛前查看天气预报和战术评分，比赛中可调整轮胎和进站时间。
- **手柄**　DualSense 支持直接连接，无需 Steam。推荐 USB 数据线。若同时开了映射软件，请先退出，以免重复输入。扳机与振动可在设置中调整。

| 操作 | 键盘 | DualSense |
|---|---|---|
| 确认 / 返回 | Enter / Esc | × / ○ |
| 加速 / 制动 | W / S | R2 / L2 |
| 转向 | A / D | 左摇杆 |
| 预约或取消进站 | J | L1 |
| 选择轮胎 | K | 十字键左 |
| 切换机位 | C | △ |

## 文件校验与修复

将 PowerShell 切换到安装程序所在目录，运行 `Get-FileHash .\Speed_0.5.1_Win64_Setup.exe -Algorithm SHA256`。原版安装程序共 3,116,475,789 字节，SHA-256 为

```text
8bf1cabe90724e9f49bbe05602314c51bae45e9abec65ba76902bdcacb9e4e17
```

若校验失败，请重新下载损坏的分卷。游戏安装后如有文件缺失，可以重新运行安装程序选择“修复游戏”。

游戏免费供个人安装游玩。赛道、车队、车手及赛事均为游戏设定。第三方素材署名和使用条款随安装程序提供，第三方许可授予的权利不受影响。
