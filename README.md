# STM32F407 数字示波器

基于 **STM32F407VET6** 的便携式数字示波器 / 信号发生器。以定时器触发 + ADC 三重交替采样实现最高 **7.2 MSa/s** 采集，配合 CMSIS-DSP 完成 1024 点 FFT 与 Vpp 测量；DAC + DMA 输出四种波形；通过 USART1 以 **921600 bps** 与淘晶驰（TJC）串口屏交互，屏幕端负责波形渲染与按键操作。

---

## 1. 功能概览

| 类别 | 能力 |
| --- | --- |
| 信号采集 | 6 档采样率：100 Hz / 1 kHz / 10 kHz / 100 kHz / 1 MHz / **7.2 MSa/s**（三重交替）；单次 1024 点 |
| 频谱分析 | 1024 点实数 FFT（`arm_rfft_fast_f32`），自动定位主频；512 点频谱上屏 |
| 参数测量 | Vpp / Vmax / Vmin（软件统计）、频率与占空比（硬件输入捕获） |
| 自动量程 | 逐级变频 FFT 试探，自动锁定最佳采样率 |
| 信号发生 | 正弦 / 方波 / 三角 / 锯齿，1 Hz – 500 kHz，Vpp、直流偏置、占空比可调 |
| 显示交互 | 淘晶驰串口屏，7 字节定长命令帧，波形以 8 位压缩后透传 |

---

## 2. 硬件与引脚

| 功能 | 外设 | 引脚 | 说明 |
| --- | --- | --- | --- |
| 被测信号输入 | ADC1/2/3_IN1 | **PA1** | 三路 ADC 共用同一通道，用于交替采样 |
| 方波/频率输入 | TIM5_CH1 | **PA0** | TI1 输入，CH1 上升沿、CH2 下降沿（*indirect* 映射，共用 TI1） |
| 波形输出 | DAC_OUT1 | **PA4** | 12 位，DMA 驱动 |
| 串口屏 | USART1_TX/RX | **PA9 / PA10** | 921600-8-N-1，DMA 空闲中断接收 |
| 采样时基 | TIM8_TRGO | 内部 | 触发 ADC1 规则组转换 |
| DAC 时基 | TIM2_TRGO | 内部 | 触发 DAC 转换 |
| 预留 IO | GPIO 输出 | PB0 / PB1 / PB2 | 已初始化推挽输出，当前代码未使用 |

> MCU 为 LQFP100 封装（`STM32F407V(E-G)Tx`）。ADC 输入与 DAC 输出均为 0 – 3.3 V 满量程，**无前端调理电路**，被测信号须自行保证不超压。

---

## 3. 时钟与采样率设计

### 3.1 时钟树

```
HSE 8 MHz → PLL(M=4, N=144, P=2) → SYSCLK 144 MHz
  ├─ AHB  = 144 MHz
  ├─ APB1 = 36 MHz   → 定时器时钟 72 MHz（TIM2 / TIM5）
  ├─ APB2 = 72 MHz   → 定时器时钟 144 MHz（TIM3 / TIM8）
  └─ ADC  = PCLK2 / 2 = 36 MHz（ADC 上限）
```

### 3.2 ADC 采样率换算

ADC 转换时间 = 3 周期采样 + 12 周期转换 = 15 周期 @ 36 MHz ≈ **417 ns**，单 ADC 理论上限 **2.4 MSa/s**。
TIM8 输出 TRGO 触发 ADC1，实际采样率即 `144 MHz / PSC / ARR`：

| 档位 | `OSC_Fs_Index` | PSC | ARR | 触发频率 | 实际采样率 | ADC 模式 |
| --- | --- | --- | --- | --- | --- | --- |
| 100 Hz | 0 | 144 | 10000 | 100 Hz | 100 Sa/s | 单 ADC + DMA |
| 1 kHz | 1 | 144 | 1000 | 1 kHz | 1 kSa/s | 单 ADC + DMA |
| 10 kHz | 2 | 144 | 100 | 10 kHz | 10 kSa/s | 单 ADC + DMA |
| 100 kHz | 3 | 144 | 10 | 100 kHz | 100 kSa/s | 单 ADC + DMA |
| 1 MHz | 4 | 72 | 2 | 1 MHz | 1 MSa/s | 单 ADC + DMA |
| 7.2 MHz | 5 | 30 | 2 | 2.4 MHz | **7.2 MSa/s** | ADC1/2/3 三重交替 |

7.2 MSa/s 的实现要点：TIM8 以 2.4 MHz 触发主 ADC（ADC1），ADC2/ADC3 工作在 `ADC_TRIPLEMODE_INTERL` 交替模式，每次触发三路 ADC 依次各转换一次（`TwoSamplingDelay = 5 cycles`），等效采样率提升 3 倍。DMA 以 `DMAACCESSMODE_2`（32 位半字打包）搬运，每个 32 位字承载两路结果，故缓冲区长度为 `ADC_NUMBER / 2 = 512`。

### 3.3 DAC 输出时序

`DAC_Config.Point` 由目标频率反推：`Point = 8e6 / f`（上限 1440 点），TIM2 重装载值 `ARR = 72e6 / Point / f - 1`。
两者联立可得 `ARR + 1 ≡ 9`，即 **DAC 更新率恒为 8 MSa/s**；仅在 `f < 5.56 kHz`（点数被 1440 截断）时更新率降为 `72e6 / (1440·f)`。
500 kHz 上限对应每周期 16 点，是波形保真度的实际边界。

---

## 4. 软件架构

```
STM32F407/
├── Core/                      # CubeMX 生成：时钟、GPIO、ADC/DAC/TIM/USART/DMA 初始化
│   ├── Inc/  Src/
├── Hardware/                  # 板级驱动
│   ├── ADC_DMA.c/h            # 采样启动/重启、变频、滤波、缩放、统计、自动量程
│   ├── DAC_DMA.c/h            # 波形表生成、频率设置、DMA 输出
│   ├── HMI.c/h                # 上屏协议：波形/频谱/测量值下发，命令解析
│   └── message_UART.c/h       # UART + DMA 空闲中断收发封装
├── myCode/                    # 应用层
│   ├── Config.c/h             # 全局配置与测量结果结构体
│   ├── FFT.c/h                # 1024 点实数 FFT 与主频定位
│   ├── Fre_Measure.c/h        # TIM5 输入捕获测频/占空比
│   └── OSC_Trigger.c/h        # 边沿/电平触发算法（已实现，未接入主流程）
├── Drivers/                   # STM32F4xx HAL + CMSIS
├── Middlewares/               # CMSIS-DSP（X-CUBE-ALGOBUILD 引入）
├── MDK-ARM/OSC.uvprojx        # Keil 工程
└── OSC.ioc                    # CubeMX 工程
```

配套资源：`淘晶驰屏幕/test.HMI` 为串口屏工程（需 USART HMI 上位机打开），`STM32F407/指令.docx` 为协议说明。

### 4.1 主循环数据流

```
while(1)
 ├─ message_Read() → HMI_ReceiveHandle()          命令解析，立即生效
 ├─ if (OSC_Enable) 且 计数到 ~100 次 HAL_Delay(1)
 │    ├─ ADC_ReadData_u32()            查询 DMA 完成标志
 │    ├─ [7.2M] ADC_MultiModeBufferConvert()  拆分 32 位打包数据
 │    ├─ Filter_IIR()                  一阶 IIR 低通（α=0.8 / 0.4）
 │    ├─ ADC_DataHandle(…, 20, 730)    取中段 730 点统计 Vpp/Vmax/Vmin
 │    ├─ Fre_Measure_Get_Fre()         读取捕获值
 │    ├─ Scale_X_Axis()                水平缩放插值（100%–1000%）
 │    └─ 三选一分发：Auto_Measure / FFT_App + 频谱帧 / 波形帧
 │    └─ ADC_Restart()                 重新武装 DMA
 └─ if (DAC_Param.HaveChange_Flag)    重建波表 → 重设频率 → 启动 DMA
```

刷新周期约 100 ms（`HAL_Delay(1)` 累加计数），与 800 点波形帧的串口传输耗时（≈9.5 ms）匹配。

---

## 5. 串口屏协议

### 5.1 下行：屏幕 → MCU（7 字节定长帧）

| 字节 | 含义 |
| --- | --- |
| `[0]` | 命令字 |
| `[1]` | 子命令 / 方向 |
| `[2..5]` | 数据域，**小端**。频率用满 32 位；Vpp / 偏置取低 16 位、单位 0.01 V；占空比为整数百分比（50 表示 50%） |
| `[6]` | 必须为 `0x00`，否则整帧丢弃 |

主循环读取 16 字节，仅前 7 字节参与解析。

| 命令 | 子命令 | 功能 | 应答 |
| --- | --- | --- | --- |
| `0xAA` | — | 启动采样 | 无 |
| `0xBB` | — | 停止采样 | 无 |
| `0xBC` | — | 自动量程（若上次已成功，直接跳至 1 MHz 档） | 无 |
| `0xCC` | — | 开启 FFT 模式 | 无 |
| `0xDD` | — | 关闭 FFT 模式 | 无 |
| `0xEE` | — | 翻转 DAC 使能 | 无 |
| `0x01` | `0x00` / `0x01` | 采样率 −1 档 / +1 档 | `n0.val` |
| `0x02` | `0x00` / `0x01` | 横轴缩放 −50 / +50（100–1000，步进 50） | `n1.val` |
| `0x10` | `0x00`–`0x03` | 波形类型：正弦 / 方波 / 三角 / 锯齿（`0x04` 已定义但未实现，见 §8） | 无 |
| `0x11` | `0x00` | 频率，`[2..5]` 32 位小端，单位 Hz | 无 |
| `0x11` | `0x01` | Vpp，`[2..3]` 16 位小端，单位 0.01 V | 无 |
| `0x11` | `0x02` | 占空比，`[2..3]` 整数百分比 | 无 |
| `0x11` | `0x03` | 直流偏置，单位 0.01 V | 无 |

### 5.2 上行：MCU → 屏幕（TJC 指令集，`FF FF FF` 结尾）

| 数据 | 指令 | 内容 |
| --- | --- | --- |
| 波形 | `addt s0.id,0,800` + 800 字节 | 12 位 ADC 值 `/16` 压缩为 8 位后逐字节透传，末尾 `0x01` 退出透传 |
| 频谱 | `addt s0.id,0,512` + 512 字节 | 幅度按 `max/255` 归一化；**倒序**发送（index 511 → 0），横轴自高到低 |
| 采样率 | `n0.val` | 当前 `OSC_Fs` |
| 缩放 | `n1.val` | 当前缩放百分比 |
| 频率（捕获） | `n2.val` | TIM5 测得频率，Hz |
| 占空比 | `n3.val` | 百分比 |
| Vpp / Vmax / Vmin | `x2/x3/x4.val` | 毫伏 |
| 奈奎斯特 / FFT 频率 | `n4.val` / `n5.val` | `Fs/2` 与主频 |

---

## 6. 关键算法

### 6.1 输入捕获测频（TIM5）

TIM5 预分频 36 → **2 MHz** 计数，32 位自由运行但配置为**从模式复位**：TI1FP1 上升沿同时复位计数器，因此吸附值即为物理量：

- `CCR1` = 一个完整周期（计数值）→ `f = 2e6 / (CCR1 + 1)`
- `CCR2` = 高电平宽度 → `占空比 = (CCR2 + 1) / (CCR1 + 1) × 100%`

测量范围受限于时基：上限约 **2 MHz**（每周期 1 个计数），低频端无下限（受 32 位溢出限制，最慢约 2147 s）。

### 6.2 FFT 主频定位

- 1024 点，频率分辨率 `Δf = Fs / 1024`（7.2 MSa/s 时 ≈ 7.03 kHz，100 Sa/s 时 ≈ 0.098 Hz）
- `output[0]` 强制置 0 以剔除直流分量，再取幅度谱峰
- 频谱上屏前二次求峰并归一化到 0–255，适配 8 位屏显

### 6.3 自动量程状态机

`Auto_Measure()` 用四级阶梯试探，每级仅做一次 FFT：

```
state 0 → 50 kHz–500 kHz ? 锁定 : 切 100 kHz 档
state 1 → 5 kHz–50 kHz   ? 锁定 : 切 10 kHz 档
state 2 → 480 Hz–5 kHz   ? 锁定 : 切 1 kHz 档
state 3 → 直接锁定
state 99 → 按最终主频二次映射：>15k→7.2M, >2k→1M, >200→100k, >20→10k, 其余→1k
```

设计意图：先用高档位保证高速信号可辨识，再逐级下探以换取分辨率；末级再按实测主频回贴一次档位。

### 6.4 波形表生成

所有波形统一映射到 0 – 4095 DAC 码：

- 正弦：`2047.5·(sin(2πi/N)+1) · (Vpp/3.3) + offset`
- 方波：占空比决定高电平点数 `N·duty`，幅度上限饱和到 4095
- 三角 / 锯齿：线性折返，锯齿支持 `duty` 控制上升段占比（可生成不对称齿）
- 输出越界统一钳位到 `[0, 4095]`

---

## 7. 编译与烧录

1. Keil MDK-ARM 5.x 打开 `STM32F407/MDK-ARM/OSC.uvprojx`（Target：`OSC`，Device：`STM32F407VETx`）
2. 确认已安装 `ARM::CMSIS`、`STM32F4xx_DFP` 与 CMSIS-DSP（工程通过 X-CUBE-ALGOBUILD 1.4.0 引入 DSP 库）
3. Build（建议 `-O2`；`-O0` 下 1024 点 FFT + 逐字节上屏会明显拖慢刷新）
4. ST-Link / J-Link 下载；时钟配置 144 MHz 无需改动

> 若需改外设配置，请用 CubeMX 打开 `OSC.ioc` 重新生成，注意保留 `Hardware/`、`myCode/` 下的用户代码（工程已在 `USER CODE` 区段外维护）。

---

## 8. 已知问题与改进方向

通读源码后发现以下值得关注的点（按影响排序）：

1. **7.2 MSa/s 数据拆分位运算优先级错误**
   `ADC_DMA.c:107`：`(buf[i] & 0xFFFF0000 >> 16)` 中 `>>` 优先级高于 `&`，实际等价于 `buf[i] & 0xFFFF`，高 16 位被丢弃。结果相邻两采样点取到同一个值，高速档的有效采样率与波形细节均被削弱。应改为 `((buf[i] >> 16) & 0xFFFF)`。
2. **非 7.2 MSa/s 档位滤波器输出未参与显示**
   `main.c:169–172`：`Filter_IIR` 结果写入 `HasFilter`，但 `Scale_X_Axis` 的输入仍是原始 `adc_value_buffer_u32`。即 IIR 仅影响 Vpp/Vmax/Vmin 统计，屏幕波形始终是未滤波数据。
3. **FFT 上屏存在除零隐患**
   `HMI.c:53`：`int P = max / 255;` 当谱峰幅度 < 255（近乎无信号）时 `P == 0`，随后 `data[i] / P` 触发除零。Cortex-M4 默认不产生异常、返回 0，现象为频谱整屏归零而非报错。建议加 `if (P == 0) P = 1;`。
4. **触发功能未接入**
   `OSC_Trigger.c` 已实现带迟滞的上升/下降沿与电平触发，但主流程从未调用，波形处于自由刷新状态，无法稳定显示。这是"示波器观感"最直接的短板。
5. **高速档重启方式不规范**
   `ADC_Restart()` 在 7.2 MSa/s 分支仅调用 `HAL_ADC_Stop()`，未走 `HAL_ADCEx_MultiModeStop_DMA()`，DMA 可能仍处于使能状态，反复变频存在重配冲突/溢出风险。
6. **`0xBC` 分支缺少返回值**
   `HMI_ReceiveHandle()` 中自动量程分支无 `return 0`，会穿透到函数末尾 `return 2` 上报"指令错误"，功能实际已执行。
7. **死代码 / 未启用外设**：`Filter_FastMA`、`GenSawDownTable`、`SAW_DOWN` 枚举、`message_Read_RxBuffer`、TIM3 PWM（`MX_TIM3_Init` 已 init 但从未 `HAL_TIM_PWM_Start`）、PB0/PB1/PB2 均未使用，建议清理或补全。
8. **测量窗口与显示窗口不一致**
   `ADC_DataHandle(…, 20, 730)` 只统计第 20–749 点，而显示的是缩放后的 800 点，缩放到高倍率时 Vpp 可能漏掉窗口外的极值。
9. **`message_Read()` 忽略实际帧长**：固定 `memcpy` 16 字节，`HAL_UARTEx_RxEventCallback` 的 `Size` 未回传，超长命令会被静默截断。

---

## 9. 依赖

- STM32F4xx HAL Driver（ST 授权）
- ARM CMSIS / CMSIS-DSP（Apache-2.0）
- 淘晶驰 USART HMI 上位机（仅用于编辑屏工程）

## 10. 许可与作者

HAL 与 CMSIS 组件遵循各自原始许可；应用层代码版权归作者所有。
作者：**Tang** · 仓库：[Tangcy666/stm32-osc](https://github.com/Tangcy666/stm32-osc)
