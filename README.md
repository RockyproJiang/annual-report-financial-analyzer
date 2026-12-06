# 上市公司年报智能分析流水线

从上市公司年报 PDF 自动提取三大财务报表、标准化科目、计算核心指标、执行勾稽校验与异常检测，并生成可复核的结构化基准包与 Markdown 分析报告。

## 是什么

面向 A 股年报的批处理分析流水线：输入 PDF 年报，输出标准化财务数据、指标结果、勾稽校验、异常清单与 LLM 分析报告。产物以"证据链"形式保留页码与原文，每一步可回溯到源文件。

## 功能

- **PDF 报表提取**：自动识别合并资产负债表 / 利润表 / 现金流量表，保留页码与表格位置
- **关键信息提取**：审计意见、归母净利润、扣非归母净利润、现金分红、总股本、合并范围变化等
- **科目标准化**：`mapping/subject_map.csv` 把不同公司的报表科目统一为标准科目
- **财务指标计算**：流动比率、资产负债率、毛利率、ROE、净利率、周转率、净现比等
- **勾稽校验**：报表平衡、营收现金含量、成本现金支付、连续期勾稽等九项
- **异常规则引擎**：阈值告警、审计非标、退市风险、利润现金流背离、纸面利润等
- **行业特性豁免**：`mapping/industry_profile.csv` 对特定行业常见异常降级，避免误报
- **LLM 归因分析**：调用 DeepSeek 生成专业财务报告；未配置 API Key 时自动回退规则版
- **结构化输出**：基准包 JSON + 多个 CSV，便于批量汇总与二次开发

## 项目结构

```
├── main.py                     # 总入口：两阶段批处理
├── config.py                  # 全局配置（路径、API 读环境变量、阈值、并行度）
├── company_meta.py            # 公司元数据解析（股票代码 + 行业）
├── extract_financial_datav2.py # PDF 三张报表提取核心
├── extract_key_info.py        # 关键辅助信息提取
├── step1_extract.py           # Step1：并行解析 PDF
├── step2_standardize.py       # Step2：科目标准化
├── step3_indicators.py        # Step3：指标计算
├── step4_rules.py             # Step4：勾稽与异常规则
├── step5_llm_report.py        # Step5：LLM 报告生成
├── step6_structured.py        # Step6：结构化基准包输出
├── mapping/                   # 科目映射 / 行业画像 CSV
├── files/                     # 输入年报 PDF
├── output/                    # 产物（CSV / JSON / MD，按公司分目录）
└── requirements.txt
```

## 怎么用

```bash
pip install -r requirements.txt
# 可选：配置 DeepSeek（未配置则用规则版报告）
python main.py                 # 处理 files/ 下全部年报
python main.py --company 贵州茅台   # 只处理指定公司
```

输入 PDF 放入 `files/`，产物按 `output/<公司：报告期>/` 分目录输出；`03_指标结果.csv` 为下游比对的唯一基准来源（只读）。

## 设计思路

- **两阶段批处理**：先并行解析 PDF（IO 密集），再串行做指标与规则（计算密集），吞吐与正确性兼顾
- **口径统一优先**：不同公司科目名千差万别，标准化层是流水线的地基
- **可复核的证据链**：每个数字保留页码与原文，异常结论可回溯到源 PDF 页
- **LLM 可插拔**：大模型只负责归因叙述，判定逻辑全在规则引擎，Key 缺失也不影响主流程

## 技术栈

Python · pdfplumber · pandas · DeepSeek（可选）· 多进程批处理
