# NanoVNA-F V2 硬件逆向分析

> 来源：原厂固件 `update.bin`（219,964 字节，构建于 2025-06-18 13:48 CST）
> 分析方法：向量表解析 + 全量反汇编（加载地址 0x08010000）+ 字符串表 + 外设基址/常量扫描
> 配套文件：
> - `update.bin` — 原始固件（纯二进制，无文件头）
> - `nanovna-fv2.disasm.txt` — 全量反汇编（`arm-none-eabi-objdump -D -M force-thumb --adjust-vma=0x08010000`）
> - `nanovna-fv2.strings.txt` — 字符串表

## 1. 固件基本信息

| 项目 | 结论 | 依据 |
|---|---|---|
| MCU | **STM32F103 系列 LQFP100**（VET6 规格：512KB Flash / 64KB RAM，也可能是 CSK32 / GD32F103 兼容料） | 向量表、SP=0x2000FF50（64KB RAM）、FSMC 外设存在、源码路径 `stm32f1xx_hal_msp.c` |
| 工具链 | STM32CubeMX 生成的 HAL 工程 + **FreeRTOS**（任务 `Task001`、`TaskCmd`） | 字符串、任务名、HAL 代码特征 |
| 固件布局 | 纯二进制镜像，**加载地址 0x08010000**（前 64KB 为厂商 bootloader），镜像大小约 214KB | 向量表首字、复位向量 0x080101DD |
| 时钟 | HSE **12 MHz** ×6 → SYSCLK 72MHz，APB1=36 MHz，**APB2=36 MHz，ADC=6 MHz（300 kS/s）** | 实机 `RCC->CFGR=0x0011A40A` + 解调表 25 点/12 kHz 周期互相印证；**实物晶振丝印已确认：STM32 = 12.000 MHz，Si5351A = 24 MHz**（早期误判为 8 MHz×9 已作废） |
| 版本信息 | Model: NanoVNA-F_V2，Frequency: 50k ~ 3GHz，Build: Jun 18 2025 | 字符串（`info` 命令输出） |
| 上游代码 | 基于 ttrftech/NanoVNA 与 nanovna/NanoVNA-V2-Firmware | 字符串："Based on: https://github.com/ttrftech/NanoVNA" |
| USB | USB 全速设备，**CDC 虚拟串口**（产品字串 "NanoVnaPro Virtual ComPort"，厂商字串 "SYSJOINT"） | 字符串 + USB_LP 中断向量 |
| 串口协议 | 标准 NanoVNA 命令集：`sweep` `freq` `data` `cal [load|open|short|thru]` `marker` `trace` `capture` `pause` `resume` `saveconfig` `touchcal` `touchtest` `vbat` `pwm` `cwfreq` `edelay` `save/recall {id}` `lcd` `version` `reset` 等 | 字符串 |
| 存储 | 配置/校准数据存 SPI Flash，带简单文件系统（"Flash total = %d KB, free = %d KB"） | 字符串 |

## 2. 中断向量使用情况（反映外设清单）

| IRQ | 用途推断 |
|---|---|
| DMA1_CH1 / CH2 / CH3 / CH4 / CH6 | ADC1、SPI1 RX/TX（SPI Flash）、另一路 SPI/串口收发 |
| USB_LP_CAN_RX0 | USB 设备（CDC） |
| EXTI9_5 | 触摸中断（PENIRQ，EXTI 线 5–9） |
| TIM4 / TIM6 / TIM7 | 测量时序 / PWM（蜂鸣器、背光）/ HAL 时基 |
| ADC1_2 | 未挂向量（纯 DMA 驱动，典型为电池电压采样） |

未使用：I2C1/I2C2、USART1/USART2、CAN、SDIO、TIM1/TIM3/TIM5（无独立向量）、RTC 闹钟。

## 3. 已确认的外设连接

### LCD —— 多控制器自适应，FSMC 16 位并口（8080 时序）

- 命令口 `0x60000000`，数据口 `0x60020000`（RS 接 FSMC 地址线 **A16**，片选 NE1）
- 数据线 D0–D15：PD14/PD15/PD0/PD1 + PE7–PE15；NOE=PD4，NWE=PD5（F103 FSMC 固定映射）
- 分辨率 **800×480（横屏）/ 480×800**：`0x0802A106`  unconditionally 设置 (480, 800)；大字模渲染用 0x31f=799 作 X 上界。**修正：早期版本曾判定为 320×240 ILI9341，错误**
- **固件运行时读屏 ID 选择初始化分支**（函数 `0x0802A028`，发 0x0400/0x0401/0x0402 读 ID 后跳转），至少 6 套面板初始化：
  | 屏 ID 特征 | 初始化函数 |
  |---|---|
  | ID 第2字节 0x82 | `0x08017260` |
  | 0x80 / 第3字节 0xA0 | `0x080162BC` |
  | 0x80 / 0xB0 | `0x0801817C`（第4字=0） |
  | 0x80 0x00 0x00 | `0x08014EFC`（EXTC F0 `55 AA 52 08` 那一支，附加校验后）|
  | **0x004000（Rev.D，OTM8009A）** | `0x08015D70` |
  | 其它 | `0x08019110` |
- 串口调试命令 `lcd X Y WIDTH HEIGHT FFFF` 可直接读写屏

### SPI Flash —— SPI1 重映射（PB3/PB4/PB5）+ DMA

- HAL_SPI_MspInit 证据（`0x08013F1C`–`0x08013FC4`）：
  - RCC->APB2ENR |= SPI1EN
  - GPIOB Pin=0x28（PB3 SCK + PB5 MOSI，复用推挽）、Pin=0x10（PB4 MISO，输入）
  - AFIO->MAPR |= 0x07000001：`SWJ_CFG=111`（关 JTAG 留 SWD）+ `SPI1_REMAP`
- DMA1_CH2 / CH3 做收发（对应 IRQ 向量）
- W25Q 系列：JEDEC 读 ID 命令 0x9F、扇区擦除 0x20、写使能 0x06 均出现

### 触摸 —— XPT2046（SPI2，PB13/PB14/PB15）+ EXTI

- SPI2 使用默认映射（MspInit 中 GPIOB Pin=0xA000=PB13|PB15 复用、0x4000=PB14 输入），不用 DMA（慢速轮询足够）
- EXTI9_5 中断 → PENIRQ 引脚（XPT2046 典型接法）
- 固件命令：`touchcal`（四点校准，先左上后右下）、`touchtest`

### ADC1 + DMA1_CH1

- `vbat` 命令显示电池电量 → 分压电阻进 ADC 通道
- 固件含 **Rev.A ~ Rev.I 板级版本自适应**（多套 GPIO/外设配置按版本切换），ADC 可能兼做版本识别

### 其他

- TIM2 引用 20+ 处：测量引擎时序/输入捕获
- TIM4/TIM6/TIM7：PWM 输出（蜂鸣器 `beep`、背光 `pwm {0.0-1.0}`）、系统时基
- USART3 基址出现在数据表中但未见对应时钟使能，可能是工厂调试口或未启用的遗留配置

## 4. 无法从固件确定的部分

- **RF 前端模拟电路**：混频器、RF 开关、衰减器、定向电桥的连接方式固件不可见。
- **时钟合成方案**：固件未使用任何 I2C 外设。若主时钟是 Si5351，则只能走 GPIO 模拟 I2C（ttrftech/NanoVNA 原生做法）；也可能存在 SPI 控制的合成器。需实测或找原理图确认。
- 各器件精确片选/复位 GPIO：散落在各 `GPIO_Init` 调用中，需进一步逐段静态分析，或用调试器运行时读寄存器验证。

## 5. 移植建议

1. **推荐基底：`github.com/nanovna/NanoVNA-V2-Firmware`（MIT）**——原厂固件声明基于它开发，命令协议、校准模型、任务结构完全兼容，自带 FreeRTOS 与 ILI9341 驱动。需要移植的点：
   - 目标从 GD32F303 改为 STM32F1 HAL（CubeMX 重新生成即可）
   - LCD 从 SPI 屏改为 **FSMC 并口**：初始化 FSMC Bank1 后，命令写 `*(volatile uint16_t*)0x60000000`，数据写 `*(volatile uint16_t*)0x60020000`，初始化序列从原厂固件 `0x08014EFE` 处抄
   - Flash 驱动改为 SPI1 remap（PB3/4/5）+ DMA1_CH2/CH3
   - 触摸驱动：SPI2 轮询 XPT2046 + EXTI PENIRQ
2. 拿 100% 准确 pinout 的最快路径：板子接 ST-Link，OpenOCD 运行时 `mdw` 读 GPIO/AFIO/FSMC/RCC 寄存器，与本文静态分析互相印证。

## 6. 复现方法

```bash
OBJDUMP=~/.platformio/packages/toolchain-gccarmnoneeabi/bin/arm-none-eabi-objdump
$OBJDUMP -D -b binary -m arm -M force-thumb --adjust-vma=0x08010000 update.bin > nanovna-fv2.disasm.txt
strings -n 4 update.bin > nanovna-fv2.strings.txt
```

## 7. 追加发现（Rev.C 移植时）

- 屏分辨率不是 320×240：`0x0802A106` 固定把尺寸设为 **480×800**，大字模渲染到 799。早期判断作废。
- 屏控制器**运行时按 ID 分发**（`0x0802A028`），共 5 套初始化 + 1 套 fallback；Rev.D 屏 ID 为 `004000`（走 OTM8009A，`0x08015D70`）。
- 固件 shell 有 `LCD_ID` 与 `resolution` 命令（USB CDC），可直接读屏 ID，无需拆机。
- 存在 `lcd.txt` 文件时会切到 `0x08014EFC` 那支初始化（厂商留的屏类型覆盖开关）。
- 官方设置存放基址 `0x08048000`，`clearconfig` 一次最多擦 40 页（80KB）→ Rev.C 移植把 DipStick 数据放在 `0x08060000`。
- Rev.C 移植工程见 `NanoVNA-DipStick/NANOVNA_F_V2_REVC/`（时钟 72MHz、64KB RAM、F103 Flash 页存储、触摸 PB3/4/5 + CS PD6）。

## 8. 追加发现（2026-12-11：Capstone 全量交叉引用逆向射频链）

用 Python + Capstone 解析字面量池与 885 个函数后，射频部分全部实锤：

- **高频合成器 = 两颗 ADF4350**（不是 HMC830）：
  - 32 位 MSB-first 三线 SPI：Synth1 `LE=PE2, CLK=PE4`，Synth2 `LE=PE6, CLK=PE5`，共用 `DATA=PE3`（`0x0801d0a8` / `0x0801d110`）。
  - 初始化在 `0x08011598`（连写两遍）：R5=`0x00400005`、R4=`0x00A5503C`(Synth1 +5dBm) / `0x00A55024`(Synth2 -4dBm)、R3=`0x33`、R2=`0x04005E42`、R1=`0x08003E81`、R0=`0x00008000`。
  - 调频在 `0x0801cedc`（输入 kHz）：VCO 按 2.2G/1.1G/550M/275M/134M/68.75M 选 /1~/64 分频；R4=`(div_code<<20)|(khz<1.2G ? 0x00A55034 : 0x00A5503C)`；`q=(khz*div)/12; n=(double)q/2000.0; R0=(int(n)<<15)|((int)(q-int(n)*2000)<<3)`。
- **频率规划与中频**（`0x0802b850`、`0x0802c138`）：
  - `<135 MHz` 用 Si5351（24 MHz 参考，I2C 0x60），`>=135 MHz` 用两颗 ADF4350。
  - **中频 IF = +12 kHz**（Synth2 = Synth1 + 12 kHz；Si5351 LO 同样 +12 kHz）。另有 `<=17 kHz` 的 6 kHz IF 备用分支（`0x08020c24`）。
  - 源选择：**Si5351 `PA7=1, PB1=0`；ADF4350 `PA7=0, PB1=1`**（`0x08011d10`）。
- **接收与解调**（`0x0802c994`、`0x0801b2f8` / `0x0801b4b4`）：
  - ADC1_CH6（PA6）连续转换 + DMA1_CH1，7.5 周期采样（ADC=6 MHz → 300 kS/s），TIM6/TIM7 中断轮询 DMA 剩余计数并做弱信号自动增益（PC1/PC2 两位增益码）。
  - 正常频段 12 kHz IF，25 点/周期；原厂解调表 `0x08030970` 为 50 点（2 周期）Hann 窗正交表。
  - 单点测量顺序：`PA8=1` 开始扫频 → 调频 → 切 PA7/PB1 → AUX(PC3=1,PC4=0,PB0=0,PA5=1) → REF(PC3=0,PC4=1) → DUT(PC3=0,PC4=0)，扫完 `PA8=0`。
  - **S11 计算公式（`0x0801f99c`）**：**`S11 = (DUT - AUX) / REF`**（`0x080104ce` 为 `__aeabi_fsub`）！DUT 端含共模入射泄漏，必须减去 AUX 平衡端；只做 `DUT / REF` 会导致开路被拉成与短路同向、高频模值 >1。
- **其他外设**：
  - 背光 **PA10 = TIM1_CH3** PWM（`0x08014b38`）；触摸 **PD6=CS, PB6=PENIRQ(EXTI9_5)**。
  - **SPI2 外挂芯片**：`CS=PB12, RST=PA9, RDY=PD12`（`0x0801a154` / `0x0801a1e0`），开机发 `00 00 11 00 00 14 01 40` 读 33 字节信息。
  - 板版本读取函数 `0x08026c4c` 对 PC7 三次采样投票。

## 9. ST-Link V2 实机在线读取验证（2026-12-11）

通过 PlatformIO OpenOCD 0.12 + `interface/stlink.cfg` / `target/stm32f1x.cfg`（Telnet `halt` → `mdw` → `resume`，不复位、不写 Flash）读取运行中的官方固件：

- **芯片确认**：DBGMCU IDCODE `0x414`（STM32F1xx 高密度型），CPU CPUID `0x412FC231`（Cortex-M3 r2p1），3.3 V 供电，SWD 可用（NRST 未接也能软件附着）。
- **时钟树**（`RCC->CFGR = 0x0011A40A`）：HSE **12 MHz ×6** = 72 MHz，AHB 72 MHz，APB1 36 MHz，**APB2 36 MHz（PPRE2=4），ADC 时钟 = PCLK2/6 = 6 MHz**。因此移植版若按 8 MHz×9 且 APB2/1 配置，会在 12 MHz 晶振上超频到 108 MHz、ADC 18 MHz，导致采样乱码（span >4095）。
- **外设时钟使能**：
  - `AHBENR = 0x115`：DMA1、SRAM、FSMC。
  - `APB2ENR = 0x1E7D`：AFIO、GPIOA~E、ADC1、ADC2、TIM1、SPI1（无 USART1）。
  - `APB1ENR = 0x10804035`：TIM2、TIM4、TIM6、TIM7、SPI2、USB、PWR（无 I2C1/2、无 USART2/3）。
- **采样链路实测**：
  - `ADC1->CR2 = 0x001E0103`（连续转换 + DMA），`SMPR2 = 0x00040000`（CH6 7.5 周期 → 300 kS/s），`SQR3 = 6`；ADC2 `SQR3 = 10`（PC0 电池）。
  - `DMA1_CH1->CPAR = 0x4001244C`，`CMAR = 0x20006E64`，`CCR = 0x15AF`（16 位循环 + 中断）。
  - TIM6 `PSC=1, ARR=2999`（6 kHz 轮询）；TIM7 `PSC=1, ARR=17999`（1 kHz 轮询）。
  - 解调表指针 `[0x20006938] = 0x08030970`（确认当前使用 50 点 Hann 窗表）。
  - IF 偏移变量 `[0x20000050] = 0x00002EE0`（12000 Hz）。
  - 合成器频率缓存 `[0x20006910] = 0x0027AC40` / `[0x20006914] = 0x0027AC4C`（2,590,000 / 2,590,012 kHz）。
- **四档增益自校准系数**（`0x20006E54`，float32）：
  - 档 0：`1.0`；档 1：`0.5332`（约 -5.5 dB）；档 2：`0.3391`（约 -9.4 dB）；档 3：`0.0994`（约 -20.1 dB）。
- **空闲/扫频时 GPIO 快照**（ODR）：
  - `GPIOA = 0xA380`（PA5=1, PA7=1, PA9=1，PA8=0 空闲）
  - `GPIOB = 0x1341`（PB0=1, PB6=1, PB8=1, PB9=1, PB12=1）
  - `GPIOC = 0x0406`（PC1=1, PC2=1 当前增益档 3，PC10=1；PC7~9 按键未按下）
  - `GPIOD = 0x2040`（PD6=1 触摸 CS 高，PD13=1 LCD 复位高）
  - `GPIOE = 0x0002`（PE1=1 Flash CS 高，PE2~6=0）
- **定时器 PWM**：TIM1（背光 PA10，PSC=104, ARR=999, CH3 PWM，空闲时 CR1=0）；TIM2（PSC=104, ARR=1999, CH1/CH2 PWM）；TIM4（PSC=810, ARR=999）。
- **SPI 配置**：SPI1 `CR1=0x36C`（72/64=1.125 MHz，模式 0）；SPI2 `CR1=0x344`（36/32=1.125 MHz，模式 0）。
- **中频切换点实测（阈值 `0x4268` = 17,000，单位是 Hz，即 17 kHz）**：
  - 扫描首点 **10 kHz**：`[0x20000050] = 0x1770`（**IF = 6 kHz**），`[0x20000018] = 100`（100 点/周期），模式字节 `[0x2000000d] = 7`，PA6 出现 `0x0100~0x0F95` 的大幅正弦波。
  - **9.62 / 9.82 MHz**：`[0x20000050] = 0x2EE0`（**IF = 12 kHz**），`[0x20000018] = 50`（2 个 IF 周期共 50 点），模式字节 = 6。
  - **19.99 MHz**：同样 IF = 12 kHz、50 点（2 周期）、模式 6。
  - 结论：**50 kHz~3 GHz 的整条测量范围都用 12 kHz 中频（25 点/周期，300 kS/s）**，只有低于 17 kHz（VNA 标称范围以下）才切 6 kHz（50 点/周期）。移植版统一用 12 kHz 是正确的；6 kHz 分支可留作超低频扩展。
- **10 MHz / Port 1 短接实测（中心 10 MHz，扫宽 1 MHz，仅 S11）**：
  - 活跃频点 9.62~9.82 MHz 时：`PA5=1, PA7=1, PA8=1`，`PB0=0, PB1=0`；`PC3/PC4` 依次为 `1/0`（AUX）→ `0/1`（REF）→ `0/0`（DUT）；PC1/PC2 为 0/0（增益档 0）。
  - PA6 采样缓冲出现干净正弦波（约 1792~2304，峰峰 512 码），证明 Si5351 → 混频器 → 中放 → PA6 整条链路正常。
- **200 MHz / ADF4350 通路验证（已通过）**：
  - 中心 200 MHz、扫宽 1 MHz、Port 1 短接、仅 S11 时：
    - `GPIOA = 0xA320`（**PA5=1, PA7=0, PA8=1**），`GPIOB = 0x1342`（**PB0=0, PB1=1**）——确认高频段源选择为 `PA7=0, PB1=1`。
    - 合成器缓存 `[0x20006910] = 200130` kHz、`[0x20006914] = 200142` kHz（另一次 200430 / 200442 kHz），确认 Synth2 = Synth1 + 12 kHz。
    - `GPIOE = 0x0002`（PE2~PE6 调频后空闲拉低，PE1=1）。
    - `GPIOC = 0x040C / 0x0404`（PC3/PC4 依次 AUX 1/0、DUT 0/0，增益档 2）。
    - DUT 时隙 PA6 采样 1620~2447（峰峰 827 码），正弦波干净，证实 ADF4350 激励链路正常。
  - 细节：实测每个 12 kHz 周期约 25 个采样点（原厂采样率 300 kS/s，与其 14.4°/步的解调表一致）；移植版已修正为 **12 MHz 晶振 ×6、APB2=36 MHz、300 kS/s、25 点/周期**。
- **Rev.C 移植版全频段打通（2026-12-11）**：
  - 修复 ADF4351 R4 分频位掩码遗漏（必须 `& ~0x700000u` 再 `| (code << 20)`，否则 /16 被或成 /64，输出频率低 4 倍）。
  - 修复 ADF4351 LE 时序（发完 32 位后 LE 高脉冲再拉低，与官方 `0x0801d0a8` 一致）。
  - 自检 `path test 3/3` 证实：120 MHz Si5351 在 `PA7=1,PB1=0` 正常（12 kHz，span 283），切到 `0,1` 信号消失，证明源选择开关确实切换通路；150 MHz ADF4351 修复后输出 **12 kHz、span 843**。
  - 实机未校准 S11（Port 1 短接）：10 MHz `1.002 @ -175°`、150 MHz `0.871 @ -171°`、300 MHz `0.784 @ -164°`、700 MHz `0.466 @ -158°`，全频段稳定。幅度随频率下降主要源于未做 OSL 校准的桥路/开关/巴伦频响。
  - 已移植 **PC1/PC2 四档 AGC**（REF span <150 升档、接近削顶降档，REF/DUT 同档比值抵消增益）：700 MHz 与 1.5 GHz 在 g1 下 span 达 ~1360 码，3 GHz 在 g1 下 span 171 码（阈值 150，可考虑提高到 250~300 以进一步榨取 3 GHz 信噪比）。
  - 待查：3 GHz 未校准短接 S11 稳定在 `2.893 @ 105°`（模值 >1 且相位漂移大），1.5 GHz 短接为 `0.159 @ 173°`。官方 `0x08011d10` 存在 **2.5 GHz** 分界（>2.5 GHz 时设 PA7=0,PB1=1 且默认增益档=2），需对比官方固件 3 GHz 未校准短接读数，并检查高频段反射桥 MXD8641 的 V3 控制脚或做 OSL 校准验证。
- **ST-Link 使用注意**：
  - 本机 ST-Link V2（V2J37S7）在硬件断点停机状态下 HLA 轮询易报 `invalid mode value`；不要用 `bp`/`rbp` 调试该板。
  - 推荐单次快照命令：`openocd -s <scripts> -f interface/stlink.cfg -f target/stm32f1x.cfg -c "adapter speed 1000" -c "init" -c "halt" -c "mdw ..." -c "resume" -c "shutdown"`，并对 `init mode failed` 做整体重试。
  - 目标电压低于约 2.7 V 时 SWD 会不稳定，需先充电；ST-Link 的 3.3V 引脚不能代替 VNA 电池供电。

## 10. 调试状态存档（2026-12-11 晚，明日继续）

### 已确认的硬件事实（实物 + 官方固件双重验证）
- **晶振**：STM32 = **12.000 MHz**（×6 = 72 MHz，APB1=36 MHz，APB2=36 MHz，ADC=6 MHz → **300 kS/s**）；Si5351A = **24 MHz**（合成器无独立晶振，共用 24 MHz 参考）。
- **合成器**：两颗 **ADF4351**（蓝框 U9/U19，32 位 MSB-first SPI，`PE2=LE1,PE4=CLK1`，`PE6=LE2,PE5=CLK2`，共用 `PE3=DATA`）。R2=`0x04005E42` 按 10 位分频位域 R=1，PFD=24 MHz。
  - 关键修复：R4 必须 `& ~0x700000u` 再写分频码；LE 发完 32 位后高脉冲再拉低。修复后 10/120/150/700 MHz、1.5 GHz 均有 12 kHz 中频。
- **源选择开关**：`PA7=1,PB1=0` = Si5351；`PA7=0,PB1=1` = ADF4351（自检 `path test 3/3` 已验证 `0,1` 会切走 Si5351）。
- **接收增益**：`PC1`（高位）、`PC2`（低位）四档 AGC 已工作（700 MHz/1.5 GHz 在 g1 达 ~1360 码，3 GHz 在 g1 为 171 码）。
- **反射桥控制**：`PA5=1,PB0=0`（S11 桥），`PC3/PC4` 在官方 `0x0802c994` 中依次为 `10`（Step1）、`01`（Step2）、`00`（Step3），S21 时 `PA5=0,PB0=1`。

### 官方固件 USB 串口基准（重要！）
- 端口：`/dev/cu.usbmodem00000000001A1`（115200 8N1，提示符 `ch>`）。
- 命令：`cal off` → `sweep 10000000 10001000 11` → `data 0`（`data 0` 读 `0x200070bc` 原始 S11 数组）。
- **官方实测原始值（10 MHz）**：
  - 开路（OPEN）：`re = +1.02, im = 0.00`（**1.020 @ 0.0°**）
  - 短路（SHORT）：`re = -1.00, im = -0.004`（**1.004 @ -179.8°**）
  - 证明校准件、SMA 连接、硬件完全正常。

### 移植版当前现象（未解决）
- 用 `DUT / REF` 时：10 MHz 短路 `1.002 @ -175°`（与官方一致），但**开路为 `0.315 @ -172°`（与短路同向）**；150 MHz 开路 `167°`、短路 `-171°`；3 GHz 短接 `2.893 @ 105°`。
- 自检原始相量（`update_revC_phasors.bin`）：幅值约 `875 / 886 / 74`，单路相位随时间漂移（IF 微小偏差导致，比值应消去共模相位）。
- 官方 `0x0801f99c` 末尾（`0x0801fbc4`）是 **`(acc1 - acc4) / acc2`**，即 **`(Step3 - Step1) / Step2`**；`0x080104ce` 已验证为 `__aeabi_fsub`。改成 `(DUT - AUX) / REF` 后（`update_revC_s11_fix.bin`），用户反馈** Short 校准仍报 “reads like an OPEN”，相位依然飘**。

### 明日优先排查方向
1. **核对 `0x0801f99c` 中 acc1/acc2/acc4 与三次开关状态的对应关系**：确认 `acc4`（Step1 `PC3=1,PC4=0`）到底是平衡端还是另一参考端；检查官方在 `0x0802c994` 里三次采样之间是否还有延时/增益切换差异。
2. **检查我们移植版的相位漂移根因**：在 10 MHz 单频点连续读取 `ref`、`dut`、`aux` 的复数，确认 `dut/ref` 相位是否真的稳定；检查 `adc_avail()` / `adc_skip()` 在 DMA 环绕时是否多消费或漏消费采样点（导致 REF 与 DUT 的 25 点相位错位 1 点 = 14.4°）。
3. **验证 `(DUT - AUX)/REF` 各端单独幅度**：分别打印 `ref`、`dut`、`aux` 的实部/虚部（在 OPEN 和 SHORT 两种状态下），与官方串口基准对比，定位是哪一路接错或符号相反。
4. 工具脚本：`NanoVNA-DipStick/tools/stlink_snapshot.py`（只读快照）；工作区根目录有多个测试固件 `update_revC_*.bin`。
