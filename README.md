# self-Learning

用 C++ 独立解决三维几何问题。先在控制台核对数学推导，再用 OCCT 识别轮廓、复现几何误判，最后把同一批模型和计算结果接入 OpenGL 查看器。需要交互时再引入 Qt。

**三维实验原型由学习者手写。** 从视频、教材和原题出发，先预测结果，再亲自编码、调试和验证。AI 用于答疑、逐步提示、审查与补充反例，默认不代写。隔一段时间换个问题独立重做，检验能否迁移所学。

| 学习层次 | 做到什么 |
|---|---|
| [最小核心](LEARNING_PLAN.md#最小核心) | 数学与几何计算基础 → OCCT 与几何诊断 → 图形学与三维可视化。首轮约 310–470 小时 |
| [系统深化](LEARNING_PLAN.md#系统深化) | 保留完整的计算机与数学课程，深化轮廓识别、B-rep 诊断与修复、规模化优化。三类主干从起步累计 1,520–2,415 小时，重合内容只计一次，图形与集成独有学时另计 |
| [方向扩展](LEARNING_PLAN.md#方向扩展) | 根据实际问题选择几何内核、渲染或并行计算等方向 |

**继续学习**　先读 [STATUS](STATUS.md) 和当前课程 README。查阅[学习计划](LEARNING_PLAN.md)、[学习资源](RESOURCES.md)或直接看[线代视频与教材](RESOURCES.md#线性代数)、[原型实践顺序](LEARNING_PLAN.md#实践顺序)和[学习与验证方法](LEARNING_PLAN.md#学习与验证)。

[可缩放路线图](docs/learning-roadmap.html) · [SVG 原图](docs/learning-roadmap.svg) · [协作与公开规则](AGENTS.md)

![C++、计算几何与三维可视化学习路线](docs/learning-roadmap.svg)

## 两台电脑同步与接续学习

首次使用时运行 `git clone <仓库地址> self-Learning`，把占位符换成克隆地址。已有仓库直接进入根目录。

**开始前**运行以下命令。若有未同步内容或分支分叉，先核对并保留改动。确认可以快进后再拉取。

```powershell
git status --short --branch
git branch -vv
git pull --ff-only
```

同步后先读 [STATUS](STATUS.md) 和当前课程 README。课程环境按对应说明准备。换设备前确认课程作业已保存在指定环境。

**结束时**整理课程成果和总进度。逐文件检查差异与公开范围。获得提交和推送授权后，只暂存审阅过的路径，运行 `git diff --cached --check` 并复核暂存区。推送后用以下命令核对三个提交号和工作区。

```powershell
git rev-parse HEAD origin/main
git ls-remote origin refs/heads/main
git status --short --branch
```

## 新会话接手

- **学习会话**　按 AGENTS.md 接手，从 STATUS.md 的下一步和课程 README 继续。用原题和实验验证，小节结束后整理证据。
- **管理会话**　按 AGENTS.md 接手，检查计划、资料和课程成果。按实际证据维护 STATUS.md。
- 如需本轮同步，可在请求中注明「授权在检查后提交并推送本轮指定文件，保留无关修改，不强推或重写历史」。
