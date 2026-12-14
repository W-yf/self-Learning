# 当前状态

本文件是唯一总进度、课程索引和接续入口。范围见 [学习计划](LEARNING_PLAN.md)，资料见 [RESOURCES](RESOURCES.md)，路线见 [学习路线图](docs/learning-roadmap.svg)与[可缩放版](docs/learning-roadmap.html)。

```yaml
last_updated: 2026-12-14
current_day: 1
completed_learning_days: 0
progress_scope: current_learning_plan
current_stage: core_programming_foundations
current_stage_status: first_exercise_assigned
plan_revision: cpp_computational_geometry_occt
plan_review_status: approved
plan_approved_at: 2026-12-14
repository_role: learning_overview
course_repository_strategy: single_repository_course_directories
ideal_weekly_hours_core: 3
ideal_weekly_hours_math: 2
ideal_weekly_hours_application: 2
ideal_weekly_hours_total: 7
weekly_hours_flexible: true
occt_version: 7.9.x
next_task: attempt_cs50x_2026_mario_more_independently
sync_verification: compare_HEAD_origin_main_and_remote_main
remote_fetched_at: 2026-12-14
```

## 当前安排

处于[学习计划](LEARNING_PLAN.md)第一阶段。先建立 C++ 生命周期、向量与坐标变换、OCCT 几何和拓扑之间的联系。每周弹性安排 7 小时，上方分配仅对应当前阶段。

- **已启动** CS50x 2026 C 补缺，首题待独立尝试。尚无完成证据，已完成学习日为 0。
- **尚未开课** 数学与 OCCT。实际启动时再创建课程目录、登记版本与原题。
- **本轮仅调整计划** 算法与计算几何前移，线程池、完整渲染实践和 CUDA 后置选修。没有增加学习日或调整掌握层级。

## 课程目录索引

| 课程与版本 | 范围与入口 | 当前成果及下一步 |
|---|---|---|
| CS50x 2026 C 补缺 | Week 1–5 按缺口选原题；[课程 README](courses/cs50x-c/README.md) | 首题 Mario（more comfortable）待独立尝试，无完成证据；代码与原始验证保留在个人 CS50 codespace，公开目录只整理不含解答的笔记与验证摘要 |

## 下一学习会话

1. **编程，参考 3 小时**。按[课程 README](courses/cs50x-c/README.md)独立尝试 Mario（more comfortable），核对课程验证结果。根据原题暴露的缺口选学数组、指针、内存与调试，随后进入 CS106L 的引用、生命周期与 RAII。
2. **数学，参考 2 小时**。从 MIT 18.06 的线性方程和矩阵运算起步，用 3Blue1Brown 辅助理解。按 Strang 第 4 版题号做原题，结合解析几何练习向量和坐标变换。
3. **几何实践，参考 2 小时**。先读 OCCT Introduction 和 Modeling Data，辨认点、曲线、边与面。运行示例前核对实际 7.9.x 补丁版本和构建环境，再用 Bottle 示例观察拓扑遍历、位置与方向。
4. 每条线按实际进展衔接。小节结束后整理课程笔记、证据链接和下一步，区分独立完成、提示后完成、AI 生成与示例运行。

## 同步与跨电脑接续

操作步骤和新对话提示词见 [README](README.md#两台电脑同步与接续学习)。本次调整覆盖计划、资源、总览、状态与两版路线图。跨设备接续时检查工作区，核对本地 HEAD、origin/main 和远程 main 的提交。保留本机未跟踪配置 `CppProperties.json`，不作为跨设备依赖。

1. 先检查分支、上游和本地改动。保留未同步内容，条件允许时运行 `git pull --ff-only`，再读本文件与[课程 README](courses/cs50x-c/README.md)。
2. CS50 codespace 尚未实际核验，首次进入先按课程说明完成准备。作业代码和原始验证材料留在课程环境，公开目录仅保存不含解答的笔记和必要验证摘要。
