# 51 单片机核心板

基于 **STC89C52RC-40I-LQFP44** 的双层开发板，板框尺寸为 **70 × 40 mm**。板载 12 MHz 晶振、复位电路、两个用户按键和两个用户 LED。USB-C 提供 5 V 输入，AMS1117-3.3 提供 3.3 V 输出。板上排针引出了 GPIO、电源和 UART。

![51 单片机核心板 PCB 布局](docs/pcb.webp)

## 设计文件

- [嘉立创 EDA 专业版工程](hardware/8051-core-board.epro2)，包含可编辑的原理图和 PCB。
- [原理图预览](docs/schematic.webp)，图签版本为 V1.0。
- [Gerber 制板包](manufacturing/8051-core-board-gerbers.zip)，包含双面铜层、阻焊、丝印、板框和钻孔文件，导出日期为 2026-11-09。

在嘉立创 EDA 专业版开始页选择「导入嘉立创 EDA（专业版）」，再选择下载的 `.epro2` 文件。此工程归档使用 V3.2.175 保存。[嘉立创 EDA 导入指南](https://prodocs.lceda.cn/cn/import-export/import-easyeda-pro/)

## 串口与电源排针

| 排针 | 引脚定义 |
| --- | --- |
| H6 串口 | 1 `P3.0/RXD`、2 `P3.1/TXD`、3 `5V`、4 `GND` |
| H3 电源 | 1–2 `5V`、3–4 `3.3V`、5–7 `GND` |

## 许可证

原创硬件设计，包括原理图、PCB 布局和相应的 Gerber 制板数据，以 [CERN Open Hardware Licence Version 2 – Permissive](LICENSE)（`CERN-OHL-P-2.0`）发布。随工程附带的第三方器件库、封装和商标遵循各自的权利声明。
