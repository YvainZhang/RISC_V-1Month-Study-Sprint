# RISC-V 学习路线实例文档

## 1. 文档定位

本文档面向有 10 年左右经验的嵌入式软件工程师，尤其适合长期在芯片原厂、熟悉 SoC、启动流程、寄存器、驱动和 BSP 开发的人。目标不是从零入门，而是在已有工程经验基础上，系统建立 RISC-V 架构认知，并快速进入可实战的阶段。

学习主线按以下顺序展开：

1. ISA 基础与汇编认知
2. 工具链与二进制分析
3. 特权架构与异常中断
4. 启动链路与 SoC 软件栈
5. 裸机与 RTOS 实战
6. Linux on RISC-V
7. 高级专题与深入方向

---

## 2. 为什么这条路线适合资深嵌入式工程师

如果你已经长期做嵌入式和芯片原厂相关工作，那么你的短板通常不是：

- 寄存器访问
- 启动代码阅读
- 驱动开发
- BSP 移植
- 中断和内存映射理解

真正需要补的是 RISC-V 这套生态中特有的部分：

- RISC-V ISA 的组织方式和扩展体系
- 特权架构和 CSR 机制
- SBI 的职责边界
- OpenSBI、U-Boot、Linux 之间的分层
- Device Tree 在 RISC-V 平台中的角色
- `sv39/sv48` 页表和 Linux 入口路径

因此不建议按学生路径去堆视频课，而应该采用“读规范 + 跑 QEMU + 写最小系统 + 看源码”的方式推进。

---

## 3. 总体学习路线

### 阶段一：建立 ISA 主干认知

重点内容：

- `RV32I` / `RV64I`
- 32 个通用寄存器与使用约定
- 指令编码格式：R/I/S/B/U/J
- 立即数拼接方式
- Load/Store 架构
- 分支、跳转、函数调用
- 基本 ABI 和栈帧

阶段目标：

- 能看懂基础 RISC-V 汇编
- 能把 C 代码和反汇编对应起来
- 能理解编译器为何生成某种寄存器分配和栈布局

建议产出：

- 一份自己整理的寄存器和调用约定笔记
- 3 到 5 个小函数的手写汇编版本
- 一次 `objdump` 对照分析记录

### 阶段二：补齐标准扩展和工具链

重点内容：

- `M`：乘除法
- `A`：原子操作
- `F/D`：浮点
- `C`：压缩指令
- `gcc/clang`
- `objdump`
- `readelf`
- `gdb`
- linker script

阶段目标：

- 知道不同 `march` / `mabi` 选项的含义
- 能独立编译、链接、反汇编一个裸机程序
- 能理解 ELF 的段、符号、入口地址和重定位

建议产出：

- 一个最小裸机工程
- 一份常用工具命令清单
- 一次从 `.elf` 到 `.bin` 的完整分析记录

### 阶段三：学习特权架构

重点内容：

- `M/S/U mode`
- CSR 读写机制
- trap 和 exception
- interrupt 分类
- `mtvec`、`mepc`、`mcause`、`mstatus`
- timer/software/external interrupt
- PMP
- `satp`

阶段目标：

- 能独立写出最小 trap handler
- 能说清异常从发生到返回的全过程
- 能理解机器态和监管态在软件栈中的职责划分

建议产出：

- 一个可运行的 trap/interrupt demo
- 一份关键 CSR 说明表
- 一次非法指令或访存异常的调试记录

### 阶段四：理解启动链路和 SoC 软件分层

重点内容：

- Boot ROM
- First stage 初始化代码
- OpenSBI
- U-Boot
- Device Tree
- `CLINT/PLIC`
- 新一代中断架构相关概念：`ACLINT/APLIC/IMSIC`

阶段目标：

- 能把上电后的执行链条完整串起来
- 知道哪个阶段负责时钟、串口、内存、异常委托和下一阶段加载
- 能看懂一个 RISC-V 平台的 DTS 基本结构

建议产出：

- 一张启动链路图
- 一份 OpenSBI、U-Boot、Linux 责任边界说明
- 一次设备树修改和验证记录

### 阶段五：裸机和 RTOS 实战

重点内容：

- `start.S`
- 链接脚本
- `.text/.data/.bss` 初始化
- UART 驱动
- timer 驱动
- trap 和中断框架
- FreeRTOS 或自写简化调度器

阶段目标：

- 能从零搭一个最小 BSP
- 能把中断、串口、定时器、栈和链接脚本串起来
- 能在 QEMU 或开发板上稳定运行

建议产出：

- 一个最小裸机框架
- 一个基于 timer interrupt 的 demo
- 一个 FreeRTOS 移植或简化任务切换 demo

### 阶段六：Linux on RISC-V

重点内容：

- Linux 启动入口
- OpenSBI 与内核的接口关系
- `sv39/sv48`
- 页表建立
- 用户态/内核态切换
- syscall 路径
- context switch
- TLB 和缓存相关基本认知

阶段目标：

- 能读 `arch/riscv` 的关键入口代码
- 能理解内核启动和平台适配的关键点
- 能在 Linux 下做最小驱动或平台级调试

建议产出：

- 跑通 `OpenSBI + U-Boot + Linux + BusyBox`
- 一份 syscall 或异常路径跟踪笔记
- 一个简单驱动或一个 DTS 节点增改实验

### 阶段七：高级方向

按兴趣选择深入：

- Hypervisor extension
- Vector extension
- 自定义指令扩展
- 编译器后端
- 多核一致性与内存模型
- 安全启动、PMP、TEE

适用场景：

- 要做 CPU 平台软件、虚拟化、AI 加速协同、编译器或安全架构时，再进入这一层

---

## 4. 推荐学习方式

建议按下面原则推进：

- 先看规范目录和关键章节，不追求一次读完
- 同步搭建 `QEMU RISC-V virt` 环境
- 每学一个主题都配一个最小实验
- 多做反汇编分析，少停留在概念记忆
- 每个阶段必须有可运行产出

不建议的方式：

- 先刷大量泛化视频课
- 长时间只看文档不写代码
- 只看 Linux，不理解前面的特权架构和启动链路

---

## 5. 必须掌握的核心材料

优先级从高到低：

1. RISC-V Unprivileged ISA Spec
2. RISC-V Privileged Architecture Spec
3. RISC-V ELF psABI
4. OpenSBI 文档和源码
5. U-Boot RISC-V 启动代码
6. Linux `arch/riscv` 源码
7. QEMU `virt` 平台资料

阅读策略：

- 规范先抓目录结构和关键章节
- 遇到不懂的点，直接回到 QEMU 或源码印证
- 以“能解释代码行为”为标准，而不是“把规范读完”

---

## 6. 1 个月压缩学习节奏

如果你的目标是 1 个月内完成高强度入门，那么不应该追求“全面覆盖”，而应该追求“主链路打通”。建议把目标压缩成下面 4 件事：

1. 看懂基础 RISC-V 汇编和 ABI
2. 能自己写最小裸机程序并处理中断异常
3. 理解 OpenSBI、U-Boot、Linux 的启动分层
4. 能在 QEMU 上定位基础启动或 trap 问题

不建议在这 1 个月里深挖的内容：

- Vector extension
- Hypervisor extension
- 自定义指令扩展
- 编译器后端
- 复杂 Linux 驱动开发

换句话说，这 1 个月的目标是“建立完整系统认知并打通最小实战链路”，不是“把所有专题学完”。

---

## 7. 4 周可执行学习计划

下面给出一个适合资深嵌入式工程师的 4 周压缩版本。默认节奏是每周 6 天、每天 2 到 3 小时；如果你能投入更多整块时间，可以把实验做得更完整。

### 第 1 周：ISA、ABI、工具链、最小裸机

本周目标：

- 理解 `RV32I/RV64I`
- 理解寄存器约定和函数调用
- 建好 `QEMU + 工具链 + 反汇编` 工作流
- 跑通一个最小裸机程序

看什么：

- `RV32I` / `RV64I`
- 调用约定
- 栈帧
- ELF、入口点、段布局
- linker script 基础

做什么：

- 安装交叉编译器和 `qemu-system-riscv64`
- 编译最小 C 程序并反汇编
- 手写 2 到 3 个简单函数汇编
- 写最小 `start.S`
- 写最小 `linker.ld`
- 在 QEMU 上跑一个裸机 `hello world`

本周产出：

- 一个最小裸机工程骨架
- 一份 ABI 和寄存器速查笔记
- 一份 C 对照汇编分析记录

建议按天拆分：

- Day 1: 环境、工具链、QEMU 跑通
- Day 2: ISA 基础、寄存器、指令格式
- Day 3: ABI、函数调用、栈帧
- Day 4: `objdump/readelf` 分析 ELF
- Day 5: 写 `start.S` 和 `linker.ld`
- Day 6: 跑通最小裸机程序

### 第 2 周：CSR、trap、timer、UART

本周目标：

- 理解特权架构最核心部分
- 能写最小 trap handler
- 能做 UART 输出和 timer interrupt

看什么：

- `M/S/U mode`
- CSR 读写
- `mstatus`、`mtvec`、`mepc`、`mcause`
- machine timer interrupt
- `mie/mip`
- UART 的 MMIO 访问方式

做什么：

- 写 trap entry 和 trap handler
- 故意制造一次异常并打印原因
- 写 UART 驱动
- 写 timer interrupt demo
- 做一个周期性 tick 输出

本周产出：

- 一个 trap/interrupt demo
- 一个 UART 基础驱动
- 一份关键 CSR 说明表

建议按天拆分：

- Day 1: 读特权架构总览和 CSR
- Day 2: 写 trap handler
- Day 3: 做异常注入和调试
- Day 4: 写 UART 驱动
- Day 5: 写 timer interrupt
- Day 6: 串起来做最小异常中断框架

### 第 3 周：OpenSBI、U-Boot、Device Tree、启动链路

本周目标：

- 把上电后的软件链路串起来
- 知道 OpenSBI、U-Boot、Linux 各自职责
- 看懂基本 DTS 结构

看什么：

- OpenSBI 的角色
- SBI 调用的意义
- U-Boot 启动流程
- DTS 结构
- `virt` 平台设备模型

做什么：

- 跑通 `OpenSBI + U-Boot`
- 阅读一段 RISC-V 启动路径代码
- 阅读 `virt` 的 DTS
- 修改一个设备树节点并验证效果

本周产出：

- 一张启动链路图
- 一份 SBI 分层说明
- 一份设备树学习笔记

建议按天拆分：

- Day 1: 看 OpenSBI 角色与启动分层
- Day 2: 跑通 OpenSBI
- Day 3: 看 U-Boot 启动流程
- Day 4: 看 DTS 结构
- Day 5: 修改一个 DTS 节点
- Day 6: 整理 boot flow 图和职责边界

### 第 4 周：Linux 启动、页表、syscall、综合收尾

本周目标：

- 跑通 Linux on RISC-V 主链路
- 理解 `sv39`、syscall、异常入口的基本路径
- 把前 3 周知识串成完整的软件栈理解

看什么：

- `arch/riscv` 启动入口
- `sv39`
- syscall 路径
- 用户态/内核态切换
- context switch 主线

做什么：

- 跑通 `OpenSBI + U-Boot + Linux + BusyBox`
- 跟踪一次 syscall
- 阅读一段页表建立代码
- 回顾前面裸机、中断、启动链路内容
- 整理自己的知识图谱和后续深入方向

本周产出：

- 一份 Linux 启动流程笔记
- 一份 `sv39 + syscall` 理解记录
- 一份个人版 RISC-V 知识图谱

建议按天拆分：

- Day 1: 跑 Linux 和 BusyBox
- Day 2: 看 `arch/riscv` 入口
- Day 3: 看 `sv39`
- Day 4: 跟踪一次 syscall
- Day 5: 回顾整条启动链路
- Day 6: 整理总结和后续方向

配套执行文档：

- [30_day_riscv_sprint_plan.md](/Users/yvain/yvain_studio/RISCV_study/30_day_riscv_sprint_plan.md)

---

## 8. 1 个月学习的验收标准

如果这 4 周完成得比较扎实，月底至少应该达到下面这些水平：

- 能读懂基础 RISC-V 汇编和 ABI
- 能独立搭一个最小裸机工程
- 能写一个最小 trap handler，并处理 timer interrupt
- 能解释 OpenSBI、U-Boot、Linux 的职责边界
- 能在 QEMU 上跑通最小 Linux 链路
- 能定位一个基础启动或异常问题

如果你做不到最后一项，也没关系。对于 1 个月压缩节奏来说，前 5 项做到，已经是比较高效的入门结果。

---

## 9. 推荐实战项目

下面这 5 个项目最值得做：

1. 在 `QEMU virt` 上跑一个裸机 `hello world`
2. 自己写 trap/interrupt 框架
3. 写 UART 和 timer 驱动
4. 移植 FreeRTOS 到最小 RISC-V 平台
5. 跑通 `OpenSBI + U-Boot + Linux + BusyBox`

如果这 5 个项目都做完，基本就已经不是“刚开始学”，而是具备平台级开发入门能力了。

---

## 10. 判断自己是否学到位

达到下面这些标准，可以认为已经完成了第一阶段的系统入门：

- 能看懂大部分基础 RISC-V 裸机汇编
- 能独立搭出最小 BSP
- 能解释一次 trap 从发生到返回的全过程
- 能说清 OpenSBI、U-Boot、Linux 的职责边界
- 能在 QEMU 上定位一个启动、中断或设备树相关问题

---

## 11. 下一步建议

最实用的推进方式不是继续扩展理论清单，而是立即做一个实验仓库，至少包含：

- `start.S`
- `linker.ld`
- `main.c`
- `trap.c`
- `uart.c`
- `timer.c`
- `Makefile`

先在 `QEMU virt` 上跑通，再逐步补 trap、timer、OpenSBI、U-Boot 和 Linux。这样学习速度最快，也最符合资深嵌入式工程师的经验结构。

如果你需要按天执行，直接使用配套的 30 天冲刺计划文档即可。
