# Lab architecture

## Observed

```mermaid
flowchart LR
 subgraph V["VirtualBox (observed)"]
 A["Kali Linux"] ---|"Private virtual network"| B["Windows 7 SP1 x64"]
 B --- F["Sample files"]
 end
```

The Windows adapter has a private IPv4 address and /24 mask; service scan shows TCP 135, 139, 445 and several high-numbered TCP ports. Actual network mode, external connectivity and isolation were not confirmed; the reference PDF is not proof of the author's VM settings.

## Proposed safe validation environment

```mermaid
flowchart LR
 subgraph D["Disconnected disposable test network"]
 W["Supported Windows VM"] -->|"Benign test events"| S["Local Wazuh collector"]
 W -->|"Optional compatible EDR agent"| E["Approved EDR telemetry export"]
 S --> Q["Analyst triage queue"]
 E --> Q
 end
```

Use synthetic logs or a harmless file-change exercise, not real ransomware, on a supported endpoint. Keep infected historical VMs disconnected; disable shared folders, clipboard and drag-and-drop. Never connect an infected VM to cloud consoles or external networks. EDR testing should use an approved clean lab separately, with any required connectivity reviewed by the console owner.
