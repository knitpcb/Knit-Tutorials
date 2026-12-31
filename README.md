# Knit 产品教程

从一条新的 Knit 会话开始，完成硬件工程师日常工作中的一项任务。每期都附实机视频、提问原文、输入文件和可检查的结果。

| 期数 | 工作场景 | 实机视频 | 配套文件 |
| --- | --- | --- | --- |
| 03 | [样机一启动 Wi-Fi 就重启，怎么查？](tutorials/wifi-restart/README.md) | [发布页 · 07:24](https://github.com/knitpcb/Knit-Tutorials/releases/tag/v1.2.0) | [完整离线包](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.2.0/Knit-WiFi-Restart.zip) |
| 02 | [BOM 缺货替代与器件兼容性分析](tutorials/bom-compatibility/README.md) | [发布页 · 07:04](https://github.com/knitpcb/Knit-Tutorials/releases/tag/v1.1.0) | [完整离线包](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.1.0/Knit-BOM-Compatibility.zip) |
| 01 | [硬件方案选型](tutorials/hardware-selection/README.md) | [发布页 · 07:43](https://github.com/knitpcb/Knit-Tutorials/releases/tag/v1.0.0) | [完整离线包](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.0.0/Knit-Hardware-Selection-zh-CN.zip) |

## [第 3 期 · 样机一启动 Wi-Fi 就重启，怎么查？](tutorials/wifi-restart/README.md)

万用表显示 3.3 V 正常，ESP32 样机却在启动 Wi-Fi 时偶发重启。把串口日志、电源原理图和两组波形交给 Knit，逐步缩小排查范围。

使用原 USB 供电线的 A 组，20 次启动中有 7 次重启。仅换短粗供电线的 B 组，20 次启动中没有复现。两组波形记录的模组端最低电压分别为 2.62 V 和 3.19 V。换回原线后该怎么测，才能进一步区分线缆、接触和电源问题？

本期为 Knit 客户端实录，样机、串口记录、波形和重启次数均为模拟数据，未进行实板测量。解压离线包后打开 HTML，可切换 A、B 两组波形，拖动游标查看同一时刻的两路电压。

[阅读图文教程](tutorials/wifi-restart/README.md) · [下载 MP4](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.2.0/Knit-WiFi-Restart.mp4) · [查看原理图](tutorials/wifi-restart/assets/Power_RevA.png) · [查看排查记录](tutorials/wifi-restart/assets/Review.md)

[![A 组模拟波形，上图为 J1 板端输入，下图为 U2 模组供电](tutorials/wifi-restart/assets/Scope_A.png)](tutorials/wifi-restart/README.md)

## [第 2 期 · BOM 缺货替代与器件兼容性分析](tutorials/bom-compatibility/README.md)

800 块采集板等着投产，稳压器缺货。BOM 里同一料号出现两次，到底要备多少颗？采购给了两颗同封装的备选，换成额定 1 A 的那颗，板子会更凉吗？

从核对实装数量开始，上传局部原理图，对照三份 TI 手册。最后打开根据分析结果另行整理的 Excel 配套表，改一次板数，检查净需求和采购回复是否同步更新。

[阅读图文教程](tutorials/bom-compatibility/README.md) · [下载 MP4](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.1.0/Knit-BOM-Compatibility.mp4) · [获取 BOM](tutorials/bom-compatibility/assets/BOM_RevC.xlsx) · [查看原理图](tutorials/bom-compatibility/assets/LDO_RevC.png) · [获取替代评估表](tutorials/bom-compatibility/assets/BOM_Review.xlsx)

[![三款稳压器的额定电流对比](tutorials/bom-compatibility/assets/compare.jpg)](tutorials/bom-compatibility/README.md)

## [第 1 期 · 硬件方案选型](tutorials/hardware-selection/README.md)

机柜进风口和出风口各装一个温度探头。产品经理要求“误差别超过半度”。这个指标约束每个探头，还是两路相减后的温差？

从这句话出发，用 Knit 梳理验收条件、对比 TMP102 和 TMP117，再核对两版原理图，生成选型评审 PPT。打开图文教程即可复制六轮对话。

[实机视频 · 07:43](https://github.com/knitpcb/Knit-Tutorials/releases/tag/v1.0.0)　·　[下载 MP4](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.0.0/Knit-Hardware-Selection-zh-CN.mp4)　·　[下载完整资料包](https://github.com/knitpcb/Knit-Tutorials/releases/download/v1.0.0/Knit-Hardware-Selection-zh-CN.zip)

[阅读图文教程](tutorials/hardware-selection/README.md) · [查看初审图](tutorials/hardware-selection/assets/DualProbe_RevA.png) · [查看修改稿](tutorials/hardware-selection/assets/DualProbe_RevB.png) · [下载评审 PPT](tutorials/hardware-selection/assets/DualProbe_TMP117_Selection_Review_v3.pptx)

[![双探头温度记录仪的两版原理图中，U2 的地址脚接法和旁路电容发生了变化](tutorials/hardware-selection/assets/revision.jpg)](tutorials/hardware-selection/README.md)

---

各期离线包均含视频、可按章节跳转的 HTML 教程和相应资料。完整解压后打开 HTML 即可使用。视频采用 AI 合成配音。
