# ROMOMO-GUI

中文 | [English](README.md)

本仓库是 ROMOMO 关节模组的上位机程序（RoboDrive），通过 USB-CANFD 适配器与模组通信，可查询软件/硬件/机械版本等信息。

> **注意：本仓库不包含源代码。编译好的程序以 zip 形式放在 [Releases](https://github.com/Roboparty/ROMOMO-GUI/releases) 页面。**

## 下载与使用

1. 到 [Releases](https://github.com/Roboparty/ROMOMO-GUI/releases) 下载最新的 `UsbToCanfd_Release_YYYYMMDD.zip`。
2. 在 Windows 10/11 x64 上安装 USB-CANFD 适配器驱动。
3. 解压 zip，进入 `UsbToCanfd_Release_YYYYMMDD/` 目录，双击 `UsbToCanfd.exe` 运行。
4. 使用方法见 [上位机使用手册 V1.1](docs/RoboDrive_User_Manual_V1.1.zh-CN.docx)（2026-12）。

## 发布包内容

```
UsbToCanfd_Release_YYYYMMDD/
├── UsbToCanfd.exe             # 主程序
├── zlgcan.dll                 # ZLG CAN 接口库
├── kerneldlls/                # ZLG 设备驱动库及设备配置
├── Qt6*.dll, platforms/ ...   # Qt 6 运行库及插件
└── lib*.dll, msvc*.dll        # MinGW / VC++ 运行库
```

## 版本记录

| 版本 | 日期 | SHA-256 |
| --- | --- | --- |
| [v20261126](https://github.com/Roboparty/ROMOMO-GUI/releases/tag/v20261126) | 2026-11-26 | `1c0f9eba15f73abfb89f70eecfd8467d7854efe0fce4108286dc5d0aad2cb5ac` |

## 许可

本软件为免费使用的专有软件，仅提供二进制，RoboParty 保留所有权利。允许免费使用，并以完整、未修改的形式再分发；禁止反编译、修改和单独出售；不提供任何担保。完整条款见 [LICENSE](LICENSE)。

## 相关仓库

- 关节模组开源项目：[Roboparty/ROMOMO](https://github.com/Roboparty/ROMOMO)
