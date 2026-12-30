# Defensive detection design — proposed only

No SIEM or EDR telemetry was provided. The thresholds below are illustrative starting points, not validated rules.

| Hypothesis | Data source | Triage logic | False positives / validation |
|---|---|---|---|
| Abnormal SMB fan-out | Firewall/IDS flow records; destination TCP port | Flag a workstation contacting many unusual peer hosts on 445 in a short window; correlate with asset inventory | File servers, inventories and patch tools; replay synthetic flow events instead of scanning |
| Ransomware artifact creation | Wazuh FIM or supported endpoint file telemetry | Alert on unusual new artifact names and repeated file modifications in user folders | Benign test files; create harmless marker files in a dedicated directory |
| Rapid file changes | File event stream with host, process and path | Group distinct modified paths per host/process; initial example: >=50 in 60 s, tune to baseline | Backups, sync, bulk updates; generate synthetic events or harmless test-file edits |
| Unexpected process | EDR process event or Windows process auditing | Investigate suspicious filename plus unusual parent/path and file-change correlation | Renamed legitimate files; use benign process or mock records |
| SMB plus impact | SIEM correlation | Elevate when network anomaly and file-impact signals occur on the same host during a short window | Maintenance activity; validate with timestamped synthetic records |

## Analyst workflow

Confirm host identity, time window and telemetry quality; enrich alert with asset criticality and expected SMB peers. Review process ancestry, file events and network connections. De-duplicate related alerts. Escalate suspected encryption immediately for authorized containment. Preserve original evidence privately; never upload binaries or sensitive records to public sites.

Telemetry coverage varies by product, policy and operating system. Verify compatibility and authorized access before configuring a clean lab; do not install agents into the infected historical VM.
