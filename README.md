# Radio Astronomy Instrumentation, Telescope Control & DSP Projects

Overview of my engineering and research projects across **large submillimeter telescope control & hardware-in-the-loop (HIL) simulation**, **custom servo/interface PCB hardware**, **wideband RFSoC/FPGA digital spectrometers**, and **scientific control software**.

---

## Featured Repositories

### LCT 10.4 m Submillimeter Telescope Control, HIL Simulation & Hardware

1. **[LCT 10.4 m Submillimeter Telescope HIL Digital Twin Observatory (`lct-sim-observatory`)](https://github.com/SHIXIANDONG/lct-sim-observatory)**
   - **Stack**: `SystemVerilog / Quartus (EP4CE10 FPGA)` · `C / EtherCAT (CX9240 & EL6002)` · `C++ / CORBA` · `Python / PySide6 (2D/3D HMI)`
   - End-to-end hardware-in-the-loop observatory simulator (`v1.2`) integrating `15`-axis `EP4CE10` FPGA firmware (`1502` dual-UART line-buffered anti-crosstalk architecture), `CX9240` EtherCAT/serial bridges, CORBA virtual instruments, an independent sky physics daemon, and an ISA-101 dual-page 2D/3D industrial HMI (`25.0 Hz` zero-drop telemetry). Verified `23/23` automated hardware gates PASS and `102/102` multi-round real-hardware stress tests PASS, complete with test manuals and engineering design documentation.

2. **[LCT Supervisory Control Colored Timed-Arc Petri Net (`lct-petri-net`)](https://github.com/SHIXIANDONG/lct-petri-net)**
   - **Stack**: `TAPAAL 4.0.4 (CTAPN)` · `draw.io / PDF Vector Atlas` · `Standalone Interactive HTML`
   - Formal 4-tier supervisory control model (`v12`) spanning `14` functional subnets (`114` independent places, `18` shared places, `184` transitions, `765` directed arcs) covering command arbitration, `10 ms` tracking/servo interlocks, M2–M5 optomechanical subsystems, and `SMC1`–`SMC4` serial mutex pools. Includes a `15`-page editable vector atlas and a standalone offline interactive HTML walkthrough of `66` nominal and fault-recovery paths.

3. **[LCT Azimuth Dual-Motor Hardware Preload Board (`lct-an1-preload-pcb`)](https://github.com/SHIXIANDONG/lct-an1-preload-pcb)**
   - **Stack**: `EasyEDA Pro (2-Layer PCB, 96 × 78 mm)` · `TP2271-TR Analog Control` · `LEM LA 25-NP Hall Feedback` · `4-Domain Galvanic Isolation`
   - Production-ready JLCPCB PCBA hardware preload & interlock board (`LCT-AN1 Rev B.3`, `99` top-side components, Gerber/BOM/CPL) splitting a single `EL4134` `±10 V` velocity command into opposing anti-backlash dual-motor (`APZ-090-50-C` + `J100`) drive references with `±9.1 V` output clamping, `108.8 mV/A` differential armature-current feedback, isolated dual health optocouplers (`EL1819`), dual-DO + `±15 V` rail-supervisor relay enable interlock, bottom `AGND` return plane, and cuttable `RW`/`RE` output debug bridges.

4. **[LCT CX9240 Real-Time Control & HAU ARM64 Port (`lct-cx9240`)](https://github.com/SHIXIANDONG/lct-cx9240)**
   - **Stack**: `C / C++` · `Beckhoff CX9240 RT-Linux (ARM64)` · `SOEM EtherCAT`
   - Core HAU/OBS antenna control codebase ported to ARM64 Linux on `CX9240`, featuring the SOEM EtherCAT I/O bridge (`EL4134`/`EL5032`/`EL1819`/`EL2809`/`EL6002`), APZ single/dual-motor bench drivers, ESC watchdog & sample-freshness guards, and automated regression test suites.

---

### Radio Astronomy Spectrometers & Mount Control

5. **[ZU47DR RFSoC Dual-Channel 2 GHz Astronomical Spectrometer (`rfevm`)](https://github.com/SHIXIANDONG/rfevm)**
   - **Stack**: `C` (ARM Cortex-A53 Linux) · `Zynq UltraScale+ RFSoC (XCZU47DR)` · `WebSocket` · `Python`
   - Dual `1 GSPS` RF-ADC receive chains (`2 GHz` aggregate bandwidth) with `4096`-point FFT, persistent narrowband spur masking, local-median RFI excision, synchronous `Signal - Reference` differencing, live WebSocket quicklook telemetry, and NVMe SSD `.bin`/`.json` science product archiving. Includes full bilingual technical manual and core DSP source modules.

6. **[PlutoSDR HI 21 cm Neutral Hydrogen Spectrometer (`pluto-hi21cm-spectrometer`)](https://github.com/SHIXIANDONG/pluto-hi21cm-spectrometer)**
   - **Stack**: `Verilog HDL` · `Embedded C` · `Python` · `C++ / Qt`
   - End-to-end `1.42 GHz` neutral hydrogen line spectrometer on ADALM-Pluto (`AD9363` + `XC7Z010`), combining a `4`-tap Blackman-Harris Polyphase Filter Bank (PFB) + `4096`-point FFT design, board-side spectrum streamer, host session recorder, and C++ Qt desktop GUI with `ON - OFF` sky calibration.

7. **[Radio Telescope Mount Control System (`radio-telescope-mount-control`)](https://github.com/SHIXIANDONG/radio-telescope-mount-control)**
   - **Stack**: `Python` (`REST API`, `pytest`) · `C++ / Qt` · `RS-485 / Pelco-D`
   - Hardware-isolated control daemon (`mountd`) and C++ Qt operator console for `PTS3050DZ` radio telescope mounts, featuring latched `ESTOP`/`FAULT` safety interlocks, `RA/Dec` astronomical tracking, raster scan planning, Stellarium integration, and full `dry-run` simulation mode.

---

## Academic Presentations & Scientific Tooling

- **[Academic Presentations & Defense Archive (`academic-presentations`)](https://github.com/SHIXIANDONG/academic-presentations)**: Curated doctoral/master's research talks, thesis defense decks, conference posters (wideband RFSoC spectrometer, Antarctic & submillimeter astronomy, LCT optomechanical control & astronomical navigation), and observation logs.
- **Scientific Spectral & Site Characterization Tooling**: Astronomical coordinate engines, PCA-based `21 cm` baseline removal, and multi-site precipitable water vapor (PWV) analysis pipelines.

---

## Contact | 联系方式

For technical discussions, full hardware/FPGA reproduction inquiries, or research collaboration, feel free to reach out:

- **Email**: `230269149@seu.edu.cn`

---

## 中文导览

这里汇总我在**大型亚毫米波望远镜控制系统与硬件在环数字孪生**、**伺服与接口硬件 PCB 设计**、**射电天文数字后端（RFSoC / FPGA 宽带频谱仪）**及**科学仪器上位机软件**方向的代表性工程：

### LCT 10.4 m 亚毫米波望远镜控制、仿真与硬件
- **[`lct-sim-observatory` — LCT 10.4 m 硬件在环模拟天文台（v1.2）](https://github.com/SHIXIANDONG/lct-sim-observatory)**：包含 `EP4CE10` 15 轴 FPGA 固件（`1502` 双串口防串扰架构）、`CX9240` EtherCAT/串口桥、CORBA 虚拟仪器、ISA-101 2D/3D 工业监控上位机（25.0 Hz 零丢帧）、完整测试手册与设计原理工程手册（实机 `23/23` 自动化门禁与 `102/102` 压测全通过）。
- **[`lct-petri-net` — LCT 监督控制有色时间弧 Petri 网（CTAPN v12）](https://github.com/SHIXIANDONG/lct-petri-net)**：4 层 14 子网可执行 TAPAAL 形式化模型（114 独立库所 / 18 共享库所 / 184 变迁 / 765 有向弧）、15 页矢量图册及内置 66 条运行与故障路径的离线交互式 HTML 演示。
- **[`lct-an1-preload-pcb` — LCT 方位双电机硬件预载板（LCT-AN1 Rev B.3）](https://github.com/SHIXIANDONG/lct-an1-preload-pcb)**：96 × 78 mm 双层全顶面贴装 PCB 工程与嘉立创 Gerber/BOM/CPL 生产包，实现单路速度给定防背隙预载分配、双 `LA 25-NP` 电流差反馈、±9.1 V 输出限幅、四域隔离健康反馈与双 DO / ±15 V 串联使能连锁。
- **[`lct-cx9240` — LCT CX9240 实时控制与 HAU ARM64 移植源码](https://github.com/SHIXIANDONG/lct-cx9240)**：基于倍福 CX9240 RT-Linux 与 SOEM EtherCAT 的主轴与 I/O 桥接程序、APZ 台架驱动、看门狗安全防护与自动化回归测试集。

### 射电天文数字频谱仪与望远镜云台控制
- **[`rfevm` — ZU47DR RFSoC 双通道 2 GHz 宽带天文频谱读出系统](https://github.com/SHIXIANDONG/rfevm)**：核心天文频谱处理源码、在线杂散/RFI 抑制算法、数据读取脚本与完整中英系统技术手册。
- **[`pluto-hi21cm-spectrometer` — PlutoSDR 21 cm 中性氢谱线频谱仪](https://github.com/SHIXIANDONG/pluto-hi21cm-spectrometer)**：4 抽头多相滤波器组（PFB）与 4096 点 FFT HDL 设计、板端 C 服务及 C++ Qt 频谱上位机完整源码。
- **[`radio-telescope-mount-control` — 射电望远镜云台控制系统](https://github.com/SHIXIANDONG/radio-telescope-mount-control)**：Python `mountd` 后端服务、安全联锁状态机、天文坐标跟踪、Stellarium 联动及 C++ Qt 客户端完整源码与单元测试。
- **[`academic-presentations` — 学术汇报、学位答辩与会议海报归档](https://github.com/SHIXIANDONG/academic-presentations)**：博硕阶段核心科研汇报、答辩终版 PPT、国际/国内会议海报及观测记录精选归档。
