## OS Tutorial Summer of Code 2020
- [rCore Summer of Code介绍](https://github.com/LearningOS/rcore_step_by_step/wiki/rCore-Summer-of-Code)

## 课程准备
### step 0 自学rust编程（预计时间14天）
要求有基本数据结构，算法基础，相对了解或熟悉C/C++/Java等编程.

1. 自学：阅读书籍
 - [Rust 程序设计语言 简体中文版](https://kaisery.github.io/trpl-zh-cn/) 
 - [通过例子学 Rust](https://rustwiki.org/zh-CN/rust-by-example/)
 - [RUST编程之道](https://item.jd.com/12479415.html)
   - [《Rust编程之道》随书源码](https://ruststudy.github.io/tao_of_rust_docs/tao_of_rust/)
 - [深入浅出Rust](https://item.jd.com/12429296.html)
2. 编程：小练习题
 - [Small exercises to get you used to reading and writing Rust code!](https://github.com/rust-lang/rustlings)

3. 编程：100行内的中小练习题

具体安排是基于笨办法学C/python/ruby的书籍和例子，要求用rust语言重新实现45道以上的编程练习题
 - 要求用rust语言编写完成某本“笨办法学（选择一种你熟悉的编程语言）”书中描述的45道题目。 
 - 参考[Learn C The Hard Way 中文版](https://docs.kilvn.com/lcthw-zh/)
   - [C语言练习题实现](https://github.com/zedshaw/learn-c-the-hard-way-lectures)
 - 参考[Learn Python 3 The Hard Way 视屏](https://www.bilibili.com/video/av25675370?from=search&seid=15962373731896636968)
   - [LP3THW英文版和code](https://github.com/cnR1ce/Learn-Python-3-the-Hard-Way)
   - [python3语言练习题实现](https://github.com/zedshaw/learn-python3-thw-code)
 - 参考[Learn Ruby The Hard Way 中文版](http://lrthw.github.io/)
   - [ruby语言练习题实现](https://github.com/lancelakey/lrthw)
 - 如有技术问题，直接在[对应issues](https://github.com/chyyuu/learn-rust-the-hard-way/issues)中提出

4. 编程：额外参考练习：
 - [CS140e Assignment 1 Phase 1: Ferris Wheel](https://cs140e.sergio.bz/assignments/1-shell/#phase-1-ferris-wheel)
 - [笨办法学Python续 中文版](https://github.com/Kivy-CN/lmpythw-zh)
   - [笨办法学Python续练习题实现](https://github.com/zedshaw/learn-more-python-the-hard-way-solutions)
 - [codes of learn Go the hard way](https://github.com/sunfmin/learn_go_the_hard_way)

5. 考试：

通过要求
- 学习完毕后，RUST编程考试（由老师出题，学生完成笔试），通过后才能进入下一阶段学习。没通过的将被淘汰。
- 考试方式（上机考试，要求在3小时内完成3道RUST编程题目）
- 考试时间（XX月XX日晚上19:00~22:00）

## step 1 自学risc-v系统结构（预计时间7天）
要求有基本计算机组成原理，计算机系统结构基础。

1. 阅读书籍
 - 自学[PPT for RIS-V特权指令级架构](https://content.riscv.org/wp-content/uploads/2018/05/riscv-privileged-BCN.v7-2.pdf)
 - 自学[RISC-V手册：一本开源指令集的指南](http://crva.io/documents/RISC-V-Reader-Chinese-v2p1.pdf) 重点是第10章
 - 自学[RIS-V特权指令级规范](https://riscv.org/specifications/privileged-isa/) 重点是与OS相关的特权硬件访问的内容

2. rcore文档
### the doc of rcore step by step
 - [rcore step-by-step 的教程](https://learningos.github.io/rcore_step_by_step_webdoc/)


3. 其他参考学习信息
 - [Berkeley CS61C: Great Ideas in Computer Architecture (Machine Structures)](http://www-inst.eecs.berkeley.edu/~cs61c/sp18/)
 - [在线编译模拟RISC-V](https://venus.cs61c.org/)
 - [SiFive u74-core-complex-manual](https://sifive.cdn.prismic.io/sifive%2Fef288900-c959-4e6f-9ae5-e4a04d64fb69_u74-core-complex-manual-v19.05.pdf)
 - [SiFive u74mc-core-complex-manual](https://sifive.cdn.prismic.io/sifive%2F7381941c-37ac-44a3-bae4-691f2633ee7e_u74mc-core-complex-manual-v19.05.pdf)
 - [C_lang-based-uCore-Kernel os labs](https://github.com/chyyuu/ucore_os_lab/tree/riscv32-priv-1.10/)
 - [riscv-sbi-spec](https://github.com/riscv/riscv-sbi-doc/blob/master/riscv-sbi.adoc)
3. 练习与测验
 - [平时课后练习](https://github.com/LearningOS/rcore_step_by_step/issues/2)
 - 学习完毕后，通过risc-v系统结构考试（由老师出题，学生完成笔试）

## step 2 开发操作系统--based on qemu （预计时间28天）
## Labs
### Lab0:了解写RUST写OS的相关综述信息
- [Rust-OS-comparison](https://github.com/LearningOS/rcore_step_by_step/wiki/Rust-OS-comparison)
- [视频：半个世纪过去了，是时候用Rust重写操作系统了吗？（CC字幕）](https://www.bilibili.com/video/av44834267?from=search&seid=4162693380754135939)
- [视频+PPT：金枪鱼之夜：陈嘉杰同学介绍 rCore v0.2.0 实现历程和进展](https://tuna.moe/event/2019/rcore-os/)
- [PPT: 尝试用RUST写教学操作系统](http://s4lab.ustc.edu.cn/_upload/article/files/57/c6/a2ce9bd84b2ab411967842a1334d/27730908-ef69-4827-98a7-8e387875b39b.pdf)
### Lab1：boot与中断
#### TA 陈嘉杰

### 自学材料
#### 阅读文档
- https://github.com/chyyuu/ucore_os_lab/blob/riscv32-priv-1.10/docs/riscv-overview.md
- https://github.com/chyyuu/ucore_os_lab/blob/riscv32-priv-1.10/docs/toolchain-overview.md
- https://github.com/chyyuu/ucore_os_lab/blob/riscv32-priv-1.10/docs/lab1.md
- [RUST独立式可执行程序](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/%E7%8B%AC%E7%AB%8B%E5%BC%8F%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F.md)
- [RUST最小化内核](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/%E6%9C%80%E5%B0%8F%E5%8C%96%E5%86%85%E6%A0%B8.md)
- [格式化输出](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/%E6%A0%BC%E5%BC%8F%E5%8C%96%E8%BE%93%E5%87%BA.md)
- [中断处理](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/Trap.md)

#### 分析并编译运行代码
- https://github.com/chyyuu/ucore_os_lab/tree/riscv32-priv-1.10/labcodes_answer/lab0_0
- https://github.com/chyyuu/ucore_os_lab/tree/riscv32-priv-1.10/labcodes_answer/lab1
- [rcore codes](https://github.com/LearningOS/rcore_step_by_step)
  - From d614c1a456cd0e8a90f1d6e4630c3e36a120a58b To 30d346bfa2638932118b91bf6a5cc4ad10675a2a

#### 练习

* 简单：修改时钟中断的频率，实现 1s 定时输出。
* 中等：在 panic 时输出函数调用栈信息。
* 中等：为 trap.asm 添加浮点寄存器的保存。
* 困难：获取启动时 bootloader 提供的 device tree 信息，解析内容并输出。

### Lab2：物理内存管理
#### TA 陈嘉杰 刘丰源
step：

1. 页表简介

2. 内存分配

练习：

* 简单：阅读 Cargo.toml 中的 `buddy-allocator = { git = "https://github.com/xy-plus/buddy-allocator" }` 代码，理解物理内存分配，了解内存分配算法。

* 中等：修改 Cargo.toml 中的 `buddy-allocator = { git = "https://github.com/xy-plus/buddy-allocator" }` ，参考示例代码，自己实现一个内存分配算法，用自己仓库的链接替换掉上述链接，同时为自己的代码实现正确性检察函数。

* 困难：当堆空间不足的时候，进行堆空间的扩张。

### Lab3：虚拟内存管理
#### TA 王润基 刘丰源
step：

1. 创建页表

练习：

* 超简单：阅读 riscv-privileged-v1.10: 4.3.2 Virtual Address Translation Process
* 简单：实现页表的基本操作（`map`, `unmap`, `translate_page`）
* 中等：实现延迟映射物理内存
* 困难：实现 页面置换 或 写时复制 机制

### Lab4：内核线程
#### TA 王润基 贾越凯
step：

1. 内核线程

2. 线程调度

练习：

* 简单：重写上下文切换函数
* 中等：重新实现一遍线程管理器
* 困难：实现一个基于 [Future](https://doc.rust-lang.org/core/future/trait.Future.html) 的执行调度框架

### Lab5：用户进程
#### TA 戴臻旸 贾越凯
step：

1. 用户进程的创建

2. 将内核服务提供给用户进程的接口

练习：

* 简单：实现 `fork()` 系统调用（只需实现 mm copy，其他部分使用（并不存在的）已有框架）
* 中等：实现用户态信号，可以只包含 SIGSEGV 作为示例
* 困难：实现类似 `clone()` 的系统调用，并在用户态实现类似 `pthread_create` 的函数

### Lab6：调度
#### TA 戴臻旸
step：

1. 内核内的调度算法

2. 调度子系统给用户程序的接口

练习：

* 简单：实现无优先级的 RR 调度
* 中等：实现有优先级的 Stride 调度、证明 Stride 调度的关键结论、实现 `nice(prio)` 系统调用
* 困难：修改调度框架，支持线程组：每个线程组可以设置自己的调度器.
  实现（例如）`sched_setscheduler(thr_id, policy, param)`.

似乎困难太困难了，那可以改成
* 困难：实现 CPU affinity

### Lab7：同步互斥
#### TA 潘庆霖
step：

练习：
* 简单：实现一个互斥锁Mutex，并将其用于协调多个线程的命令行输出
* 中等：在用户态运行“哲学家就餐问题”
* 困难：实现条件变量，并使用条件变量在用户态运行“哲学家就餐问题”

### Lab8：文件系统
#### TA 潘庆霖
step：

1. 文件系统

练习：

* 简单：实现只读文件SFS系统
* 中等：实现可读可写的SFS文件系统
* 困难：实现创建、删除文件的系统调用，能够在用户程序中创建删除文件


## step 3 [毕业项目] 
完成下列项目之一，即可完成毕业，我们会在网络上公布已完成的毕业项目和完成者名单

### 把rcore step by step 移植到荔枝派开发板（基于rv64 2 cores）上 

### [其他挑战项目](https://github.com/rcore-os/rCore/wiki/Challenges)
