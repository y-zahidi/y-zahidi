<a href="https://y-zahidi.github.io">
<picture>
<source media="(max-width: 600px)" srcset="assets/zellige/hero-mobile.svg">
<img src="assets/zellige/hero.svg" width="100%" alt="Yassir Zahidi. I set tiles where attacks slip through. An animated Moroccan zellige mosaic: red signals travel through the gaps between tiles until one of five gold tiles, each a published Wazuh rule, catches them.">
</picture>
</a>

**Computer engineering student at ISMAGI in Rabat, Morocco, specialised in cybersecurity.** The mosaic is zellige, Morocco's traditional tilework. It is also how I see detection: every rule is a tile, and attacks live in the gaps. The five tiles that turn gold are [five Wazuh rules I published](https://github.com/y-zahidi/home-lab-siem/blob/main/config/wazuh/rules/local_rules.xml).

🟢 **Open to a security engineering internship.** Remote, Europe, or Morocco. [Portfolio](https://y-zahidi.github.io) · [LinkedIn](https://www.linkedin.com/in/yassir-zahidi/)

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

🟨 **Tile set.** Success after brute force means valid accounts are in play (`T1078`), and a service account is reason enough to escalate by itself. That is my real playbook: [read all five](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md).

</details>

</details>

<details>
<summary><strong>C.</strong> Mute the rule, SSH is always noisy</summary>
<br>

🟥 **You just removed a tile.** Tune a noisy rule before you disable it. Try another.

</details>

## Security work

<table>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/home-lab-siem"><img src="assets/zellige/tile-home-lab-siem.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/home-lab-siem">home-lab-siem</a></strong><br>A SIEM lab with 5 custom Wazuh rules mapped to MITRE ATT&CK, each with a <a href="https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md">triage playbook</a>. These are the five gold tiles above.<br><sub>Wazuh · Suricata · Docker</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/DECEPTR-UNIFIED"><img src="assets/zellige/tile-deceptr.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/DECEPTR-UNIFIED">DECEPTR-UNIFIED</a></strong><br>Architecture for a platform linking decoys, forensics, and threat intelligence.<br><sub>Cyberdeception · DFIR · OpenCTI</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/plsql-siem-database"><img src="assets/zellige/tile-plsql.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/plsql-siem-database">plsql-siem-database</a></strong><br>A security-event database with chained audit hashes, ETL, and dashboards.<br><sub>PostgreSQL · MongoDB · Python</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/ctf-writeups"><img src="assets/zellige/tile-ctf.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/ctf-writeups">ctf-writeups</a></strong><br>Hack The Box Lame and TryHackMe Blue, each ending with what a defender should take from it.<br><sub>Attack-path analysis</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/pentest-cheatsheet"><img src="assets/zellige/tile-pentest.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/pentest-cheatsheet">pentest-cheatsheet</a></strong><br>Seven reference files for authorized testing, from recon to post-exploitation.<br><sub>Nmap · Burp Suite · BloodHound</sub></td>
</tr>
</table>

## Software and data

<table>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/HTMLCamp"><img src="assets/zellige/tile-htmlcamp.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/HTMLCamp">HTMLCamp</a></strong> · <a href="https://htmlcamp.free.nf">live demo</a><br>A web-development learning platform with an in-browser code editor.<br><sub>PHP · MySQL · JavaScript</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/Rabat-Cultural-Website"><img src="assets/zellige/tile-rabat.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/Rabat-Cultural-Website">Rabat Cultural Website</a></strong> · <a href="https://rabatculture.lovestoblog.com">live site</a><br>A tourism site for Rabat, built as a custom block theme.<br><sub>WordPress · PHP · CSS</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/eduflow-lms"><img src="assets/zellige/tile-eduflow.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/eduflow-lms">eduflow-lms</a></strong><br>A learning management system with roles, notifications, and tests.<br><sub>ASP.NET Core · EF Core</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/FacturationPro-Enterprise"><img src="assets/zellige/tile-facturation.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/FacturationPro-Enterprise">FacturationPro</a></strong><br>A Windows billing and inventory application.<br><sub>C++ · VCL · SQLite</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/water-stress-morocco-analytics"><img src="assets/zellige/tile-water.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/water-stress-morocco-analytics">water-stress-morocco-analytics</a></strong><br>A data warehouse and dashboards built on synthetic data.<br><sub>MySQL · QlikView · Python</sub></td>
</tr>
<tr>
<td width="104"><a href="https://github.com/y-zahidi/travaux-pratiques"><img src="assets/zellige/tile-kotlin.svg" width="88" alt=""></a></td>
<td><strong><a href="https://github.com/y-zahidi/travaux-pratiques">travaux-pratiques</a></strong><br>13 Kotlin and Android exercises.<br><sub>Kotlin · Android XML</sub></td>
</tr>
</table>

<sub>Several projects are portfolio showcases: they publish the architecture, screenshots, and selected code, while the full source stays private.</sub>

## How a tile gets set

<p align="center"><img src="assets/zellige/loop.svg" width="560" alt="A six-step loop: Instrument, Model, Validate, Observe, Decide, Harden, then back to the start."></p>

I measure what a system can see, test it in a lab, fix what it missed, and test it again.

## Behind the pattern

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

## One tile is missing

<a href="https://www.linkedin.com/in/yassir-zahidi/"><img src="assets/zellige/last-tile.svg" width="100%" alt="A finished mosaic with one empty space, and a gold tile dropping into it."></a>

If your security team has a gap this shape, [message me on LinkedIn](https://www.linkedin.com/in/yassir-zahidi/).
