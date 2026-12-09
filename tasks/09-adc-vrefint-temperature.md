---
layout: default
title: 任务 09 · ADC 内部参考电压与结温测量
permalink: /tasks/09-adc-vrefint-temperature/
---

# 任务 09：STM32G030F6P6 ADC 内部参考电压与结温测量实验指导书

**实验一　读取 VREFINT，反推芯片供电电压并估算结温**

实验平台为 **Keil MDK 5（µVision 5 + Arm Compiler 6）**。用 STM32CubeMX 配置 STM32G030F6P6（TSSOP20）并生成 HAL 工程，在 µVision 中编译、下载和观察结果。准备目标板、SWD 调试器和万用表。两个 ADC 输入都在芯片内部，无需外接模拟信号。

## 1. 先看 ADC 实际测到了什么

12 位 ADC 输出 0～4095 的数字。给定输入电压时，读数取决于它占参考电压 VREF+ 的比例。本实验把芯片内部相对稳定的电压 VREFINT 接到 ADC 输入。**同一颗芯片上，供电越高，VREFINT 占满量程的比例越小，读数也越小。** G030F6P6 的 VREF+ 内部连接到供电，因此可以反过来用这个读数求芯片引脚处的 VCC。[数据手册 §3.7.1、图 4](https://www.st.com/resource/en/datasheet/stm32g030f6.pdf#page=14)

| 转换顺序 | ADC 输入 | 得到的原始值 | 用途 |
|---|---|---|---|
| 第 1 次 | CH13，内部参考电压 VREFINT | `vref_raw` | 和本芯片的出厂参考读数比较，求 VCC |
| 第 2 次 | CH12，片内温度传感器 | `temp_raw` | 用刚求出的 VCC 换算传感器电压，再求结温 |

## 2. 用一组数走完两次换算

ST 在约 30 °C、参考电压 3000 mV 的条件下，为每颗芯片记录了两个 12 位读数。它们以 16 位半字保存在系统存储区，可以在调试器中直接核对。[数据手册表 5、表 6](https://www.st.com/resource/en/datasheet/stm32g030f6.pdf#page=22)

| 出厂值 | 起始地址 | 对应的物理量 |
|---|---|---|
| `VREFINT_CAL` | `0x1FFF75AA` | 这颗芯片在 3000 mV 参考电压下对 VREFINT 的读数 |
| `TS_CAL1` | `0x1FFF75A8` | 这颗芯片在同一参考电压、约 30 °C 时对温度通道的读数 |

### 2.1 从 VREFINT 求 VCC

出厂和现场两次测量使用同一个内部电压。把两个 ADC 读数相除，内部电压和满量程系数就消去了。

```text
VCC（mV） ≈ 3000 × VREFINT_CAL / vref_raw
```

**演算示例**　假设这颗芯片的 `VREFINT_CAL = 1650`，现场读到 `vref_raw = 1500`，则 VCC ≈ 3000 × 1650 / 1500 = **3300 mV**。读数比出厂值小，与供电高于 3.0 V 的判断一致。

### 2.2 从温度通道求结温

G030 的数据手册给出一个温度校准点 `TS_CAL1`。先分别用各自的参考电压把现场读数和出厂读数换算成 mV，再用典型斜率 **2.5 mV/°C** 求温差。系列 HAL 中的双点温度宏还会读取 `TS_CAL2`，超出了本型号列出的校准数据。[数据手册表 59](https://www.st.com/resource/en/datasheet/stm32g030f6.pdf#page=73)

```text
现场传感器电压（mV） ≈ temp_raw × VCC（mV） / 4095
30 °C 校准电压（mV） ≈ TS_CAL1 × 3000 / 4095
结温（°C） ≈ 30 +（现场传感器电压 − 30 °C 校准电压）/ 2.5
```

接上例，假设 `TS_CAL1 = 1037`、`temp_raw = 958`。虽然 958 小于 1037，换算后的现场电压却是 **772.0 mV**，高于校准时的 **759.7 mV**。两者相差 12.3 mV，对应升温约 4.9 °C，故结温约 **34.9 °C**。这四个原始数仅供演算，上板时应换成自己的读数。

## 3. 在 CubeMX 中配置 ADC1

1. 用 MCU Selector 选择 `STM32G030F6P6`，保留 SWD 调试引脚。工程名可用 `g030_adc_internal`。
2. 在 `Analog → ADC1` 勾选 `Vrefint Channel` 和 `Temperature Sensor Channel`。切到参数页面，选择可自行指定 Rank 的扫描模式。
3. 按下表配置 ADC。生成工程后，可以在 `MX_ADC1_Init()` 中用表里的 HAL 名称逐项核对。

| 配置项 | 本实验取值 | 原因 |
|---|---|---|
| ADC 时钟 | 例如 PCLK = 16 MHz，同步 2 分频，ADC = 8 MHz | 采样时间由 ADC 时钟决定 |
| 分辨率 / 对齐 | 12 bits / Right | 与出厂读数使用同一尺度 |
| 扫描 / 转换数 | `ADC_SCAN_ENABLE`（fully configurable），2 次 | 允许 CH13 排在 CH12 前面 |
| 序列 | Rank 1 = `ADC_CHANNEL_VREFINT`，Rank 2 = `ADC_CHANNEL_TEMPSENSOR` | 软件依次取出参考通道、温度通道 |
| 采样时间 | 两个通道都选 `ADC_SAMPLINGTIME_COMMON_1`，Common 1 = 160.5 cycles | 8 MHz 下采样窗口约 20.1 µs |
| 触发 / 运行 | Software Start，Continuous 与 Discontinuous 均关闭 | 每次 Start 完成一组两次转换 |
| 完成标志 / 自动等待 | `ADC_EOC_SINGLE_CONV`，`LowPowerAutoWait = ENABLE` | 每个通道各等一次 EOC，读取前一结果后再进行下一次转换 |
| 其他 | DMA、硬件过采样、Auto Power Off 均关闭 | 使用轮询，结果直接按 12 位解释 |

**换了时钟要重算采样窗口。** VREFINT 至少需要 4 µs，温度通道至少需要 5 µs。计算时用“采样周期数 ÷ ADC 时钟”，例如 160.5 ÷ 8 MHz ≈ 20.1 µs。首次启用内部通道还需要启动稳定时间，程序在首次采样前另等 1 ms。[VREFINT 电气参数](https://www.st.com/resource/en/datasheet/stm32g030f6.pdf#page=42) · [温度传感器电气参数](https://www.st.com/resource/en/datasheet/stm32g030f6.pdf#page=73)

### 3.1 生成并打开 Keil 工程

1. 在 CubeMX 的 `Project Manager → Project → Toolchain / IDE` 选择 **MDK-ARM V5**（某些版本带具体版本号）。在 `Code Generator` 勾选保留用户代码，保存 `.ioc` 后点击 `GENERATE CODE`。以后调整采样时间再生成时，第 4 节写在用户区的代码就能保留。
2. 用 µVision 打开生成的 `MDK-ARM/g030_adc_internal.uvprojx`。如果提示缺少器件支持，在 Pack Installer 安装包含 `STM32G030F6Px` 的 `Keil::STM32G0xx_DFP`，再打开工程。[Keil 器件页](https://www.keil.com/dd2/stmicroelectronics/stm32g030f6px/)
3. 在 `Project → Options for Target → Target` 确认使用 **Arm Compiler 6**，在 `Output` 勾选 `Debug Information`。先按 **F7** 编译一次空白工程，在 Build Output 中确认编译器为 V6 且结果为 0 Error(s)。这一步先验证器件包和工程设置，之后加入采集代码时更容易定位报错。[µVision 工程选项](https://www.keil.com/products/uvision/ide_prj_options.asp)

## 4. 在 main.c 加入采集代码

沿用 CubeMX 生成的 ADC 句柄，下例名为 `hadc1`。如果工程实际生成的是 `hadc`，统一替换示例中的句柄名。若单独生成了 `adc.c`，确认 `main.c` 已包含生成的 `adc.h`。以下四段分别放进现有用户代码区。

**① 在 `USER CODE BEGIN PV` 中定义观察量。** 单位写进变量名，便于在 Watch 窗口直接读数。

```c
/* 这些结果要在 µVision 的 Watch 中观察，即使主程序没有再读取它们，
   volatile 也要求编译器保留实际写入。把观察量放在函数外，函数返回后仍可查看；
   static 将这些变量名的可见范围限制在本文件。 */
static volatile uint32_t vref_raw;      /* Rank 1 原始码，留给学员手算 VCC */
static volatile uint32_t temp_raw;      /* Rank 2 原始码，与同一轮的 VCC 配套 */
static volatile uint32_t vcc_mv;        /* 单位 mV，方便直接与万用表对照 */
static volatile float die_temp_c;       /* 单位 °C，保留小数便于观察温升趋势 */
static volatile uint32_t sample_count;  /* 每完成一整组加一，用来判断数据是否更新 */
```

**② 在 `USER CODE BEGIN 0` 中加入采集函数。** 一次 Start 对应两个 Rank，每次 Poll 后立即取值。两次都成功才发布这一组结果。

```c
static void SampleInternalAdc(void)
{
    /* CubeMX 已把两个输入排成一个序列。软件触发一次就从 Rank 1 开始；
       如果在循环中每读一个通道都重新 Start，就破坏了这个读取顺序。 */
    if (HAL_ADC_Start(&hadc1) != HAL_OK) {
        Error_Handler();
        return;
    }

    /* ADC 只有一个规则组数据寄存器。raw[0]、raw[1] 对应 Rank 1、Rank 2；
       下标取决于 CubeMX 配置的顺序，即使 CH13 的通道号比 CH12 大也一样。 */
    uint32_t raw[2];
    for (uint32_t i = 0; i < 2; ++i) {
        /* EOC 设为“每次转换完成”，所以每个 Rank 都要等一次。
           10 ms 是等待上限；正常转换一完成就返回。采样窗口由 ADC 时钟决定。 */
        if (HAL_ADC_PollForConversion(&hadc1, 10U) != HAL_OK) {
            /* 任一通道超时，这一对数据就不完整。停止 ADC，保留上一组观察值。 */
            (void)HAL_ADC_Stop(&hadc1);
            Error_Handler();
            return;
        }
        /* Auto Wait 已开启。这里把当前结果从 DR 取走，硬件才能继续；
           如果只 Poll 两次、最后再读，第一次结果仍留在 DR，第二次 Poll 可能仍看到旧的 EOC。 */
        raw[i] = HAL_ADC_GetValue(&hadc1);
    }

    /* 两个结果已保存在 RAM 中，可以停止 ADC，等下一轮重新触发。 */
    if (HAL_ADC_Stop(&hadc1) != HAL_OK) {
        Error_Handler();
        return;
    }
    /* 内部参考通道在正常供电下应有非零读数。下一步要用它作分母。 */
    if (raw[0] == 0U) {
        Error_Handler();
        return;
    }

    /* HAL 会读取本芯片的 VREFINT_CAL。对于本实验的 12 位读数，
       这个宏相当于 3000 × VREFINT_CAL / raw[0]，结果单位为 mV。 */
    uint32_t supply_mv = __HAL_ADC_CALC_VREFANALOG_VOLTAGE(raw[0],
                                                           ADC_RESOLUTION_12B);
    /* 现场采样时，满量程对应刚求出的 supply_mv。使用浮点除法，
       保留不到 1 mV 的差异，后面才能观察到较小的温度变化。 */
    float sensor_mv = (float)raw[1] * supply_mv / 4095.0f;
    /* 星号读取校准地址里存的半字。出厂时满量程对应 3000 mV，
       所以这里用 3000。两次读数各自还原成 mV 后，才可以相减。 */
    float cal30_mv = (float)(*TEMPSENSOR_CAL1_ADDR) * 3000.0f / 4095.0f;

    vref_raw = raw[0];
    temp_raw = raw[1];
    vcc_mv = supply_mv;
    /* 比 30 °C 时高出多少 mV？除以典型斜率 2.5 mV/°C 就得到温差。
       例如高出 12.3 mV，折合约 +4.9 °C，加上校准点即约 34.9 °C。 */
    die_temp_c = 30.0f + (sensor_mv - cal30_mv) / 2.5f;
    /* 最后更新计数。在调用返回后断下，Watch 中各项就来自同一轮。 */
    ++sample_count;
}
```

**③ 在 `USER CODE BEGIN 2` 中执行一次 ADC 自校准。** 放在 `MX_ADC1_Init()` 之后、首次 `HAL_ADC_Start()` 之前。自校准用于校正 ADC 自身偏差，第 2 节的出厂值仍用于电压和温度换算。

```c
/* 上电初始化后，先让 ADC 测量并校正自身偏差。
   此时尚未开始常规转换；本实验保持供电，一次自校准即可。 */
if (HAL_ADCEx_Calibration_Start(&hadc1) != HAL_OK) {
    Error_Handler();
}
/* MX_ADC1_Init 已选通两个内部信号。首次读取前留 1 ms 给内部电路稳定；
   之后每次转换的采样窗口仍由 CubeMX 中设置的 160.5 个 ADC 周期决定。 */
HAL_Delay(1U);
```

**④ 在 `while (1)` 内的 `USER CODE BEGIN 3` 中周期采样。**

```c
SampleInternalAdc();  /* 紧接着采集两个通道，用本轮的 VCC 换算本轮温度。 */
HAL_Delay(500U);      /* 结温变化较慢，约半秒更新一次便于观察。可在此行设断点。 */
```

## 5. 在 µVision 下载、观察与验收

### 5.1 下载程序并观察第一组数据

1. 保存 `main.c`，按 **F7** 重新编译并确认 0 Error(s)。目标板上电，连接 SWDIO、SWCLK、GND，并按探针要求连接目标参考电压。使用板载调试器时可直接连接调试 USB 口。
2. 打开 `Options for Target → Debug`，在 `Use` 选择实际调试器。以 ST-LINK 为例，选择 `ST-Link Debugger → Settings`，将 Port 设为 `SW`，确认能读到目标的 SW Device ID。在 `Utilities` 选择同一调试器，然后执行 `Flash → Download`。[Keil 的 ST-LINK 调试示例](https://www.keil.com/appnotes/files/apnt_268.pdf#page=6)
3. 选择 `Debug → Start/Stop Debug Session`，打开 `View → Watch Windows → Watch 1`。在 `main.c` 里依次选中 `sample_count`、`vref_raw`、`temp_raw`、`vcc_mv`、`die_temp_c`，右键加入 Watch 1。在 `HAL_Delay(500U)` 行按 **F9** 设断点，按 **F5** 运行。每次停在此处，一整组换算已经完成。再按 F5，观察计数增加、两路原始值和结果一起更新。
4. 想核对公式时，在调试状态打开 `View → Memory Windows → Memory 1`，输入 `0x1FFF75A8`，切换到 16 位显示。第一个半字是本芯片的 `TS_CAL1`，紧邻的下一个半字是 `VREFINT_CAL`。用十进制值代入第 2 节公式，与同一次断点处的 Watch 结果比较。

### 5.2 用万用表和温升趋势验证

1. 在 `HAL_Delay(500U)` 行再按 **F9** 取消断点，按 **F5** 连续运行。需要抄录一组稳定值时，再在同一处断下。
2. 万用表选直流电压档，在芯片旁的供电去耦电容两端测量。其电源端连 TSSOP20 第 4 脚 VDD/VDDA，地端连第 5 脚 VSS/VSSA。将表读数换成 mV，和 `vcc_mv` 比较，并记录差值。[封装引脚图](https://www.st.com/resource/en/datasheet/stm32g030f6.pdf#page=28)
3. 记录上电后的稳定读数。用温热的指腹短时接触芯片塑封顶部，再移开，观察升温和回落趋势。传感器反映芯片结温，芯片自热、手指与封装间的热传导都会影响读数。0.1 °C 的显示位数也不代表绝对测温精度。

| 条件 | vref_raw | temp_raw | 推算 VCC / mV | 万用表 / mV | 差值（推算 − 表测）/ mV | 结温 / °C |
|---|---:|---:|---:|---:|---:|---:|
| 上电稳定 | | | | | | |
| 接触塑封后 | | | | | | |
| 移开并冷却后 | | | | | | |

**验收时回答三个问题。** 用本芯片的出厂值和原始码手算，能否复现 Watch 里的电压与温度？电压估值和表测值相差多少？温度能否随加温上升、移开后回落？将手算结果、表测差值和观察到的趋势一起记在实验记录中。

## 6. 常见现象与排查

| 现象 | 优先检查 |
|---|---|
| 第一次 Poll 成功，第二次超时 | 确认转换数是 2、EOC 按单次转换设置、间断模式已关，两次 Poll 中间执行了 GetValue |
| 推算电压超过芯片供电范围 | 检查 Rank 1 是否确实为 CH13、是否 12 位右对齐，再核对校准半字和万用表测点 |
| 温度偏差很大，但 VCC 正常 | 核对 Rank 2、`TS_CAL1` 地址和 3000 mV 出厂条件，再检查温差的符号和 mV 单位 |
| 调试时偶发超时或两通道错位 | 关闭调试器对 ADC 数据寄存器 DR 的自动刷新，改看 RAM 里的观察量。读取 DR 会影响 EOC 和自动等待 |
| 调整时钟后结果漂移 | 用新的 ADC 时钟重算采样窗口，检查两个通道实际选用的公共采样时间 |

## 7. 日常口头进度汇报

每天按实际进度选用一段。开工时讲清今天要解决的问题和验证方法；有了实测结果，再用第 5 节同一组记录替换方括号里的内容。汇报方式沿用[任务 07 的口头进度汇报](https://github.com/wwng2333/stm32-learning/blob/main/tasks/07-25q64-status-register-write-enable.md)。

### 7.1 开始实验前

> 今天我准备在 STM32G030F6P6 上用 ADC 测两个量：芯片的供电电压和内部结温。我会先读内部参考电压 VREFINT，用这颗芯片的出厂校准值反推供电，再拿万用表测芯片旁的供电去耦电容，看看两者相差多少。电压核对后，我会用同一轮的供电值换算温度通道的读数，观察芯片受热和冷却时结温怎样变化。

### 7.2 阶段性汇报

> 目前两路采集已经跑起来了，我在 Keil 的 Watch 里能看到每完成一组，采样计数就增加一次。这一组 VREFINT 原始码是［读数］，换算供电是［推算值］mV，万用表测到［表测值］mV。接下来我会用这一组的温度原始码和芯片自己的 30 °C 校准值手算一次，核对程序里的结温。

如果当天卡在采样环节，可以直接说清停在哪里。例如遇到第二次转换超时时，可以这样汇报：

> 目前程序能读到第一路 VREFINT，但等待第二路温度转换时超时了，今天还没有取得完整的一组数据。我接下来会先检查 CubeMX 里是否配置了两个 Rank，再在 Keil 里确认第一次转换后确实读走了数据，然后重新观察第二次转换能否完成。

### 7.3 完成汇报

> 今天完成了芯片供电和结温的实测。ADC 反推供电为［推算值］mV，万用表为［表测值］mV，按“推算减表测”计算，差值是［带符号差值］mV。芯片稳定时估算结温为［初始值］°C，接触塑封后为［接触后读数］°C，移开后为［冷却读数］°C，观察到的趋势是［实际变化］。我还用同一组原始码和出厂校准值手算了一遍，与 Watch 结果［核对情况］。
