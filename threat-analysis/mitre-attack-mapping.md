# MITRE ATT&CK mapping

Mappings describe observed or inferred behavior in this lab, not proof that WannaCry autonomously performed each test activity. See the linked official technique definitions.

| Technique | Tactic | Evidence | Status |
|---|---|---|---|
| [T1046 Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | Discovery | E19 | Observed assessment activity |
| [T1210 Exploitation of Remote Services](https://attack.mitre.org/techniques/T1210/) | Lateral Movement | E14, E12 | Consistent with remote service compromise; no multi-host spread demonstrated |
| [T1083 File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) | Discovery | E09, E10 | Observed directory listing |
| [T1005 Data from Local System](https://attack.mitre.org/techniques/T1005/) | Collection | E08, E07 | Observed test-document transfer |
| [T1486 Data Encrypted for Impact](https://attack.mitre.org/techniques/T1486/) | Impact | E03, E02, E01 | Strong visual indicators; file crypto unverified |
| [T1491.001 Internal Defacement](https://attack.mitre.org/techniques/T1491/001/) | Impact | E02, E01 | Observed wallpaper change |

No evidence supports an initial phishing vector, credential theft, persistence, external exfiltration, recovery inhibition or automated propagation. No mappings for those behaviors are claimed.
