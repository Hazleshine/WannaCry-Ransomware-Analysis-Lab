# WannaCry Ransomware Analysis Lab

**Sana Yasmine | 29–30 December 2026 | Security research portfolio**

A screenshot-based investigation of a WannaCry-associated incident in a two-VM lab, modeled on a hypothetical healthcare environment. The focus is vulnerability assessment, confidentiality and availability impact, threat classification, detection design and incident response.

> **Safety and scope:** This repository is a retrospective defensive case study, not an exploitation tutorial. No malware binaries, original command sequences, download links, credentials, payment addresses, infected VM images or sample records are included. Do not recreate the live-malware activity. Use benign simulations in a disconnected disposable lab for future validation.

## Key findings

| Finding | Evidence | Confidence |
|---|---|---|
| Windows endpoint exposed SMB (TCP 445) and RPC-related services | E19 | High: scanner output |
| MS17-010 assessment reported likely vulnerability on Windows 7 Home Basic SP1 x64 | E14 | High for the tool's reported result; patch inventory not collected |
| Remote session was reported opened | E12, E09, E10 | High for the reported session and listings; exact privileges not verified |
| A 459-byte test financial document was reported copied and subsequently visible on Kali | E08, E07 | High for transfer output and presence; content/hash not verified |
| New artifacts and altered file icons appeared, followed by a ransom notice and changed wallpaper | E03, E02, E01 | High for visual change; encryption inferred, not cryptographically verified |
| Multiple machines infected or actual patient data affected | None | Not established |

## Environment and architecture

- Oracle VirtualBox; Kali Linux and Windows 7 Home Basic SP1 (64-bit).
- Nmap 7.99 and Metasploit 6.5.3-dev were visible in original screenshots.
- Private lab subnet; endpoint/network identifiers are omitted.
- Actual network isolation and internet egress controls were not verified. No claim of safe containment is made.

```mermaid
flowchart LR
  subgraph V["VirtualBox lab — observed"]
    K["Kali Linux<br/>Assessment workstation"]
    W["Windows 7 SP1 x64<br/>Test files and endpoint"]
    K ---|"Private virtual network / SMB exposure"| W
  end
  subgraph P["Proposed only — supported clean test environment"]
    S["Wazuh SIEM"]
    E["CrowdStrike Falcon or Sophos Central"]
    T["Analyst triage and case log"]
    S --> T
    E --> T
  end
```

[Architecture and safe validation design](documentation/lab-architecture.md)

## Visual evidence

All images below are derived from the author's screenshots, cropped or masked for responsible publication. Evidence IDs follow the original upload order, not the chronological order.

### Baseline (E20)

![Windows desktop with sample files](screenshots/E20-baseline.png)

### Network exposure and vulnerability (E19, E14)

![Service discovery result](screenshots/E19-service-discovery.png)

![MS17-010 assessment result](screenshots/E14-vulnerability-result.png)

### Remote access and confidentiality (E12, E08, E07)

![Remote session reported opened](screenshots/E12-session-result.png)

![Test-file listing and transfer result, paths masked](screenshots/E08-test-file-transfer.png)

![Test document visible on Kali](screenshots/E07-file-presence.png)

### Availability impact (E05, E03, E02, E01)

E05 shows an example image opening shortly before the recorded impact captures; it is not proof of its final accessibility.

![Sample image displayed](screenshots/E05-image-accessibility.png)

![New ransomware-associated artifacts and altered icons](screenshots/E03-file-artifacts.png)

![Ransomware notification with payment details excluded](screenshots/E02-ransom-notification.png)

![Changed wallpaper and file icons](screenshots/E01-impact-wallpaper.png)

## Analysis and documentation

| Document | Contents |
|---|---|
| [Technical report (PDF)](documentation/WannaCry-Technical-Report.pdf) | Case study, selected evidence, analysis and recommendations |
| [Evidence register](documentation/evidence-register.md) | Review/disposition of all 20 supplied captures |
| [Incident timeline](documentation/incident-timeline.md) | Screenshot-based chronology and limitations |
| [Vulnerability analysis](threat-analysis/vulnerability-analysis.md) | SMB/MS17-010 interpretation |
| [MITRE ATT&CK mapping](threat-analysis/mitre-attack-mapping.md) | Evidence-backed technique mapping |
| [IOC analysis](threat-analysis/indicators-of-compromise.md) | Host and behavioral indicators |
| [IOC CSV](threat-analysis/indicators.csv) | Machine-readable defensive watchlist |
| [Impact assessment](threat-analysis/impact-assessment.md) | CIA and hypothetical healthcare consequences |
| [Detection recommendations](defensive-analysis/detection-strategies.md) | Telemetry, triage and benign validation |
| [Incident response playbook](defensive-analysis/incident-response-playbook.md) | Contain, investigate, recover and improve |
| [Mitigation](defensive-analysis/mitigation-recommendations.md) | Prioritized controls |
| [Future validation](defensive-analysis/future-validation.md) | Wazuh, Falcon, Sophos and automation roadmap |
| [References](documentation/references.md) | Defensive reading and source provenance |

## Project status

**Completed:** virtual lab evidence collection, exposure assessment, remote-access observation, test-document transfer and ransomware-associated visual impact analysis.

**Documented retrospectively:** evidence register, ATT&CK mapping, IOC analysis, business impact and incident response recommendations.

**Proposed, not implemented:** Wazuh monitoring, Falcon or Sophos telemetry, detection tuning, automated triage, backup recovery validation. No SIEM alerts, PCAPs, malware hashes or recovery measurements were supplied.

## Author

Sana Yasmine — cybersecurity portfolio | SOC / MDR / VAPT

This is an educational case study. The hospital is fictional; the screenshots show test machines, not a real healthcare breach.
