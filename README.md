# Legion-Y9000P-2022-OpenCore

Lenovo Legion Y9000P 2022（IAH7H，i9-12900H + RTX 3060 Laptop）在 macOS Tahoe 26 上的 OpenCore EFI，使用 NullMoth 的 NVIDIA 驱动，独显直连输出内屏。

前提是 BIOS 已设为独显直连，安装时用独立 U 盘引导，不改动现有 Windows 分区。

`EFI/OC/config.plist` 里的 SMBIOS 为占位值，首次使用前必须替换成本机自行生成的三码与 en0 的 MAC，否则无法登录 Apple 账户。

使用前请阅读 [DISCLAIMER.md](DISCLAIMER.md)。许可为 [MIT](LICENSE)，`EFI/OC/Kexts` 内的驱动版权归各自原作者。
