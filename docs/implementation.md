# Implementation notes / 技术实现说明

Latest exported workflow snapshot reviewed on 2026-12-15. This is an independent MVP, not a production customer-support system.

## Workflows

| Module | Nodes | Implementation |
| --- | ---: | --- |
| Complaint resolution | 11 | Chat and batch intake, input normalization, approved SOP lookup, model inference, deterministic validation, ticket insertion and separate public/internal outputs |
| SOP evolution | 9 | Select resolved cases with recorded resolutions, compare approved knowledge, validate an AI-generated draft, save it for human review |
| Product insight | 9 | Filter a fixed evaluation cohort, deduplicate feedback, aggregate categories, validate proposed issues and save them for review |
| VOC validation | 6 | Load five cases per batch, invoke the complaint workflow, wait between requests, calculate evaluation results |

## Technical decisions

- n8n orchestrates data flow; JavaScript handles normalization, JSON parsing, schema and SOP verification, and risk-routing rules.
- Groq provides LLM inference. The complaint model's configured output cap is 450 tokens; evaluation uses a 30-second wait between cases.
- SOP records are versioned. A proposed update is saved as pending review and only manually approved knowledge is available to the complaint agent.
- The public chat returns a limited report; batch calls retain structured output for validation. No external message is sent.
- Product proposals are tied to evidence, with suggested priorities, owners, acceptance criteria and verification plans. They are not implemented product fixes.

## Latest export verification

The export contains 4 workflows (35 nodes) and 3 data tables. The database snapshot contains 74 ticket rows, 10 SOP rows (9 approved, 1 superseded), and 11 product issue rows (including earlier mock or duplicate records). The final three evidence-derived proposals are distinct from the earlier records.

The historical 30-case evaluation is described in the [README](../README.md). Counts in the latest snapshot include earlier test runs and should not be interpreted as evaluation sample counts or production service outcomes.

## Known limitations

- Product insight uses a fixed set of 30 validation tickets; incremental processing has not been deployed.
- The historical input-type field is incomplete; snapshot totals are not a reliable live reporting denominator.
- The model can misclassify complaints or call a mock tool unnecessarily. Rule validation and human routing mitigate risk but are not perfect safeguards.
- The exported files have been statically checked; a fresh deployment has not been executed.
- Full workflow source, credentials, SOP text, raw feedback and private backup files are intentionally excluded from this public showcase.
