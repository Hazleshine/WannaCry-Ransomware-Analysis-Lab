# Future enhancement roadmap — not implemented

For Sana's SOC/MDR portfolio, use a supported, clean test endpoint or synthetic event files.

1. **Wazuh:** configure file integrity monitoring on a dedicated scratch directory; create harmless marker files and compare detection timestamps. Record event IDs, alert coverage, false positives.
2. **CrowdStrike Falcon OR Sophos Central:** with approved console access and supported test endpoint, review vendor-sanctioned benign test detections or synthetic/exported telemetry. Do not use real ransomware. Keep policies under owner approval; avoid competing agents unless approved.
3. **Automation:** parse sanitized event exports locally, normalize host/time/indicator fields, correlate duplicates, assign severity and produce an incident summary for human review. No automatic quarantine or external actions without authorization.
4. **Recovery drill:** restore dummy files from clean backup and compare checksums. Report measured recovery time only after actual validation.

Acceptance criteria: one reproducible benign test per signal, screenshots of authorized alert results (sanitized), mapping to ATT&CK, analyst notes, false-positive review and recovery verification. Mark each milestone completed only after evidence collection.
