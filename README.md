# 上市公司年报智能分析流水线

从上市公司年报 PDF 自动提取三大财务报表、标准化科目、计算核心指标、执行勾稽校验与异常检测，并生成可复核的结构化基准包与 Markdown 分析报告。

## 项目简介

本流水线面向 A 股上市公司年度报告（PDF）的自动化财务分析。输入为年报 PDF，输出标准化财务数据、财务指标、勾稽校验结果、异常清单与基于大模型（DeepSeek，可选）的 Markdown 分析报告。

产物以"证据链"形式保留页码与原文——每个数字都能回溯到源 PDF 的页，任何异常结论都可复核。流水线采用两阶段批处理：先并行解析 PDF（IO 密集），再串行做指标与规则（计算密集），兼顾吞吐与正确性。

## 功能特性

| 能力 | 说明 |
| --- | --- |
| PDF 报表提取 | 自动识别合并资产负债表 / 利润表 / 现金流量表，保留页码与表格位置 |
| 关键信息提取 | 审计意见、归母净利润、扣非归母净利润、非经常性损益合计、现金分红、总股本、合并范围变化 |
| 科目标准化 | `mapping/subject_map.csv` 把不同公司报表科目统一为标准科目 |
| 财务指标计算 | 流动比率、现金流量比率、资产负债率、产权比率、毛利率及同比 pp、营业现金比率、资本积累率、ROE、净利率、周转率、净现比等 |
| 勾稽校验 | 资产负债表平衡、负债分项之和、营业利润勾稽、净利润勾稽、现金净增加勾稽、未分配利润勾稽、营收现金含量、成本现金支付、连续期勾稽 |
| 异常规则引擎 | 阈值告警、审计意见非标、退市风险、持续经营、利润现金流背离、非经常性损益占比、会计口径变化、环比骤变、纸面利润 |
| 行业特性豁免 | `mapping/industry_profile.csv` 对特定行业常见异常降级，避免误报 |
| LLM 归因分析 | DeepSeek 生成专业财务报告（事实 / 逻辑链 / 推测 / 核查路径）；未配置 Key 自动回退规则版 |
| 结构化输出 | 基准包 JSON + 多个 CSV，便于批量汇总与二次开发 |
| 源文件一致性修复 | 自动修正"负债合计 ≠ 流动负债 + 非流动负债"等内部不一致，报告中留痕 |

## 技术架构

```
main.py（总入口，两阶段批处理）
  │
  ├── Step1  step1_extract.py        多进程并行解析 PDF（IO 密集）
  │           ├── extract_financial_datav2.py   三张报表提取核心
  │           └── extract_key_info.py          关键辅助信息
  │
  ├── Step2  step2_standardize.py     科目标准化（subject_map.csv）
  ├── Step3  step3_indicators.py      财务指标计算
  ├── Step4  step4_rules.py           勾稽校验 + 异常规则引擎
  ├── Step5  step5_llm_report.py      LLM 报告（可选，Key 缺失回退规则版）
  └── Step6  step6_structured.py      结构化基准包输出
```

- `config.py` 统一管理路径、API（读环境变量）、阈值与并行度
- `company_meta.py` 解析公司元数据（股票代码 + 所属行业）
- `output/<公司：报告期>/03_指标结果.csv` 是下游比对的唯一基准来源（只读，绝不写入）

## 项目结构

```
├── main.py                     # 总入口：两阶段批处理
├── config.py                  # 全局配置（路径、API、阈值、并行度）
├── company_meta.py            # 公司元数据解析（股票代码 + 行业）
├── extract_financial_datav2.py # PDF 三张报表提取核心
├── extract_key_info.py        # 关键辅助信息提取
├── step1_extract.py           # Step1：并行解析 PDF
├── step2_standardize.py       # Step2：科目标准化
├── step3_indicators.py        # Step3：指标计算
├── step4_rules.py             # Step4：勾稽与异常规则
├── step5_llm_report.py        # Step5：LLM 报告生成
├── step6_structured.py        # Step6：结构化基准包输出
├── mapping/
│   ├── subject_map.csv        # 科目映射表
│   ├── industry_keywords.csv  # 行业关键词
│   ├── industry_profile.csv   # 行业画像（豁免规则）
│   └── company_meta.csv       # 公司元数据
├── files/                     # 输入年报 PDF
├── output/                    # 产物（CSV / JSON / MD，按公司分目录）
└── requirements.txt
```

## 环境要求

- **Python** ≥ 3.10
- 依赖：`pandas`、`pdfplumber`、`openai`（`pip install -r requirements.txt`）
- LLM 报告需要 DeepSeek API Key（可选，未配置自动回退规则版报告）

## 安装与启动

```bash
pip install -r requirements.txt

# 处理 files/ 下全部年报
python main.py

# 只处理指定公司
python main.py --company 贵州茅台
```

### 配置项

| 配置 | 说明 |
| --- | --- |
| `files/` | 输入年报 PDF 放这里（`<公司>：<年份>年年度报告.pdf`） |
| `output/` | 产物目录，按 `output/<公司：报告期>/` 分目录 |
| DeepSeek API Key | 环境变量配置（`config.py` 读取）；未配置则用规则版报告 |
| 并行度 | `config.py` 中调整 Step1 多进程进程数 |

## 使用指南

1. 把年报 PDF 放入 `files/`，命名建议 `<公司>：<年份>年年度报告.pdf`
2. 运行 `python main.py`，流水线自动完成提取 → 标准化 → 指标 → 规则 → 报告
3. 查看产物：
   - `01_关键信息.csv` / `01_原始提取.csv` / `01_审计汇总.csv` / `01_错误日志.csv`
   - `02_标准化数据.csv` 标准化后的三张报表
   - `03_指标结果.csv` 指标结果（下游比对基准）
   - `04_异常清单.csv` 异常与豁免记录
   - `05_证据链.json` 每个数字的页码与原文
   - `06_分析报告.md` LLM / 规则版分析报告
   - `07_结构化基准包.json` 下游消费的结构化产物

## 常见问题

**Q：提取某张报表失败？**
A：查看 `01_错误日志.csv`；常见原因：报表版式非标准、科目名未收录。新增科目映射加到 `mapping/subject_map.csv`。

**Q：指标结果里出现奇怪数值？**
A：先看 `04_异常清单.csv` 是否已被行业豁免；再核对 `02_标准化数据.csv` 原始值；必要时回溯 `05_证据链.json` 到源 PDF 页。

**Q：LLM 报告没生成？**
A：未配置 DeepSeek Key 时自动回退规则版报告，属预期行为；配置 Key 后重新运行 Step5。

**Q：想批量处理很多公司？**
A：`main.py` 已按两阶段批处理设计，PDF 全部放入 `files/` 即可；Step1 多进程并行，吞吐由 CPU 核数决定。

**Q：负债合计与流动 + 非流动不等？**
A：流水线会自动检测并修正这类内部不一致，修正记录留在报告中留痕（源文件一致性修复）。

## 设计思路

- **两阶段批处理**：先并行解析 PDF，再串行做指标与规则，吞吐与正确性兼顾
- **口径统一优先**：不同公司科目名千差万别，标准化层是流水线的地基
- **可复核的证据链**：每个数字保留页码与原文，异常结论可回溯到源 PDF 页
- **LLM 可插拔**：大模型只负责归因叙述，判定逻辑全在规则引擎，Key 缺失不影响主流程

## 技术栈

Python · pdfplumber · pandas · DeepSeek（可选）· 多进程批处理

## 许可证

MIT
