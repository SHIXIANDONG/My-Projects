# Research and Engineering Projects

I develop instruments and control systems for radio astronomy. My work spans circuit design, FPGA development, real-time control, digital signal processing, and software for operating instruments and analyzing observations.

My current focus is the control system for the 10.4 m LCT submillimeter telescope. I also develop digital backends for radio telescopes, software to control observing equipment, and tools for scientific computing.

Outside of research, I explore indie game development, pixel art, and interaction design (with a little help from AI, of course).

## Research and Development Interests

- **Telescope control** — Real-time systems, servo drives, hardware-in-the-loop simulation, and formal modeling
- **Radio astronomy instrumentation** — Digital spectrometers, RF signal acquisition, and digital backends
- **Embedded systems** — FPGAs, RFSoCs, ARM Linux, and industrial communications
- **Electronics** — Analog circuits, signal conditioning, PCB design, and hardware debugging
- **Scientific computing** — Astronomical data processing, spectral analysis, and data visualization

---

## 01 · The 10.4 m LCT Submillimeter Telescope

### [LCT Real-Time Control System Upgrade](https://github.com/SHIXIANDONG/lct-cx9240)

I work on porting the LCT antenna control software to ARM64 Linux on the Beckhoff CX9240. The upgrade integrates EtherCAT communication, encoder readout, servo drives, and control of a dual-motor test bench.

`C` `C++` `ARM64` `Linux` `EtherCAT` `SOEM`

### [Observatory Simulator](https://github.com/SHIXIANDONG/lct-sim-observatory)

This hardware-in-the-loop platform connects a physical telescope controller to a PC and an FPGA that simulate the telescope’s main axes, optomechanical mechanisms, and auxiliary equipment. The 2D and 3D monitoring interfaces help with debugging control software and testing the system as a whole.

`SystemVerilog` `FPGA` `C++` `Python` `PySide6` `CORBA`

### [AN1 Preload Board for the Azimuth Drive](https://github.com/SHIXIANDONG/lct-an1-preload-pcb)

I designed the AN1 board to reduce gear backlash in the telescope’s dual-motor azimuth drive. It distributes velocity commands to the two motors and provides current feedback, signal isolation, and drive-enable interlocks. The repository includes schematics, PCB design files, manufacturing files, and design review records.

`Analog Circuits` `PCB` `EasyEDA Pro` `Servo Control` `Hardware Interlocks`

### [Petri Net Modeling](https://github.com/SHIXIANDONG/lct-petri-net)

The paper on this work has not yet been published.

`Petri Nets` `CTAPN` `TAPAAL` `Formal Modeling` `HTML`

---

## 02 · Radio Astronomy Instruments and Digital Backends

### [Dual-Channel Wideband RFSoC Spectrometer](https://github.com/SHIXIANDONG/rfevm)

Built on the Xilinx Zynq UltraScale+ RFSoC ZU47DR, this spectrometer acquires RF signals on two channels, computes spectra, and suppresses radio frequency interference. It subtracts reference spectra from signal spectra, displays spectra in real time, and stores the data for scientific analysis.

`RFSoC` `ZU47DR` `C` `DSP` `FFT` `RFI`

### [RFEVM V2.0 Full Project Archive](https://github.com/SHIXIANDONG/rfevm_V2.0)

This archive preserves a stable version of the RFSoC spectrometer readout system. The programmable logic handles data acquisition, while the ARM processor computes spectra. The archive includes hardware platform files, Vitis application source code, SD card deployment files, and development documentation.

`RFSoC` `Vitis` `ARM` `Embedded Linux` `C`

### [PlutoSDR Spectrometer for the 21 cm Hydrogen Line](https://github.com/SHIXIANDONG/pluto-hi21cm-spectrometer)

I developed this spectrometer to observe the 21 cm emission line of neutral hydrogen in the Milky Way. It uses the ADALM-Pluto software-defined radio, a polyphase filter bank, and an FFT for spectral analysis. Embedded software streams the data to a host application that records observations and displays spectra.

`PlutoSDR` `AD9363` `Verilog` `PFB` `FFT` `C++` `Qt`

### [Radio Telescope Mount Control System](https://github.com/SHIXIANDONG/radio-telescope-mount-control)

This system automates mount control for small radio telescopes. A control service and a desktop interface support astronomical coordinate transformations, target tracking, raster scans, Stellarium integration, and equipment safety features.

`Python` `C++` `Qt` `RS-485` `Pelco-D` `Stellarium`

---

## 03 · Scientific Computing and Research Resources

### [Research Code and Astronomical Data Processing](https://github.com/SHIXIANDONG/research-code)

These Python and MATLAB tools convert astronomical coordinates, calculate observing windows for the Galactic Center, and correct baselines in neutral hydrogen spectra. The collection also includes tools for principal component analysis, precipitable water vapor analysis, and scientific plotting.

`Python` `MATLAB` `PCA` `Astronomical Data Processing` `Data Visualization`

---

## Technical Skills and Tools

| Area | Technologies and Tools |
| --- | --- |
| Programming languages | C, C++, Python, MATLAB, JavaScript |
| Hardware description languages | Verilog, SystemVerilog |
| FPGAs and SoCs | Xilinx RFSoC, Zynq, Intel Cyclone IV |
| Embedded and real-time systems | ARM, Embedded Linux, RT-Linux, LynxOS |
| Industrial communications | EtherCAT, RS-485, UART, TCP/IP, CORBA |
| Hardware design | EasyEDA Pro, analog circuit design, PCB design |
| Development tools | Vivado, Vitis, Quartus, Verilator, Git |
| Software and visualization | Qt, PySide6, Matplotlib, HTML5 Canvas |
| Scientific computing and modeling | FFT, PFB, PCA, Petri nets, TAPAAL |

---

## Contact

I welcome questions and collaboration on radio astronomy instrumentation, telescope control systems, digital signal processing, and related engineering projects.

[230269149@seu.edu.cn](mailto:230269149@seu.edu.cn)
