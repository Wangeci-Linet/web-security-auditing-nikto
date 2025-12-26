# Lab: Web Vulnerability Scanning with Nikto

## Objective
The objective of this lab was to utilize the Nikto vulnerability scanner to identify security weaknesses in web servers, including missing security headers, outdated software versions and specific CVE-documented vulnerabilities.

## Tools & Resources
* **Kali Linux:** Offensive security platform used for the lab environment.
* **Nikto:** Command-line vulnerability scanner used for web server analysis.
* **MousePad:** Text editor used to create the target IP list file (`Ip_list.txt`).
* **Firefox:** Browser used for verifying web services and researching remediation measures.
* **NVD (National Vulnerability Database):** Reference source for researching CVE-1999-0678 and CVE-2003-1418.

## Key Commands used
| Action | Command | Description|
| :--- | :--- | :--- |
| **View Help** | `nikto --help` | Display command options and usage |
| **SQLi Tuning** | `nikto -h [target] -Tuning 9` | Specifically scan for SQL injection vulnerabilities |
| **List Scan** | `nikto -h IP_list.txt` | Scan multiple targets defined in a text file |
| **SSL Scan** | `nikto -h [target] -ssl` | Scan HTTPS-enabled domains on port 443 |
| **Export CSV** | `nikto -h [target] -o [file] -Format csv` | Save results in a comma-separated format |

---

## Lab Execution & Screenshots

### 1. Basic Scan on Public Target
I performed a scan on `scanme.nmap.org`. This identified an outdated Apache/2.4.7 server and missing anti-clickjacking headers.

![Scanme Results](./screenshots/01-scanme-results.png)

### 2. Multi-Target Automation
I created `IP_list.txt` containing internal network addresses (10.6.6.11, 10.6.6.13, 10.6.6.14, 10.6.6.23 and 172.17.0.2).

![Target List Setup](./screenshots/02-ip-list-setup.png)
![Multi-Target Execution](./screenshots/03-multi-scan-terminal.png)

### 3. Vulnerability Investigation
For host `172.17.0.2`, Nikto identified two specific critical vulnerabilities:
* **CVE-1999-0678:** Default Apache settings allowingremote reading of documentation.
* **CVE-2003-1418** Information leakage through ETag headers and MIME boundaries.

---

## Findings & Remediation
* **MIME Sniffing Vulnerability:** The missing `X-Content-Type-Options` header can allow a browser to guess and render content incorrectly. **Remediation:** Add `X-Content-Type-Options: nosniff` to the server header configuration.
* **Information Disclosure (CVE-2003-1418):** Sensitive information is leaked through server headers. **Remediation:** Apply the existing source code patch to the server.

## Final Report Generation
The results were exported into a CSV format for data analysis and an HTML format for professional review.

![Final CSV Export Verification](./screenshots/05-csv-export-view.png)
