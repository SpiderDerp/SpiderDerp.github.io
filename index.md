## About Me
Hi! My name is Sreeram Rave and I am a Computer Engineering graduate from the University of Illinois Urbana-Champaign and a Pre-Silicon Validation Engineer at Qualcomm.
My interests are Computer Architecture, FPGAs, AI/ML, and Game Development.

[Resume (Last Updated November 2026)](https://drive.google.com/file/d/1dMH1fuOJVjWF2rjULwasxJjHsdsHMObC/view?usp=drivesdk)

## Projects

**<ins>Nettsend: Network-Native HFT Microarchitecture</ins>**

Architected an ultra-low-latency, in-order RISC-V processor on AMD Versal FPGAs, designing custom ISA extensions that make Ethernet a first-class citizen to directly load network byte offsets into CPU registers with a hardware-accelerated market data ingestion path in programmable logic (PL) that physically isolates tick-to-trade execution from standard OS control plane traffic via Network-on-Chip (NoC) partitioning.

**Made Using:** SystemVerilog

[View Here](https://github.com/uiuc-ie421-hft-tech-fall-2026/group_26)

**<ins>2-Wide Out-of-Order RV32IM Processor</ins>**

Collaborated in a team of 3 to architect and verify a 2-wide superscalar out-of-order RV32IM processor with a speculative front-end (pipelined I-cache, stream-buffer prefetcher, GShare predictor, BTB, RAS) and a split LSQ with CAM-based memory disambiguation, synthesizing at 550 MHz and achieving up to 1.27 IPC.

**Made Using:** SystemVerilog

[View Here](https://drive.google.com/file/d/1I2MUACuz7DHK3qHnji96pkg6UzlEPcnO/view?usp=sharing)

**<ins>FPGA Game Boy Advance Emulator</ins>**

Functionally-accurate GBA SoC on Spartan-7 with an ARM7TDMI CPU (VHDL) and original SystemVerilog subsystems for memory map, PPU, IRQ, timers, and cartridge/DDR interfaces, featuring multi-clock video/timing, a dual-port 240x160 framebuffer with HDMI scaling, and MicroBlaze USB HID keyboard input.

**Made Using:** SystemVerilog, VHDL, C

**<ins>Local RLHF Pipeline for Phi-3</ins>**

Fine-tuned a 3.8B-parameter Phi-3 model via end-to-end RLHF on Apple Silicon (MPS), training a custom Reward Model on a TruthfulQA-derived dataset and stabilizing a PPO loop with a hybrid device-offloading architecture for stable reward convergence.

**Made Using:** PyTorch, Transformers, TRL, Python

[View Here](https://github.com/SpiderDerp/rlhf-apple-silicon)

**<ins>FPGA Commodore 64 Emulator</ins>**

Cycle-accurate Commodore 64 FPGA SoC on Spartan-7 (xc7s50) integrating the 6510 CPU, VIC-II graphics, SID audio, and CIA peripherals, with multi-clock video infrastructure, dual-port framebuffer output, MicroBlaze USB HID input, and Python BRAM/ROM tooling for timing closure.

**Made Using:** SystemVerilog, VHDL, C, Python

[View Here](https://github.com/SpiderDerp/urbana-c64-emulator)

**<ins>BeatPeeler</ins>**

Android application to separate vocal and instrumental tracks using the REPET algorithm, evaluated with audio quality metrics including SDR, SIR, and SAR.

**Made Using:** Python, Java, C++

[View Here](https://github.com/SpiderDerp/BeatPeeler)

**Made Using:** Python, Java, C++

**<ins>4-Way Set-Associative Blocking Cache</ins>**

Synthesizable state-machined 4-way set-associative cache with a pseudo-LRU replacement policy, OpenRAM-generated SRAM hard IPs for data/tag arrays, and a SystemVerilog testbench using constrained random testing and covergroups for full coverage.

**Made Using:** SystemVerilog

**<ins>5-Stage Pipelined RV32I Processor</ins>**

Synthesizable 5-stage RV32I processor with full hazard detection, data forwarding, stall control, and branch flush logic, verified for ISA compliance with Spike RVFI, directed tests, and CoreMark, targeting 500 MHz-class timing.

**Made Using:** SystemVerilog, RISC-V

**<ins>RISC-V Operating System (Rizz-V)</ins>**

Custom operating system for the RISC-V architecture capable of running user-space applications such as a shell, DOOM, and other compatible games.

**Made Using:** C, RISC-V Assembly

**<ins>FPGA GameBoy Emulator</ins>**

Functional Game Boy emulator on the Spartan-7 FPGA written with SystemVerilog

**Made Using:** SystemVerilog, C

**<ins>Tilt-Controlled Car</ins>**

A controller that can steer and accelerate a car by tilting it.

**Made Using:** TTL Chips, Gyroscope Chip, RPi Pico, Arduino IDE

[View Here](https://drive.google.com/file/d/107fnsYd8tKXBt2Vku7593nw2kLQ-Qgvp/view?usp=drivesdk)

## Games

**<ins>i need to find lean in 60 seconds before i die of cardiac arrest (Lean60)</ins>**

A 60 second 2D platformer made for browsers.

**Made Using:** C#, Unity, JavaScript, WebGL

[Play Here](https://spiderderp.github.io/Lean60/)

**<ins>Att-A</ins>**

Multiplayer card game made for browsers.

**Made Using:** C#, Unity, WebGL

[Play Here](https://spiderderp.github.io/Att-A/)

**<ins>Infinity Slime Dungeon</ins>**

A rogue-lite Idle RPG made for web browsers.

**Made Using:** C#, Unity

[Play Here](https://antiveninstudios.itch.io/infinity-slime-dungeon)

**<ins>Rocket Math</ins>**

An arcade-style math game where you solve math problems to propel your rocket. Made for web browsers.

**Made Using:** C#, Unity

[Play Here](https://antiveninstudios.itch.io/rocket-math)

**<ins>TImon</ins>**

A Pokemon Battle Engine that can run on a TI-84 Plus CE calculator

**Made Using:** C

[View Here](https://github.com/SpiderDerp/TImon)

## Contact Me
<srave2@illinois.edu>
