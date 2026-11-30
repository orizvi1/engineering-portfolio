# AI Cyber Defense Agent

**Independent learning project · Early development**  
**Technologies:** Python, Ollama, Qwen2.5, tool calling, PySide6

[← Back to portfolio](../README.md) · [Portfolio website](../index.html#ai-agent)

## The idea

I'm learning to design and build local AI agents, with a long-term interest in defensive cybersecurity automation.

The goal is to explore a system that can analyze authorized security telemetry and eventually support detection and carefully controlled responses to threats such as **DDoS, SQL injection, and prompt injection**.

**This is a development goal, not a working attack-prevention product.**

## What I have explored

- Python conversation loop using `ollama.chat`.
- Local **Qwen2.5 3B** model through Ollama.
- Conversation history and system instructions.
- Simple Python tool calling and tool-result handling.
- Early PySide6 desktop interface experiments.
- Learning the differences between conversational applications and tool-using agents.

## Current experiment

```text
User request
    |
    v
Python app + conversation context
    |
    v
Ollama / local language model
    |
    v
Tool call -> authorized Python function
    |
    v
Tool result returned to model
```

## Planned cybersecurity roadmap

1. Gather test security logs in an isolated, authorized lab.
2. Add explainable rule-based anomaly/injection detectors.
3. Use the agent to summarize findings and correlate events.
4. Propose human-reviewed mitigations before any disruptive action.
5. Evaluate detection quality, false positives, prompt injection resistance, and tool permission boundaries.

## Honest development status

This is currently an **early learning prototype**. I have **not** implemented or validated production-grade DDoS prevention, SQL injection blocking, or prompt injection defense.

No source repository for a production cybersecurity product is claimed.
