# AI Complaint Resolution Agent

**AI Agent 客诉运营与 SOP 自动化系统**  
Independent MVP · n8n · JavaScript · Groq / LLM · Apify

将分散的海外用户反馈转化为可追踪的工单，并将已解决客诉经验沉淀为经过审核的 SOP，把高频问题整理成可评审的产品问题单。

An independently built and evaluated workflow prototype for complaint triage, human-reviewed SOP evolution, and VOC-driven product insights. It is a portfolio case study, not a production deployment.

| Public reviews | Business workflows | Validation cases | Product issue records |
| ---: | ---: | ---: | ---: |
| 1,050 | 3 + 1 test workflow | 30 | 3 |

[![AI / OPS — Portfolio cover](assets/cover.jpg)](docs/AI-Operations-Portfolio.pdf)

**[查看完整作品集 PDF / View full portfolio (10 pages)](docs/AI-Operations-Portfolio.pdf)**

## Real execution · 实际运行

![Real n8n complaint agent execution](assets/05-complaint-execution.jpg)

*真实 n8n 运行界面：从客诉输入到模型推理、规则校验及工单入库。截图已脱敏；以下为历史 MVP 运行记录，非在线交互演示。*

[技术实现说明 / Implementation notes](docs/implementation.md) · [测试指标 / Validation data](data/validation-summary.csv)

## 01 / Context & scope

针对任务激励型 App 的公开评价，使用 Apify 采集 Google Play 1,000 条、App Store 50 条，共 1,050 条去重评价。研究发现奖励兑现、兑换与收益规则相关反馈较集中。首期重点验证分类、风险识别、知识匹配、人工分流和可追踪性，不执行真实资金或账号操作。

## 02 / System architecture

```mermaid
flowchart TD
    A[Public VOC and simulated complaints] --> B[01 Complaint Agent]
    B --> C[(Complaint Tickets)]
    C --> D[02 SOP Evolution: resolved cases only]
    D --> E[Human review and version approval]
    E --> F[(Approved SOP Knowledge)]
    F --> B
    C --> G[03 Product Insight: fixed evaluation cohort]
    G --> H[(Product Issues)]
    H --> I[Product and operations review]
    J[04 Independent Validation Harness] --> B
    B -. Evaluation results .-> J
```

| Workflow | Core function |
| --- | --- |
| 01 Complaint Resolution | Normalize input, read approved SOPs, generate structured AI judgments, validate and route, persist tickets and return a demo report. |
| 02 SOP Knowledge Evolution | Select new resolved cases, generate draft knowledge, require human approval, manage versions and reuse approved knowledge. |
| 03 Product Insight & Iteration | Clean and aggregate a fixed VOC evaluation cohort, generate structured problem proposals, support simulated triage and follow-up. |
| 04 VOC Validation Harness | Run cases in batches, throttle requests, compare results with reference labels and record evaluation metrics. |

## 03 / Workflow implementation · 真实工作流

### 01 — Complaint resolution agent
![Complaint workflow](assets/01-complaint-workflow.jpg)

Chat 和批量 VOC 双入口 → 输入标准化 → 读取已批准 SOP → Groq 推理 → JavaScript 校验与风险分流 → 工单入库及回复草案。

### 02 — SOP knowledge evolution
![SOP workflow](assets/02-sop-workflow.jpg)

已解决工单 → SOP 草案 → 人工审核 → 版本更新。截图为无新增合格案例时的执行状态，因此筛选节点之后未运行；历史记录中已验证新版知识回流。

### 03 — Product insight
![Product insight workflow](assets/03-product-insight-workflow.jpg)

固定评估样本清洗、去重和聚合 → AI 生成产品问题 → 结构化校验与入库。历史验证中生成 3 条问题记录；截图为此前已有问题、重复运行时的去重状态。

### 04 — VOC validation harness
![Batch validation execution](assets/04-validation-execution.jpg)

独立验证工作流逐批调用核心 Agent，5 条/批、间隔 30 秒，保存结果供评估。截图为实际执行记录，隐藏可关联原始评价的字段。

## 04 / Tool ecosystem

| Tool | Application |
| --- | --- |
| Apify | Public review collection |
| CSV / Excel | Data preparation and evaluation samples |
| n8n | Workflow orchestration, triggers, execution logs and batch tests |
| JavaScript | Input normalization, JSON validation, rule-based routing and aggregation |
| Groq / LLM | Semantic classification, risk judgment, SOP drafts and product insights |
| n8n Data Tables | Tickets, SOP versions and product issue backlog |
| Hosted Chat / Executions | Interactive demo and runtime verification |
| ChatGPT | Assisted code and prompt drafting, debugging and test analysis |

## 05 / Evaluation results

30 real VOC samples (six batches of five); AI-assisted reference labels require further human review.

| Metric | Result |
| --- | ---: |
| Category accuracy | 25/30 (83.3%) |
| Risk accuracy | 25/30 (83.3%) |
| Routing accuracy | 27/30 (90%) |
| SOP verification | 27/30 (90%) |
| Expected high-risk cases routed to human review | 14/14 (100%) |
| High-risk classification recall | 12/14 (85.7%) |
| Ticket persistence | 30/30 (100%) |

A fixed five-case retest improved classification from 40% to 80% after model/prompt adjustments. In one comparable advertising case, token consumption decreased from 4,392 to 1,433 (67.4% reduction). Three product issue records were generated and persisted. One simulated SOP version update was reviewed and later matched by the complaint agent.

## 06 / My contribution and limitations

- Personally defined business priorities, designed and configured workflows, ran tests, reviewed outputs and simulated approval/follow-up.
- AI assisted with code, prompts, draft content and analysis. Final decisions and execution verification were my responsibility.
- This MVP used public feedback and simulated business data. No real service replies, refunds, compensation or account actions were performed.
- The product-insight workflow was validated on a fixed cohort; continuous incremental ingestion, production interfaces and scheduled operation remain future work.
- Tool miscalls, generic replies and reference-label quality remain limitations. Results are small-sample validation, not company-wide service performance.

## 07 / Repository scope

This public repository is a documentation showcase, not a runnable n8n deployment. Full n8n JSON, prompts, SOP content and raw review records are deliberately not included. No open-source license is granted for the underlying workflow source code.
