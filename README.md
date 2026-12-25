<a href="https://y-zahidi.github.io"><picture><source media="(prefers-reduced-motion: reduce) and (max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/lantern/hero-mobile-dark-still.svg"><source media="(prefers-reduced-motion: reduce) and (max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/lantern/hero-mobile-light-still.svg"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/lantern/hero-dark-still.svg"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/lantern/hero-light-still.svg"><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/lantern/hero-mobile-dark.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/lantern/hero-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/hero-dark.svg"><img src="assets/lantern/hero-light.svg" width="100%" alt="Yassir Zahidi. I build detection for attacks like these. A turning globe made like a pierced brass lantern. Red countries hold the most blocklisted addresses, with the United States first, and red lines fly from them to Rabat."></picture></a>

**Computer engineering student at ISMAGI in Rabat, Morocco, specialised in cybersecurity.** The globe is made like a pierced brass lantern, a craft of Morocco and the Arab world. Red countries held the most blocklisted addresses on 25 December 2026, in a sample of 500 from [IPsum](https://github.com/stamparm/ipsum). Lines end in Rabat because I read them there, not because it is the target. [Open the live globe](https://y-zahidi.github.io).

The lanterns below are how I see detection: every rule lights a dark corner, and attacks live where no lantern hangs. They stand for the five attacks covered by [six Wazuh rules I published](https://github.com/y-zahidi/home-lab-siem/blob/main/config/wazuh/rules/local_rules.xml).

🟢 **Open to a security engineering internship.** Remote, Europe, or Morocco. [Portfolio](https://y-zahidi.github.io) · [LinkedIn](https://www.linkedin.com/in/yassir-zahidi/)

## The five lanterns

Each one is an attack my Wazuh rules detect. Pick a lantern to open its triage playbook.

<p align="center">
<a href="https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100100--ssh-brute-force-t1110001"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/rule-100100-dark.svg"><img src="assets/lantern/rule-100100-light.svg" width="124" alt="Rule 100100: SSH brute force. Open its triage playbook."></picture></a>
<a href="https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100101--suspicious-powershell-t1059001"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/rule-100101-dark.svg"><img src="assets/lantern/rule-100101-light.svg" width="124" alt="Rule 100101: Suspicious PowerShell. Open its triage playbook."></picture></a>
<a href="https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100102--port-scan-from-a-single-source-t1046"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/rule-100102-dark.svg"><img src="assets/lantern/rule-100102-light.svg" width="124" alt="Rule 100102: Port scan. Open its triage playbook."></picture></a>
<a href="https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100103--file-integrity-violation-in-protected-paths-t1565001"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/rule-100103-dark.svg"><img src="assets/lantern/rule-100103-light.svg" width="124" alt="Rule 100103: Protected file changed. Open its triage playbook."></picture></a>
<a href="https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100104--probable-web-shell-upload-t1505003"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/rule-100104-dark.svg"><img src="assets/lantern/rule-100104-light.svg" width="124" alt="Rule 100104: Probable web shell upload. Open its triage playbook."></picture></a>
</p>

## Your turn: triage this alert

You are on shift. Rule `100100` fires, level 10.

```text
Failed password for invalid user admin from 203.0.113.42 port 51234 ssh2
SSH brute-force attempt: 5+ failed logins from 203.0.113.42 in 60s
```

What do you check first? Open one.

<details>
<summary><strong>A.</strong> Block the IP and close the ticket</summary>
<br>

🟥 **The signal got through.** Blocking may be right, but you closed the ticket without knowing whether they already got in. Try another.

</details>

<details>
<summary><strong>B.</strong> Look for a successful login from the same IP</summary>
<br>

🟨 **Caught.** Failed logins are noise. A success from the same address in the next 30 minutes is the real signal.

You find one, on a service account. Now what?

<details>
<summary>Keep watching for another hour</summary>
<br>

🟥 **Too slow.** They have a valid account, and every minute helps them.

</details>

<details>
<summary>Escalate immediately</summary>
<br>

🟨 **Lantern lit.** Success after brute force means valid accounts are in play (`T1078`), and a service account is reason enough to escalate by itself. That is my real playbook: [read them all](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md).

</details>

</details>

<details>
<summary><strong>C.</strong> Mute the rule, SSH is always noisy</summary>
<br>

🟥 **You just put out a lantern.** Tune a noisy rule before you disable it. Try another.

</details>

## Security work

<p align="center">
<a href="https://github.com/y-zahidi/home-lab-siem"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/lantern/card-home-lab-siem-dark.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/lantern/card-home-lab-siem-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-home-lab-siem-wide-dark.svg"><img src="assets/lantern/card-home-lab-siem-wide-light.svg" width="664" alt="home-lab-siem: a SIEM lab with six custom Wazuh rules, each mapped to MITRE ATT&CK and documented for the analyst. Wazuh, Suricata, Docker."></picture></a>
<a href="https://github.com/y-zahidi/DECEPTR-UNIFIED"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-deceptr-dark.svg"><img src="assets/lantern/card-deceptr-light.svg" width="330" alt="DECEPTR-UNIFIED: architecture linking decoys, forensics, and threat intelligence. Cyberdeception, DFIR, OpenCTI."></picture></a>
<a href="https://github.com/y-zahidi/plsql-siem-database"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-plsql-dark.svg"><img src="assets/lantern/card-plsql-light.svg" width="330" alt="plsql-siem-database: security events with chained audit hashes, ETL, and dashboards. PostgreSQL, MongoDB, Python."></picture></a>
<a href="https://github.com/y-zahidi/ctf-writeups"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-ctf-dark.svg"><img src="assets/lantern/card-ctf-light.svg" width="330" alt="ctf-writeups: Hack The Box Lame and TryHackMe Blue, seen from the defender's side too."></picture></a>
<a href="https://github.com/y-zahidi/pentest-cheatsheet"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-pentest-dark.svg"><img src="assets/lantern/card-pentest-light.svg" width="330" alt="pentest-cheatsheet: seven reference files for authorized testing, recon to post-exploitation. Nmap, Burp Suite, BloodHound."></picture></a>
</p>

## Software and data

<p align="center">
<a href="https://github.com/y-zahidi/HTMLCamp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-htmlcamp-dark.svg"><img src="assets/lantern/card-htmlcamp-light.svg" width="330" alt="HTMLCamp: learn web development with an in-browser code editor. PHP, MySQL, JavaScript."></picture></a>
<a href="https://github.com/y-zahidi/Rabat-Cultural-Website"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-rabat-dark.svg"><img src="assets/lantern/card-rabat-light.svg" width="330" alt="Rabat Cultural Website: a tourism site for Rabat, on a custom block theme. WordPress, PHP, CSS."></picture></a>
<a href="https://github.com/y-zahidi/eduflow-lms"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-eduflow-dark.svg"><img src="assets/lantern/card-eduflow-light.svg" width="330" alt="eduflow-lms: a learning platform with roles, notifications, and tests. ASP.NET Core, EF Core."></picture></a>
<a href="https://github.com/y-zahidi/FacturationPro-Enterprise"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-facturation-dark.svg"><img src="assets/lantern/card-facturation-light.svg" width="330" alt="FacturationPro: a Windows billing and inventory application. C++, VCL, SQLite."></picture></a>
<a href="https://github.com/y-zahidi/water-stress-morocco-analytics"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-water-dark.svg"><img src="assets/lantern/card-water-light.svg" width="330" alt="water-stress-morocco-analytics: a data warehouse and dashboards on synthetic data. MySQL, QlikView, Python."></picture></a>
<a href="https://github.com/y-zahidi/travaux-pratiques"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/card-kotlin-dark.svg"><img src="assets/lantern/card-kotlin-light.svg" width="330" alt="travaux-pratiques: 13 Kotlin and Android exercises. Kotlin, Android XML."></picture></a>
</p>

**Try them live:** [HTMLCamp](https://htmlcamp.free.nf) · [Rabat Cultural Website](https://rabatculture.lovestoblog.com)

<sub>Several projects are portfolio showcases: they publish the architecture, screenshots, and selected code, while the full source stays private.</sub>

## How a lantern gets lit

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/loop-dark.svg"><img src="assets/lantern/loop-light.svg" width="560" alt="A six-step loop: Instrument, Model, Validate, Observe, Decide, Harden, then back to the start."></picture></p>

I measure what a system can see, test it in a lab, fix what it missed, and test it again.

## Behind the light

- **Security internship, May 2024:** built a multi-layer SIEM with Wazuh, Suricata, Sysmon, MISP, and FortiGate
- **ALTEN:** handled N1/N2 support tickets
- **Diploma:** Specialized Technician in Cybersecurity
- **Certifications include** Fortinet NSE 1–3, ICSI CNSS, EC-Council Network Defense Essentials, Google IT Support, and Linux Essentials
- **Languages:** Arabic, French (DELF B2), and English

| Area | Tools |
|:--|:--|
| **Detection** | Wazuh, Suricata, Sysmon, MISP, Sigma, MITRE ATT&CK |
| **Testing** | Nmap, Burp Suite, Metasploit, BloodHound, Nessus |
| **Systems and network** | Linux, Windows Server, FortiGate, Docker |
| **Development** | Python, Bash, SQL, PHP, JavaScript, C++, C#, Kotlin |

## One lantern is missing

<a href="https://www.linkedin.com/in/yassir-zahidi/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lantern/last-lantern-dark.svg"><img src="assets/lantern/last-lantern-light.svg" width="100%" alt="A string of lit brass lanterns with one empty place, and a red lantern dropping into it."></picture></a>

If your security team has a gap this shape, [message me on LinkedIn](https://www.linkedin.com/in/yassir-zahidi/).
