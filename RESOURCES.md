# 学习资源

按[学习计划](LEARNING_PLAN.md)选题。每个主题先用一套主材料，遇到具体问题再查补充资料。[当前进度](STATUS.md)

## 编程、算法与系统

| 主材料 | 选读与练习 |
|---|---|
| [CS50x 2026](https://cs50.harvard.edu/x/2026/) · [大纲](https://cs50.harvard.edu/x/2026/syllabus/) | Week 1–5 的 C 原题，见[课程说明](courses/cs50x-c/README.md) |
| [CS106L Spring 2025](https://web.stanford.edu/class/archive/cs/cs106l/cs106l.1256/) · [PPP 第 3 版](https://www.stroustrup.com/programming.html) | 生命周期、容器、泛型、移动语义与 RAII。教材用于补缺 |
| [CS106B Spring 2025](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/) · [讲次](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/lecture_index) | 递归、复杂度、哈希、树和图。原题沿用该学期框架 |
| [CSAPP 第 3 版](https://csapp.cs.cmu.edu/3e/) · [15-213 课表](https://www.cs.cmu.edu/afs/cs/academic/class/15213-s25/www/schedule.html) · [自学实验](https://csapp.cs.cmu.edu/3e/labs.html) | 第 1–3、5–6 章。Cache Lab 选用允许自学的材料 |
| [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [MIT 6.042J](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/) | 前者选并发原题与模拟器，后者配合证明、递推与图算法 |

调试与性能分析可查 [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) · [Compiler Explorer](https://godbolt.org/) · [Missing Semester](https://missing.csail.mit.edu/2020/debugging-profiling/)。中文辅助材料有[Dr.Dng CSAPP 讲解](https://www.bilibili.com/video/BV1hf4y1P7qW/)。

## 数学与计算几何

| 材料 | 用法 |
|---|---|
| [MIT 18.06 · Spring 2010](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · [3Blue1Brown](https://www.3blue1brown.com/topics/linear-algebra) | 线性方程、基、投影和行列式。原题对应 Strang 第 4 版，视频辅助建立直觉 |
| [吕林根、许子道《解析几何》第 5 版](https://xuanshu.hep.com.cn/front/book/findBookDetails?bookId=5bc22e30f18f967ee7f37856) | 向量与坐标、直线与平面、二次曲线曲面 |
| [Erickson · CS 497](https://jeffe.cs.illinois.edu/teaching/497geom/) · [Shewchuk · Robust Predicates](https://www.cs.cmu.edu/~quake/robust.html) | 从凸包、方向判定和几何变换入手，用近共线反例理解符号误判 |
| [Fundamentals of Numerical Computation](https://fncbook.com/) | 第 1 章的浮点数、条件与稳定性，练习相消与误差传播 |
| [MIT 18.01SC](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/) · [MIT 18.02SC](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) | 导数、参数曲线、偏导、链式法则、梯度与切平面 |
| [Shene 讲义](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/) · [Bézier 原题](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/Bezier/problems.html) · [B 样条原题](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/B-spline/problems.html) · [Farin 第 5 版](https://www.farinhansford.com/books/cagd/toc.html) | 先用讲义和原题练习求值、节点与连续性，再查有理曲线和曲面 |

## OCCT 7.9.x

官方链接固定在 `V7_9_0`。实验以实际补丁版本的头文件和示例为准。

| 要解决的问题 | 对应资料 |
|---|---|
| 认识模块，区分几何与拓扑 | [Introduction](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/introduction/introduction.md) · [Modeling Data](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/modeling_data/modeling_data.md) · [Bottle 教程](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/tutorial/tutorial.md) |
| 构造、变换、求交、定位布尔运算失败 | [Modeling Algorithms](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/modeling_algos/modeling_algos.md) · [Boolean Operations](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/specification/boolean_operations/boolean_operations.md) |
| 检查形体有效性与修复副作用 | [BRepCheck_Analyzer](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRepCheck/BRepCheck_Analyzer.hxx) · [Shape Healing](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/shape_healing/shape_healing.md) |
| 显示、选择和数据交换 | [User Guides](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/user_guides.md) · [Quaoar 第 4 集](https://www.youtube.com/watch?v=PXkv7fmURnI) · [第 7 集](https://www.youtube.com/watch?v=ie7UCyg_b4Q) · [第 8 集](https://www.youtube.com/watch?v=qGPxaqyNMRE) |
| 观察上层建模与重算 | [FreeCAD](https://github.com/FreeCAD/FreeCAD) · [Part Box 示例](https://github.com/FreeCAD/FreeCAD/blob/main/src/Mod/Part/App/FeaturePartBox.cpp)，按示例所用版本核对 |

## 按需查阅

<details>
<summary>软件设计与 CAM 概念</summary>

- [Sommerville《软件工程》第 10 版](https://www.pearson.com/en-us/pearsonplus/p/9780137503148) · [配套材料](https://software-engineering-book.com/intro/) · [视频](https://software-engineering-book.com/videos/)。选第 4–7、22–23 章的需求、建模、接口和风险分析题。
- [《软件设计的哲学》讨论页](https://web.stanford.edu/~ouster/cs190-winter23/lectures/aposd/) · [CS190](https://web.stanford.edu/~ouster/cs190-winter23/) · [PrimeGenerator](https://web.stanford.edu/~ouster/cs190-winter23/lectures/primes/) · [CMU 17-313](https://cmu-313.github.io/)。按需查阅模块边界、规格与设计练习。
- [机械制造技术基础](https://www.icourse163.org/course/detail.htm?cid=1003482003) · [机械 CAD/CAM 技术](https://www.cmpedu.com/books/book/5606280.htm) · [LinuxCNC 五轴运动学](https://linuxcnc.org/docs/stable/html/motion/5-axis-kinematics.html)。核对定位、公差、刀位与坐标系。

</details>

<details>
<summary>Qt、拾取与渲染</summary>

- [Qt Widgets](https://doc.qt.io/qt-6/widgets-getting-started.html) · [Hello GL2](https://doc.qt.io/qt-6/qtopengl-hellogl2-example.html) · [OCCT Qt samples](https://github.com/Open-Cascade-SAS/OCCT/tree/V7_9_0/samples/qt)。按窗口、显示和交互需求选例。
- [GAMES101](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html) · [作业 0 说明](https://games-cn.org/wp-content/uploads/2023/10/pa0.pdf) · [作业 0](https://games-cn.org/forums/topic/graphics-intro-hw0/) · [作业 1](https://games-cn.org/forums/topic/graphics-intro-hw1/) · [作业 2](https://games-cn.org/forums/topic/graphics-intro-hw2/) · [作业 3](https://games-cn.org/forums/topic/graphics-intro-hw3/) · [作业 4](https://games-cn.org/forums/topic/graphics-intro-hw4/)。选作 0–2 和 3 基础部分，4 可配合 Bézier。
- [LearnOpenGL](https://learnopengl.com/) 配合窗口、光照、模型加载和深度测试。数学与光栅化可查《Fundamentals of Computer Graphics》第 4 版。

</details>

<details>
<summary>CPU 并发与调度</summary>

- [CS149 Assignment 2](https://github.com/stanford-cs149/asst2)。学过线程、锁与条件变量后选 Part A。需要依赖调度时再看 Part B 和 [Taskflow 文档](https://taskflow.github.io/taskflow/) · [源码](https://github.com/taskflow/taskflow)。
- [C++20 协程教程](https://www.scs.stanford.edu/~dm/blog/c%2B%2B-coroutines.html) · [SPSCQueue](https://github.com/rigtorp/SPSCQueue)。分别查挂起与对象生命周期、单生产者单消费者的同步和原测试。

</details>

<details>
<summary>CUDA 与性能分析</summary>

- [PMPP 第 5 版](https://www.inspectioncopy.elsevier.com/book/details/9780443439001) · [OLCF 培训实验](https://github.com/olcf/cuda-training-series/tree/master/exercises) · [CUDA Samples](https://github.com/NVIDIA/cuda-samples)。教材选第 1–6、10 章。培训实验按 hw1、hw2、hw5、hw3 练习执行映射、分块、归约与剖析。
- [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html) · [Best Practices](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html) · [浮点与 IEEE 754](https://docs.nvidia.com/cuda/floating-point/index.html)。按实际 Toolkit 版本核对内存、同步与精度。
- [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html) · [Nsight Systems](https://docs.nvidia.com/nsight-systems/UserGuide/index.html) · [Nsight Compute](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)。先排错，后检查传输、等待与内核开销。
- [CCCL](https://nvidia.github.io/cccl/) · [cuBLAS/cuBLASLt](https://docs.nvidia.com/cuda/cublas/index.html) · [CUTLASS](https://docs.nvidia.com/cutlass/latest/overview.html) · [CUTLASS 示例](https://github.com/NVIDIA/cutlass/tree/main/examples) · [PyTorch 自定义算子](https://docs.pytorch.org/tutorials/advanced/cpp_custom_ops.html)。有可信基准后再研究并行原语、矩乘布局与算子集成。

</details>
