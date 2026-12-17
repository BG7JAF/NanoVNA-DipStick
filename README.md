# 适用于 NanoVNA-H4 的 DipStick 固件（Dude Tested，中文版）

把 NanoVNA-H4 变成一台趁手的手持天线分析仪：端口朝上握在手里，选一个频段，
读驻波比。校准向导会用箭头指向该接哪个校准件。

本固件基于 DiSlord 的 [NanoVNA-D](https://github.com/DiSlord/NanoVNA-D)，
而 NanoVNA-D 又源自 edy555 的开源项目
[NanoVNA](https://github.com/ttrftech/NanoVNA)。

> **这是中文本地化分支。** 界面文字来自源码中的 `TR("English", "中文")`，
> 字形表由 Noto Sans SC 生成（见 `tools/dtfont_zh.py` 与
> `vna_modules/FONTS-LICENSE.md`）。英文原版说明见上游仓库
> [HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)。

**问题反馈与功能建议：请使用
[GitHub Issues](https://github.com/BG7JAF/NanoVNA-DipStick/issues)**，
不要发到 YouTube 评论或邮件。所有信息都集中在一处，不会被遗漏，别人也能看到
已经报告过或在计划中的内容。从 DT-1.0 起，每一个界面都是 DipStick 自己的；
想用原版 NanoVNA-D 界面，请刷回官方固件。

**当前版本：[DT-1.16](../../releases/tag/DT-1.16)** （在真实 H4 上测试通过，
硬件版本 4.3_MS）。测试版以预发布形式放在 Releases 页面，每一版都注明测试到
什么程度，[RELEASING.md](RELEASING.md) 里说明了如何反馈“这台能用”。
每个版本的新内容见 [CHANGELOG-DT.md](CHANGELOG-DT.md)。

**项目状态：** 新功能暂停一到两周，正在重构校准数据的存储与内存管理。
欢迎提交问题修复和测试报告。详情见 [issue #147](../../issues/147)。

**H4 上的已知问题：** 在原厂固件上覆盖安装 DT-1.16 会擦除出厂校准数据
（[issue #127](../../issues/127)）。请务必先按安装步骤做好备份。
该问题的修复正在 DT-1.17 上测试。

**用户手册：** [DipStick 用户手册（PDF）](doc/DipStick-User-Manual.pdf)，
内含每个界面的带标注截图。

**快速解答：** [FAQ](FAQ.md) 覆盖了“哪个固件该用哪个文件”“如何刷回原厂”
“校准相关问题”以及被问得最多的其他问题。

| 主菜单 | 校准 | 天线检查 | 多频段扫描 |
|---|---|---|---|
| ![主菜单](doc/dt/main-menu.png) | ![校准](doc/dt/calibrate-open.png) | ![天线检查](doc/dt/antenna-check.png) | ![多频段扫描](doc/dt/multi-band-scan.png) |

| 驻波比曲线 | 史密斯圆图 | 线缆检查 | 同轴电缆测试 |
|---|---|---|---|
| ![驻波比曲线](doc/dt/chart-swr.png) | ![史密斯圆图](doc/dt/chart-smith.png) | ![线缆检查](doc/dt/cable-check.png) | ![同轴电缆测试](doc/dt/coax-test.png) |

## 适用于 2.8 寸 NanoVNA-H 的 DipStick Lite

买到的是小一号的 **2.8 寸 NanoVNA-H**？**DipStick Lite** 把 DipStick 的
天线工具装到它上面：天线检查、调谐模式、驻波比曲线、线缆检查、同轴电缆测试
和校准向导，竖屏布局、端口朝上，使用 DipStick 的平滑字体。

**当前版本：[Lite 0.16](../../releases/tag/lite-0.16)。** 在最后一个测试版本上，
有四台真实的 2.8 寸机器通过了全部检查，发布文件与测试文件逐字节相同。
0.16 的新内容：MENU 和 BACK 统一放在右下角最后一个按键，支持 ADS-B 978 与 1090，
长列表会提示还有更多内容，开机卡死问题已修复，线缆检查对短线的读取更准。

**两个文件，二选一安装：**

| 文件 | 史密斯圆图 | SD 卡支持 |
|---|---|---|
| `NanoVNA-H_DipStick-Lite-0.16.bin` | 无 | 有 |
| `NanoVNA-H_DipStick-Lite-0.16-smith.bin` | 有 | 无 |

芯片空间装不下两者。Lite 的 SD 卡支持指的是 `sd_list`、`sd_read`、`sd_delete`
这三条串口命令，以及开机时从卡上运行 `config.ini`。Lite 的界面从不使用 SD 卡，
所以除非你要用这些功能，选史密斯圆图版本不会损失什么。如果你的 H 带卡槽，
刷史密斯版本时请把卡拔出来。两个文件之间随意切换不会丢失校准数据。

<img src="doc/dt-lite/smith-chart.png" width="240" alt="DipStick Lite 上的史密斯圆图">

**用户手册：** [DipStick Lite 用户手册（PDF）](doc/DipStick-Lite-User-Manual.pdf)。

| 菜单 | 天线检查 | 调谐模式 | 驻波比曲线 | 线缆检查 | 同轴电缆测试 | 校准 |
|---|---|---|---|---|---|---|
| ![菜单](doc/dt-lite/menu.png) | ![天线检查](doc/dt-lite/antenna-check.png) | ![调谐模式](doc/dt-lite/tune.png) | ![驻波比曲线](doc/dt-lite/swr-chart.png) | ![线缆检查](doc/dt-lite/cable-check.png) | ![同轴电缆测试](doc/dt-lite/coax-test.png) | ![校准](doc/dt-lite/calibrate.png) |

**同轴电缆测试**（Lite 0.6+ 与 DT-1.06+）：先让电缆远端开路测一次，再短路测一次，
即可算出电缆的特性阻抗（Z0），不需要知道长度和速度因子。若先填入实际长度，
还会顺带算出速度因子。对非常规或自制的传输线很方便。

- **安装：** 新手请看[分步教程](INSTALL-Lite.md)。简单说，与下面的 H4 相同，
  只是文件名为 `NanoVNA-H_DipStick-Lite-x.y.bin`。
  从原厂固件升级时，更新（DFU）模式在 CONFIG → EXPERT SETTINGS → DFU。
  **在 H 上请使用 dfu-util。** 很多 H 机器在 STM32CubeProgrammer 里只显示
  *NVM size 64 KB*，实际却有完整的 128 KB，而 STM32CubeProgrammer 无法写入
  比它显示容量更大的文件。dfu-util 不做这个检查，在这些机器上刷 Lite 没问题，
  校准数据也能保留（[issue #89](../../issues/89)）。若 STM32CubeProgrammer
  显示 128 KB 也可以用它，但要按 128 KB（大小 `0x20000`）备份。
  在 H 上使用 dfu-util 的两条命令是：
  ```
  dfu-util -d 0483:df11 -a 0 -s 0x08000000:131072 -U h-backup.bin
  dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H_DipStick-Lite-x.y.bin
  ```
  千万不要把 H4 的文件刷到 H 上，也不要把 Lite 的文件刷到 H4 上。
- **进入更新模式**：菜单 → 设置 → 固件更新（连按两次），或开机时按住旋钮。
- **已有的校准数据不会被擦除。** DipStick Lite 使用校准槽位 0（HF 全频段，
  1.5–31 MHz）、1（VHF/UHF）和 2（LoRa/33cm）；请分别校准你实际使用的频段，
  再相信读数。
- 设置里的 **屏幕** 与 **旋钮** 选项可以把画面翻转或反转旋钮方向，
  以适配不同批次结构的 H。
- **扫频点数：** 每次扫频 101 点（天线检查、驻波比曲线、线缆检查、同轴电缆
  测试、校准），与 H 上的原厂固件相同；H4 版本为 201 点。调谐模式则始终测量
  单个频率。
- **功能：** DipStick Lite 基本已经功能完整。H 的芯片空间基本用满
  （96 KB 中只剩约 6 KB），因此 Lite 之后只会有问题修复和小幅调整。
  新功能先做进 H4 版本，只有装得下才会移植到 Lite。H4 的余量还很充裕。

## 其他硬件：NanoVNA-F V2（实验性）

你有 SYSJOINT **NanoVNA-F V2**（4.3 寸屏，最高 3 GHz）吗？
[`NANOVNA_F_V2/`](NANOVNA_F_V2/) 目录下正在移植：把 DipStick 作为该板子独立的
固件，通过机器自带的更新盘安装。当前实验版本为 **V0.22**（本分支同时包含
Rev.C 的时钟/中频/合成器与 GPIO 修复）。有两个文件：Rev.D 板用
`NanoVNA-FV2_DipStick-V0.22.bin`，Rev.C 板用
`NanoVNA-FV2-RevC_DipStick-V0.22.bin`（原厂固件的 About 界面的 Hardware 一行
会显示你是哪一种）。把文件改名为 `update.bin` 并复制到更新盘。
F V2 采用多种不同的 LCD 面板，安装前请先看其 README 里的屏幕 ID 说明。
该 README 有完整的安装步骤、如何刷回原厂固件，以及已知的硬件问题。

**中文界面（ZH=1）：** 在编译时加上 `ZH=1` 即可生成中文界面固件，例如
`make -C NANOVNA_F_V2 REVC=1 ZH=1`，输出
`NanoVNA-FV2-RevC_DipStick-V0.22-zh.bin`。Rev.D 则是
`make -C NANOVNA_F_V2 ZH=1`。界面文字来自 `vna_modules/dt_ui.c`、
`dt_screens.c` 和 `NANOVNA_F_V2/dipstick.c` 中的 `TR("English", "中文")`；
修改任何文字后需要重新生成 CJK 字形表（详见 `NANOVNA_F_V2/README.md`）。

**用户手册：** [DipStick for NanoVNA-F V2 用户手册（PDF）](doc/DipStick-FV2-User-Manual.pdf)。

**NanoVNA-F V3：** 也有实验版本 `NanoVNA-FV3_DipStick-V0.2.bin`，以预发布形式提供。
项目组里没有人拥有 V3：它依据 V3 原厂固件与芯片通信的内容编写，并在模拟器中
与原厂固件比对验证。第一个版本 V0.1 已在真机上运行过（一块 Rev.B 板、
MAX 型合成器、屏幕 ID 008000，由 anribeson 测试）：屏幕与触摸正常，可以校准，
读已知天线和 50 欧姆负载结果正确，刷回原厂固件也正常。
V0.2 也已在使用 LMX 型合成器的 Rev.D 板（DirtyOptics 测试）上运行：校准、
天线检查、多频段扫描和线缆检查均正常。如果你拥有 V3 并且愿意测试，
请先阅读[该移植说明的 V3 章节](NANOVNA_F_V2/README.md#nanovna-f-v3实验版本)。

F V2 出厂时是封闭固件。它当初很可能就应该开源：在它之前的 NanoVNA-F 上运行的是
edy555 的 GPL NanoVNA 固件的 FreeRTOS 版本，而那份源码
[已经公开](https://github.com/flyoob/NanoVNA-F)。总之现在它有开源固件了：
就是本移植，以及我们对该硬件所了解的一切。

## 其他硬件：初代 NanoVNA-F（实验性）

你拥有 **初代 NanoVNA-F**（BH5HNU / Deepelec 的 4.3 寸机器，也叫
**DeepVNA 101**）吗？它有独立的 DipStick 版本 **V0.1**，以预发布形式放在
[Releases](../../releases) 页面：`NanoVNA-F_DipStick-V0.1.bin`。
界面与 F V2 版本相同，覆盖 50 kHz 到 1.3 GHz。它**不适用**于
NanoVNA-F V2 或 V3。

项目组里没有人拥有该机器，因此它是依据厂商公开的源码
（[flyoob/NanoVNA-F](https://github.com/flyoob/NanoVNA-F)，GPL v3）编译的，
并由机主们测试。发布当天就有六台机器跑了起来，硬件版本 2.3、3.1 和 3.2：
校准、50 欧姆负载，以及与 RigExpert、另一台 NanoVNA 和原厂固件的对比
（由 bazatheman0、rioent、R1ch1e-Lee、N7SIX、Flying-Pit 和 dylanmc 测试，
见 issue #52）。硬件 2.2 尚未试过。目前还没有连接 PC 程序的 USB 链路。

安装方式与 F V2 版本相同：把文件改名为 `update.bin`，开机时按住中键，
复制到出现的那个盘里。详情以及刷回原厂的方法见
[NANOVNA_F/README.md](NANOVNA_F/README.md)。

## 其他硬件：NanoVNA V2_2（非官方移植）

你拥有 **NanoVNA V2_2**（例如 Zeenko SAA-2N，4 寸屏，最高 3 GHz）吗？
**ukbodypilot** 已把 DipStick 移植到它上面，运行在开源的 NanoVNA V2 固件上：
[ukbodypilot/NanoVNA-V2-DipStick](https://github.com/ukbodypilot/NanoVNA-V2-DipStick)。
它通过本仓库中的 `DT_V2` 编译选项使用与 DipStick 相同的界面代码，
因此跟随 DipStick 的发布节奏。这是非官方移植：请到那边下载并反馈问题。

## 功能特性

- **竖屏、端口朝上**，就像一台手持分析仪。字体大而平滑
  （Atkinson Hyperlegible），在臂展距离内也容易看清。
- **校准向导**：箭头先指向 PORT 1，再依次指向 OPEN、SHORT、LOAD。
  如果接错了校准件，它会提示（“这读起来像 OPEN”）。
  校准结果按频段范围保存：HF 全频段、VHF/UHF、LoRa/33cm 或单个频段。
- **天线检查**：大字号显示目标频率的驻波比，并给出五格评分；
  显示最佳驻波比及其所在位置（扫频边缘之外会标出），
  目标频点处的阻抗、2:1 带宽、频段两端的驻波比，以及
  **加长 / 缩短** 提示。**MODE**（点按或按旋钮）可把目标频率切换到
  你所在 ITU 频段规划中的 CW、数字、SSB、AM 或 FM 部分
  （设置 → ITU 区域）。
- **频段预设**：160m 到 23cm，以及 LoRa 433/868/915、航空频段、MURS、
  海用、GMRS/FRS 和 CB。每个频段都会显示它由哪份已保存的校准覆盖。
- **▲ / ▼ 频段键**：天线检查界面中 BAND 两侧的方向键可直接跳到相邻频段
  （30m → 20m，10m → 6m），无需进菜单。
- **曲线图**：频段内的驻波比、史密斯圆图（含 2:1 圆）、R + jX 曲线，
  标记点可用旋钮或触摸移动：显示标记处的频率、驻波比、阻抗和回波损耗。
- **线缆检查**：同轴电缆长度（英尺或米，依据所选电缆类型的速度因子：
  可从列表中选择，也可自行输入）、当前频段上的损耗、
  从 160m 到 70cm 每个频段（另加 LoRa 868 和 915，需有 LoRa 校准）的损耗表、
  每 100 英尺 / 100 米的损耗，以及远端是开路还是短路，
  并给出到短路段的距离。
- **同轴电缆测试**：测量电缆的特性阻抗（Z0），远端先开路再短路
  （Z0 = 开路阻抗与短路阻抗乘积的平方根，因此不需要长度和速度因子）。
  填入实际长度后还会算出速度因子；按 USE VF 可将其保存为线缆检查中的
  自定义速度因子。对无标识同轴电缆和自制传输线很方便。
- **多频段扫描**：给出某一组频段中每个频段的最佳驻波比与对应频率，
  适用于多频段天线，每个频段最多五格评分。
- **调谐模式**：单频点实时测量。大字号驻波比与五格评分、阻抗、串联 L 或 C、
  回波损耗、|Z|、相位与 Q 值，还有带最佳值标记的驻波比表，
  便于调整天调、鞭状天线或匹配网络。转动旋钮或按 - / + 键改变频率，
  也可按 FREQ 直接输入（例如 14.074 MHz）。
- **SD 卡备份**（H4 硬件 4.3 及更新版本）：设置 → 备份到 SD 会把全部校准数据
  保存到卡上的 `DIPSTICK` 文件夹；“从 SD 恢复”可再取回。什么都没校准时，
  DipStick 首次启动会从卡中载入。
- **测量结果保存**：在天线检查中按 SAVE 保存读数（保留最近 10 条），
  再按 COMPARE 可把保存值叠加在同频段的实时扫频曲线下方，
  便于对比调谐前后、雷雨之后或更换馈线前后的变化。
- **内置出厂校准**（HF、VHF/UHF、LoRa/33cm），刷好 H4 后可直接测量。
  这些校准是近似值，并标注为 STARTER；用你自己的校准件校准某个频段后，
  该频段的出厂校准即被替换。（DT-1.03 之前 OPEN 与 SHORT 是反的，
  详见更新日志。请始终自行校准。）
- **帮助页面**：点按带 **?** 的界面标题即可查看该界面的说明。
- **75 Ω 参考阻抗**（设置中），用于电视同轴和 75 Ω 天线。
- 开机时自动进入**上次使用的频段**。
- **五套主题**：DT（黑黄配色）、夜间红、日光白、磷光绿、色盲友好，
  另有亮度、屏幕方向、旋钮方向、触摸校准、发生器芯片和固件更新模式等设置项。
- 在未接任何设备、响应曲线过于平坦（假负载或损耗过大的同轴）以及没有校准
  数据时给出提示。
- About 界面上藏了一个彩蛋。

## 安装

硬件：**NanoVNA-H4**（STM32F303，4 寸屏）。2.8 寸的 NanoVNA-H 请见上面的
*DipStick Lite*。

刷固件不会损坏 H4：更新（DFU）模式固化在芯片里，无法被擦除，
所以刷坏了也总能救回来（见下面的*无法开机时怎么办*）。
DipStick 属于测试版本，和任何第三方固件一样，**安装风险由你自己承担**。

**开始之前**

1. 从 [Releases](../../releases) 下载 `NanoVNA-H4_DT-x.y.bin`。
   用发布页面上的 SHA-256 校验文件完整性，并确认它是 **H4** 的文件
   （把 NanoVNA-H 的文件刷到 H4 上会白屏）。
2. 给 H4 充电，并使用质量可靠的 USB 数据线。刷写过程中不要拔线。
   不确定线是否支持数据？让机器正常运行时插上电脑，看看有没有新的串口出现。
   没有新设备就说明是只充电的线。
   - Windows：设备管理器 → 端口 中出现新的 COM 口。
   - Mac：`ls /dev/cu.usbmodem*`
   - Linux：`ls /dev/ttyACM*`
3. 让 H4 进入更新（DFU）模式，此时屏幕保持熄灭。
   - 在 DipStick 中：设置 → 固件更新（连按两次）。
   - 从原厂固件首次安装：CONFIG → EXPERT SETTINGS → DFU → RESET AND ENTER DFU。
   - 或开机时按住旋钮。
   - 或在机器插着电正常运行时，用终端程序打开它的串口
     （Mac 上例如 `screen /dev/cu.usbmodem*`），输入 `reset dfu` 后回车。
     该方法在原厂 NanoVNA-D 和 DipStick 上都有效。

**选择刷写工具**

| | dfu-util | STM32CubeProgrammer |
|---|---|---|
| 运行环境 | Linux、Mac、Windows | Windows、Mac、Linux |
| 适用范围 | 所有 H4 | 仅显示 **256 KB** 的 H4（见第 2 步） |
| 操作方式 | 三条命令 | 图形界面点选 |

不确定就用 dfu-util：它适用于所有 H4，你也不必关心自己的机器是 128 KB 还是 256 KB。

**dfu-util**

1. 安装：
   - **Linux**：`sudo apt install dfu-util`（Debian、Ubuntu、Raspberry Pi OS）、
     `sudo dnf install dfu-util`（Fedora）或 `sudo pacman -S dfu-util`（Arch）。
   - **Mac**：`brew install dfu-util`。
   - **Windows**：解压
     [dfu-util 二进制包](https://dfu-util.sourceforge.net/releases/dfu-util-0.11-binaries.tar.xz)
     （用 7-Zip 打开 `.tar.xz`），在其 `win64` 目录下执行下面的命令。
2. H4 处于更新模式时，确认 dfu-util 能看到它：
   ```
   dfu-util -l
   ```
   列表中应出现设备 `[0483:df11]`。如果没有：
   - **Linux**：若能列出设备却打不开（`LIBUSB_ERROR_ACCESS` 或权限错误），
     请在下面两条命令前加上 `sudo`。
   - **Windows**：用 [Zadig](https://zadig.akeo.ie/) 为
     “STM32 BOOTLOADER” 安装 WinUSB 驱动，然后重试。
   - **所有系统**：检查数据线是否支持数据传输、屏幕是否已熄灭（更新模式）。
3. 备份（固件、设置和校准数据）：
   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U h4-backup.bin
   ```
4. 刷写：
   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H4_DT-x.y.bin
   ```
   在 Mac 上，dfu-util 有时会停在 `Transitioning to dfuMANIFEST state` 不再返回。
   如果显示 `File downloaded successfully` 且屏幕重新亮起，说明刷写已完成：
   按 Ctrl-C 结束。

**STM32CubeProgrammer**（ST 免费提供）

1. 选择 **USB**，然后 **Connect**。
2. 查看 **Target information → NVM size**：
   - **256 KB**：继续往下做。
   - **128 KB**：停在这里，改用 dfu-util。CubeProgrammer 在这类机器上无法写入
     DipStick（提示 *“Operation exceeds memory limits”*），备份校准数据也可能不成功。
     见下面的 *128 KB 机器*。
3. **备份**：在 Device memory 标签页，地址填 `0x08000000`，大小填 `0x40000`
   （256 KB），点 **Read**，然后 **Save as** 为 `h4-backup.bin`。
4. **Erasing & Programming**：选择 `.bin` 文件，起始地址 `0x08000000`，
   点 **Start Programming**。不要勾选 “Full chip erase”（会擦掉校准数据），
   也绝不要改动 **Option bytes**（可能导致芯片被锁死）。

**刷完之后**：关机再开机。检查设置 → 发生器芯片是否与你的 H4 上的振荡器芯片
一致；刷写可能把它复位。多数新机器是 MS5351；硬件版本 **4.4_ZK**
（背面标签）是 **SWC5351**。

### 128 KB 机器

H4 的芯片有 128 KB 和 256 KB 两种版本，二者出自同一片硅片；ST 只为便宜的
那一版保证前 128 KB。所有 H4 固件（包括原厂 NanoVNA-D）都用满了整个 256 KB
（设置和校准数据位于高端地址），所以这类机器实际上已经在依赖这部分空间，
通常也能正常工作。STM32CubeProgrammer 会显示你的是哪一种，而它是唯一在意此事的
工具：dfu-util 对两种机器的刷写方式完全相同，所以用 dfu-util 时你不必关心。
DipStick 已在 256 KB 机器上测试通过；在报告 128 KB 的机器上使用属于
**自担风险**。目前有一台 128 KB 机器被反馈在关机时丢失校准数据（issue #34）：
DipStick 会检查每次保存，并在“已校准”界面上提示写入未成功。
如果你的机器也这样，请在那个 issue 中补充你的硬件版本。

### 无法开机时怎么办

开机时按住旋钮：屏幕保持熄灭，H4 会进入更新模式。此时可以刷入你的备份
（`h4-backup.bin`，刷法与刷 DipStick 相同）、再次刷入 DipStick，
或从 [NanoVNA-D 发布页](https://github.com/DiSlord/NanoVNA-D/releases)
下载 H4 用的文件。

### 需要导入校准数据吗？

不需要：可以直接开始测量。初始状态取决于之前机器里已有的内容：

| 安装前的 H4 状态 | DipStick 首次启动时的行为 | 界面显示 |
|---|---|---|
| 已经运行 DipStick 0.8 或更新版本 | 保留你的校准数据 | 你的频段范围 |
| 原厂固件或 DipStick 0.6，且已保存校准（多数新 H4 出厂即带一份） | 导入一次 | **IMPORTED** |
| SD 卡上有含 `.CAL` 文件的 `DIPSTICK` 文件夹 | 若未找到其他数据则从中载入 | **FROM SD** |
| 某些频段范围仍无校准（HF、VHF/UHF、LoRa/33cm） | 使用该范围的内置出厂校准 | **STARTER** |

这些范围之外（23cm）的频段会显示 **NO CAL**，直到你自行校准：
这是正常现象，不是故障。在该频段上按 **CAL**（或主菜单 → 校准），
按箭头指示依次使用 H4 原配校准件完成 OPEN、SHORT、LOAD。
每个频段范围约一分钟，之后该范围内的所有频段都可直接使用。

STARTER、IMPORTED 和 FROM SD 的校准数据来自其他机器（或工厂的全范围校准）：
它们是可用的，但比较粗糙。想要最准确的读数，请用你自己的校准件和线缆
逐个频段范围校准。之后按 **设置 → 备份到 SD** 可以在卡上留一份副本。

刷写时保住校准数据：照用上面的 `dfu-util` 命令，或在 STM32CubeProgrammer 中
不要勾选 “Full chip erase”。

刷回原厂固件：刷入你的备份，或从
[NanoVNA-D 发布页](https://github.com/DiSlord/NanoVNA-D/releases) 下载 H4 文件。

**H4 版本与原厂固件的区别：** 从 DT-1.0 起不再有经典模式：
NanoVNA-D 的图形界面、菜单和键盘没有被编入，DipStick 自行绘制全部界面
（这腾出了大约 30 KB 空间用于上述功能）。扫频点数由 401 降为 201
（对天线测量足够；多频段扫描每个频段 51 点，调谐模式为单频点），
内部排针上的串口控制台被关闭。USB 不变，因此 NanoVNA-Saver、
NanoVNA-App 等 PC 程序照常连接，仍可驱动完整扫频。
若需要原厂界面或 401 点的实验室级测量，请刷回原厂 NanoVNA-D。

## 快速上手

1. **主菜单 → 校准 → HF 全频段。** 按箭头指示依次在 PORT 1（端口朝上时的
   右上口）完成 OPEN、SHORT、LOAD。每个频段范围约一次、一分钟。
   （一开始可以先跳过：STARTER 校准给出的读数比较粗糙。）
2. **天线检查 → BAND → HF → 20m。** 读那个大数字。BAND 两侧的 ▲ / ▼ 键
   可以跳到相邻频段。
3. 转动旋钮改变目标频率，按 SHORTEN / LENGTHEN 提示调整，然后重新扫频。

请在天线实际接入的位置进行校准（线缆或转接器的末端）。更换线缆或转接器后
请重新校准。

## 操作方式

| | 旋钮上/下 | 按下旋钮 | 长按旋钮 |
|---|---|---|---|
| 列表 | 移动选中项 | 打开 | 返回 |
| 天线检查 | 移动目标频率 | 主菜单 | 主菜单 |
| 调谐模式 | 改变频率 | 切换步进 | 主菜单 |
| 频率输入框 | | 以 MHz 输入 | 返回调谐模式 |
| 曲线图 | 移动标记 | 切换曲线 | 主菜单 |
| 线缆检查 | 切换同轴类型 | 开始测量 | 主菜单 |
| 帮助页面 | | 返回 | 返回 |

按住旋钮上/下可持续移动，按得越久速度越快。屏幕底部的软按键和列表行
也支持触摸操作。在天线检查界面，点按 TARGET 行可把目标频率恢复到频段中心；
在曲线图上点按可把标记移到该处。点按带 **?** 的标题可查看帮助。
（H4 上开机时按住旋钮进入 DFU 更新模式。）

## 编译

```
git clone https://github.com/BG7JAF/NanoVNA-DipStick.git
cd NanoVNA-DipStick
make TARGET=F303          # build/H4.bin  （DipStick，NanoVNA-H4）
make TARGET=F072          # build/H.bin   （DipStick Lite，2.8 寸 NanoVNA-H）
```
需要 `arm-none-eabi-gcc`（在 13.2 上测试通过）。两种目标之间切换前请执行
`make clean`。
机器处于更新模式时，`make TARGET=F303 flash`（或 `TARGET=F072`）会用 dfu-util
写入编译产物。

### 中文界面（ZH=1）

目前中文界面用于 **NanoVNA-F V2** 固件（H4 与 Lite 版本暂未提供中文构建）：

```
make -C NANOVNA_F_V2 ZH=1              # NanoVNA-FV2_DipStick-V0.22-zh.bin   (Rev.D)
make -C NANOVNA_F_V2 REVC=1 ZH=1       # NanoVNA-FV2-RevC_DipStick-V0.22-zh.bin (Rev.C)
```

中文界面文字集中在 `vna_modules/dt_ui.c`、`vna_modules/dt_screens.c`、
`vna_modules/dt_analyzer.c` 和 `NANOVNA_F_V2/dipstick.c` 的 `TR("English", "中文")`
宏中；`-DDT_LANG_ZH` 开启后宏展开为中文，未开启时展开为英文。

CJK 字形表 `NANOVNA_F_V2/dt_cjk.c` 由上述源码配合 Noto Sans SC
（`fontwork/NotoSansSC.ttf`，SIL OFL 许可）生成，生成脚本为 `tools/dtfont_zh.py`，
输出路径固定为 `NANOVNA_F_V2/dt_cjk.c`（在仓库根目录执行）。
**改动任何界面文字后都要重新生成字形表**：

```
python3 tools/dtfont_zh.py vna_modules/dt_ui.c vna_modules/dt_screens.c \
    vna_modules/dt_analyzer.c NANOVNA_F_V2/dipstick.c
```

脚本只渲染源码中实际出现过的汉字，所以先翻译文字，再重新生成即可。

### 源码导览

| 文件 | 作用 |
|---|---|
| `vna_modules/dt_ui.c` | 竖屏界面：导航、旋钮/触摸输入、校准向导、多频段扫描、线缆检查、帮助 |
| `vna_modules/dt_screens.c` | 由纯数据模型绘制各界面；主题 |
| `vna_modules/dt_gfx.c` | 按条带渲染显示列表，抗锯齿文字 |
| `vna_modules/dt_analyzer.c` | 驻波比凹陷分析、线缆长度/损耗、75 Ω 参考、频段预设、已保存校准查找 |
| `vna_modules/dt_plot.c` | H4 版本保留的 `plot.c` 部分（DipStick 自绘所有界面） |
| `vna_modules/dt_starter.c` | 内置出厂校准数据（生成数据） |
| `vna_modules/dt_fonts.c` | 生成的字体点阵（见 `tools/dtfont.py`、`vna_modules/FONTS-LICENSE.md`） |
| `vna_modules/dtl_ui.c` | DipStick Lite（NanoVNA-H）：全部界面，使用原厂 LCD 文字与填充函数绘制 |
| `tools/sim/dt_sim.c` | PC 模拟器：运行真实的界面与分析代码，模拟天线、校准件、旋钮、触摸和 LCD |

### 在 PC 上测试

```
cd tools/sim
gcc -O1 -w -I../.. -I../../vna_modules -o dt_sim dt_sim.c ../../vna_modules/dt_screens.c \
    ../../vna_modules/dt_gfx.c ../../vna_modules/dt_fonts.c -lm
mkdir -p out && ./dt_sim
```
它会遍历每个界面和路径（接错校准件、频段、多频段扫描、曲线图、
用于线缆检查的模拟同轴电缆、设置、帮助），并把截图保存到 `out/`。

DipStick Lite 有自己的模拟器，它还会检查一次扫频是否能在不黑屏的情况下
原地重绘：
```
cd tools/sim
gcc -O1 -w -o dtl_sim dtl_sim.c -lm
mkdir -p out_lite && ./dtl_sim
```

## 鸣谢 RigExpert

RigExpert 为 DipStick 写了一篇细致的评测：
[A close look at the DipStick firmware](https://rigexpert.com/news/a-poor-mans-rigexpert-a-close-look-at-the-dipstick-firmware-for-nanovna-h4-december-11-2026-%C2%B7-rigexpert-ukraine-dipstick-makes-the-nanovna-h4-much-easier-to-use-but-it-does-not-turn-it-i/)。
感谢他们。他们指出的要点是对的：DipStick 改变的是界面，而不是仪器本身。
本项目与 RigExpert 没有任何关联。

## 致谢与许可

- 固件：GPL v3 或更高版本，与 NanoVNA-D 相同。参见源码头部。
- NanoVNA-D 由 DiSlord 编写；原始 NanoVNA 由 edy555（ttrftech）编写。
- 开机频段以及 CB / 23cm 预设的思路来自
  [NanoAnalyzer](https://github.com/pcpackrat/NanoAnalyzer)（作者 pcpackrat）。

### 贡献者

感谢每一位测试、反馈和参与开发 DipStick 的人。

**代码与文档**

- **whelgeson**：线缆检查中的同轴电缆列表和自定义速度因子
  （PR #8）、修复 “Operation exceeds memory limits” 的 dfu-util 用法
  （issue #7）、按 ITU 区域频段规划设定天线检查 MODE 目标频率（PR #12）。
- **ukbodypilot**：NanoVNA V2_2 移植、`DT_V2` 编译选项（PR #14），
  以及移植版本自己的配图（PR #21）。
- **ruchirguitar**：Lite 上的 HF 总览（PR #43）、长按旋钮持续移动（PR #41）、
  开机频段设置（PR #42）和隐藏行点按修复（PR #39），
  以及竖屏下错乱的 USB 截图（PR #40）。
- **raveofthewaves**：用 Sanitizer 跑模拟器发现的校准界面溢出问题（PR #38）；
  Lite 的测试与体积工具（PR #58）、更小的固件（PR #59）和更快的文字绘制
  （PR #61）；通过 USB 的 `touchcal` 和 `touchtest`（PR #60）；
  以及 `capture` 卡死的反馈（issue #80）。
- **olibob**：面向 Rev.C 机器的 NanoVNA-F V2 固件（PR #47）和主菜单上的呼号
  （PR #55），两者都在 Rev.C 机器上跑通。
- **tanganyika**：ITU 第 1 区 60m 频段规划（PR #78）、主菜单补充 Coax Test
  说明（PR #75），以及为每个系统分别补齐的 dfu-util 小节（含 Linux 步骤，
  PR #81）。
- **Specter242**：修复 PC 程序导致 H4 死机（pull request #35）、
  让 NanoVNA-Saver 能把 Lite 扫到 1.5 GHz 的板型名称（PR #36），
  以及等待触摸抬起的超时处理（来自 pull request #37）。
- **pid1**：Lite 上的设置子菜单（PR #98）和按页移动的列表按键（PR #96）；
  定位、跟踪并测试 `touch` 与 `release` 卡死问题（issue #93）；
  Lite 0.13 与 0.14 的实机运行；以及本 README 中的安装与编译修正
  （PR #91、#92）。
- **bazatheman0、rioent、R1ch1e-Lee、N7SIX、Flying-Pit、dylanmc**：在自己的机器上
  运行初代 NanoVNA-F 的硬件检查和首个 DipStick 版本，并在数小时内提交了
  照片与对比结果（issue #52）。
- **chevybowtie**：F V2 版本 V0.17 起在天线检查中加入 ADS-B 978 和 1090
  （来自 pull request #104）。
- **qetuo**：测试与问题反馈（频段方向键跳到未校准频段、深色主题下的按键描边、
  以目标频点驻波比作为主读数、23cm 校准检查）以及发生器芯片研究（PR #6）。

**测试与反馈**

- **NickLD**：在 2.8 寸 H 上发现并测量了 LoRa/33cm 的校准故障，并确认了修复
  （issue #72）。
- **Damien0505**：发现并追踪了信号较弱的机器上 OPEN 步骤告警的原因
  （issue #45）。
- **cbyrdmo**：在真实 H4 上运行了 DT-1.14 与 DT-1.15（issue #73）。
- **anribeson**：提出 NanoVNA-F V3 移植需求，并成为第一位在真实 V3 上运行它
  的人（issues #50、#53）。**DirtyOptics**：在 Rev.D 机器上提交了首份 V0.2 报告
  （issue #53）。
- **sorensandvold-spec**、**SergiuEpure** 与 **M0MBN**：NanoVNA-F V2 的屏幕与
  升级报告，以及在其他屏幕版本和 Rev.C 板上的测试
  （issues #30、#33、#49）。
- **pelakuti**、**timborn** 与 **Steven80808**：来自其他机器的可用性报告
  （issues #85、#82、#46）。
- **K7BUX**：NanoVNA-Saver 在 H4 上无法工作（issue #29）。
- **dtpoirot-git**：触摸校准点按故障（issue #19）和 macOS 安装报告
  （issues #16–#18、#57）。
- **Diaz-762**：Lite 上的电池百分比（issue #15）。
- **Mesh Dealer Dave**（MeshedUpMeshHead）：提供了清晰的日志，报告了 128 KB
  刷写问题（issue #7）。
- **k2ece** 与 **ensjens**：报告触摸屏上下颠倒（issue #5）。
- **Kalib-KN4V**：报告 ST7789 NanoVNA-H 上的屏幕上下颠倒（issue #9）。
- **coreymckay4433**（YouTube）：提出了同轴电缆测试（测量电缆阻抗与速度因子）
  的想法。
- **superLost2**：DipStick Lite 右侧文字裁切回归检查（PR #87）。

想参与开发？请看 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 支持者

DipStick 免费提供。感谢每一位在
[Buy Me a Coffee](https://buymeacoffee.com/hamradiodude) 上支持本频道的人：
正是你们让这类项目得以持续。

### 许可与来源

- 文字：Atkinson Hyperlegible（盲文研究院，SIL Open Font License 1.1），
  转换为点阵；欧姆符号取自 DejaVu Sans。见
  `vna_modules/FONTS-LICENSE.md`。
- 中文界面字体：Noto Sans SC（SIL OFL），见
  `fontwork/NotoSansSC.ttf` 与 `tools/dtfont_zh.py`。
- NanoVNA-D 原版 README：[doc/README-NanoVNA-D.md](doc/README-NanoVNA-D.md)。

与 RigExpert 或其他分析仪器厂商无任何关联。请自担风险；
NanoVNA 输出的信号功率极低，不可用于发射功率。

**Dude Tested** · 73
