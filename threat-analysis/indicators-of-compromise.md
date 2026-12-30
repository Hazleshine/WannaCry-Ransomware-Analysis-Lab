# Indicators of compromise

The associated artifact labels are derived from screenshots, not sample analysis. Use as investigation leads; no single filename proves infection.

| Indicator | Type | Evidence / qualification |
|---|---|---|
| WannaCry (executable icon; extension hidden) | File name | E03; original console references WannaCry.exe |
| Wana Decrypt0r 2.0 | Window title | E02 |
| .wnry | Filename suffix | E03; ransomware-associated artifact names, not necessarily encrypted user files |
| 00000000.eky, 00000000.pky, 00000000.res | Artifact names | E03; functions not independently analyzed |
| Ransom notice and altered wallpaper | Visual/system change | E02, E01 |
| Rapid addition of artifacts and changed file icons | Behavioral signal | E03, E01; actual modification rate not measured |
| SMB exposure (TCP 445) | Risk context | E19; not an IOC alone |
| Unusual SMB connections | Proposed telemetry | No packet capture supplied |

No malicious domains, IPs, sample hashes, payment addresses or confirmed external C2 indicators are available for this lab. Use multiple corroborating indicators, isolate suspected devices and collect trustworthy telemetry before attribution.
