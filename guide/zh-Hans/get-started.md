[FlightDeck88 文档](README.md)

# 快速入门

安装 FlightDeck88，在 Windows 中打开预览，然后连接 TURZX 显示屏。

## 系统要求

| 项目 | 要求 |
| --- | --- |
| Windows 电脑 | Windows x64，以及以管理员身份运行应用的权限。 |
| 桌面运行时 | [适用于 Windows x64 的 .NET 10 桌面运行时](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)。 |
| 显示屏 | **TURZX 8.8 英寸 Rev C USB 显示屏**，分辨率为 1920 × 480。无需连接显示屏也可在 Windows 中预览和调整设置。 |
| 网络连接 | 用于获取实时航班数据、查询机场和加载地图瓦片。 |

[![装在电脑机箱内的 TURZX 8.8 英寸显示屏上正在运行 FlightDeck88](../screenshots/turzx-88-display.jpg)](../screenshots/turzx-88-display.jpg)

*FlightDeck88 在安装于电脑机箱内的 TURZX 8.8 英寸显示屏上运行。*

## 安装 FlightDeck88

1. 如果尚未安装，请安装[适用于 Windows x64 的 .NET 10 桌面运行时](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)。
2. 打开 [FlightDeck88 最新发行版](https://github.com/azachert/FlightDeck88/releases/latest)。在 **Assets** 下下载并打开 `FlightDeck88-<version>-win-x64.msi`。
3. 选择 **Only me**（仅为当前用户安装）或 **Everyone who uses this computer**（为此电脑的所有用户安装）。为所有用户安装需要管理员批准。默认安装目录分别是 `%LOCALAPPDATA%\Programs\FlightDeck88` 和 `C:\Program Files\FlightDeck88`。
4. 从 Windows 开始菜单打开 **FlightDeck88**，并在系统提示时确认授予管理员权限。

用标题栏中的箭头找到并选择 **简体中文**。FlightDeck88 会记住你的选择。

![Windows 预览中已选中 English，并显示 Connect display 按钮](../screenshots/dashboard.png)

*连接 TURZX 之前，应用显示 **本地预览**（截图中为 **Local preview**）。*

## 连接 TURZX 显示屏

1. 使用显示屏的 USB 线，将显示屏接到电脑上支持数据传输的 USB 端口。
2. 如果 TURZX 厂商应用正在运行，请将其退出。如果通知区域中有厂商应用的图标，也可以从那里退出，以便 FlightDeck88 使用该 USB 端口。
3. 在 FlightDeck88 中选择 **连接屏幕**。出现 **已连接 TURZX** 后，仪表板便会显示在屏幕上。

如果画面上下颠倒，请在 **设置** → **外观与屏幕**中启用 **屏幕旋转 180°**。你也可以在同一处调整 **亮度**。

选择 **断开连接** 可关闭显示屏并释放 USB 连接。Windows 中的预览会保持打开。

## 后续操作

- [查看并自定义仪表板](dashboard.md)
- [设置参考点以查看附近的飞机](flight-data.md#设置参考点)
- [排查显示屏连接问题](troubleshooting.md#显示屏和-usb-连接)
