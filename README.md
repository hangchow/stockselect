# stockselect

基于公开持仓数据整理可筛选股票池。当前仓库主要包含 ValueSider 投资人持仓抓取脚本、对应测试，以及同步到仓库内的汇总 CSV。

## 项目初始化

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

如果想验证本地环境和核心逻辑，可运行：

```bash
python -m unittest discover -s tests
```

## 快速开始

抓取并汇总 ValueSider 投资人持仓：

```bash
./.venv/bin/python fetch_valuesider_holdings.py
```

说明：

- 运行期临时文件默认写到 `output/tmp/valuesider`
- 主统计结果默认发布到 `output/valuesider`
- 如果把 `--output-dir` 改到别处，但不想同步回默认目录，可加 `--no-publish`

## 文档入口

- `README_fetch_valuesider_holdings.md`：ValueSider 抓取脚本的用途、参数说明和输出文件说明
- `fetch_valuesider_holdings.py`：当前主脚本入口
- `tests/test_fetch_valuesider_holdings.py`：数据清洗、汇总和发布逻辑的测试

## 目录概览

- `output/tmp/`：运行期临时输出
- `output/valuesider/`：仓库内保留的汇总结果
- `tests/`：测试代码
