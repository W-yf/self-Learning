# 学习资源

[学习计划](LEARNING_PLAN.md)规定优先级和验收方式，[STATUS](STATUS.md)记录实际进度。[交互路线图](docs/learning-roadmap.html) · [SVG](docs/learning-roadmap.svg)

编程从 CS50x 与 CS106L 起步，数学从 MIT 18.06 起步，几何实践先读 OCCT Introduction 和 Modeling Data。每个主题选一套主材料，按原题、实验或官方示例验证。下列资料供分阶段取用。

## 编程、算法与系统

算法基础与系统选章交错学习。先用浮点例子理解表示误差，学习几何遍历时补图与哈希，遇到规模问题时回查内存和缓存。

| 主资源 | 使用范围 |
|---|---|
| [CS50x 2026](https://cs50.harvard.edu/x/2026/) · [大纲](https://cs50.harvard.edu/x/2026/syllabus/) | 从 Week 1–5 的 C 相关原题选取指针、数组、结构体、内存与调试补缺。已有能力通过练习确认。选学这些周不等于完成整课 |
| [CS106L Spring 2025](https://web.stanford.edu/class/archive/cs/cs106l/cs106l.1256/) | 选学类型与引用、容器、泛型、类、特殊成员、移动、RAII 和智能指针，配套原有作业 |
| [Programming: Principles and Practice Using C++，第 3 版](https://www.stroustrup.com/programming.html) | 补 CS106L 所需的函数、类等语言缺口，按需选原题。不额外完整修读或另学整套 GUI |
| [CS106B Spring 2025](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/) · [讲次索引](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/lecture_index) | 第二阶段选递归、复杂度、容器、排序、树、哈希、图与路径算法。使用该学期框架，区分 Stanford 教学库与 STL |
| [CSAPP 第 3 版官方站点](https://csapp.cs.cmu.edu/3e/) | 优先第 1–2 章表示与浮点、第 3 章布局、第 5–6 章优化与缓存。链接、进程和虚拟内存按需回查 |
| [CMU 15-213 Spring 2025 课表](https://www.cs.cmu.edu/afs/cs/academic/class/15213-s25/www/schedule.html) · [自学实验](https://csapp.cs.cmu.edu/3e/labs.html) | 对应讲义、代码和工具导读。Cache Lab 按需使用允许自学的 Self-Study Handout，遵守公开边界 |
| [OSTEP 作者官网](https://pages.cs.wisc.edu/~remzi/OSTEP/) | 第三阶段以线程、锁、条件变量、数据竞争、死锁与对应原题为主。调度、虚拟化与持久化按需扩展 |
| [MIT 6.042J / Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/) | 随算法选逻辑、证明、归纳、不变量、递推、图、计数与概率原题 |

[C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) 用于资源管理和接口判断。[Compiler Explorer](https://godbolt.org/) 用于观察编译结果。[Missing Semester 调试与性能分析](https://missing.csail.mit.edu/2020/debugging-profiling/) 随练习短查。中文讲解可选 [Dr.Dng CSAPP 带学](https://www.bilibili.com/video/BV1hf4y1P7qW/)，此前只核对过目录，关键结论仍回查教材和官方资料。

## 数学、计算几何与曲线曲面

先处理向量、坐标与投影，结合平面轮廓练几何判定。需要切线、法向和曲面分析时再补微积分与样条。每段都选原题推导或计算。

| 主资源 | 使用范围 |
|---|---|
| [MIT 18.06 Linear Algebra，Spring 2010](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) | 从方程组、矩阵、基、正交投影与行列式起步，特征分解和 SVD 随专题补充。原题对应 Strang《Introduction to Linear Algebra》第 4 版，其他版本按题意核对 |
| [3Blue1Brown 线性代数](https://www.3blue1brown.com/topics/linear-algebra) | 辅助建立直觉，配合 18.06 计算与推导。不代替习题验证 |
| [吕林根、许子道《解析几何》第 5 版，出版社入口](https://xuanshu.hep.com.cn/front/book/findBookDetails?bookId=5bc22e30f18f967ee7f37856) | 与线代配合学习向量与坐标、平面与空间直线、常见二次曲线曲面及原题 |
| [Jeff Erickson · CS 497 Computational Geometry](https://jeffe.cs.illinois.edu/teaching/497geom/) | 从平面凸包、方向判定、几何变换与课程原题入手，练习正确性与复杂度分析 |
| [Shewchuk · Robust Predicates](https://www.cs.cmu.edu/~quake/robust.html) | 观察近共线时行列式符号为何可能误判。区分可靠的方向判定与模型容差策略 |
| [Driscoll 与 Braun · Fundamentals of Numerical Computation](https://fncbook.com/) | 第 1 章浮点表示、问题条件与算法稳定性，选取相消和误差传播的例子及练习 |
| [MIT 18.01SC Single Variable Calculus，Fall 2010](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/) | 选极限、导数与几何应用原题。积分、级数按面积计算与近似问题补充 |
| [MIT 18.02SC Multivariable Calculus，Fall 2010](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) | 选学向量与参数曲线、偏导、链式法则、梯度和切平面。参数曲面法向由 CAGD 内容衔接，不要求完整修读整课 |
| [Shene：Introduction to Computing with Geometry Notes](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/) · [Bézier 原题](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/Bezier/problems.html) · [B-spline 原题](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/B-spline/problems.html) | 配合原题学习参数曲线、连续性、Bézier、de Casteljau、B-spline、节点与 de Boor，延伸到有理曲线/NURBS 和曲面基本概念 |
| [Farin《Curves and Surfaces for CAGD》第 5 版目录](https://www.farinhansford.com/books/cagd/toc.html) | 曲线曲面参考教材，按 Shene 当前主题查阅推导、性质与原题。不再叠加完整修读 |

## OCCT 7.9.x 与几何验证

以下文档固定在 `V7_9_0`。实验登记所用补丁版本，具体 API 和行为与该版本的头文件、文档及示例核对。

| 资源 | 使用范围 |
|---|---|
| [Quaoar 第 7 集](https://www.youtube.com/watch?v=ie7UCyg_b4Q) · [第 8 集](https://www.youtube.com/watch?v=qGPxaqyNMRE) | 全局概览辅助，结合官方文档辨认模块及关系。[第 4 集 AIS](https://www.youtube.com/watch?v=PXkv7fmURnI) 可按显示与拾取需求选看，视频不作为版本 API 依据 |
| [Introduction，V7_9_0](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/introduction/introduction.md) | 先建立 Foundation、Modeling Data/Algorithms、Visualization、Data Exchange、Application Framework 的全局结构 |
| [Modeling Data，V7_9_0](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/modeling_data/modeling_data.md) | 重点阅读 gp、Geom、TopoDS，曲线/曲面参数，以及位置、方向、容差与 B-rep 的关系 |
| [Bottle Tutorial，V7_9_0](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/tutorial/tutorial.md) | 从 Profile 到完整 Bottle，联系几何对象、Edge/Wire/Face/Solid、建模操作与结果检查 |
| [Modeling Algorithms](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/modeling_algos/modeling_algos.md) | 查阅构造、变换、求交等操作，配合对应输入输出验证 |
| [BRepCheck_Analyzer](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRepCheck/BRepCheck_Analyzer.hxx) | 查有效性检查范围和接口约定，结合几何量、拓扑关系和预期语义验收 |
| [Boolean Operations](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/specification/boolean_operations/boolean_operations.md) | 按输入形体条件、相交、结果构建和异常案例定位布尔运算问题 |
| [Shape Healing](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/shape_healing/shape_healing.md) | 区分分析与修复，比较局部容差和拓扑变化，保留修复前后的验证数据 |
| [User Guides，V7_9_0](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/user_guides.md) | 按需定位 Visualization、数据交换与 OCAF 文档。入门先理解显示/选择、导入导出、文档/属性/撤销等职责 |

用合成方盒、带内孔平面和圆柱面观察拓扑、坐标变换、参数范围、p-curve 与接缝。诊断时先构造最小输入，按现象查同版本接口和局部源码。规模实验复用已验证的模型生成方法和参考实现。

## 软件设计与工程基础

从原题与已有实践选取规格、所有权、错误处理、接口和回归测试问题。

| 资源 | 使用范围与实践性质 |
|---|---|
| [Ian Sommerville《软件工程》第 10 版目录](https://www.pearson.com/en-us/pearsonplus/p/9780137503148) | 选读第 4 章需求、第 5 章基本建模、第 6 章架构、第 7 章对象与接口。第 22、23 章选风险、协作、任务依赖、估时与迭代。第 9、25 章维护、变更、构建与发布按需查阅。使用对应章节原有习题。译本按章名核对 |
| [作者配套资料](https://software-engineering-book.com/intro/) · [视频](https://software-engineering-book.com/videos/) | 案例、讲义、视频与部分习题解答。区分作者制作和推荐的他人视频。配套资料公开不等于整本书免费，教材须合法获取 |
| [《软件设计的哲学》作者课程讨论页](https://web.stanford.edu/~ouster/cs190-winter23/lectures/aposd/) | 补充阅读复杂性、接口与实现、信息隐藏、深浅模块、通用与专用设计、错误处理、命名及设计意图。按约束判断适用性 |
| [Stanford CS190，Winter 2023](https://web.stanford.edu/~ouster/cs190-winter23/) · [PrimeGenerator 原始练习](https://web.stanford.edu/~ouster/cs190-winter23/lectures/primes/) | 按需选用教师发布的代码审查练习，并非自动评分 lab。完整课程依赖实现、审查与修改反馈，Raft 等项目留作进阶选修 |
| [CMU 17-313](https://cmu-313.github.io/) | 项目规划、规格与设计文档讲义按需查阅。2026 年公开课程包含团队协作、需求访谈与开源项目，不作为本轮完整必修课 |

练习以主教材原有分析、建模和方案比较题为主。设计题可能存在多个合理方案。C++ 所有权、生命周期及既有 Git 内容与原单元衔接，不重复安排。不额外建立架构练习项目。

## 图形学基础与按需扩展

坐标变换、投影和拾取随 OCCT 示例学习。需要窗口交互或渲染细节时，再选下面的教程与作业。

### Qt Widgets 与显示集成

- [Qt Widgets Getting Started 原教程](https://doc.qt.io/qt-6/widgets-getting-started.html) 以官方 Notepad 教程学习窗口、布局、信号槽、菜单/动作和基本文件操作。使用与实际 Qt 版本匹配的文档。
- [官方 Hello GL2 示例](https://doc.qt.io/qt-6/qtopengl-hellogl2-example.html) 按显示集成需要理解 QOpenGLWidget 与 Qt/OpenGL 的衔接。不另加完整 GUI 或图形框架课程。
- [OCCT Qt samples，V7_9_0](https://github.com/Open-Cascade-SAS/OCCT/tree/V7_9_0/samples/qt) 提供固定版本的官方集成示例，含 Tutorial、OCCTOverview、Common 等目录。按 Qt/OCCT 窗口、显示和交互集成需要选读，属于官方示例。

### GAMES101 与 LearnOpenGL 选修

- [GAMES101 官方课程主页](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html) 提供线代、变换、光栅化、插值、着色与纹理的讲解，按作业补先修。
- 可选做[作业 0](https://games-cn.org/forums/topic/graphics-intro-hw0/) · [作业 1](https://games-cn.org/forums/topic/graphics-intro-hw1/) · [作业 2](https://games-cn.org/forums/topic/graphics-intro-hw2/) · [作业 3](https://games-cn.org/forums/topic/graphics-intro-hw3/) 基础要求。[作业 4](https://games-cn.org/forums/topic/graphics-intro-hw4/) Bézier 可选。[作业 0 说明](https://games-cn.org/wp-content/uploads/2023/10/pa0.pdf) 涉及 C++、Eigen、CMake 和齐次变换。
- [LearnOpenGL 作者教程](https://learnopengl.com/) 选读 Getting started、Lighting、Model Loading，以及 Advanced OpenGL 的 Depth testing、Blending、Framebuffers。教程示例与练习用于掌握 OpenGL 实时渲染流程，不将整站设为必修。
- Fundamentals of Computer Graphics，第 4 版（虎书）选读数学、变换和光栅化章节及习题，按需查阅。

### CAM 概念参考

| 资源 | 使用范围 |
|---|---|
| [天津大学《机械制造技术基础》课程大纲](https://www.icourse163.org/course/detail.htm?cid=1003482003) | 选看 1.3–1.4、2.2–2.4、5.2–5.5，学习工艺过程、装夹定位、工艺路线、余量与公差，配套相关原题 |
| [《机械 CAD/CAM 技术》第 5 版目录](https://www.cmpedu.com/books/book/5606280.htm) | 选读 7.3 刀位点计算和 7.4.2 刀具轨迹生成，理解设计几何、刀位与路径的关系 |
| [LinuxCNC 五轴运动学](https://linuxcnc.org/docs/stable/html/motion/5-axis-kinematics.html) | 遇到轴名、坐标系或 RTCP 时选一种机床构型对照。实际接口以对应设备与系统文档为准 |

## CPU 并发选修

OSTEP 同步与 C++ 线程、锁、条件变量是线程池实验的先修。并发基础可用原书练习验证，下面的扩展仅在需要时选择。

| 资源 | 使用范围与实践性质 |
|---|---|
| [Stanford CS149 Assignment 2](https://github.com/stanford-cs149/asst2) | 选做 Part A 的逐次创建线程、自旋线程池与休眠线程池，结合原测试分析任务分配、同步和线程生命周期。涉及依赖任务图再看 Part B |
| [Taskflow 官方文档](https://taskflow.github.io/taskflow/) · [源码](https://github.com/taskflow/taskflow) | Part B 后选读成熟库的任务图、executor 与调度实现。属于库阅读，不是课程原题 |
| [David Mazières：My tutorial and take on C++20 coroutines](https://www.scs.stanford.edu/~dm/blog/c%2B%2B-coroutines.html) | 按作者教程与示例理解 handle、promise、挂起/恢复及对象生命周期。不是 Stanford 课程 lab |
| [rigtorp/SPSCQueue](https://github.com/rigtorp/SPSCQueue) | 先理解 acquire/release，再读单生产者、单消费者有界队列的源码及原测试。成熟库不是原题，不扩展到 MPMC |

## CUDA 与并行计算选修

先获得正确的 CPU 参考结果和可信的热点数据。如需验证 GPU 加速，依次练习执行与正确性、分块与归约、性能剖析。比较时标明主机与设备传输、分配及同步是否计时。

| 资源 | 使用范围 |
|---|---|
| [PMPP 第 5 版出版社目录](https://www.inspectioncopy.elsevier.com/book/details/9780443439001) | 基础第 1–6 章，归约第 10 章。高级矩乘第 23 章后续按需，不把归约写成前六章内容 |
| [OLCF / NERSC CUDA Training Series 原实验](https://github.com/olcf/cuda-training-series/tree/master/exercises) | 按 hw1 向量加法与朴素矩乘、hw2 分块矩乘、hw5 归约、hw3 性能剖析的顺序选做。将求和归约改为求最大值是 hw5 原题要求。实验采用 OLCF 培训材料 |
| [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html) · [Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html) | 执行映射、内存、同步、传输和优化的官方依据。使用与实际 Toolkit 相符的文档 |
| [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html) | 按适用范围使用 memcheck、racecheck、initcheck、synccheck，并独立验证算法与数值结果 |
| [Nsight Systems](https://docs.nvidia.com/nsight-systems/UserGuide/index.html) · [Nsight Compute](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html) | 先定位应用时间线、启动/等待/传输，再分析 kernel 指标及资源开销 |
| [NVIDIA 浮点与 IEEE 754](https://docs.nvidia.com/cuda/floating-point/index.html) | 舍入、FMA、CPU/GPU 差异与编译选项。同样辅助 CPU 几何数值判断 |
| [CCCL](https://nvidia.github.io/cccl/) | 后续扫描、归约等并行原语与性能比较 |
| [cuBLAS/cuBLASLt](https://docs.nvidia.com/cuda/cublas/index.html) | 矩乘和线性代数库基线，比较前匹配布局、精度与计时范围 |
| [CUTLASS](https://docs.nvidia.com/cutlass/latest/overview.html) | 分块 GEMM 之后研究布局、数据复用、CuTe 与架构相关优化 |
| [PyTorch 自定义 C++/CUDA 算子](https://docs.pytorch.org/tutorials/advanced/cpp_custom_ops.html) | 选择算子方向后使用，先理解张量语义，分别验证注册与数值结果 |

CS149 circle renderer 留作后续实践候选，启动前核对原作业和公开范围。

## 开源项目参考

| 项目 | 局部用途 |
|---|---|
| [FreeCAD](https://github.com/FreeCAD/FreeCAD) · [Part Box 示例](https://github.com/FreeCAD/FreeCAD/blob/main/src/Mod/Part/App/FeaturePartBox.cpp) | 观察属性、重算、OCCT 建模和结果更新的上层集成。该项目的当前分支示例不代替实验版本 API 文档 |
| [CUDA Samples](https://github.com/NVIDIA/cuda-samples) | 按当前 Toolkit 选例子，核对索引、边界输入、数据移动和 CPU 参考结果 |
| [CUTLASS 示例](https://github.com/NVIDIA/cutlass/tree/main/examples) | CUDA 算子性能阶段再选用，理解布局并对照参考结果 |

## 资料与成果管理

课程成果统一放在 `courses/<course>/`，实际开课后才创建目录并在总 STATUS 登记。默认通过本仓库同步文档接续。独立项目或需隔离的受限作业才另设仓库。

可阅读不等于可公开复制或公布答案。按课程规则处理框架、测试、实验包与解答。公开仓库只保存允许公开的内容，不复制公司代码或客户数据。综合实践采用独立实现和合成数据。
