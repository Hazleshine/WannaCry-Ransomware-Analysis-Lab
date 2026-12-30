# Incident timeline

Capture chronology from filenames (local capture clock, not forensic event time). Guest clocks differ; no UTC conversion or event-duration claims are made.

| Phase | Evidence | Observation |
|---|---|---|
| Dec 29 evening | E20 | Baseline desktop includes ordinary sample media and test documents. |
| Dec 30 late morning | E19, E18 | Network scan reported SMB and other open services; Windows adapter configuration visible. |
| Assessment | E17–E14 | Tool output reports likely MS17-010 vulnerability on Windows 7 SP1 x64. |
| Remote access | E13–E11 | An earlier attempt failed; later console reported a session opening. |
| Data access | E10–E07 | System and directory listings; test-document transfer reported 459 bytes; file visible on Kali. |
| Impact | E06–E01 | Sample image displayed, malware-associated console evidence, visual artifacts, ransom window and changed wallpaper. |

The capture sequence does not prove automated worm propagation, precise infection time, privilege level, successful cryptographic encryption across all files, or recovery outcome.
