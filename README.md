# AirPodsDesktop 中文安装版

为 Windows 10/11 x64 用户整理的 AirPods 桌面工具。基于 [SpriteOvO/AirPodsDesktop v0.7.0 Beta](https://github.com/SpriteOvO/AirPodsDesktop/releases/tag/v0.7.0)，由社区独立打包。支持开盖动画、电量显示和托盘快速回连。无需安装 BatteryTray。

## 选择下载文件

在本仓库 **Releases → v0.7.0 → Assets** 中选择需要的文件。日常使用只需下载 EXE。

| 文件 | 用途 |
| --- | --- |
| AirPodsDesktop-0.7.0-Setup-x64.exe | 约 219 MiB，离线安装，含动画和运行组件 |
| AirPodsDesktop-0.7.0-Source.zip | 约 181 MiB，上游源码、安装器源码、构建说明和许可证 |

需要完整源代码时请选上表中的 Source.zip。GitHub 自动生成的 Source code 压缩包只包含本仓库的文件。

## 首次安装

1. 在 Windows 设置中开启蓝牙，打开“蓝牙和设备”，选择“添加设备 → 蓝牙”，将 AirPods 置于配对模式并连接。已配对可跳过。
2. 双击安装程序。安装到当前用户目录，无需管理员权限。安装器没有数字签名，请先核对文件来源和下方 SHA-256。若系统阻止运行，请勿关闭安全防护。
3. 安装程序按蓝牙设备名称识别 AirPods。检测到多副时，按提示选择自己的耳机。如未识别，请在安装后从托盘打开程序，手动绑定耳机并在设置中选择快速连接设备。
4. 安装后程序自动运行，并启用登录启动。点击任务栏右下角的 ∧ 可找到 AirPodsDesktop。以后也可从开始菜单搜索“AirPodsDesktop 便携版”。

## 使用与排查

- **开盖弹窗**　双耳入盒，合盖约 10 秒，再靠近电脑开盖。设备连接并收到蓝牙广播后可显示动画和电量。具体读数取决于型号、固件和充电盒状态。
- **快速回连**　保持耳机在盒外。断开时单击托盘图标请求连接，已连接时单击可查看电量。若耳机正被手机占用，先在手机端断开。无需删除 Windows 配对记录。
- **没有弹窗**　先确认 Windows 已连接耳机，然后检查绑定对象和开盖弹窗选项。重命名过的耳机可能需要手动绑定。
- **检测到已有安装**　安装器会停止以保护已有设置。请使用已有程序。默认关闭自动暂停、低延迟和播放时自动连接。
- **兼容性**　已在一台 Windows 11 电脑配合 AirPods 4 验证上游程序的弹窗和回连。安装器通过离线解包自检，尚未在全新系统完成端到端测试。原程序启动后可能联网检查更新。

## 取消自启和卸载

在程序设置中取消登录启动，从托盘退出程序。删除以下安装目录及开始菜单快捷方式即可移除程序。日志和个人配置会保留。

- 安装目录 `%LOCALAPPDATA%\Programs\AirPodsDesktop-0.7.0`
- 快捷方式 `%APPDATA%\Microsoft\Windows\Start Menu\Programs\AirPodsDesktop 便携版.lnk`
- 日志目录 `%APPDATA%\AirPodsDesktop`
- 当前用户设置 `HKCU\Software\AirPodsDesktop\AirPodsDesktop`

## 文件校验

在下载目录打开 PowerShell，运行 `Get-FileHash .\AirPodsDesktop-0.7.0-* -Algorithm SHA256`，对照下载文件的校验值。

```text
4C22FE285D20F49D8781BA9A9F18FF97AAD06C8A870D9A8360599E419B53B0D4  AirPodsDesktop-0.7.0-Setup-x64.exe
D605C9022DCFE8999EFFF445B6E77AB0180DE7B608A1EE4D1187350FF468F268  AirPodsDesktop-0.7.0-Source.zip
```

## 源码与许可

应用采用[上游提交 8905c61](https://github.com/SpriteOvO/AirPodsDesktop/tree/8905c617fae64c8aca3b602e2c16985e84d47a1d) 对应的官方便携版。源码包内的 AirPodsDesktop-source.zip 为上游快照，构建说明见 Build.md。安装器源码为 Setup.cs 和 Build.cmd，采用 GPL-3.0-or-later。重建安装器时，将上游同版本 win64-portable.zip 下载后命名为 AirPodsDesktop.zip，与上述文件放在一起，在装有 .NET Framework 4.8 的 x64 Windows 上运行 Build.cmd。

原项目版权归 SpriteOvO 和贡献者所有。许可详见源码包内 LICENSE.txt 和源文件声明，第三方组件及素材遵循各自许可。本项目与 Apple 无隶属关系。
