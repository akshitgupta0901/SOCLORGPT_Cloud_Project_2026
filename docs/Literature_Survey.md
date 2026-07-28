# Literature Survey (15 Papers)

| # | Paper | Method | Dataset | Advantages | Limitations | Research Gap |
|---|---|---|---|---|---|---|
| 1 | Retrieval-Augmented LLMs for Security Incident Analysis | RAG-based QA over heterogeneous logs | Not cloud-native specific | Confirms query-filtering + RAG improves accuracy | Not cloud-native log sources | No CloudTrail/GuardDuty-specific handling |
| 2 | Retrieval-Augmented LLM for AWS Cloud Threat Detection: CloudTrail-MITRE ATT&CK Mapping | RAG over CloudTrail, MITRE ATT&CK mapping | CloudTrail logs | Strong AWS-native grounding, compliance reporting | Single log source only | No multi-source correlation |
| 3 | GenDFIR | RAG + LLM for incident timeline reconstruction | Forensic timeline datasets | Good for post-incident reconstruction | Not real-time SOC triage | No live query interface |
| 4 | AutoBnB-RAG | Multi-agent incident response with RAG | Simulated incident scenarios | Modular agent design | High orchestration cost | Not evaluated at production scale |
| 5 | CyberRAG | Agentic RAG for attack classification/reporting | Attack classification data | End-to-end classification + reporting | Classification-centric | Retrieval quality not deeply analyzed |
| 6 | MORSE | RAG bridging cybersecurity expertise gaps | Analyst Q&A data | Improves junior analyst performance | No log volume/latency focus | No cloud-scale evaluation |
| 7 | CyKG-RAG | Knowledge-graph-enhanced RAG | KG-linked security data | Structured relational retrieval | Heavy KG maintenance cost | Not compared to vector-only RAG |
| 8 | RAGLog | RAG for log-based anomaly detection | System logs | Early RAG-for-anomaly demonstration | Limited evaluation scope | No structured-log chunking strategy |
| 9 | LogRAG | Semi-supervised log anomaly detection with RAG | HDFS/system logs | Reduces labeled-data need | Semi-supervised, not conversational | No natural-language analyst interface |
| 10 | LogGPT | ChatGPT-based log anomaly detection | System logs | Early LLM log analysis proof-of-concept | No retrieval, prompt-only | Motivates RAG as improvement |
| 11 | LogBERT | Transformer-based log anomaly detection (pre-LLM) | HDFS/BGL logs | Well-benchmarked baseline | No generative explanation | No natural-language output for analysts |
| 12 | LLM-Based Parsing and Embedding with Attention | LLM-generated regex parsing + embedding | System trace logs | Reduces manual parser effort | Case-study scale only | No SOC production evaluation |
| 13 | KRONE | Hierarchical abstraction for scalable log anomaly detection | Large-scale system logs | Reduces per-line LLM inference cost | Added abstraction complexity | No multi-source correlation |
| 14 | Benchmarking LLMs for Attack Investigations | Benchmarks multiple LLMs on investigations | Attack investigation benchmarks | Useful evaluation methodology reference | Benchmarking only | No proposed architecture |
| 15 | LLM4Log Survey | Systematic review of LLM-based log analysis | N/A (survey) | Broad coverage of the field | No new system | Confirms multi-source correlation underexplored |
