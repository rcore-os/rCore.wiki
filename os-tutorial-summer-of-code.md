## OS Tutorial Summer of Code 2020 （初稿）
- [OS Tutorial Summer of Code介绍](https://github.com/LearningOS/rcore_step_by_step/wiki/rCore-Summer-of-Code)

欢迎在校学生在2020年暑假参加鹏城实验室与清华大学举办的**OS Tutorial Summer of Code 2020**活动，本次活动分为两个阶段**rCore Labs Tutorial**和[zCore操作系统实践与研究](https://github.com/rcore-os/zCore/wiki/zcore-summer-of-code) 。如有兴趣参加，请发个人简历给 yuchen AT tsinghua.edu.cn ，获得邀请后，将开始参与如下面所示的**rCore Labs Tutorial**活动。完成本次活动的同学将获得鹏城实验室资助，到鹏城实验室进行为期一个月的实习，开展[zCore操作系统实践与研究](https://github.com/rcore-os/zCore/wiki/zcore-summer-of-code)。

### 相关信息：
- **注意：** 为及时了解和指导同学的学习和实践情况并推动学生相互帮助，本次活动要求学生把每日学习实践的过程记录在自己在github的公开repo上。可参见[每日学习实践的具体例子](https://github.com/GCYYfun/DailySchedule)。
- 如果已经掌握RUST编程，可以跳过step 0；如果已经掌握RISC-V，可以跳过step 1；如果没学过OS课，建议选择一门在线OS课程学习一下。
- [Rust语言在StackOverflow上连续第5次（2016--2020）获得“最受程序员喜爱的语言”评比第一名](https://stackoverflow.blog/2020/06/05/why-the-developers-who-use-rust-love-it-so-much/)
- [RISC-V 基金会总部于2020年3月正式迁移至瑞士](https://riscv.org/risc-v-history/)

## 课程准备
### step 0 自学rust编程（预计时间7天）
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


5. 通过要求
 - 基本掌握RUST编程，能读懂下面的rCore tutorial的代码。

## step 1 自学risc-v系统结构（预计时间7天）
要求有基本计算机组成原理，计算机系统结构基础。

1. 阅读书籍和在线课程
 - 自学[PPT for RIS-V特权指令级架构](https://content.riscv.org/wp-content/uploads/2018/05/riscv-privileged-BCN.v7-2.pdf)
 - 自学[RISC-V手册：一本开源指令集的指南](http://crva.io/documents/RISC-V-Reader-Chinese-v2p1.pdf) 重点是第10章
 - 自学[RIS-V特权指令级规范](https://riscv.org/specifications/privileged-isa/) 重点是与OS相关的特权硬件访问的内容
 - [计算机组成与设计：RISC-V 教材](https://item.jd.com/12887758.html)  选择感兴趣的看，不要求全部看完
 - [计算机组成与设计：RISC-V 浙大在线课程](http://www.icourse163.org/course/ZJU-1452997167) 这是完整的一门课，不要求全部看完

2. rcore文档
### rcore tutorial
 - [rcore tutorial教程 第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/)


3. 其他参考学习信息
 - [Berkeley CS61C: Great Ideas in Computer Architecture (Machine Structures)](http://www-inst.eecs.berkeley.edu/~cs61c/sp18/)
 - [在线编译模拟RISC-V](https://venus.cs61c.org/)
 - [C_lang-based-uCore-Kernel os labs](https://github.com/chyyuu/ucore_os_lab/tree/riscv64-priv-1.10/)
 - [riscv-sbi-spec](https://github.com/riscv/riscv-sbi-doc/blob/master/riscv-sbi.adoc)

3. 通过要求

- 掌握RUST编程，能修改下面的rCore tutorial的代码，理解RISC-V与OS相关的硬件特性（中断，异常，系统调用，寄存器，特权级，MMU...）。

## step 2 开发操作系统--based on qemu （预计时间14天）
## Labs
### Lab0:了解写RUST写OS的相关综述信息
#### 实验指导
 - [Lab0 实验指导--rcore tutorial教程第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/docs/lab-0/guide/intro.html)

#### 其他阅读文档
- [操作系统(RISC-V)清华在线课程](https://next.xuetangx.com/course/thu08091002729/3175284?fromArray=search_result) 这是完整的一门课，不要求全部看完，请根据自己的需求选择。
- [Rust-OS-comparison](https://github.com/LearningOS/rcore_step_by_step/wiki/Rust-OS-comparison)
- [视频：半个世纪过去了，是时候用Rust重写操作系统了吗？（CC字幕）](https://www.bilibili.com/video/av44834267?from=search&seid=4162693380754135939)
- [视频+PPT：金枪鱼之夜：陈嘉杰同学介绍 rCore v0.2.0 实现历程和进展](https://tuna.moe/event/2019/rcore-os/)
- [PPT: 尝试用RUST写教学操作系统](http://s4lab.ustc.edu.cn/_upload/article/files/57/c6/a2ce9bd84b2ab411967842a1334d/27730908-ef69-4827-98a7-8e387875b39b.pdf)

### Lab1：boot与中断

#### 实验指导
 - [Lab1 实验指导--rcore tutorial教程第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/docs/lab-1/guide/intro.html)

#### 其他阅读文档
- https://github.com/chyyuu/ucore_os_lab/blob/riscv64-priv-1.10/docs/riscv-overview.md
- https://github.com/chyyuu/ucore_os_lab/blob/riscv64-priv-1.10/docs/toolchain-overview.md
- https://github.com/chyyuu/ucore_os_lab/blob/riscv64-priv-1.10/docs/lab1.md
- [RUST独立式可执行程序](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/%E7%8B%AC%E7%AB%8B%E5%BC%8F%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F.md)
- [RUST最小化内核](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/%E6%9C%80%E5%B0%8F%E5%8C%96%E5%86%85%E6%A0%B8.md)
- [格式化输出](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/%E6%A0%BC%E5%BC%8F%E5%8C%96%E8%BE%93%E5%87%BA.md)
- [中断处理](https://github.com/LearningOS/rcore_step_by_step/blob/master/docs/Trap.md)


### Lab2：物理内存管理
#### 实验指导
 - [Lab2 实验指导--rcore tutorial教程第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/docs/lab-2/guide/intro.html)

### Lab3：虚拟内存管理
#### 实验指导
 - [Lab3 实验指导--rcore tutorial教程第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/docs/lab-3/guide/intro.html)

### Lab4：内核线程&用户进程&调度
 - [Lab4 实验指导--rcore tutorial教程第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/docs/lab-4/guide/intro.html)


### Lab5：块设备和文件系统
 - [Lab5 实验指导--rcore tutorial教程第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/docs/lab-5/guide/intro.html)

### Lab6：加载执行文件形成用户进程
 - [Lab6 实验指导--rcore tutorial教程第三版](https://os20-rcore-tutorial.github.io/rCore-Tutorial-deploy/docs/lab-6/guide/intro.html)

### 通过要求
- 通过阅读文档，代码，分析运行过程等能理解上面的Lab1-6的内容
- 具备了能在Lab1-6的基础上完成类似Lab1-6内容的实际能力（比如实现一个OS课上讲过的页面置换算法，调度算法，中断处理例程等）
- 提交学习完Lab1-6的学习报告（如果实现了类似Lab1-6的代码，可提交实现的新代码）

## 技术指导委员会
- 陈向群 
- 张汉东
- 蒋德钧
- 向勇  
- 陈渝

## 助教
- 王润基
- 吴一凡
- 刘丰源
- 涂轶翔
- 赵成钢
- 陈兴