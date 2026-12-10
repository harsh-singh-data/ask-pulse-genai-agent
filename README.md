# Ask Pulse – a GenAI agent on live sales and supply data

> Case study. Ask Pulse runs inside Pulse at Sundrop Brands; the code and data belong to the company, so this repo covers the design and the results.

**Role:** designed and built · **Stack:** Python, LLM APIs (tool calling), PostgreSQL, Next.js

## The problem
Managers wanted answers like *"Why is MT behind E-Com this month?"* without opening five dashboards. A plain text-to-SQL bot was risky: one invented number in front of leadership costs all trust.

## Design
```mermaid
flowchart TD
  Q[Manager's question<br/>in plain English] --> R[Agent planner]
  R -->|tool call| C[Curated metric catalog<br/>approved definitions only]
  C --> SQL[Parameterised SQL<br/>on PostgreSQL]
  SQL --> R
  R -->|tool call| CM[compare_metrics<br/>ranked gaps + chart]
  CM --> R
  R --> V{Number verifier}
  V -->|every figure traced<br/>to a query result| A[Answer + chart]
  V -->|mismatch| R
```

- **Curated catalog, not free SQL.** The model only picks from approved metrics and filters, so each answer uses the same definitions as the dashboards.
- **Number verifier.** Every number in the reply must match a value returned by a tool; otherwise the agent retries.
- **Guardrails.** Out-of-scope or unanswerable questions get a clear "can't answer" instead of a guess.
- **compare_metrics tool.** Handles cross-metric questions (for example the MT vs E-Com gap) with ranked contributors and a chart.

<!--AUTO-->
## All results
- Let managers ask **live sales data in plain English** by shipping **Ask Pulse**, an LLM agent over a curated catalog
- Raised accuracy **28/30 to 30/30** on a **golden question set** by adding a **number verifier** and guardrails
- Answered cross-metric questions (MT vs E-Com gap) by adding a **compare_metrics tool** with ranked charts
- Compared **planner-executor and reflection loops** vs **single-call** on accuracy, latency and cost by tracing runs
- Extracted fields from **financial PDFs** at **85% accuracy** with **Qwen and Llama** small models by **LoRA fine-tuning** behind eval gates
<!--/AUTO-->

## Related work
- **LoRA fine-tuning:** extracted fields from financial PDFs at **85% accuracy** with Qwen and Llama small models, behind eval gates
- **Agent patterns benchmark:** compared planner–executor and reflection loops against single-call on accuracy, latency and cost by tracing runs
- **LLM SQL assistant (Piramal Pharma):** built on a LoRA-tuned model for Piramal PCH's whole sales and supply-chain team
