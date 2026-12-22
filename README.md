[![Mihael Baazov — Independent Security Researcher · BIZU Cyber Force](assets/bizu-cover.png)](https://agent1b.github.io/)

[Website](https://agent1b.github.io/) · [Articles](https://agent1b.github.io/#articles) · [Projects](https://agent1b.github.io/#projects) · [LinkedIn](https://www.linkedin.com/in/michael-baazov-63571b3b6/) · [Email](mailto:michbz@proton.me)

I’m Mihael Baazov, an independent security researcher in Israel. I run my own business, **MDDF**, and I’m part of **BIZU Cyber Force**, a group of independent security researchers.

When I test a patch in my lab, I like to go back through the logs and see what I could have spotted before the fix. If I can pick out a pattern, I write a Sigma rule for it.

## Microsoft CVE acknowledgements

| Microsoft advisory | Component | Published |
| --- | --- | --- |
| [CVE-2026-44815](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-44815) | Windows DHCP Client | Jun 9, 2026 |
| [CVE-2026-69346](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-69346) | Windows Print Spooler Components | Sep 8, 2026 |

<details>
<summary>A note on the two spellings of my name</summary>

Microsoft lists me as Mihael on the first advisory and Michael on the second. Both credits are mine. The second links to [my LinkedIn profile](https://www.linkedin.com/in/michael-baazov-63571b3b6/).

</details>

## Research articles

These are my independent analyses of publicly disclosed vulnerabilities.

- [CopyFail — Reproducing a nine-year Linux kernel bug](https://agent1b.github.io/2026/05/11/copyfail-cve-2026-31431.html) · CVE-2026-31431
- [A deep dive into a Windows Print Spooler heap overflow](https://agent1b.github.io/2026/05/01/cve-2026-23669.html) · CVE-2026-23669

## Selected projects

**[SOC Detection Lab](https://github.com/Agent1b/SOC-Detection-Lab)**<br>
I traced most of the alerts on my idle Wazuh server to container health checks. The write-up includes the counts and a Python script to check the math.

**[Detection Engineering](https://github.com/Agent1b/extrasploit-c2-detection-research)**  
A Sigma rule for Windows Run and RunOnce entries, with six synthetic Sysmon events you can use to test it.

**[Home Security Lab](https://github.com/Agent1b/Home-Security-Lab)**  
How I filter DNS with Pi-hole, check sign-ins on Ubuntu and restore files from Nextcloud.

**[Metatron](https://agent1b.github.io/projects/metatron-project/)**  
A computer vision project that brings camera feeds, event recordings and drone controls into one dashboard.

## Coordinated disclosure

I test on systems I own or have explicit permission to assess. I report findings to the affected vendors and coordinate disclosure before publishing technical details.

<details>
<summary>Tools, languages and training</summary>

| Area | Tools and languages |
| --- | --- |
| Systems | Windows, Linux, VMware, VirtualBox |
| Programming | Python, C, C#, Assembly, JavaScript, Bash |
| Analysis | Wireshark, Burp Suite, Nmap, Sysmon |
| Detection | Sigma, MITRE ATT&CK, IOC analysis |
| Development | Git, GitHub |

- **Certified Hands-on Cyber Security Specialist + Linux** — KERNELiOS, 506 hours, 2026
- **Cisco CCNA** — In progress

</details>
