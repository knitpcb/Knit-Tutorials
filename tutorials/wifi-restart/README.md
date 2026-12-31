[Knit 产品教程](../../README.md) / 第 3 期

# 样机一启动 Wi-Fi 就重启，怎么查？

[实机视频 · 07:24](https://github.com/knitpcb/Knit-Tutorials/releases/tag/v1.2.0)　·　[下载 MP4](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.2.0/Knit-WiFi-Restart.mp4)　·　[下载完整资料包](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.2.0/Knit-WiFi-Restart.zip)

万用表显示 3.3 V，ESP32 样机启动 Wi-Fi 却在 20 次中重启了 7 次。下一步该换电源线、查稳压器，还是看程序？这次让 Knit 按收到证据的顺序逐步缩小排查范围。

**输入文件**　[电源原理图](assets/Power_RevA.png) · [串口日志](assets/UART_A.txt) · [A 组波形](assets/Scope_A.png) · [B 组波形](assets/Scope_B.png)  
**复核资料**　[A 组 CSV](assets/Scope_A.csv) · [B 组 CSV](assets/Scope_B.csv) · [复测记录与空表](assets/Review.md)

视频记录 Knit 桌面端的实际操作，采用 AI 合成配音。W3 Rev A 板卡、串口日志、波形和重启次数均为模拟资料。器件参数可按文中链接回查厂商手册。

## 00:00　新建会话

点击 Knit 左上角的「新会话」，看到空白输入框后，先说明故障发生的条件和频率。暂时不上传波形，看看还缺哪些证据。下面的代码框保留了提问原文。

![Knit 桌面端的新会话入口](assets/start.jpg)

**第 1 轮**

~~~text
我这块 ESP32 样机刚打样回来，不开 Wi-Fi 跑着挺稳，一启动 Wi-Fi 就偶尔重启。试了 20 次，重启了 7 次。万用表看 3.3 V 又挺正常。
先别急着改板。你会先查哪三件事？我该补什么资料，才能区分是硬件还是程序问题？简短点，只在这里回答。
~~~

## 00:39　初步排查

![Knit 根据故障现象给出的初步排查建议](assets/plan.jpg)

Knit 建议优先查供电瞬态。万用表上稳定的读数可能漏掉毫秒级变化。乐鑫的[硬件设计指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html)也提示，射频发射时电流可能突增。先查一次失败日志，再看电源波形，最后只换一个条件做对照。

## 01:11　读图与串口

在同一会话点回形针，添加 `Power_RevA.png` 和 `UART_A.txt`，确认附件名称后再发送。

**第 2 轮**

~~~text
补上电源原理图和一次失败时的串口片段。这个样机和数据都是模拟的。
先找出日志里最关键的一行，再顺着原理图说清 J1、U1、U2 的供电路径和 EN 接法。手边只有双通道示波器，图上两个测点分别能看出什么？哪些原因还没排除？不用改图，简短列出来。
~~~

![W3 Rev A 从 J1 经 U1 到 U2 的电源路径，以及 R1、C5 组成的 EN 网络](assets/Power_RevA.png)

沿原图核对三处，防止把稳压器和模组的脚号混在一起。

| 测点 | 图上连接 | 核对依据 |
| --- | --- | --- |
| J1 | CH1 在板端 USB 入口，测量 VBUS | 这里已经经过供电线 |
| U1 · NCP1117ST33T3G | 3 脚 IN、1 脚 GND、2 脚 OUT。金属散热片也接输出 | [onsemi 第 1 页](https://www.onsemi.com/download/data-sheet/pdf/ncp1117-d.pdf#page=1) |
| U2 · ESP32-WROOM-32E | CH2 在 2 脚 3V3 附近。3 脚 EN 经 R1（10 kΩ）上拉至 3.3 V，经 C5（1 µF）接地 | [乐鑫第 11 页表 3](https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf#page=11) |

双通道这次都以板上 GND 为参考，分别看供电入口和模组端。原理图能看出 EN 有上拉，是否出现低脉冲还需另测。

![Knit 对电源路径和串口信息的分析](assets/log.jpg)

A 组的一份失败日志里，`Wi-Fi start` 后出现 `Brownout detector was triggered`，随后再次启动。[ESP-IDF 的说明](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/fatal-errors.html#brownout)支持把这一次复位与欠压联系起来。单份日志无法解释全部 7 次重启，也不能定位是哪一段供电路径出了问题。

## 02:32　分析波形

先上传原线的 `Scope_A.png`。看图时把测点、刻度和最低值出现的时刻一起核对。

**第 3 轮**

~~~text
这是原 USB 线下的一次模拟波形 A。帮我用小表读出两路测点、最低电压和对应时刻。两路最低值能直接相减算稳压器压差吗？
请按图上模组的推荐供电范围判断，注明依据。波形和串口没有同步。下一步如果只改一个条件，先试什么？
~~~

![原 USB 线下的两路采样波形，横轴共用，纵轴刻度不同](assets/Scope_A.png)

乐鑫模组手册[第 28 页表 14](https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf#page=28)规定推荐供电范围为 3.0～3.6 V，外部电源应具备至少 500 mA 的供电能力。CH2 最低只有 **2.62 V**，低于推荐下限 0.38 V。具体的[欠压复位阈值](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-esp-brownout-det-lvl-sel)还要核对固件配置和芯片差异。

**可以用 3.62 − 2.62 算出稳压器压差吗？** 打开 [A 组 CSV](assets/Scope_A.csv)，分别找到 CH1 和 CH2 最小值所在行。

| 同一次采样的时刻 | CH1，J1 输入 | CH2，U2 供电 |
| --- | ---: | ---: |
| 0.620 ms | **3.620 V** | 2.852 V |
| 0.760 ms | 3.787 V | **2.620 V** |

两个谷值相隔 140 µs，测点也在 J1 和 U2。要看 U1 的瞬时输入输出差，需在 U1 的 3 脚和 2 脚同步采样并取同一时刻的值。串口与波形没有同步，不能把图中的零点当作 Wi-Fi 启动或复位时刻。

## 04:08　换线对照

保持同一电源，改用短粗 USB 线，把 `Scope_B.png` 加到会话里，让 Knit 对照前一张图。

**第 4 轮**

~~~text
按你说的，B 组只换一根短粗 USB 线。电源、端口、板子、固件、负载和测量设置没变。这次模拟启动 20 次，没有重启。A、B 各附一张代表波形。
请把两组的重启次数、两路最低电压放在同一张表，算出变化。现在能说是线坏了、问题已经解决了吗？给我一个最省事的反向验证办法。
~~~

![更换供电线后的波形](assets/Scope_B.png)

| 供电条件 | Wi-Fi 启动后重启 | CH1，板端 J1 最低值 | CH2，模组 U2 最低值 |
| --- | ---: | ---: | ---: |
| A　原 USB 供电线 | 7/20 | 3.62 V | 2.62 V |
| B　同一电源，改用短粗 USB 供电线 | 0/20 | 4.76 V | 3.19 V |

每组波形只展示一段记录，次数来自每组 20 次启动的统计。**换线后这 20 次没有复现。** 两个测点的最低值都提高了，优先复查供电线和接触路径。插拔也可能改变接触状态，仍需查源端限流和稳压器输入余量。

![Knit 对比两组波形与重启次数](assets/check.jpg)

查 [NCP1117 第 3 页](https://www.onsemi.com/download/data-sheet/pdf/ncp1117-d.pdf#page=3)，3.3 V 固定档的一组输出规格以输入 4.75～10 V、负载 0～800 mA 为条件。B 组 J1 的最低值 4.76 V 仅比该输入下界高 10 mV，还要量 U1 输入端。手册的 1.20 V 最大压差对应 800 mA，不能套用到未知的瞬时负载上。

## 05:21　安排复测

**第 5 轮**

~~~text
换回原线的复测还没做。只用这台双通道示波器，怎么继续区分电源端、线和接头、板上稳压器？请按优先级给三步表，写清每步的两个测点、保持不变的条件、看到什么就往哪查。提醒我怎样把波形和复位记录对应起来。别假设已经测过。
~~~

先用原线完成 A → B → A 的最后一轮。保持板卡、固件、电源端口和 Wi-Fi 启动步骤相同，每次启动分别保存波形和复位日志。按观察结果选择下一组测点。

普通共地示波器的两只探头地夹应接到同一安全参考点。不要把两个地夹分接在线缆两端，以免改变回流路径。参见[泰克共地测量说明，第 4 页](https://download.tek.com/document/51W_10640_1.pdf#page=4)。

| 复测时看到什么 | 接着查哪里 |
| --- | --- |
| 源端稳定，J1 明显下陷 | 同步比较线缆两端电压，检查接头和回流路径 |
| J1 稳定，模组电源仍下陷 | 用两个通道同测 U1 输入和输出，另查负载电流及[输出电容与 ESR 要求](https://www.onsemi.com/download/data-sheet/pdf/ncp1117-d.pdf#page=9) |
| 模组电源稳定，EN 有低脉冲 | 检查复位信号来源及 R1、C5 的连接 |
| 电源和 EN 都稳定，仍发生复位 | 调取完整启动日志、复位原因和异常栈，继续检查固件 |

## 06:27　整理记录

**第 6 轮**

~~~text
下午要跟硬件和固件同事碰一下。把这次模拟排查整理成一页简短的调试记录，直接贴在对话里。
请分清已观察到的现象、当前判断和待验证事项。硬件、固件下一步各做什么？最后给一句能放进问题单的状态说明。没做的测试不要填结果。
~~~

![在 Knit 中核对排查结论与后续复测安排](assets/result.jpg)

硬件同事先回换原线、分段复测供电。固件同事先保留当前版本，按轮次收集完整启动日志和复位原因，再单独用最小程序做对照。为确认时序，可另开一轮同时采集模组供电和 UART TX。仅靠相同编号可以配对文件，无法确认毫秒级的先后。

本期依据上述排查过程另行整理了[复测记录与可复制空表](assets/Review.md)。填表时把观测结果、推断和未完成的验证分开。下面这段话可供项目组同步进展时参考。

> 原线组 20 次启动中重启 7 次，有一份日志提示欠压，模组端波形最低为 2.62 V。换短粗线后 20 次未复现，模组端最低为 3.19 V。下一步换回原线，复查线缆和接触路径，并同步测量稳压器输入输出。根因待确认。
