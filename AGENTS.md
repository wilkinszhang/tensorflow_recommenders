# 仓库贡献指南（Repository Guidelines）

## 项目结构

Python 源码位于 `tensorflow_recommenders/`。请按功能将代码放入对应的子目录。

- `layers/` 存放可复用的 Keras 组件。
- `tasks/` 定义排序和召回任务的优化目标。
- `metrics/` 实现评估指标。
- `models/` 定义模型基类和通用接口。
- `experimental/` 存放实验性功能。

新增公开 API 时，请检查相应子包的 `__init__.py`，确认是否需要导出新接口。
教程笔记本位于 `docs/examples/`，配图位于 `assets/`。
`tools/` 包含 API 文档生成工具和构建脚本。

## 本地环境与构建

请先激活独立的 Python 环境，再从仓库根目录执行以下命令。

- `python -m pip install -e . pytest flake8 pylint` 以可编辑模式安装本项目，并安装测试和代码检查工具。
- `python -m pip install -e ".[docs]"` 安装 Linux 测试工作流所需的额外依赖，包括召回测试使用的 ScaNN。
- `python -m pip wheel . --no-deps -w dist` 构建 wheel 安装包并将其写入 `dist/`。

本项目需要 Keras 2。使用 TensorFlow 2.16 或更高版本时，请在启动 Python 前设置环境变量。
在 PowerShell 中执行 `$env:TF_USE_LEGACY_KERAS = "1"`，在 Bash 中执行 `export TF_USE_LEGACY_KERAS=1`。

## 代码风格与静态检查

Python 代码每级缩进两个空格，每行不超过 80 个字符。模块、函数和变量使用
`snake_case` 命名，类使用 `PascalCase` 命名。参照同一模块中的示例编写类型注解和
Google 风格的文档字符串。

运行 `flake8 . --select=E9,F63,F7,F82` 可在本地执行与推送工作流相同的检查。
提交拉取请求（PR）后，工作流还会用 Pylint 检查有改动的 Python 文件。
例如，要检查召回任务模块，可运行
`pylint --rcfile=.pylintrc tensorflow_recommenders/tasks/retrieval.py`。

## 测试

测试文件与被测模块放在同一目录，文件名采用 `*_test.py` 格式。测试类继承
`tf.test.TestCase`，测试方法以 `test_` 开头。比较浮点张量时使用
`self.assertAllClose`。每次修复缺陷时，请补充相应的回归测试。持续集成（CI）
未设置最低测试覆盖率要求。

- `python -m pytest tensorflow_recommenders/tasks/retrieval_test.py` 仅运行召回任务测试。
- `python -m pytest -v` 运行全部测试并显示详细结果。

## 提交与拉取请求

提交标题沿用仓库常见的简短祈使句，例如 `Add Unified Embedding tutorial.`
请在 PR 中说明改动内容，附上相关 Issue 的链接，并列出已运行的测试。

贡献者本人或其雇主须签署 [Google 贡献者许可协议（CLA）](https://cla.developers.google.com/)。
所有改动都须通过 GitHub PR 接受代码审查。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
