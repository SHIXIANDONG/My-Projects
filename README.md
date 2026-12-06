# Radio Astronomy Instrumentation, Control & DSP Projects

Overview of my engineering and research projects across **wideband RFSoC/FPGA digital spectrometers**, **telescope mount & multi-axis control systems**, and **scientific data processing software**.

---

## Open-Source Repositories

1. **[ZU47DR RFSoC Dual-Channel 2 GHz Astronomical Spectrometer (`rfevm`)](https://github.com/SHIXIANDONG/rfevm)**
   - **Stack**: `C` (ARM Cortex-A53 Linux) · `Zynq UltraScale+ RFSoC (XCZU47DR)` · `WebSocket` · `Python`
   - Dual `1 GSPS` RF-ADC receive chains (`2 GHz` aggregate bandwidth) with `4096`-point FFT, persistent narrowband spur masking, local-median RFI excision, synchronous `Signal - Reference` differencing, live WebSocket quicklook telemetry, and NVMe SSD `.bin`/`.json` science product archiving. Includes full bilingual technical manual and core DSP source modules.

2. **[PlutoSDR HI 21 cm Neutral Hydrogen Spectrometer (`pluto-hi21cm-spectrometer`)](https://github.com/SHIXIANDONG/pluto-hi21cm-spectrometer)**
   - **Stack**: `Verilog HDL` · `Embedded C` · `Python` · `C++ / Qt`
   - End-to-end `1.42 GHz` neutral hydrogen line spectrometer on ADALM-Pluto (`AD9363` + `XC7Z010`), combining a `4`-tap Blackman-Harris Polyphase Filter Bank (PFB) + `4096`-point FFT design, board-side spectrum streamer, host session recorder, and C++ Qt desktop GUI with `ON - OFF` sky calibration.

3. **[Radio Telescope Mount Control System (`radio-telescope-mount-control`)](https://github.com/SHIXIANDONG/radio-telescope-mount-control)**
   - **Stack**: `Python` (`REST API`, `pytest`) · `C++ / Qt` · `RS-485 / Pelco-D`
   - Hardware-isolated control daemon (`mountd`) and C++ Qt operator console for `PTS3050DZ` radio telescope mounts, featuring latched `ESTOP`/`FAULT` safety interlocks, `RA/Dec` astronomical tracking, raster scan planning, Stellarium integration, and full `dry-run` simulation mode.

---

## Ongoing Research & Engineering Systems

- **Large Submillimeter Telescope Control & Digital Twin Observatory**: Multi-axis optomechanical servo supervision over EtherCAT (`CX9240`) and `15`-axis FPGA hardware-in-the-loop simulation for tracking, focusing, subreflector hexapod alignment, and safety interlock verification.
- **Scientific Spectral & Site Characterization Tooling**: Astronomical coordinate engines, PCA-based `21 cm` baseline removal, and multi-site precipitable water vapor (PWV) analysis pipelines.

---

## Contact | 联系方式

For technical discussions, full hardware/FPGA reproduction inquiries, or research collaboration, feel free to reach out:

- **Email**: `230269149@seu.edu.cn`

---

## 中文导览

这里汇总我在**射电天文数字后端（RFSoC / FPGA 宽带频谱仪）**、**望远镜指向跟踪控制**与**科学仪器上位机软件**方向的代表性工程：

- **[`rfevm` — ZU47DR RFSoC 双通道 2 GHz 宽带天文频谱读出系统](https://github.com/SHIXIANDONG/rfevm)**：公开核心天文频谱处理源码、在线杂散/RFI 抑制算法、数据读取脚本与完整系统技术手册。
- **[`pluto-hi21cm-spectrometer` — PlutoSDR 21 cm 中性氢谱线频谱仪](https://github.com/SHIXIANDONG/pluto-hi21cm-spectrometer)**：包含 4 抽头多相滤波器组（PFB）与 4096 点 FFT HDL 设计、板端 C 服务及 C++ Qt 频谱上位机完整源码。
- **[`radio-telescope-mount-control` — 射电望远镜云台控制系统](https://github.com/SHIXIANDONG/radio-telescope-mount-control)**：包含 Python `mountd` 后端服务、安全状态机、天文坐标跟踪、Stellarium 联动及 C++ Qt 客户端完整源码与单元测试。
