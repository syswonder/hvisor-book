# hvisor Book 结构

[简介](./Introduction.md)

# 关于 hvisor

- [hvisor 概述](./chap01/Overview.md)

- [hvisor 支持的指令集和处理器](./chap01/ISA.md)

- [hvisor 支持的硬件平台](./chap01/Board.md)

- [hvisor 硬件适配](./chap01/PlatformDev.md)

- [hvisor 性能测试](./chap01/Performance.md)

# hvisor 快速上手指南

- [Qemu AArch64 快速上手](./chap02/QemuAArch64.md)

- [Qemu RISC-V 快速上手](./chap02/QemuRISC-V.md)

- [Qemu X86_64 快速上手](./chap02/QemuX86_64.md)

- [龙芯 3A5000 hvisor 快速上手](./chap02/Loongson-3A5000.md)

- [NUC14MNK X86_64 快速上手](./chap02/NUC14MNK.md)

- [NXP i.MX 8 快速上手](./chap02/NXPIMX8.md)

- [Xilinx ZCU102 hvisor 快速上手](./chap02/subchap01/Xilinx-ZCU102.md)

	- [Qemu ZCU102 hvisor 启动](./chap02/subchap01/Qemu-ZCU102.md)
	
	- [Board ZCU102 hvisor 多模式启动](./chap02/subchap01/Board-ZCU102.md)
	
	- [ZCU102 Nonroot 启动](./chap02/subchap01/Nonroot-ZCU102.md)
	
    - [UBOOT FIT 镜像制作、加载与启动](./chap02/subchap01/UbootFitImage-ZCU102.md)

- [RK3588 hvisor 快速上手](./chap02/RK3588.md)

- [基于 RK3588 的 矽慧通 X3300 快速上手](./chap02/SYSOUL-X3300.md)

- [基于 RK3588 的 矽慧通 X3300 快速上手 (Android 虚拟机)](./chap02/SYSOUL-X3300_Android.md)

- [基于 RK3568 的 Dayu200 快速上手 (OpenHarmony 虚拟机)](./chap02/Dayu200-OpenHarmony.md)

- [Phytium-pi hvisor 快速上手](./chap02/Phytium-pi.md)

- [FPGA-Rockechip 快速上手](./chap02/FPGA-Rockechip.md)

- [FPGA 香山昆明湖快速上手](./chap02/FPGA-XiangShan.md)

- [SpaceMiT K3-COM260 快速上手](./chap02/K3-COM260.md)


# hvisor 使用手册

- [如何编译](./chap03/Compile.md)

- [启动 Root Linux](./chap03/BootRootLinux.md)

- [启动 NonRoot Linux](./chap03/BootNonRootLinux.md)

- [启动两个VM：Linux 和 RTOS](./chap03/BootNonRootRTOS.md)

- [ZONE的配置与管理](./chap03/ZoneConfig.md)

- [命令行工具](./chap03/CMDTools.md)

- [VirtIO 的使用](./chap03/VirtIOUseage.md)

- [共享内存通信 IVC 的使用](./chap03/IVC.md)

- [hvisor Kconfig 配置体系](./chap03/Kconfig.md)

# hvisor架构与实现

- [hvisor 架构](./chap04/Structure.md)

- [hvisor 启动与运行](./chap04/BootAndRun.md)

- [CPU 虚拟化](./chap04/subchap01/CPUVirtualization.md)

    - [PerCPU 定义](./chap04/subchap01/PerCPU.md)

    - [ARM 处理器虚拟化](./chap04/subchap01/ARMVirtualization.md)

    - [RISC-V 处理器虚拟化](./chap04/subchap01/RISCVirtualization.md)
    
    - [LoongArch 处理器虚拟化](./chap04/subchap01/LoongArchVirtualization.md)

    - [X86_64 处理器虚拟化](./chap04/subchap01/X86_64Virtualization.md)

- [内存虚拟化](./chap04/MemVirtualization.md)

- [中断虚拟化](./chap04/subchap02/InterruptVirtualization.md)

    - [ARM 中断控制 GIC](./chap04/subchap02/ARM-GIC.md)

    - [RISC-V 中断控制 PLIC](./chap04/subchap02/RISC-PLIC.md) 

    - [RISC-V 中断控制 AIA](./chap04/subchap02/RISC-AIA.md)

    - [LoongArch 中断控制](./chap04/subchap02/LoongArch-Controller.md)
    
    - [X86_64 中断控制 APIC](./chap04/subchap02/X86_64-APIC.md)

- [I/O 虚拟化](./chap04/subchap03/IO-Virtualization.md)

    - [IOMMU](./chap04/subchap03/IOMMU/IOMMU-Define.md)

        - [ARM SMMU 的实现](./chap04/subchap03/IOMMU/ARM-SMMU.md)

        - [RISC-V IOMMU 标准的实现](./chap04/subchap03/IOMMU/RISC-IOMMU.md)
        
        - [X86_64 IOMMU 实现](./chap04/subchap03/IOMMU/X86_64-VTD.md)

- [VirtIO](./chap04/subchap03/VirtIO/VirtIO-Define.md)
    - [Block](./chap04/subchap03/VirtIO/BlockDevice.md)
    - [Net](./chap04/subchap03/VirtIO/NetDevice.md)
    - [Console](./chap04/subchap03/VirtIO/ConsoleDevice.md)
    - [GPU](./chap04/subchap03/VirtIO/GPUDevice.md)
    - [SCMI](./chap04/subchap03/VirtIO/SCMI-Virtio.md)

- [PCI 虚拟化](./chap04/subchap03/PCIE/PCI-Virtualization.md)
    - [pcie实现](./chap04/subchap03/PCIE/pcie_coding.md)
    - [pcie配置](./chap04/subchap03/PCIE/pcie_setup.md)
    - [虚拟pcie设备](./chap04/subchap03/PCIE/virt_pcie_dev.md)

- [Hvisor 管理工具](./chap04/subchap04/ManageTools.md)
  
    - [Hypercall](./chap04/subchap04/HyperCall.md)

# hvisor 的规划

- [TODO](./chap05/Planning.md)

# 附录

- [贡献者列表](./appendix/contrib.md)

- [关于](./appendix/about.md)
