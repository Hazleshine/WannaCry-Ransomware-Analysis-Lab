# Mitigation recommendations

| Priority | Control | Verification |
|---|---|---|
| Immediate | Isolate suspected affected assets; stop unnecessary SMB reachability | Confirm isolation and permitted flows |
| Immediate | Replace unsupported OS; apply relevant supported security updates | Approved asset and patch inventory; authorized validation |
| High | Disable SMBv1 where dependencies permit; use modern SMB | Configuration evidence and application testing |
| High | Segment workstation, server and sensitive service networks | Firewall policy review and expected-flow tests |
| High | Maintain offline/immutable backups and test clean recovery | Document sample restore and integrity verification |
| High | Deploy compatible EDR, centralized logs and alerting | Confirm telemetry on supported clean endpoints |
| Ongoing | Train staff, review incident playbook, exercise continuity | Tabletop exercise and tracked remediation |

See Microsoft MS17-010 and CISA StopRansomware guidance in references.
