### Jon Hauk

Edmonton, AB · Automation & Software Engineer, AI systems | Windows, network & security tooling

**Security+ · Network+ · A+ · CCSK v5**, plus CompTIA CIOS and CSIS
stackables. Six credentials in about nine weeks while working full time.
[Verify on Credly](https://www.credly.com/users/jon-nicholas-hauk/badges).

I build the tools I need, then run them on my own machines until they stop
lying. Industrial ops background: blast radius, rollback, and whether a
control actually ran.

**How I work:** most code in these projects was drafted with AI coding tools.
I own architecture, review, tests, and breakage. Assess me on how I use the
tools. I'll follow a team's policy, including unassisted work when required.

---

#### Start here

**[fieldkit](https://github.com/Jon-Hauk/fieldkit)**: read-only Windows/Linux
diagnostics. One command, one report, nothing installed or modified on the
target. Windows: 42 checks on PowerShell 5.1. Linux: stdlib Python 3.8+, 19
findings, **146 tests in CI**. Unreadable controls report `UNKN`, not pass.

**[engineering-records](https://github.com/Jon-Hauk/engineering-records)**:
decision records, incidents, and lab write-ups. Example: six security gates
committed where they had never executed; five could not have worked as
configured. Filed as an incident instead of a quiet fix.

**[monthend-report-demo](https://github.com/Jon-Hauk/monthend-report-demo)**:
messy accounting CSV exports in, month-end Excel workbook and one-page PDF out.
Every skipped line is logged with file, line and original text. **10 tests**
reconcile the output to a known source of truth to the cent. Synthetic data only.

---

#### More projects

- **[sysmon-sentinel-triage](https://github.com/Jon-Hauk/sysmon-sentinel-triage)**: eight Sysmon detections in KQL for Microsoft Sentinel, plus a log redactor. Draft: synthetic events only, nothing run on live telemetry.
- **[Collect-Diagnostics](https://github.com/Jon-Hauk/Collect-Diagnostics)**: single-file, read-only Windows diagnostic collector with a redaction mode. 21 Pester tests.
- **[win-sec-snapshot](https://github.com/Jon-Hauk/win-sec-snapshot)**: one-command, read-only Windows posture snapshot in JSON and Markdown.
- **[file-triage-demo](https://github.com/Jon-Hauk/file-triage-demo)**: explains in plain English which copied files won't open, why, and the safe next step. Synthetic data only.
- **[automation-kits](https://github.com/Jon-Hauk/automation-kits)**: single-file kits a client can read and run alone.
- **[localagent](https://github.com/Jon-Hauk/localagent)**: local Ollama harness; every write and execution waits for approval.
- **[curriculum-proof](https://github.com/Jon-Hauk/curriculum-proof)**: machine-scored results from an AI pipeline on Alberta diploma exams (math, physics, chemistry). Public forms may be in training data; one run per form.

---

#### Live

**[Thesisfold](https://thesisfold.com)** (formerly Veridian): multi-agent AI
console (React 19, Express 5, PostgreSQL/Drizzle, Clerk, SSE). I wrote the
threat model and security pass: fixed divergent paid-access checks (one ignored
user ID), constant-time API-key compare, quota reserved before the model call so
abort cannot bypass the daily cap.

---

#### Lab work (private; write-ups public)

- **IDS lab**: Suricata on Jetson Orin Nano. One signature fired on two
  deliberate requests; negative control quiet; separate PCAP confirmed payload.
  [Write-up](https://github.com/Jon-Hauk/engineering-records/blob/main/labs/LAB-2026-09-30-ids-suricata.md).
- **M365 / Entra posture**: fixtures green; first live tenant run found four
  defects. Revoked a standing admin write grant afterward.
  [Write-up](https://github.com/Jon-Hauk/engineering-records/blob/main/labs/LAB-2026-09-20-entra-identity.md).
- **Zero-trust tailnet as code**: default-deny, CI access tests, live-vs-repo
  policy diff. Permitted sources went from a /11 to four hosts, TCP-only, two
  ports, checked against the compiled filter.
  [ADRs 0002–0004](https://github.com/Jon-Hauk/engineering-records/tree/main/adr).

---

#### Work with me

I take scoped, fixed-price work for small businesses through
**[Aetherfold](https://aetherfold.ca)**: office tech checkups, Microsoft 365
setup, and automation. Remote, based in Edmonton. Email
[jonhauk@aetherfold.ca](mailto:jonhauk@aetherfold.ca) with what you're trying to
do.

[LinkedIn](https://www.linkedin.com/in/jhauk780/) ·
[Credly](https://www.credly.com/users/jon-nicholas-hauk/badges)
