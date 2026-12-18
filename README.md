# ROMOMO-GUI

[中文](README.zh-CN.md) | English

RoboDrive is the host software for ROMOMO joint modules on Windows. It communicates with the modules through a USB-CANFD adapter and can query software, hardware, and mechanical version information.

> **Note: This repository does not contain source code. Compiled binaries are distributed as zip archives on the [Releases](https://github.com/Roboparty/ROMOMO-GUI/releases) page.**

## Download and Usage

1. Download the latest `UsbToCanfd_Release_YYYYMMDD.zip` from [Releases](https://github.com/Roboparty/ROMOMO-GUI/releases).
2. Install the USB-CANFD adapter driver on Windows 10/11 x64.
3. Extract the zip, open the `UsbToCanfd_Release_YYYYMMDD/` directory, and double-click `UsbToCanfd.exe` to run.
4. For usage instructions, see the [Host Software User Manual V1.1](docs/RoboDrive_User_Manual_V1.1.docx) (2026-12).

## Package Contents

```
UsbToCanfd_Release_YYYYMMDD/
├── UsbToCanfd.exe             # Main executable
├── zlgcan.dll                 # ZLG CAN interface library
├── kerneldlls/                # ZLG device driver libraries and device configuration
├── Qt6*.dll, platforms/ ...   # Qt 6 runtime libraries and plugins
└── lib*.dll, msvc*.dll        # MinGW / VC++ runtime libraries
```

## Version History

| Version | Date | SHA-256 |
| --- | --- | --- |
| [v20261126](https://github.com/Roboparty/ROMOMO-GUI/releases/tag/v20261126) | 2026-11-26 | `1c0f9eba15f73abfb89f70eecfd8467d7854efe0fce4108286dc5d0aad2cb5ac` |

## License

This is free-to-use proprietary software distributed in binary form only. RoboParty reserves all rights. You may use the software free of charge and redistribute it in complete, unmodified form; decompilation, modification, and separate sale are prohibited; the software is provided "as is" without warranty of any kind. See [LICENSE](LICENSE) for the full terms.

## Related Repositories

- Open-source joint module project: [Roboparty/ROMOMO](https://github.com/Roboparty/ROMOMO)
