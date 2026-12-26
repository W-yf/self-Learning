# 学习资源

[学习计划](LEARNING_PLAN.md)规定先修和验收，[STATUS](STATUS.md)记录实际进度。每个主题先跟一套系统视频和教材，独立做题、手写代码与调试。官方示例用于查接口和对照行为，AI 只按[辅助学习规则](AGENTS.md#手写与-ai-辅助)提供帮助。

[最小核心](#最小核心) · [计算机与工程](#计算机与工程) · [数学与几何](#数学与几何) · [建模与渲染](#建模与渲染) · [方向扩展](#方向扩展)

## 最小核心

[第一阶段](#数学与几何计算基础)配合线代和编程课做控制台实验。[第二阶段](#occt-与几何诊断)读拓扑、容差及诊断资料。[第三阶段](#图形学与三维可视化)再接入显示。首轮选读的内容，回到主课时仍按[完整范围](LEARNING_PLAN.md#系统深化)做题和验收。

### 线性代数

| 用途 | 推荐资料 | 怎么用 |
|---|---|---|
| 主课 | [MIT 18.06 · 2010 春季](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · [34 讲视频](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/video_galleries/video-lectures/) · [双语字幕版](https://www.bilibili.com/video/BV1xQ4y1Z7AY/) | 按[线代分段计划](LEARNING_PLAN.md#线性代数怎么接入原型)学。首轮先用方程、矩阵、基、秩、投影与行列式 |
| 主教材 | [Strang《线性代数导论》第 5 版中译本](https://xuanshu.hep.com.cn/front/h5Mobile/bookDetails?bookId=6620038b74ce561611bd9f10) · [MIT 第 4、5 版章节对照](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/readings/) | 先读向量、线性组合与方程组。按主题对照视频和教材，教学日历序号与视频讲次有差异 |
| 自学与习题 | [MIT 18.06SC](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/) · [第一讲与练习](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/pages/ax-b-and-the-four-subspaces/the-geometry-of-linear-equations/) | 正课只看一遍。先独立做题，再查助教讲解和答案。2010 年作业按第 4 版题号布置，使用第 5 版时按主题选对应习题或 SC 练习 |
| 几何直觉 | [3Blue1Brown《线性代数的本质》双语合集](https://www.bilibili.com/video/BV1ys411472E/) · [原站](https://www.3blue1brown.com/topics/linear-algebra) | 配合基、线性变换、行列式与特征向量，先预测变换结果再看动画 |
| 空间几何 | [吕林根、许子道《解析几何》第 5 版](https://xuanshu.hep.com.cn/front/book/findBookDetails?bookId=5bc22e30f18f967ee7f37856) | 向量、坐标、点线面、位置关系与常见二次曲面。用同一组点验证手算和程序的变换结果 |

### 编程与计算机基础

| 起点 | 第一轮怎么用 |
|---|---|
| [CS50x 2026](https://cs50.harvard.edu/x/2026/) · [大纲](https://cs50.harvard.edu/x/2026/syllabus/) | Week 1–5 的 C 原题，见[课程说明](courses/cs50x-c/README.md) |
| [CS106L Spring 2025](https://web.stanford.edu/class/archive/cs/cs106l/cs106l.1256/) · [PPP 第 3 版](https://www.stroustrup.com/programming.html) | 以 CS106L 和原作业为主，PPP 补缺。关注生命周期、移动、RAII、容器与迭代器 |
| [CSAPP 第 3 版](https://csapp.cs.cmu.edu/3e/) · [CS106B Spring 2025](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/) | 先查 CSAPP 的数据表示、浮点与内存布局，结合 CS106B 的复杂度、基本容器与遍历练习 |

### 规格、验证与独立学习

- [南京大学《生成式软件工程》](https://jyywiki.cn/GSE/2026/) · [第 1 讲视频](https://www.bilibili.com/video/BV1pb8o6yE8f/) · [官方讲义](https://jyywiki.cn/GSE/2026/lect1.md) · [学生整理的图文讲义](https://blog.simona.plus/lecture-to-notes/index.html#course=nju-gse-2026)。用 Intent、Spec、Impl 检查自己写的实验，遇到表述差异以原课为准。
- 设计实验前选读[需求与架构](https://jyywiki.cn/GSE/2026/lect7.md)，设计反例时看[软件质量保障 1](https://jyywiki.cn/GSE/2026/lect11.md) 和 [2](https://jyywiki.cn/GSE/2026/lect12.md)。先写下可推翻自己判断的输入，运行后解释结论适用到哪里。
- [Peter Naur · Programming as Theory Building](https://www.sciencedirect.com/science/article/pii/0165607485900328)（选读）。复盘时合上代码，尝试解释设计理由，以及需求变化时应修改哪里。

### 从几何到画面

按[实践顺序](LEARNING_PLAN.md#实践顺序)查阅。以下源码链接以 OCCT `V7_9_0` 为索引，实验先核对实际 7.9.x 补丁版本，调试以匹配的头文件、源码和构建结果为准。

#### 数学与几何计算基础

| 练习 | 资料入口 |
|---|---|
| 从控制台开始 | [CMake 教程](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) · 先用自写的小程序核对手算值。学习矩阵分解时可用 [Eigen 线性代数教程](https://libeigen.gitlab.io/eigen/docs-nightly/group__TutorialLinearAlgebra.html) 做独立对照 |
| 核对点、向量和坐标变换 | [gp_Pnt](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/gp/gp_Pnt.hxx) · [gp_Vec](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/gp/gp_Vec.hxx) · [gp_Trsf](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/gp/gp_Trsf.hxx) |
| 认识模型，区分曲线与边、曲面与面 | [Introduction](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/introduction/introduction.md) · [Modeling Data](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/modeling_data/modeling_data.md) |
| 比较精确解和浮点结果 | 配合 CSAPP 第 2 章读 [FNC 的条件数与敏感性](https://fncbook.com/conditioning/)。用《解析几何》的直线与平面题，改变角度或坐标尺度，分别核对输入扰动和计算误差 |

#### OCCT 与几何诊断

| 练习 | 资料入口 |
|---|---|
| 构造模型，遍历拓扑，读写 STEP | [Bottle 教程](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/tutorial/tutorial.md) · [Modeling Algorithms](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/modeling_algos/modeling_algos.md) · [STEP Translator](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/step/step.md) |
| 核对共享边、位置与方向 | [TopoDS_Shape](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/TopoDS/TopoDS_Shape.hxx) · [TopExp](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/TopExp/TopExp.hxx)。对同一方盒比较逐面遍历和去重映射，解释边出现次数的差别 |
| 识别平面轮廓与孔的候选面 | [BRepTools](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRepTools/BRepTools.hxx) · [BRepAdaptor_Surface](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRepAdaptor/BRepAdaptor_Surface.hxx)。对照外环、内环和曲面类型，用局部圆柱面检验识别条件 |
| 判断近共线、相交与边界 | [Mount 计算几何讲义](https://www.cs.umd.edu/class/fall2021/cmsc754/lectures.html) · [Shewchuk 稳健几何谓词](https://www.cs.cmu.edu/~quake/robust.html) · [Precision](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/Precision/Precision.hxx)。先区分几何判定的符号、浮点误差和模型允许的偏差 |
| 缩小失败输入，跟踪源码 | [BRepCheck_Analyzer 接口](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRepCheck/BRepCheck_Analyzer.hxx) · [BRepCheck_Analyzer.cxx](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRepCheck/BRepCheck_Analyzer.cxx) · [调试与性能分析](https://missing.csail.mit.edu/2020/debugging-profiling/)。用同一对异常与正常模型比较报告和几何量，后续接[修复与布尔运算](#建模与渲染) |

#### 图形学与三维可视化

| 练习 | 资料入口 |
|---|---|
| 学变换与投影 | [GAMES101](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html) 第 1–4 讲 · [作业 0 说明](https://games-cn.org/wp-content/uploads/2023/10/pa0.pdf) · [作业 0](https://games-cn.org/forums/topic/graphics-intro-hw0/) · [作业 1](https://games-cn.org/forums/topic/graphics-intro-hw1/) |
| 建立窗口，画第一个三角形 | [LearnOpenGL](https://learnopengl.com/) · [创建窗口](https://learnopengl.com/Getting-started/Creating-a-window) · [渲染循环](https://learnopengl.com/Getting-started/Hello-Window) · [顶点与索引](https://learnopengl.com/Getting-started/Hello-Triangle) · [GLSL](https://learnopengl.com/Getting-started/Shaders) |
| 在 OpenGL 里复现同一组变换 | [变换](https://learnopengl.com/Getting-started/Transformations) · [坐标空间](https://learnopengl.com/Getting-started/Coordinate-Systems) · [相机](https://learnopengl.com/Getting-started/Camera) |
| 验证光栅化、深度、插值和着色 | GAMES101 第 5–9 讲 · [作业 2](https://games-cn.org/forums/topic/graphics-intro-hw2/) · [作业 3](https://games-cn.org/forums/topic/graphics-intro-hw3/) 基础部分 · [往期作业与更正汇总](https://games-cn.org/forums/topic/allhw/) |
| 分开检查贴图、明暗、遮挡和缺面 | [纹理](https://learnopengl.com/Getting-started/Textures) · [基础光照](https://learnopengl.com/Lighting/Basic-Lighting) · [深度测试](https://learnopengl.com/Advanced-OpenGL/Depth-testing) · [面剔除](https://learnopengl.com/Advanced-OpenGL/Face-culling) |
| 从 OCCT 的面取得三角形 | [Mesh 指南](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/mesh/mesh.md) · [BRep_Tool::Triangulation](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRep/BRep_Tool.hxx) · [Poly_Triangulation](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/Poly/Poly_Triangulation.hxx) |
| 选择窗口与交互方式 | 简单窗口可用 [GLFW](https://www.glfw.org/docs/latest/quick.html)。需要交互时学 [Qt Widgets](https://doc.qt.io/qt-6/widgets-getting-started.html) 的控件、布局与信号槽，结合 [QOpenGLWidget](https://doc.qt.io/qt-6/qopenglwidget.html) 和 [Hello GL2](https://doc.qt.io/qt-6/qtopengl-hellogl2-example.html) 核对渲染与资源生命周期 |
| 联调查看器 | [OCCT Visualization](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/visualization/visualization.md) 对照 AIS 显示与选择，使用同一几何核验自写的 OpenGL 显示 |

作业如有不同版本，先核对题面、勘误和框架。课程页面可从 GAMES101 主页进入。受限框架、答案和测试只在相应课程环境使用。查看器使用独立代码与合成或许可明确的模型。

## 计算机与工程

首轮用过的教材继续用同一版本。系统深化按[各门课程的完整范围](LEARNING_PLAN.md#计算机基础与软件工程)选择作业和实验。

| 课程 | 主材料和练习 |
|---|---|
| 现代 C++ | CS106L 与 PPP 之后，结合 [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)、cppreference 的[生命周期](https://en.cppreference.com/w/cpp/language/lifetime.html)与[容器失效规则](https://en.cppreference.com/w/cpp/container.html)，用 [Compiler Explorer](https://godbolt.org/) 对照对象布局、拷贝与编译结果 |
| 数据结构 | [CS106B Spring 2025](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/) · [讲次](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/lecture_index) · [原作业说明](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1256/about_assignments)。覆盖 7 次主要作业涉及的能力，区分教学库与 STL |
| 离散数学 | [MIT 6.042J](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/) 的证明、归纳、递推、图、计数与概率题。为几何遍历写终止与无遗漏证明 |
| 算法设计 | [MIT 6.006](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) · [习题与解答](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/assignments/)。重点补充图算法、动态规划和复杂度分析 |
| 系统 | [CSAPP 第 3 版](https://csapp.cs.cmu.edu/3e/) · [15-213 课表](https://www.cs.cmu.edu/afs/cs/academic/class/15213-s25/www/schedule.html) · [自学实验](https://csapp.cs.cmu.edu/3e/labs.html) · [章节组织](https://csapp.cs.cmu.edu/3e/courses.html)。重点 Data、Cache、Malloc Lab，Shell、Architecture 按需。[Dr.Dng CSAPP 讲解](https://www.bilibili.com/video/BV1hf4y1P7qW/) 用作辅助 |
| 操作系统 | [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [原书配套练习](https://pages.cs.wisc.edu/~remzi/OSTEP/Homework/homework.html)。先推算调度与分页，再用模拟器核对。并发增加手写同步练习，持久化关注文件系统及一致性 |
| 软件工程 | [Sommerville《软件工程》第 10 版](https://www.pearson.com/en-us/pearsonplus/p/9780137503148) · [配套材料](https://software-engineering-book.com/intro/) · [视频](https://software-engineering-book.com/videos/)。选第 4–7、22–23 章的需求、建模、接口和风险分析题。 |
| 设计与调试 | [《软件设计的哲学》讨论页](https://web.stanford.edu/~ouster/cs190-winter23/lectures/aposd/) · [CS190](https://web.stanford.edu/~ouster/cs190-winter23/) · [PrimeGenerator](https://web.stanford.edu/~ouster/cs190-winter23/lectures/primes/) · [CMU 17-313](https://cmu-313.github.io/)。按需查阅模块边界、规格与设计练习。 [Missing Semester](https://missing.csail.mit.edu/2020/debugging-profiling/) 用于调试与性能分析 |

## 数学与几何

| 课程 | 主材料和练习 |
|---|---|
| 线性代数 | 继续 MIT 18.06 [10 套作业](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/)与[考试原卷](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/)，覆盖四个基本子空间、最小二乘、QR、特征分解、正定矩阵、SVD |
| 解析几何 | 继续《解析几何》第 5 版中的轨迹、二次曲线与曲面、一般方程及坐标变换习题 |
| 单变量微积分 | [MIT 18.01SC](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/) · [原题库](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/resources/problem-sets/)。按单元练极限、微分应用、积分、弧长、级数与 Taylor 误差 |
| 多元微积分 | [MIT 18.02SC](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) · [原题库](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/resources/problem-sets/)。保留综合题，覆盖偏导、约束极值、换元、重积分、曲线曲面积分与定向 |
| 数值计算 | [Fundamentals of Numerical Computation](https://fncbook.com/) 第 1–5 章选题，涵盖[条件与稳定性](https://fncbook.com/conditioning/)、线性系统、[QR 与拟合](https://fncbook.com/qr/)、[求根](https://fncbook.com/newton/)、插值、[差分](https://fncbook.com/finitediffs/)与[数值积分](https://fncbook.com/integration/) |
| 计算几何 | [Erickson · CS 497](https://jeffe.cs.illinois.edu/teaching/497geom/) · [Mount CMSC 754 讲义](https://www.cs.umd.edu/class/fall2021/cmsc754/lectures.html) · [Shewchuk · Robust Predicates](https://www.cs.cmu.edu/~quake/robust.html)。配合求交、剖分、空间搜索和近共线反例 |
| CAGD | [Shene 讲义](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/) · [Bézier 原题](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/Bezier/problems.html) · [B 样条原题](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/B-spline/problems.html) · [Farin 第 5 版](https://www.farinhansford.com/books/cagd/toc.html)。从求值、细分、插结到有理曲线、曲面、插值和逼近。先独立计算，再用 OCCT 核验 |
| 微分几何 | [UCLA Math 120A 讲义](https://www.math.ucla.edu/~sucharit/120A-notes.html) 第 3–4、13、19 讲起，学习曲率、挠率和基本形式。用 [CMU 离散微分几何](https://www.cs.cmu.edu/~kmcrane/Projects/DDG/) 对照网格上的几何量 |

## 建模与渲染

| 问题 | 深化材料 |
|---|---|
| 构造、变换、求交、定位布尔运算失败 | [Modeling Algorithms](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/modeling_algos/modeling_algos.md) · [Boolean Operations](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/specification/boolean_operations/boolean_operations.md) |
| 检查形体有效性与修复副作用 | [BRepCheck_Analyzer](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/src/BRepCheck/BRepCheck_Analyzer.hxx) · [Shape Healing](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/shape_healing/shape_healing.md) |
| 显示、选择和数据交换 | [User Guides](https://github.com/Open-Cascade-SAS/OCCT/blob/V7_9_0/dox/user_guides/user_guides.md) · [Quaoar 第 4 集](https://www.youtube.com/watch?v=PXkv7fmURnI) · [第 7 集](https://www.youtube.com/watch?v=ie7UCyg_b4Q) · [第 8 集](https://www.youtube.com/watch?v=qGPxaqyNMRE) |
| 观察上层建模与重算 | [FreeCAD](https://github.com/FreeCAD/FreeCAD) · [Part Box 示例](https://github.com/FreeCAD/FreeCAD/blob/main/src/Mod/Part/App/FeaturePartBox.cpp)，按示例所用版本核对 |
| 几何表示与网格处理 | GAMES101 几何部分 · [作业 4](https://games-cn.org/forums/topic/graphics-intro-hw4/)。配合曲线求值、细分与网格简化。数学与光栅化可查《Fundamentals of Computer Graphics》第 4 版 |
| 实时渲染 | 从 LearnOpenGL 的光照、材质和多光源继续到[模型加载](https://learnopengl.com/Model-Loading/Model)、[帧缓冲](https://learnopengl.com/Advanced-OpenGL/Framebuffers)、混合、模板测试、[实例化](https://learnopengl.com/Advanced-OpenGL/Instancing)与[抗锯齿](https://learnopengl.com/Advanced-OpenGL/Anti-Aliasing) |

## 方向扩展

<details>
<summary>CAM、Qt 与高级渲染</summary>

- [机械制造技术基础](https://www.icourse163.org/course/detail.htm?cid=1003482003) · [机械 CAD/CAM 技术](https://www.cmpedu.com/books/book/5606280.htm) · [LinuxCNC 五轴运动学](https://linuxcnc.org/docs/stable/html/motion/5-axis-kinematics.html)。核对定位、公差、刀位与坐标系。
- [OCCT Qt samples](https://github.com/Open-Cascade-SAS/OCCT/tree/V7_9_0/samples/qt)。需要拓扑树、交互选择或属性查询时对照官方示例。
- GAMES101 选读 BVH、光线追踪、材质和动画。LearnOpenGL 选读高级光照、阴影、HDR、PBR 与延迟渲染。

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
