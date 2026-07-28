# Research Gap Analysis

Across the reviewed literature, three consistent limitations emerge:

1. **Single-source focus** — Most RAG-for-security systems (papers #2, #8, #9) operate on one log type at a time (e.g., CloudTrail alone, or generic system logs alone). Real SOC investigations require correlating signals across CloudTrail, VPC Flow Logs, and GuardDuty simultaneously, since an attack often leaves partial traces in each.

2. **Generic chunking strategies** — Papers adapted from general-purpose RAG (papers #1, #3, #6) treat logs like prose text for chunking purposes. Structured log formats (key-value fields, timestamps, event IDs) lose meaning when chunked this way, degrading retrieval precision.

3. **Scale vs. cost tradeoffs underexplored** — Papers addressing log volume (#12, #13) focus on detection accuracy, with limited discussion of the latency/cost implications of running LLM inference at real SOC log volumes.

## Possible Improvement
A log-aware chunking method that groups events by session/entity/time-window across multiple log sources simultaneously, paired with hybrid keyword+vector retrieval, addresses the first two gaps directly and provides a foundation for evaluating the third.

## Novelty Summary
SOCLORGPT differs from existing RAG-for-security systems in two connected ways: multi-source log correlation and the log-aware chunking strategy that enables it. Where prior work (notably the CloudTrail-MITRE ATT&CK RAG system) retrieves from a single log source, SOCLORGPT indexes CloudTrail, VPC Flow Logs, and GuardDuty findings together, allowing a single analyst query to surface related events across all three. This is made possible by a chunking method designed for structured log data rather than adapted from prose-oriented RAG pipelines. The system further closes the loop with an event-driven auto-triage pipeline (EventBridge → Lambda → SNS) that generates incident summaries automatically from GuardDuty findings.
