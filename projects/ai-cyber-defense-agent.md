# AI Monitoring & Cyber Defense Agent

**Personal home-lab project · Working prototype, ongoing development**

[← Back to portfolio](../README.md) · [Portfolio presentation](../index.html#ai-agent)

## Problem

A monitoring alert identifies that a system needs attention, but a human still needs context: what changed, which metric triggered the event, and what evidence supports the next step.

I am building a local, defensive AI-assisted monitoring prototype to turn alerts into structured, explainable triage summaries. The project runs in a personal lab, not on a production or military network.

## Architecture

```mermaid
flowchart LR
    A["Windows host<br/>Zabbix Agent 2"] --> B["Zabbix<br/>PostgreSQL"]
    B --> C["Python service<br/>Zabbix API"]
    C --> D["SQLite<br/>alert history"]
    C --> E["Ollama<br/>Qwen2.5 3B"]
    E --> F["Structured JSON<br/>validation"]
    F --> G["Human review"]
```

## What I have built and tested so far

- Set up a local Zabbix environment using Docker and PostgreSQL, with Zabbix Agent 2 on a Windows host.
- Retrieved live host telemetry through the Zabbix API in Python, including resource, network and availability metrics.
- Explored multithreaded data collection and SQLite alert-history persistence.
- Integrated a local Qwen2.5 3B model through Ollama to analyze events and produce structured fields such as severity, category, evidence and reasoning.
- Worked on Pydantic validation of generated JSON and continue to test response reliability and edge cases.

## Engineering decisions

| Decision | Why |
|---|---|
| Zabbix collects telemetry | Keep monitoring separate from AI-generated analysis. |
| Python uses an API | Make data collection and analysis testable independently. |
| SQLite stores history | Keep a lightweight local record for investigation. |
| Local model | Learn how to analyze telemetry without sending it to a hosted model. |
| Structured output + human review | Make results easier to validate and avoid treating a model response as a trusted security decision. |

## Example workflow

When a monitored host reports an unusual resource or availability event, the service retrieves the relevant metrics, saves the event context, and asks the local model for a structured summary. The intended operator can then review the evidence, investigate the underlying issue and choose the next step.

## Next steps

- Expand repeatable tests for malformed model output, missing telemetry and false positives.
- Improve alert correlation and build a clear operator-facing dashboard.
- Evaluate latency, consistency and the accuracy of event classification.
- Keep any potential remediation human-approved and limited to an authorized lab.

**Current scope:** monitoring and assisted triage. This is not a production security product, and it does not claim validated attack prevention, autonomous remediation, or commercial deployment.

