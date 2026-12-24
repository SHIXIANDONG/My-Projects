# 个人科研与工程项目

我的研究与开发工作主要围绕射电天文仪器、望远镜控制系统、数字信号处理及嵌入式系统展开，涵盖从硬件电路设计、FPGA 开发、实时控制到科学数据处理与上位机软件开发的完整过程。

目前主要参与 LCT 10.4 m 亚毫米波望远镜控制系统的研究与开发，同时开展射电天文数字终端、观测设备控制及相关科研软件的开发工作。

此外，我也在探索独立游戏开发、像素美术与交互设计（当然是ai辅助）。

## 研究与开发方向

- **望远镜控制** — 实时控制系统、伺服驱动、硬件在环仿真与形式化建模
- **射电天文仪器** — 数字频谱仪、射频信号采集与天文观测终端
- **嵌入式系统** — FPGA、RFSoC、ARM Linux 与工业通信
- **电子硬件** — 模拟电路、信号调理、PCB 设计与硬件调试
- **科学计算** — 天文数据处理、频谱分析与数据可视化

---

## 01　LCT 10.4 m 亚毫米波望远镜

### [LCT 实时控制系统升级](https://github.com/SHIXIANDONG/lct-cx9240)

开展 LCT 天线控制系统在 Beckhoff CX9240 平台上的移植与开发，实现传统控制程序向 ARM64 Linux 平台的迁移，集成 EtherCAT 现场总线、编码器采集、伺服驱动及双电机台架控制功能。

`C` `C++` `ARM64` `Linux` `EtherCAT` `SOEM`

### [模拟天文台](https://github.com/SHIXIANDONG/lct-sim-observatory)

构建面向望远镜控制系统开发与测试的硬件在环仿真平台。通过 FPGA 和计算机模拟望远镜主轴、光机机构及辅助设备，结合实际控制器与二维、三维监控界面，支持控制程序调试和系统级功能验证。

`SystemVerilog` `FPGA` `C++` `Python` `PySide6` `CORBA`

### [方位硬件预载板 AN1](https://github.com/SHIXIANDONG/lct-an1-preload-pcb)

针对望远镜方位轴双电机驱动中的齿轮间隙问题，设计硬件预载与接口电路，实现双电机速度指令分配、电流反馈、信号隔离及驱动使能联锁。仓库包含电路原理图、PCB 源工程、生产文件及设计复核记录。

`模拟电路` `PCB` `EasyEDA Pro` `伺服控制` `硬件联锁`

### [Petri 网建模](https://github.com/SHIXIANDONG/lct-petri-net)

论文工作暂未发表

`Petri Net` `CTAPN` `TAPAAL` `形式化建模` `HTML`

---

## 02　射电天文仪器与数字终端

### [基于 RFSoC 的双通道宽带天文数字频谱仪](https://github.com/SHIXIANDONG/rfevm)

基于 Xilinx Zynq UltraScale+ RFSoC ZU47DR 平台开发双通道宽带数字频谱仪，实现射频信号采集、频谱计算、射频干扰抑制、信号与参考谱差分、实时频谱显示及科学数据存储。

`RFSoC` `ZU47DR` `C` `DSP` `FFT` `RFI`

### [RFEVM V2.0 完整工程](https://github.com/SHIXIANDONG/rfevm_V2.0)

归档 RFSoC 天文频谱读出系统的稳定运行版本，采用可编程逻辑完成数据采集、ARM 处理器完成频谱计算的系统架构，保留硬件平台文件、Vitis 应用源码、SD 卡部署文件及相关开发资料。

`RFSoC` `Vitis` `ARM` `Embedded Linux` `C`

### [基于 PlutoSDR 的 21 cm 中性氢谱线频谱仪](https://github.com/SHIXIANDONG/pluto-hi21cm-spectrometer)

面向银河系中性氢 21 cm 谱线观测，基于 ADALM-Pluto 软件无线电平台开发数字频谱仪，集成多相滤波器组、FFT 频谱分析、嵌入式数据传输、观测记录及频谱显示功能。

`PlutoSDR` `AD9363` `Verilog` `PFB` `FFT` `C++` `Qt`

### [射电望远镜云台控制系统](https://github.com/SHIXIANDONG/radio-telescope-mount-control)

开发面向小型射电望远镜的自动化云台控制系统，支持天文坐标转换、天体跟踪、栅格扫描、Stellarium 联动及设备安全，提供后端控制服务和桌面操作界面。

`Python` `C++` `Qt` `RS-485` `Pelco-D` `Stellarium`

---

## 03　科学计算与学术资料

### [科研代码与天文数据处理](https://github.com/SHIXIANDONG/research-code)

整理科研过程中开发的数据处理与分析程序，主要包括天文坐标转换、银心可观测时间计算、中性氢频谱基线处理、主成分分析、大气可降水量分析及科研绘图工具。

`Python` `MATLAB` `PCA` `天文数据处理` `数据可视化`

---

## 技术栈

| 领域 | 技术与工具 |
| --- | --- |
| 编程语言 | C、C++、Python、MATLAB、JavaScript |
| 硬件描述语言 | Verilog、SystemVerilog |
| FPGA 与 SoC | Xilinx RFSoC、Zynq、Intel Cyclone IV |
| 嵌入式与实时系统 | ARM、Embedded Linux、RT-Linux、LynxOS |
| 工业通信 | EtherCAT、RS-485、UART、TCP/IP、CORBA |
| 硬件设计 | EasyEDA Pro、模拟电路、PCB 设计 |
| 开发工具 | Vivado、Vitis、Quartus、Verilator、Git |
| 软件与可视化 | Qt、PySide6、Matplotlib、HTML5 Canvas |
| 科学计算与建模 | FFT、PFB、PCA、Petri Net、TAPAAL |

---

## 联系方式

欢迎就射电天文仪器、望远镜控制系统、数字信号处理及相关工程技术进行交流与合作。

**Email**：[230269149@seu.edu.cn](mailto:230269149@seu.edu.cn)
