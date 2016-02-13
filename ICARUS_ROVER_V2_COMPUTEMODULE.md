# Compute Module
The Compute Module is a high performance computing system.  The ICARUS Rover V2 has 2 Compute Modules:
* [Robot Controller](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_RC)
* [Sensor Controller](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_SC)

# Requirements

Each Compute Module should have the following:

* 1 Ethernet Port (hopefully 2)
* 4 USB Ports (could settle with 2)
* x86/x64 CPU (For easier development)
* Video out (HDMI or DVI)
* 5V Power Input
* External Storage (microSD preferred)
* 1 GB RAM (at least)
* Audio Out
* No powered fan for heat sink
* Safe shutdown
* Decent development community

# SBC's
Cubieboard4 -- Cubieboard.org, Wang and Tom Dev., Ltd. – The $125 Cubieboard4 runs Android 4.4 or Linux on an octa-core Allwinner A80 SoC, which is here paired with a 64-core PowerVR G6230 GPU. The 111 x 111mm SBC offers 2GB of DDR3 RAM plus a generous 8GB eMMC, expandable to 64GB. You also get VGA and HDMI ports, four USB 2.0 ports, a USB 3.0 port, WiFi, Bluetooth, GbE, and a 54-pin expansion connector.

Firefly-RK3288 -- Firefly -- The $129 Firefly-RK3288 is built around Rockchip's 1.8 GHz, quad-core Cortex-A17 RK3288 SoC paired with a Mali-T760 GPU. The 118 x 85mm board's HDMI 2.0 port can output up to 4Kx2K@60Hz video resolution at up to 18 Gbps, claims Firefly. The Android/Ubuntu dual-boot board is equipped with 2GB DDR3 RAM and 16 GB eMMC flash, while a "Plus" version offers 4 GB RAM and 32 GB flash. In either case, you get dual-band 802.11ac, Bluetooth 4.0, a GbE port, and three USB ports. Additional I/O includes VGA, LVDS, eDP, MIPI-DSI/CSI, SPDIF, serial debug, IR, and dual 42-pin expansion connectors

Gizmo 2 -- AMD, GizmoSphere.org, SemiconductorStore.com -- AMD-backed GizmoSphere.org's Gizmo 2 is $10 cheaper than when it launched in November, but still costs $189. The second-generation version swaps out the G-Series APU found on the original Gizmo for a faster, dual-core G-Series SoC model. The SBC ships with 1 GB of DDR3 RAM and adds HDMI, microSD, mSATA, and USB 3.0 ports, in addition the previous I/O. It ships with Timesys Embedded Linux.

Odroid-XU3 -- Hardkernel, Odroid project -- The $179 Odroid-XU3 runs Android or Ubuntu on an octa-core, Exynos5422 SoC with four, 2 GHz Cortex-A15 cores and four 1.4 GHz Cortex-A7 cores, paired with a Mali-T628 GPU. The board provides 2 GB LPDDR3 RAM and an empty eMMC socket, and offers micro-HDMI, DisplayPort, SPDIF audio, and Ethernet ports. You also get USB 3.0 host and OTG ports, plus four more USB 2.0 host ports and a 20-pin expansion connector. A slightly smaller and cheaper ($99) Lite version removes the DisplayPort and energy monitoring features, and trims the clock rate to 1.8 GHz.

Parallella -- Adapteva, Parallella.org – Aimed at power-efficient server clustering applications and parallel programming research, the $99 Parallella runs Ubuntu on Xilinx Zynq-7010 or -7020 SoCs, which have dual Cortex-A9 cores linked to FPGA subsystems. The secret sauce here is Adapteva's own homegrown 16-core Epiphany coprocessor. The board ships with 1 GB DDR3 RAM, and offers microSD, gigabit Ethernet, micro-HDMI, and dual USB ports. Four 60-pin connectors provide for Epiphany and FPGA extensions.

Radxa Rock 2 Square -- Radxa – Unlike the Rock Pro and Rock Lite, the $129 Rock 2 has a modular, sandwich-style design. Its Rock 2 SOM module has a faster, quad-core Cortex-A17 RK3288 with Mali-T764 GPU, as well as up to twice the RAM (2-4 GB) and up to four times the flash (16-32 GB) of the Pro. The module plugs into a Square Baseboard that runs on 5V/3A power, and offers WiFi, Bluetooth 4.0 (BLE), GbE, and four USB ports. Other features include HDMI 2.0, SPDIF, and analog audio ports, as well as LVDS, eDP, IR, debug, and UART I/O. There's also 40-pin GPIO output and a 50-pin LVDS connector. A pricier, OEM-focused Full Baseboard version offers most of the Square's features, but offers slightly different expansion connectors, and adds a second GbE port, an MIPI interface, and 3G support. Both versions support microSD cards up to 128 GB, as well as SATA HDDs up to 4 TB.

Udoo Quad -- Udoo (Seco) -- The 110 x 85 mm Udoo Quad combines a quad-core i.MX6 SoC running Android or Linux with a Cortex-M3 based Arduino Due subsystem. In addition to the $135 Udoo Quad, you can choose from a pair of dual-core i.MX6DualLite options that have increased in price since the announcement. There's a $115 Udoo Dual that lacks the Quad's SATA port and faster Vivante GC355 GPU, and a $99 Dual Basic that also foregoes WiFi and gigabit Ethernet. All the models ships with 1 GB of DDR3 RAM.