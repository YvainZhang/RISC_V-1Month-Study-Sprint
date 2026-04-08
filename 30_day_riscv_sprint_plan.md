# 30 天 RISC-V 冲刺计划

## 1. 使用方式

这份计划面向已有较强嵌入式背景的工程师，目标是在 30 天内打通 RISC-V 主链路，而不是覆盖所有专题。

建议投入强度：

- 工作日每天 2 到 3 小时
- 周末每天 3 到 5 小时

执行原则：

- 每天只做少量高价值任务
- 每天必须有可见产出
- 学习顺序严格按主链路推进
- 看规范时只抓关键章节，不做全文精读

最终目标：

- 看懂基础 RISC-V 汇编和 ABI
- 独立搭最小裸机工程
- 写 trap handler、UART、timer interrupt
- 理解 OpenSBI、U-Boot、Linux 的分层
- 跑通 `OpenSBI + U-Boot + Linux + BusyBox`

---

## 2. 第 1 周：ISA、ABI、工具链、最小裸机

### Day 1

目标：

- 搭好实验环境

看什么：

- RISC-V ISA 总览
- `RV32I`、`RV64I` 的区别

做什么：

- 安装交叉工具链
- 安装 `qemu-system-riscv64`
- 确认 `gcc/as/ld/objdump/readelf/gdb` 可用

当日产出：

- 一份环境安装记录
- 一份工具命令清单

### Day 2

目标：

- 建立寄存器和指令格式认知

看什么：

- 32 个通用寄存器
- 指令格式：R/I/S/B/U/J
- load/store 和 branch/jump

做什么：

- 手工分析 10 到 15 条常见指令
- 自己总结寄存器用途

当日产出：

- 一份寄存器速查表
- 一份指令格式笔记

### Day 3

目标：

- 理解 ABI 和函数调用

看什么：

- 参数传递
- 返回值
- caller-saved / callee-saved
- 栈帧

做什么：

- 写 2 到 3 个简单 C 函数
- 反汇编并对照分析

当日产出：

- 一份 C 对照汇编记录

### Day 4

目标：

- 理解 ELF、段布局和入口点

看什么：

- `.text/.rodata/.data/.bss`
- ELF header
- symbol 和 section

做什么：

- 用 `readelf` 和 `objdump` 分析一个最小 ELF
- 确认入口点、段分布和符号位置

当日产出：

- 一份 ELF 分析笔记

### Day 5

目标：

- 开始搭最小裸机框架

看什么：

- linker script 基础
- `start.S` 的职责

做什么：

- 写最小 `linker.ld`
- 写最小 `start.S`
- 设定栈并跳转到 `main`

当日产出：

- 最小裸机工程骨架

### Day 6

目标：

- 跑通第一个裸机程序

看什么：

- QEMU `virt` 平台基础
- 串口输出方式

做什么：

- 写最小 `main.c`
- 使用 QEMU 跑通裸机 `hello world`

当日产出：

- 一个可运行的最小裸机 demo

### Day 7

目标：

- 完成第 1 周收尾

复盘什么：

- ISA
- ABI
- ELF
- 裸机入口链路

做什么：

- 回顾这一周所有笔记
- 重新从头搭一遍最小工程

当日产出：

- 第 1 周总结
- 一份“最小裸机启动路径”说明

---

## 3. 第 2 周：CSR、trap、timer、UART

### Day 8

目标：

- 进入特权架构主线

看什么：

- `M/S/U mode`
- trap 基本流程
- CSR 概览

做什么：

- 列出关键 CSR：`mstatus`、`mtvec`、`mepc`、`mcause`、`mie`、`mip`

当日产出：

- 一份关键 CSR 速查表

### Day 9

目标：

- 写 trap 入口

看什么：

- `mtvec`
- trap entry 基本保存现场思路

做什么：

- 写最小 trap entry
- 从汇编跳到 C trap handler

当日产出：

- 一个可编译的 trap 框架

### Day 10

目标：

- 完成异常处理最小闭环

看什么：

- `mepc`
- `mcause`
- trap 返回路径

做什么：

- 人为制造一次异常
- 打印 `mcause/mepc`
- 能从 trap 返回或停在可分析状态

当日产出：

- 一份异常调试记录

### Day 11

目标：

- 建立 UART 驱动

看什么：

- MMIO 访问
- `virt` 平台 UART 基本寄存器

做什么：

- 写 `uart_putc`
- 写 `uart_puts`
- 封装一个极简打印接口

当日产出：

- 一个可复用 UART 基础驱动

### Day 12

目标：

- 理解 timer interrupt

看什么：

- machine timer interrupt
- `mie/mip`
- tick 的基本机制

做什么：

- 接入 timer interrupt
- 定时打印 tick

当日产出：

- 一个 timer interrupt demo

### Day 13

目标：

- 串起中断和异常框架

看什么：

- exception 和 interrupt 的分流
- trap handler 结构设计

做什么：

- 统一异常和中断处理框架
- 区分不同 `mcause`

当日产出：

- 一个最小 trap/interrupt 子系统

### Day 14

目标：

- 完成第 2 周收尾

复盘什么：

- CSR
- trap
- UART
- timer

做什么：

- 清理代码结构
- 重新跑一遍异常和中断用例

当日产出：

- 第 2 周总结
- 一张 trap 流程图

---

## 4. 第 3 周：OpenSBI、U-Boot、Device Tree、启动链路

### Day 15

目标：

- 理解软件启动分层

看什么：

- Boot ROM
- OpenSBI
- U-Boot
- Linux

做什么：

- 画一版从上电到内核入口的执行链图

当日产出：

- 一张 boot flow 草图

### Day 16

目标：

- 理解 OpenSBI 的职责

看什么：

- SBI 的作用
- 为什么 Linux 不直接依赖 M-mode 细节

做什么：

- 阅读 OpenSBI 的启动入口和几个基础接口说明

当日产出：

- 一份 OpenSBI 职责笔记

### Day 17

目标：

- 跑通 OpenSBI

看什么：

- OpenSBI 在 QEMU `virt` 上的运行方式

做什么：

- 启动 OpenSBI
- 观察启动日志
- 确认下阶段程序被正确拉起

当日产出：

- 一份 OpenSBI 启动记录

### Day 18

目标：

- 看 U-Boot 主线

看什么：

- U-Boot 在 RISC-V 上的启动责任
- 与 OpenSBI 的接口关系

做什么：

- 跑通 `OpenSBI + U-Boot`
- 看一段 RISC-V 相关启动代码

当日产出：

- 一份 U-Boot 启动主线笔记

### Day 19

目标：

- 建立设备树认知

看什么：

- DTS 基础结构
- `chosen`
- `memory`
- `cpus`
- `soc`
- `uart`

做什么：

- 阅读 `virt` 平台 DTS
- 标出关键节点

当日产出：

- 一份 DTS 结构学习笔记

### Day 20

目标：

- 做一个 DTS 修改实验

看什么：

- 节点属性和地址映射

做什么：

- 修改一个设备树节点
- 验证变更效果

当日产出：

- 一份 DTS 修改实验记录

### Day 21

目标：

- 完成第 3 周收尾

复盘什么：

- OpenSBI
- U-Boot
- DTS
- 启动分层

做什么：

- 重新整理 boot flow 图
- 写出 OpenSBI、U-Boot、Linux 职责边界

当日产出：

- 第 3 周总结
- 一张正式版启动链路图

---

## 5. 第 4 周：Linux 启动、页表、syscall、综合串联

### Day 22

目标：

- 跑通 Linux 主链路

看什么：

- `OpenSBI + U-Boot + Linux + BusyBox` 的运行关系

做什么：

- 启动 Linux
- 进入 BusyBox shell

当日产出：

- 一份 Linux 启动记录

### Day 23

目标：

- 读内核入口代码

看什么：

- `arch/riscv` 启动入口
- 早期初始化主线

做什么：

- 顺着入口代码记一遍调用主线

当日产出：

- 一份 Linux 入口路径笔记

### Day 24

目标：

- 建立页表主线认知

看什么：

- `sv39`
- 页表级数
- 地址转换主线

做什么：

- 画一张 `sv39` 地址转换草图
- 对照内核相关代码理解页表建立

当日产出：

- 一份 `sv39` 学习笔记

### Day 25

目标：

- 跟踪一次 syscall

看什么：

- 用户态到内核态切换
- exception entry
- syscall 返回路径

做什么：

- 选一个简单 syscall
- 跟踪调用入口和返回流程

当日产出：

- 一份 syscall 跟踪记录

### Day 26

目标：

- 理解 context switch 主线

看什么：

- 任务切换保存和恢复什么
- trap 与调度的关系

做什么：

- 阅读一段 context switch 相关代码
- 总结和裸机保存现场的异同

当日产出：

- 一份 context switch 对照笔记

### Day 27

目标：

- 串起整个月的软件栈

复习什么：

- ISA
- ABI
- trap
- OpenSBI
- U-Boot
- Linux 入口
- `sv39`

做什么：

- 从“上电”开始，完整口述一遍主链路

当日产出：

- 一份完整软件栈讲解稿

### Day 28

目标：

- 做一次问题定位练习

做什么：

- 人为构造一个简单问题
- 例如串口不打印、trap 进错分支、DTS 节点不生效
- 练习定位路径

当日产出：

- 一份问题定位记录

### Day 29

目标：

- 收尾和补缺

做什么：

- 补前面没完成的实验
- 整理代码和笔记
- 把零散知识归类

当日产出：

- 一份个人知识图谱初稿

### Day 30

目标：

- 完成闭环验收

做什么：

- 重新检查本月所有目标
- 评估哪些点已掌握、哪些点需要继续深入
- 规划下一个月的专题方向

当日产出：

- 一份月度总结
- 一份后续深入路线

---

## 6. 每周验收标准

### 第 1 周结束时

- 你能看懂基础汇编和 ABI
- 你能解释栈帧和参数传递
- 你能跑通最小裸机程序

### 第 2 周结束时

- 你能解释一次 trap 的完整路径
- 你能写最小 trap handler
- 你能处理 timer interrupt

### 第 3 周结束时

- 你能说清 OpenSBI、U-Boot、Linux 分层
- 你能看懂 DTS 基本结构
- 你能解释 `virt` 平台上的启动链路

### 第 4 周结束时

- 你能跑通 Linux 主链路
- 你能解释 `sv39` 基本机制
- 你能跟踪一次 syscall 或异常入口

---

## 7. 本计划刻意不做的内容

为了保证 30 天内形成闭环，下面这些内容刻意不作为主任务：

- Vector extension 深入
- Hypervisor extension 深入
- 自定义指令扩展实现
- 编译器后端
- 复杂 Linux 驱动开发
- 多核一致性深入分析

这些内容建议放到第 2 个月以后再展开。

---

## 8. 冲刺结束后的下一步

如果 30 天执行扎实，下一阶段建议二选一：

1. 平台软件方向  
继续做 OpenSBI、U-Boot、启动链路、设备树和 Linux early boot。

2. 嵌入式系统方向  
继续做裸机工程、FreeRTOS 移植、中断管理、上下文切换和驱动框架。

如果你的目标是更偏芯片原厂平台岗位，优先走第 1 条；如果更偏 MCU/RTOS/固件岗位，优先走第 2 条。
