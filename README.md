<a href="https://y-zahidi.github.io"><picture><source media="(max-width: 600px)" srcset="assets/line/hero-mobile.svg"><img src="assets/line/hero.svg" width="100%" alt="Yassir Zahidi, computer engineering student in Rabat, specialised in cybersecurity. One white line draws a world map, with Rabat marked in yellow."></picture></a>

I write detection rules, attack my own lab, and fix what the rules missed. I study computer engineering at ISMAGI in Rabat, Morocco.

**I am looking for a security engineering internship:** remote, in Europe, or in Morocco.

**[See my website](https://y-zahidi.github.io)** · [LinkedIn](https://www.linkedin.com/in/yassir-zahidi/) · [Email](mailto:yassirzahidi8@gmail.com)

## Six ways in, all watched

These are the Wazuh rules I published. Each one links to its playbook: what to check, and when to escalate.

| Attack | What the rule sees | Rule |
|:--|:--|:--|
| [SSH brute force](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100100--ssh-brute-force-t1110001) | Passwords guessed for usernames that do not exist | `100100` |
| [Attack on a real account](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100100--ssh-brute-force-t1110001) | The same guessing, but the account exists | `100105` |
| [Suspicious PowerShell](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100101--suspicious-powershell-t1059001) | A script that downloads or decodes hidden code | `100101` |
| [Port scan](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100102--port-scan-from-a-single-source-t1046) | One machine knocking on many doors | `100102` |
| [Protected file changed](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100103--file-integrity-violation-in-protected-paths-t1565001) | A system file changing when nobody planned it | `100103` |
| [Web shell upload](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md#100104--probable-web-shell-upload-t1505003) | A script landing in an uploads folder | `100104` |

The rules are [tested automatically](https://github.com/y-zahidi/home-lab-siem/actions) on every change.

## Your turn: read this alert

You are on shift. Rule `100100` fires, level 10.

```text
Failed password for invalid user admin from 203.0.113.42 port 51234 ssh2
SSH brute-force attempt: 5+ failed logins from 203.0.113.42 in 60s
```

What do you do first?

<details>
<summary><strong>A.</strong> Block the address and close the ticket</summary>
<br>

**Too early.** Blocking may be right, but you closed the ticket without knowing whether they already got in. Try another.

</details>

<details>
<summary><strong>B.</strong> Look for a successful login from the same address</summary>
<br>

**Good.** Failed logins are noise. A success from the same address in the next 30 minutes is the real signal.

You find one, on a service account. Now what?

<details>
<summary>Keep watching for another hour</summary>
<br>

**Too slow.** They have a valid account, and every minute helps them.

</details>

<details>
<summary>Escalate immediately</summary>
<br>

**Caught.** A login that works after a brute force means a valid account is in the wrong hands (`T1078`). A service account is reason enough to escalate. This is my real playbook: [read them all](https://github.com/y-zahidi/home-lab-siem/blob/main/docs/detections.md).

</details>

</details>

<details>
<summary><strong>C.</strong> Mute the rule, SSH is always noisy</summary>
<br>

**Now nobody is watching.** Tune a noisy rule before you turn it off. Try another.

</details>

## How I work

<picture><source media="(max-width: 600px)" srcset="assets/line/method-mobile.svg"><img src="assets/line/method.svg" width="100%" alt="One line that becomes a laptop, a lock, an eye, a shield and a circular arrow: build, attack, watch, fix, repeat."></picture>

## Security work

- **[home-lab-siem](https://github.com/y-zahidi/home-lab-siem)**: a complete monitoring lab that starts with Docker, with Wazuh, Suricata and the six rules above
- **[DECEPTR-UNIFIED](https://github.com/y-zahidi/DECEPTR-UNIFIED)**: a platform design that links decoys, threat intelligence and forensics
- **[plsql-siem-database](https://github.com/y-zahidi/plsql-siem-database)**: security events in a database, with chained audit records that show tampering
- **[ctf-writeups](https://github.com/y-zahidi/ctf-writeups)**: Hack The Box Lame and TryHackMe Blue, seen from the defender's side too
- **[pentest-cheatsheet](https://github.com/y-zahidi/pentest-cheatsheet)**: seven reference files for authorised testing
- **[Sigma converter](https://y-zahidi.github.io/#playground)**: write a rule once, get it for Wazuh, Splunk, Sentinel and Suricata, in your browser

## Software and data

- **[HTMLCamp](https://github.com/y-zahidi/HTMLCamp)**: learn web development with a code editor in the browser ([try it](https://htmlcamp.free.nf))
- **[Rabat Cultural Website](https://github.com/y-zahidi/Rabat-Cultural-Website)**: a tourism site for Rabat, on a custom WordPress theme ([try it](https://rabatculture.lovestoblog.com))
- **[eduflow-lms](https://github.com/y-zahidi/eduflow-lms)**: a learning platform with roles, notifications and tests, in ASP.NET Core
- **[FacturationPro](https://github.com/y-zahidi/FacturationPro-Enterprise)**: a Windows billing and inventory application, in C++
- **[water-stress-morocco-analytics](https://github.com/y-zahidi/water-stress-morocco-analytics)**: a data warehouse and dashboards, on synthetic data
- **[travaux-pratiques](https://github.com/y-zahidi/travaux-pratiques)**: 13 Kotlin and Android exercises

<sub>Several projects are showcases: they publish the architecture, screenshots and selected code, while the full source stays private.</sub>

## Experience and skills

- **Cybersecurity intern at a ministry, May 2024:** built a monitoring test setup in one month with Wazuh, Suricata, Sysmon, MISP and FortiGate
- **ALTEN:** handled N1/N2 support tickets
- **Diploma:** Specialized Technician in Cybersecurity
- **Certifications include** Fortinet NSE 1 to 3, ICSI CNSS, EC-Council Network Defense Essentials, Google IT Support and Linux Essentials
- **Languages:** Arabic, French (DELF B2) and English

| Area | Tools |
|:--|:--|
| **Detection** | Wazuh, Suricata, Sysmon, MISP, Sigma, MITRE ATT&CK |
| **Testing** | Nmap, Burp Suite, Metasploit, BloodHound, Nessus |
| **Systems and network** | Linux, Windows Server, FortiGate, Docker |
| **Development** | Python, Bash, SQL, PHP, JavaScript, C++, C#, Kotlin |
