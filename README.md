# 社科研究工具下载

两套工具用于练习经济学论文读稿和文献综述。压缩包内附源文件、运行说明和虚构材料。点击下表链接即可下载，解压后请保留隐藏目录。

[下载全部工具（ZIP）](./Research-Skills.zip?raw=true)

| 工具与版本 | 下载 | 最小练习 |
| --- | --- | --- |
| JICEP 论文审稿，基于 7f18798 的课堂版 | [下载审稿工具](./jicep-review.zip?raw=true) | 从两页虚构论文中找出两处证据与结论不符的地方 |
| review-gen V4.1，课堂改进版 | [下载综述工具](./review-gen.zip?raw=true) | 在三条模拟文献记录中识别重复，说明纳入和排除理由 |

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

## 使用范围

请只用获准处理的材料。练习稿、虚构编号和模拟文献均不可引用或提交。工具包没有真实稿件、个人文献库、历史输出或密钥。请勿将自己的私密材料或配置上传至仓库。
