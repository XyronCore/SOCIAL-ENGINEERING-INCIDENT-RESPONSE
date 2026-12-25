\<p align="center">   \<br>   \<strong style="font-size: 64px; letter-spacing: 12px;">TRACE\<span style="color: #e63946;">.\</span>\</strong>   \<br>\<br>   \<strong>Social Engineering Incident Response & Digital Forensics Lab\</strong>   \<br>\<br>   \<sub>DIGITAL FORENSICS · INCIDENT RESPONSE · EVIDENCE ANALYSIS\</sub>   \<br>   \<em>Every incident leaves a trace. Follow the evidence.\</em>   \<br>\<br> \</p>

---

\<p align="center">   \<img src="assets/legendary.gif" alt="A spinning USB flash drive" width="180"> \</p>

\<p align="center">   \<strong style="color: #e63946;">CASE-001\</strong>   \<br>   \<strong style="font-size: 30px;">THE FOUND DEVICE\</strong> \</p>

\<p align="center">
&#x20; One ordinary-looking USB device. One unsuspecting employee.
&#x20; One workstation that may have been compromised.
\</p>

---



What initially appeared to be an ordinary workplace situation developed into a potential cybersecurity incident.

An employee discovered an unidentified USB device near his workstation. After being told that it contained documents needed for an upcoming meeting, he connected it to his computer.

Shortly afterward, suspicious activity began appearing on the workstation.

Files had been accessed and modified. Unfamiliar processes had executed. Unexpected network communications had occurred. System configuration changes suggested that someone may have attempted to maintain access.

The employee reported the incident to IT.

Now, the investigation begins.

---

## 📁 CASE OVERVIEW

**CASE ID:** CASE-001
**CASE NAME:** THE FOUND DEVICE
**ORGANIZATION:** Northbridge Business Solutions
**INCIDENT CATEGORY:** Social Engineering / Unauthorized Device Usage
**INVESTIGATION TYPE:** Digital Forensics & Incident Response
**ENVIRONMENT:** Synthetic Windows workstation and controlled network environment

### The situation

Northbridge Business Solutions is a medium-sized company that handles business consulting, financial analysis, and administrative services.

An employee named Daniel Reed reported connecting an unidentified USB device to his workstation after being told that it contained documents required for a meeting.

The device was not part of the company's registered equipment inventory.

Following the incident, IT personnel identified several unusual indicators, including unexpected command execution, suspicious file activity, unfamiliar network communications, and changes to system configuration.

The workstation was isolated, and an investigation was initiated.

**The central question is simple: What actually happened on this computer?**

---

## 🎯 PROJECT PURPOSE

This project is designed to teach students how to investigate a simulated cybersecurity incident from the perspective of a digital forensic investigator and incident responder.

Rather than simply presenting a collection of suspicious files and logs, the project provides a complete investigative scenario. Students must examine the available evidence, identify relevant artifacts, correlate findings, reconstruct the incident timeline, and determine what can be established from the evidence.

The objective is not to guess what happened.

**The objective is to prove what happened using digital evidence.**

### What students will learn

- Understand how social engineering can lead to unauthorized access.
- Identify attack surfaces and attack vectors.
- Investigate USB device activity and device identification records.
- Examine process and script execution artifacts.
- Identify system reconnaissance activity.
- Investigate file access, copying, modification, and deletion.
- Examine suspicious network communications.
- Identify possible persistence mechanisms.
- Reconstruct an incident timeline using multiple evidence sources.
- Verify evidence integrity using cryptographic hashes.
- Distinguish confirmed findings from assumptions and unanswered questions.
- Produce a structured incident investigation report.

---

## ⚠️ THE INVESTIGATION

The investigation is designed around several interconnected attack surfaces and potential attack vectors.

| Attack Surface    | Investigation Focus                               |
| ----------------- | ------------------------------------------------- |
| USB interface     | Device identification and connection history      |
| Process execution | Command execution and suspicious processes        |
| Script execution  | PowerShell and other execution artifacts          |
| File system       | Accessed, copied, modified, and deleted files     |
| Network           | DNS queries and outbound communications           |
| Windows Registry  | Unauthorized configuration changes                |
| Task Scheduler    | Potential persistence mechanisms                  |
| Event logging     | System activity and possible logging interference |

These areas are not independent. The investigator must correlate them to understand the full incident.

For example, a suspicious file alone does not establish that data was transferred. Network traffic alone does not establish what information was sent. Multiple sources must be examined together.

---

## 🧪 THE INVESTIGATION PROCESS

Students will follow a structured investigation workflow:

1. **Incident Intake** — Understand the reported incident and establish the investigation scope.
2. **Evidence Preservation** — Identify, document, and verify the integrity of available evidence.
3. **USB Device Examination** — Investigate the unidentified device and its connection history.
4. **Execution Analysis** — Examine evidence of suspicious processes and script execution.
5. **System Reconnaissance** — Identify commands and artifacts indicating system discovery.
6. **File System Examination** — Investigate file access, copying, staging, and modification.
7. **Deleted File Investigation** — Examine available evidence of deleted content.
8. **Network Investigation** — Correlate workstation activity with captured network traffic and server records.
9. **Persistence Analysis** — Investigate scheduled tasks and Registry modifications.
10. **Timeline Reconstruction** — Build a chronological account of the incident.
11. **Final Assessment** — Determine the impact, document findings, and identify unresolved questions.

---

## 🧰 TOOLS & DIGITAL EVIDENCE

The project will introduce commonly used forensic and analysis tools, including:

- **FTK Imager** — Forensic acquisition and evidence verification.
- **Autopsy** — File system examination and forensic artifact analysis.
- **Wireshark** — Network traffic investigation.
- **Windows Event Viewer** — Windows event log examination.
- **Registry Explorer** — Windows Registry analysis.
- **Eric Zimmerman's Tools** — Examination of Windows forensic artifacts.
- **SHA-256 utilities** — Evidence integrity verification.

### Evidence you will examine

The case will contain realistic, synthetically generated forensic evidence, including:

- Forensic disk image (`.E01`)
- Windows event logs (`.evtx`)
- Network capture (`.pcapng`)
- Windows Registry hives
- USB device installation records
- File system and execution artifacts
- Supporting documents and known-good file backups
- Evidence manifests and SHA-256 hash records

Every evidence item will have a documented purpose and will contribute to one or more investigative questions.

---

## 📝 INCIDENT ESCALATION REPORT

An investigation does not end when suspicious activity is discovered.

Findings must be documented clearly so they can be communicated to the appropriate higher-level department.

As part of this project, students will also use a dedicated **Incident Escalation Report** page.

The page will provide structured fields for recording:

- Incident identification and classification
- Executive summary
- Initial incident description
- Affected systems and users
- Investigation methodology
- Evidence collected and examined
- Confirmed findings
- Indicators of compromise
- Timeline of events
- Potential impact and data exposure
- Unanswered questions and limitations
- Recommended containment and remediation actions
- Investigator details and escalation notes

The report will be designed as a static HTML form for training purposes. It will demonstrate how an analyst organizes and communicates findings to a higher department. It will not submit information to a real reporting system.

---

## 🗂️ PROJECT STRUCTURE

The repository will be organized into dedicated sections:

| Section                   | Purpose                                      |
| ------------------------- | -------------------------------------------- |
| Case Overview             | Incident background and scenario             |
| Attack Chain              | Understanding the suspected attack path      |
| Investigation Methodology | Step-by-step investigative workflow          |
| Evidence Catalog          | Description of available forensic evidence   |
| Investigation Guide       | Detailed examination stages                  |
| Analyst Worksheets        | Spaces for recording observations            |
| Escalation Report         | Structured incident reporting                |
| Instructor Materials      | Expected findings and validation information |

---

## ⚖️ IMPORTANT PROJECT NOTES

This is an educational forensic simulation.

- All organizations, employees, devices, and incidents are fictional.
- All evidence will be generated in a controlled laboratory environment.
- No real company information or personal data will be used.
- Network communications will be simulated using controlled local services.
- The project is intended for defensive investigation, forensic education, and incident response training.

The evidence is designed to support a realistic investigation, but students must evaluate its reliability and limitations rather than automatically accepting the scenario's initial assumptions.

---

# 🔍 YOUR OBJECTIVE

You have received the evidence package for CASE-001.

Your task is to investigate the workstation, reconstruct the incident, identify what happened, determine what information may have been affected, and prepare a professional report for escalation.

**Do not assume. Do not speculate. Follow the evidence.**

---

\<p align="center">
&#x20; \<b>CASE-001 — THE FOUND DEVICE\</b>\<br>
&#x20; Digital Forensics & Incident Response Training Lab
\</p>
