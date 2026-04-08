# RISC-V 1 Month Study Sprint

一个面向资深嵌入式软件工程师的 RISC-V 1 个月冲刺学习仓库。

这个仓库的目标不是做“大而全”的资料收集，而是用 30 天时间打通 RISC-V 的主链路：

- ISA 和 ABI
- 裸机最小系统
- 特权架构和 trap
- UART 和 timer interrupt
- OpenSBI、U-Boot、Device Tree
- Linux on RISC-V

适合人群：

- 有嵌入式软件开发经验
- 做过 BSP、驱动、启动代码、SoC 平台相关工作
- 想在短时间内系统补齐 RISC-V 架构和软件栈认知

## 学习目标

在 1 个月结束时，达到下面这些能力：

- 能读懂基础 RISC-V 汇编和 ABI
- 能独立搭建最小裸机工程
- 能写最小 trap handler
- 能实现 UART 输出和 timer interrupt
- 能理解 OpenSBI、U-Boot、Linux 的职责边界
- 能在 QEMU 上跑通最小 Linux 链路

## 仓库内容

- [riscv_learning_roadmap.md](./riscv_learning_roadmap.md)
  1 个月压缩版学习路线，按 4 周组织，强调主链路和阶段目标。

- [30_day_riscv_sprint_plan.md](./30_day_riscv_sprint_plan.md)
  可直接执行的 30 天冲刺计划，按天拆分为“目标 / 看什么 / 做什么 / 当日产出”。

## 推荐学习路径

### 第 1 周

- ISA
- ABI
- ELF
- linker script
- 最小裸机程序

目标：

- 搭好 `QEMU + toolchain + objdump/readelf` 工作流
- 跑通最小裸机 `hello world`

### 第 2 周

- CSR
- trap
- exception / interrupt
- UART
- timer interrupt

目标：

- 写出最小 trap handler
- 跑通 UART 输出和 timer demo

### 第 3 周

- OpenSBI
- U-Boot
- Device Tree
- boot flow

目标：

- 理解 RISC-V 平台启动分层
- 看懂 `virt` 平台基础 DTS

### 第 4 周

- Linux on RISC-V
- `sv39`
- syscall
- context switch 主线

目标：

- 跑通 `OpenSBI + U-Boot + Linux + BusyBox`
- 跟踪一次 syscall 或异常入口路径

## 使用建议

建议这样使用这个仓库：

1. 先阅读路线文档，理解 1 个月主线目标。
2. 再按 30 天计划逐日执行。
3. 每天都保留学习笔记、实验代码和问题定位记录。
4. 每周做一次复盘，确认是否达到周验收标准。

## 学习原则

- 主链路优先，不追求全面铺开
- 看规范只抓关键章节
- 以 QEMU 实验和源码阅读为主
- 每个阶段必须有可运行产出
- 优先建立系统理解，再扩展高级专题

## 后续可扩展方向

完成 30 天冲刺后，可以继续往下面方向深入：

- FreeRTOS on RISC-V
- Linux early boot
- OpenSBI 平台化
- Vector extension
- Hypervisor extension
- 自定义指令扩展
- 平台驱动和 BSP

## 当前阶段建议

如果这个仓库后续继续扩展，建议增加：

- `notes/`
- `labs/`
- `baremetal/`
- `qemu/`
- `refs/`

这样可以把“路线文档、每日计划、实验代码、调试记录”逐步沉淀成完整学习仓库。
