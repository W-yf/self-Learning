# self-Learning

用 C++ 和 OCCT 7.9.x 练习计算几何。围绕轮廓与特征识别、B-rep 诊断与修复、规模化性能优化，逐步学会独立定位问题、验证正确性和解释性能差异。

| 想做什么 | 从哪里开始 |
|---|---|
| 继续学习 | [当前进度、课程目录和下一步](STATUS.md) |
| 了解学习安排 | [四阶段计划与验收标准](LEARNING_PLAN.md) · [可缩放路线图](docs/learning-roadmap.html) |
| 找原题和示例 | [课程、教材与官方文档](RESOURCES.md) |
| 整理或提交成果 | [协作、证据与公开规则](AGENTS.md) |

![C++、计算几何与 OCCT 学习路线](docs/learning-roadmap.svg)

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
