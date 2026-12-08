# Week 2 — Footprinting & Network Scanning
**Networkwalks Cybersecurity Internship | Batch B084 | Fuad Ahmed**  
Date: 8 December 2026

## Scope and modules
- W2-PM1: six assigned footprinting tools on the designated training domain.
- W2-PM5: host discovery on my own VMware VMnet8 subnet.
- W2-PM-FINAL: detailed report covering both modules.

Testing was limited to the assigned exercises and my own lab. No exploitation or vulnerability validation was performed. Public evidence redacts cookie values, verification tokens and unrelated device identifiers. The online Zenmap practice questions are a separate submission step.

## Final report
- [Penetration testing report (PDF)](report/Fuad_Ahmed_Week2_Penetration_Testing_Report.pdf)
- [Editable report (DOCX)](report/Fuad_Ahmed_Week2_Penetration_Testing_Report.docx)

## W2-PM1 — Footprinting evidence
| Task | Result | Output |
|---|---|---|
| whois | Domain registration information obtained | [Text log](PM1/outputs/PM1-01-whois.txt) · [Screenshot](PM1/screenshots/PM1-01-whois.png) |
| whatweb | Technology fingerprints and HTTP redirect observed | [Text log](PM1/outputs/PM1-02-whatweb.txt) · [Screenshot](PM1/screenshots/PM1-02-whatweb.png) |
| nslookup | Domain resolution successful | [Text log](PM1/outputs/PM1-03-nslookup.txt) · [Screenshot](PM1/screenshots/PM1-03-nslookup.png) |
| curl | HTTP 200 response headers captured | [Text log](PM1/outputs/PM1-04-curl.txt) · [Screenshot](PM1/screenshots/PM1-04-curl.png) |
| wafw00f | ModSecurity fingerprint reported | [Text log](PM1/outputs/PM1-05-wafw00f.txt) · [Screenshot](PM1/screenshots/PM1-05-wafw00f.png) |
| dnsrecon | Enumeration completed; DNS warnings require validation | [Text log](PM1/outputs/PM1-06-dnsrecon.txt) · [Screenshot](PM1/screenshots/PM1-06-dnsrecon.png) |

### Troubleshooting
DNSRecon initially displayed results but the text file was empty. Combining standard error and standard output before piping to `tee` fixed the logging problem. The original screenshot and repeat-run log have different timestamps.

## W2-PM5 — Network discovery
`nmap -sn 10.0.0.0/24` (own virtual lab only)

| Host | IPv4 | MAC |
|---|---|---|
| Windows VMnet8 | 10.0.0.1 | 00:50:56:C0:00:08 |
| Kali Linux | 10.0.0.2 | 00:0C:29:5A:AD:BE |

256 addresses scanned; 2 hosts up; 3.73 seconds. No port scan was performed.

- [PM5-01-zenmap-installed](PM5/screenshots/PM5-01-zenmap-installed.png)
- [PM5-02-local-ip](PM5/screenshots/PM5-02-local-ip.png)
- [PM5-03-ping-scan](PM5/screenshots/PM5-03-ping-scan.png)
- [PM5-04-mac-address](PM5/screenshots/PM5-04-mac-address.png)
- [PM5-05-topology](PM5/screenshots/PM5-05-topology.png)

![Zenmap topology](PM5/screenshots/PM5-05-topology.png)

[Original topology PDF](PM5/PM5-Network-Topology.pdf)

## Learning outcomes
Evidence collection, DNS and HTTP observations, virtual network discovery, responsible reporting, and troubleshooting. Observations are not confirmed vulnerabilities.

## Zenmap Network Scanning Practice Lab

Successfully completed the official Networkwalks Zenmap Network Scanning Practice Lab on 8 December 2026, achieving a score of **100%**.

![Zenmap Practice Lab Result](PM5/screenshots/PM5-06-practice-lab-result.png)
