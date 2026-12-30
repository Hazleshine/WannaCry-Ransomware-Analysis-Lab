# Impact assessment

| CIA dimension | Observed lab evidence | Hypothetical hospital consequence |
|---|---|---|
| Confidentiality | E08 reports a 459-byte test file transfer, E07 shows file presence. | Unauthorized access could expose medical/billing data. No real records or external exfiltration established. |
| Integrity | E03/E01 show changed icons and new artifacts. | Records and workflow files may become unreliable. No integrity hashes collected. |
| Availability | E02/E01 show ransom warning and desktop changes. | Clinical workflow disruptions and delayed access to records are plausible, not observed. Encryption and recovery not independently tested. |

The original reference PDF uses a fictional hospital scenario. This lab does not demonstrate hospital service disruption, a real breach, multi-host spread, clinical harm, financial loss or verified recovery. Prioritize containment, continuity, investigation and clean restoration.
