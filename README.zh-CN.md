# 在行空板 UNIHIKER M10 上使用 Muse AI

[English](README.md) · **简体中文**

在手机上告诉 Muse「我想用 A、B 两个按键玩一个接礼物的小游戏」，然后拿起行空板就能试玩。通过 Muse Gadget SDK，Muse 可以在 [UNIHIKER M10](https://www.dfrobot.com/product-2691.html) 上编写并运行 Python 程序，调用屏幕、按键和传感器。

![手机上的 Muse 对话与行空板上的圣诞接礼物游戏](assets/gift-catch.png)

[下载 Windows 烧录套装 · 1.54 GB](https://github.com/loriaaaaa/UNIHIKER-M10-Muse/releases/download/v0.5.0/UNIHIKER-M10-OS-v0.5.0-Batch-Tool-v2.4.5-Windows.zip) · [官方烧录教程](https://www.unihiker.com/wiki/SystemAndConfiguration/UnihikerOS/unihiker_os_burn/) · [接入 Muse](#接入-muse)

## 能做什么？

以下案例选自《What Can You Build with Muse AI and UNIHIKER M10?》。仓库提供实拍图、提示词和接入教程。应用程序由 Muse 在你的设备上生成，实际画面和交互可能有所不同。

| 应用 | 怎么玩 | 所需硬件 |
| --- | --- | --- |
| 圣诞接礼物 | 用 A、B 键左右移动篮子，看看倒计时结束前能接住多少礼物 | 仅需 UNIHIKER M10 |
| 光照计 | 用手遮挡光线传感器，观察亮度条和最近一分钟的变化 | 仅需 UNIHIKER M10 |
| 感光花朵 | 用手电筒照亮传感器，花朵慢慢绽放，遮光后逐渐合拢 | 仅需 UNIHIKER M10 |
| 植物助手 | 土壤变干时，屏幕上的植物露出缺水的表情，调试完成后可扩展自动浇水 | UNIHIKER M10 和土壤湿度传感器。浇水另需继电器、水泵和匹配的电源 |

## 准备行空板

准备一根 USB 数据线、一台电脑、一块能联网的 UNIHIKER M10，以及一部已安装 Muse 并开启蓝牙的手机。如果 UNIHIKER M10 已运行 UNIHIKER OS v0.5.0，可以直接进入下一节。

> [!WARNING]
> 烧录可能清除板上的文件，请先备份。套装内含 **UNIHIKER OS v0.5.0** 和 **Windows 版 Batch Tool v2.4.5** 两个原始压缩包。烧录后还需单独安装 Muse SDK。

1. 下载页面上方的套装。在 PowerShell 中执行 `Get-FileHash .\UNIHIKER-M10-OS-v0.5.0-Batch-Tool-v2.4.5-Windows.zip`，与 [SHA256SUMS.txt](SHA256SUMS.txt) 中的 SHA-256 比对。
2. 解压外层 ZIP，再分别解压工具 ZIP 和系统镜像 `.7z`。保留 `.img` 原文件名，烧录工具会用其中的 MD5 值校验镜像。
3. 以管理员身份运行 `UNIHIKERBatchTool.exe`，加载镜像，等待校验完成。按照[官方烧录教程](https://www.unihiker.com/wiki/SystemAndConfiguration/UnihikerOS/unihiker_os_burn/)操作 Home 键、连接 USB 并完成烧录。macOS 和 Linux 用户也可从该页面获取对应工具。
4. 启动 UNIHIKER M10，连接 Wi-Fi。其他版本可查阅[官方系统镜像说明](https://www.unihiker.com/wiki/SystemAndConfiguration/UnihikerOS/unihiker_os_image/)。

## 接入 Muse

### 1. 获取 SDK 令牌并登录行空板

登录 [Muse Gadgets](https://gadgets.muse.ai/)，打开 **Account → SDK tokens**。如果还没有令牌，选择 **Generate token**。请妥善保存，不要将令牌发到聊天、截图或 Git 仓库中。

用 USB 数据线连接 UNIHIKER M10，在**电脑终端**中登录。下面以用户名 `unihiker` 和 USB 地址 `10.1.2.3` 为例，请按实际情况替换。

```sh
ssh unihiker@10.1.2.3
```

### 2. 安装 Muse Linux SDK

Muse 能以指定账户的权限在板上执行命令。请先阅读 [SDK 官方说明](https://github.com/meta/muse-gadget-sdk/blob/main/linux/README.md)，尽量为 Muse 指定权限受限的独立账户。安装过程需要 sudo 权限。

在 **UNIHIKER M10 终端**中下载安装脚本，阅读后按 `q` 退出查看。

```sh
curl -fsSL https://raw.githubusercontent.com/meta/muse-gadget-sdk/main/linux/install.sh -o install.sh
less install.sh
```

将 `unihiker` 替换为你希望 Muse 使用的账户，运行安装脚本，确认权限提示后再继续。

```sh
bash install.sh --run-as unihiker
```

仅在终端提示输入 SDK token 时粘贴令牌并回车，输入内容不会回显。记下终端显示的设备名 `MuseGadget…`。

### 3. 用手机配对

在可信网络下，打开 Muse 的 **Settings → Devices → Developer mode**，启用 **Allow community devices**。返回 **Devices**，点击 **+**，选择与终端名称一致的设备。阅读并确认访问权限，如有提示，再确认 Wi-Fi 网络。

<img src="assets/pairing.png" width="330" alt="启用开发者模式、选择设备并确认权限">

配对窗口持续 10 分钟。如果手机搜不到设备，可在 UNIHIKER M10 上执行 `sudo musegadget pair` 重新开启配对。

### 4. 检查连接

在手机 Muse 对话框中发送以下提示词。

> 请使用 device.health 查询我的行空板 UNIHIKER M10 已运行多久，还有多少可用内存和磁盘空间。仅查询，不修改任何设置。

可以在板上分别运行 `uptime -p`、`free -h` 和 `df -h /` 对照结果。如果设备离线，先检查 Wi-Fi，再运行 `sudo musegadget doctor`。如果屏幕能显示但读不到传感器，检查运行应用的 Python 环境能否导入 `unihiker` 和 `pinpong`。

## 动手试一试

> 把我的行空板 UNIHIKER M10 变成光照计。读取板载光线传感器，用彩色动态条显示亮度，并绘制最近 60 秒的变化曲线。

用手遮住传感器再移开，观察亮度条是否随之变化。确认数据正常后，在同一个对话里继续说下去。

> 保留刚才的传感器数据，把亮度条换成一朵会发光的花。光线变亮时花瓣逐渐展开，变暗时慢慢合拢。

| 光照计 | 感光花朵 |
| --- | --- |
| ![实时亮度和历史曲线](assets/meter.png) | ![手机灯光照亮花朵](assets/flower.png) |

**复现封面上的圣诞游戏**

> 在 UNIHIKER M10 上做一个 30 秒的圣诞接礼物游戏。按 A 向左移动，按 B 向右移动，接住礼物就加分。结束时显示总分，同时按下 A 和 B 重新开始。

**接入土壤湿度传感器**

> 让我的植物有自己的表情。请先询问传感器型号和连接端口，再显示原始读数，指导我标定干土和湿土。测试期间保持水泵关闭。

![行空板上的植物助手](assets/plant.png)

开启自动浇水前，先确认继电器的关闭状态，设置单次浇水时长上限，并确保传感器读数缺失时水泵保持关闭。
