# HP ProDesk 400 G5 Mini OpenCore EFI

这个仓库用于保存 HP ProDesk 400 G5 Mini / 1L 小主机的 OpenCore EFI 引导文件。仓库中的 `EFI/OC/config.plist` 保留了当前 U 盘里的 SMBIOS 配置，可以直接用于试机；如果你要长期使用、登录 Apple ID，仍建议后续生成自己独立的一套三码。

## 适配机型

- 机型：HP ProDesk 400 G5 Mini / 1L
- 平台：Intel 第 8 代 Coffee Lake
- 核显：Intel UHD Graphics 630
- OpenCore SMBIOS：`iMac19,1`
- 当前配置倾向：安装和调试优先，默认保留 verbose 启动参数

如果你的 CPU、无线网卡、硬盘控制器或显示接口和这台机器不同，需要按自己的硬件调整 `config.plist`、Kext 和 USB 映射。

## 推荐下载方式

推荐下载 Release 页面里的 `EFI.zip`。这个压缩包解压后会直接得到一个 `EFI` 文件夹，观众只要把这个 `EFI` 文件夹复制到 U 盘或硬盘的 EFI 分区根目录即可。

也可以使用 GitHub 的 `Code -> Download ZIP` 下载源码包，但源码包解压后外层会多一个项目目录。不要把整个项目目录复制到 EFI 分区；应该进入解压后的项目目录，只复制里面的 `EFI` 文件夹。

正确目录结构应该是：

```text
EFI 分区根目录/
  EFI/
    BOOT/
      BOOTx64.efi
    OC/
      OpenCore.efi
      config.plist
      ACPI/
      Drivers/
      Kexts/
      Resources/
      Tools/
```

在 Windows 里通常显示为：

```text
X:\EFI\BOOT\BOOTx64.efi
X:\EFI\OC\config.plist
```

在 macOS 挂载后可能显示为：

```text
/Volumes/EFI/EFI/BOOT/BOOTx64.efi
/Volumes/EFI/EFI/OC/config.plist
```

这里第一个 `EFI` 是分区卷标，第二个 `EFI` 才是需要复制进去的文件夹。

## macOS 下制作安装 U 盘

这是最推荐的方式，适合已经有一台 Mac 或可用黑苹果的情况。

1. 准备一个 16GB 或更大的 U 盘，提前备份 U 盘里的所有资料。
2. 从 App Store、系统设置或 Apple 官方渠道下载完整的 macOS 安装程序。
3. 打开“磁盘工具”，抹掉 U 盘，方案选择 `GUID 分区图`，格式可选 `Mac OS 扩展(日志式)`。
4. 打开终端，用 `createinstallmedia` 写入安装盘。下面的命令只是例子，安装器名称和 U 盘卷标要按你的实际情况替换：

```bash
sudo /Applications/Install\ macOS\ Sonoma.app/Contents/Resources/createinstallmedia --volume /Volumes/MyUSB
```

5. 写入完成后，挂载 U 盘的 EFI 分区。可以使用 MountEFI，也可以在终端里先看磁盘编号：

```bash
diskutil list
sudo diskutil mount diskXs1
```

6. 打开挂载出来的 EFI 分区，删除里面旧的 `EFI` 文件夹。
7. 解压本项目 Release 里的 `EFI.zip`，把解压得到的 `EFI` 文件夹复制到 EFI 分区根目录。
8. 最终确认路径是 `/Volumes/EFI/EFI/BOOT/BOOTx64.efi` 和 `/Volumes/EFI/EFI/OC/config.plist`。

## Windows 下制作 Recovery U 盘

如果你只有 Windows，可以制作 OpenCore Recovery 安装盘。这个方式安装时需要联网下载 macOS。

1. 准备一个 16GB 或更大的 U 盘，提前备份 U 盘里的所有资料。
2. 用管理员身份打开 PowerShell 或命令提示符，运行 `diskpart`。
3. 按下面流程清空并格式化 U 盘。一定要通过容量确认磁盘号，选错磁盘会清空其他硬盘。

```text
diskpart
list disk
select disk N
clean
convert gpt
create partition primary
format fs=fat32 quick label=OPENCORE
assign letter=O
exit
```

4. 使用 `macrecovery.py` 下载 macOS 恢复镜像：
   - 下载 [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)（点 `Code -> Download ZIP` 或 git clone）。
   - 进入 `OpenCorePkg\Utilities\macrecovery` 目录。
   - 执行以下命令下载 macOS Sequoia 恢复镜像：

   ```bash
   python macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000000000 download
   ```

   - 下载完成后你会得到 `BaseSystem.dmg` 和 `BaseSystem.chunklist` 两个文件。
5. 在 U 盘根目录创建 `com.apple.recovery.boot` 文件夹，把 `BaseSystem.dmg` 和 `BaseSystem.chunklist` 放进去。
6. 解压本项目 Release 里的 `EFI.zip`，把解压得到的 `EFI` 文件夹复制到 U 盘根目录。
7. 最终确认路径是 `O:\EFI\BOOT\BOOTx64.efi`、`O:\EFI\OC\config.plist` 和 `O:\com.apple.recovery.boot\BaseSystem.dmg`。

## 启动与安装

1. 插入制作好的 U 盘。
2. 开机按 `F9` 打开 HP 启动菜单。
3. 选择 U 盘的 UEFI 启动项，进入 OpenCore。
4. 在 OpenCore 菜单中选择 macOS 安装器或 Recovery。
5. 安装完成后，进入系统，挂载系统硬盘的 EFI 分区。
6. 把调试通过的 `EFI` 文件夹复制到系统硬盘 EFI 分区根目录。
7. 回到 BIOS，把系统硬盘里的 OpenCore 启动项设为优先启动。

系统硬盘 EFI 分区的最终结构同样应该是：

```text
EFI 分区根目录/
  EFI/
    BOOT/
    OC/
```

不要放成下面这些错误结构：

```text
EFI 分区根目录/
  hp-prodesk-400g5-opencore-efi/
    EFI/

EFI 分区根目录/
  EFI/
    EFI/
      BOOT/
      OC/
```

## BIOS 建议设置

进入 BIOS：开机按 `F10`。启动菜单：开机按 `F9`。

- 关闭 `Secure Boot`
- 关闭 `Fast Boot`
- 使用纯 UEFI 启动，关闭 Legacy / CSM
- SATA 模式使用 `AHCI`
- 开启 `VT-x`
- 如果无法关闭 `VT-d`，当前配置已启用 `DisableIoMapper`
- 如果无法关闭 CFG Lock，当前配置已启用 `AppleXcpmCfgLock`
- 显存 / DVMT 能调的话建议设为 `64MB` 或更高

不同 BIOS 版本菜单名称可能略有差异，找不到的项目可以先跳过，再根据启动日志排查。

## 当前配置提示

- `boot-args` 当前包含 `-v debug=0x100 keepsyms=1 -amfipassbeta igfxonln=1`，适合安装和排错。稳定后可以按需去掉 `-v debug=0x100 keepsyms=1`。
- `SecureBootModel` 当前为 `Disabled`，便于安装和调试。
- 仓库包含 `itlwm.kext`，如果使用 Intel Wi-Fi，通常需要搭配 HeliPort 使用；如果想使用系统原生 Wi-Fi 菜单，可自行研究并替换为匹配版本的 `AirportItlwm.kext`。
- 仓库包含 Intel 蓝牙相关 Kext，蓝牙稳定性通常和 USB 映射、macOS 版本、无线网卡型号有关。
- USB 当前使用 USBToolBox 方案。换机器或换接口需求时，建议重新定制 USB 映射。

## SMBIOS 说明

本仓库保留了当前 U 盘中的 SMBIOS 信息，方便观众下载后直接试机。如果只是验证能否启动，可以先不改。

长期使用时建议自行生成新的 SMBIOS，并在 `EFI/OC/config.plist -> PlatformInfo -> Generic` 中替换：

- `SystemProductName`
- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`

生成后建议先确认序列号不是有效真机序列号，再登录 Apple ID。

## 常见问题

### 卡在苹果标志或自动重启

先保留 `-v` 查看详细日志。重点检查 BIOS 设置、Kext 顺序、OpenCore 与 Kext 版本是否匹配，以及 `config.plist` 是否被错误编辑。

### 黑屏或显示器无信号

优先使用 DP 接口测试。当前配置包含 `igfxonln=1`，用于帮助唤醒核显输出。如果你使用转接线、HDMI 或不同显示器，可能需要调整核显 framebuffer 参数。

### 没有网络

有线网通常依赖 `RealtekRTL8111.kext`。无线网如果是 Intel 模块，当前 EFI 使用 `itlwm.kext`，需要搭配 HeliPort。其他无线网卡需要替换对应 Kext 或硬件。

### 无法登录 iMessage / FaceTime

如果直接使用仓库自带 SMBIOS 无法登录，建议生成独立三码并重新登录。确认网络正常后再尝试 Apple ID 相关服务。

### 睡眠、蓝牙或 USB 异常

这类问题多数和 USB 映射、蓝牙模块、BIOS 电源管理相关。建议先确认所有 USB 端口，再重新生成适合自己机器的 USB 映射。

## 维护建议

- 更新 OpenCore 前先备份整个 `EFI` 文件夹。
- OpenCore、Drivers、Kext 和 `config.plist` 要成套更新，不要只替换其中一个文件。
- 每次更新后使用 `ocvalidate` 检查配置。
- 如果未来公开仓库又不想让所有人共用同一套 SMBIOS，可以在发布前把三码改成占位值，并在 Release 说明中提醒用户自行生成。

## 免责声明

本仓库仅用于学习、研究和个人硬件折腾记录。请使用你自己合法获得的 macOS 安装程序，并自行承担刷写、安装、升级和数据丢失风险。
