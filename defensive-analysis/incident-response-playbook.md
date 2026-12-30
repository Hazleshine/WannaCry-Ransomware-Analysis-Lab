# Incident response playbook — recommended, not executed

**Trigger:** correlated ransomware-like file activity, ransom notice, or credible endpoint alert. **Priority:** high/critical subject to scope and service impact.

| Phase | Analyst / owner action | Exit evidence |
|---|---|---|
| Triage | Open incident record; identify host, time, alert and affected service. Escalate active encryption to incident lead. | Case ID and initial scope |
| Containment | Isolate the affected device from networks via approved controls; restrict SMB paths; coordinate with service owners to maintain safe continuity. | Isolation confirmed; critical services assessed |
| Preservation | Preserve relevant logs, screenshots, process/file metadata and other evidence under approved forensic handling. Avoid unnecessary changes. | Evidence inventory and hashes where appropriate |
| Scope | Search comparable indicators across hosts; review SMB flows, patch posture, file changes and account activity. | Affected/cleared host list with confidence |
| Eradication | Rebuild affected systems from trusted media; patch/replace legacy systems, remove SMBv1, rotate exposed credentials when indicated. | Clean build and control verification |
| Recovery | Restore verified clean backups to a controlled environment; test file integrity, functionality and service-owner approval before reconnecting. | Restore verification and sign-off |
| Lessons learned | Review exposure, containment time, detection gaps and backup readiness; assign owners/dates. | Action register and follow-up checks |

If handling a real incident, follow organizational escalation, legal/privacy reporting and continuity requirements; do not contact or pay the ransom actor based on the notice. For the historical VM, keep it disconnected and disable interaction with host/shared resources; restore a clean snapshot only after authorized evidence handling.

## Case record template

- Incident ID / analyst / detection source:
- Affected asset and business owner:
- First observed time / timezone / confidence:
- Findings and supporting evidence IDs:
- Containment authorization / action / result:
- Scope and unresolved questions:
- Recovery checks / approval:
- Lessons learned and ticket owners:
