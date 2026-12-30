# 社科研究工具下载

五套工具涵盖论文审稿、文献综述、面板核查和回归结果展示。压缩包内附源文件、运行说明和虚构材料。点击下表链接即可下载，解压后请保留隐藏目录。两个实证工具只需 Python 3.10 或更新版本，无需联网。

[下载原四套工具（ZIP）](./Research-Skills.zip?raw=true)

| 工具与版本 | 下载 | 最小练习 |
| --- | --- | --- |
| JICEP 论文审稿，基于 7f18798 的课堂版 | [下载审稿工具](./jicep-review.zip?raw=true) | 从两页虚构论文中找出两处证据与结论不符的地方 |
| review-gen V4.1，课堂改进版 | [下载综述工具](./review-gen.zip?raw=true) | 在三条模拟文献记录中识别重复，说明纳入和排除理由 |
| FOMC 事件面板核查 1.0 | [下载面板工具](./fomc-panel-audit.zip?raw=true) | 在九行虚构面板中核对联合主键、事前测量和跨期样本 |
| 行业汇率暴露动态响应图 1.0 | [下载绘图工具](./fx-response-plot.zip?raw=true) | 分开显示三组估计值与区间，标明未估计的交易日 |
| Finance Referee 通用金融论文审稿 1.0 | [下载金融审稿 Skill](./finance-referee.zip?raw=true) | 用虚构论文按六维规则核查证据，逐条人工裁决，并比较多智能体完整与受限流程 |

## FOMC 事件面板核查

在解压后的 fomc-panel-audit 目录运行以下命令。

    python scripts/audit.py assets/panel.csv --require STMT --out demo-audit

检查 audit.json、issues.csv 和 by_horizon.csv。九行练习中应有五行符合条件，其余四行涉及重复、同日测量或缺失。各列的缺失可能重叠，按受影响的记录数核算样本损失。脚本只读原表，重复运行请给新的输出目录。

设计参考 [Awesome Econ AI Community 的 python-panel-data 1.0.0](https://github.com/meleantonio/awesome-econ-ai-stuff)。在面板标识和缺失诊断思路上增加公告日、行业和期限的联合检查、BetaDate 严格早于公告的要求，以及跨期限共同样本比对。代码和示例独立编写。

## 行业汇率暴露动态响应图

在解压后的 fx-response-plot 目录运行以下命令。

    python scripts/plot.py assets/estimates.csv --horizons 0,1,3,5 --out demo-plot

用浏览器打开 demo-plot/index.html，在三组交互项间切换。也可以直接查看 assets/example-output/ 中的示范结果。每个模型与交互项组合单独生成一幅 SVG。区间直接读取输入表，脚本不做回归。默认置信水平标签为 95%，应按原表调整。

下图只使用虚构练习数据，h = 3 未估计。

![虚构数据中的交互项及置信区间](./example-intervals.svg)

设计参考 [aj-geddes 的 Data Visualization](https://github.com/aj-geddes/useful-ai-prompts)。借鉴分组与统一量尺的思路，独立实现区间核对、缺期提示、离线筛选和矢量图导出。

两个工具均可将含 SKILL.md 的目录放到项目 .agents/skills/ 下使用。操作示例和各字段定义见对应的 SKILL.md。

## JICEP 论文审稿

在 Codex 中打开含 AGENTS.md 和 .agents 的 jicep-review 文件夹。准备 Python 3.12 或 3.13、Git 和一个可用模型。在独立的 Python 虚拟环境中执行以下命令。

    python -m pip install -r requirements.lock.txt
    python .agents/skills/jicep-review/scripts/jicep_review.py init

然后在 Codex 中发送下列请求。

> 使用 jicep-review 审稿 input/demo.pdf，编号 JICEP-D-00-00000。先给中文提要和逐条证据，注明页码、判断依据与改法，等我逐条确认。

核对第 1 页的文字与第 2 页的表格，分别判断统计显著性和资金流向的证据。练习可停在中文证据稿。正式导出另需 Poppler、latexmk 和 pdflatex。这个教学项目与期刊没有官方隶属关系。

## review-gen 文献综述

使用 OpenCode 和 Zotero，在测试库中新建“综述练习”分类，导入 examples/practice.ris。遵照包内 README 安装 Zotero MCP、合并示例配置并建立语义索引。在包含 .opencode 的目录中打开 OpenCode，使用以下请求。

> 用 review-gen 筛选“综述练习”里的货币政策意外与行业收益文献。先查重，列出文献取舍及理由，在 G-纳入停下。

检查重复项、主题相关性和记录来源。正式写作依次由使用者确认纳入范围、大纲、引用和终稿。

## Finance Referee 通用金融论文审稿

课堂展示版基于脱敏审稿 Skill，包含六维审稿规则、金融研究和识别核查、证据页码记录、结构化草稿、人工裁决、英文报告模板及 LangGraph 多智能体演示。附虚构论文和模拟审稿样例，不包含真实投稿或审稿记录。

解压后，在 OpenCode 打开含 AGENTS.md 和隐藏目录 .agents 的 finance-referee 文件夹。建议 Python 3.12 或 3.13；依赖和可选多智能体演示命令见包内 README.md。

> 使用 finance-referee 审阅 input/demo.pdf，编号 FIN-001。按六维规则给出中文解读、证据页码及候选意见，等待人工逐条裁决，不自动批准导出。

## 使用范围

请只用获准处理的材料。练习稿、虚构编号和模拟文献均不可引用或提交。工具包没有真实稿件、个人文献库、历史输出或密钥。请勿将自己的私密材料或配置上传至仓库。
