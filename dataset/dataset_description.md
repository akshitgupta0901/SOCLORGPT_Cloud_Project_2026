# Dataset Details

| Field | Primary Dataset | Secondary Dataset |
|---|---|---|
| Name | AIT Log Data Set v2.0 | BETH Dataset |
| Source | Austrian Institute of Technology (AIT) | UCL / cloud-provider honeypot collection |
| URL | zenodo.org (AIT-LDS v2.0) | Kaggle / GitHub (jinxmirror13/BETH_Dataset_Analysis) |
| Size | Multiple GB across 8 testbeds | ~8 million records |
| Number of Records | Varies per host/testbed | 8,004,918 events |
| Number of Features | Varies by log type (Apache, auth, DNS, VPN, Suricata, syslog, audit) | 14 raw features per record |
| Data Type | Structured/semi-structured text logs | Structured (kernel process + DNS logs) |
| License | Research use (Landauer et al., IEEE TR 2021) | Research use (Highnam et al., ICML Workshop 2021) |
| Purpose | Primary training/evaluation corpus — multi-source logs with attack labels | Secondary validation — real cloud-native honeypot data |
| Preprocessing Required | Parsing per log type, normalization, log-aware chunking, timestamp alignment across sources | Feature normalization, binary label encoding, train/val/test split (60/20/20) |

A third source — synthetic CloudTrail/GuardDuty logs generated in a sandbox AWS account — will supplement these to validate the parser against real AWS schema. Details will be added here once generated.
