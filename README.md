# Hi, I'm Aseel Alqoud | اصيل القعود 👋

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=2E9EF7&center=true&vCenter=true&width=560&lines=Cybersecurity+Analyst;Cloud+Security+%7C+AWS;SOC+%26+SIEM+Monitoring;Penetration+Testing;Security+Automation+%26+AI+Agents)](https://git.io/typing-svg)

**Security+ • eJPT • Cybersecurity B.S., Gannon University (Cum Laude)**

</div>

<p align="center">
  <a href="mailto:aseel.g215@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/aseel-yg"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/hpppm/revclear"><img src="https://img.shields.io/badge/RevClear-Source%20Code-brightgreen?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://revclear.tech"><img src="https://img.shields.io/badge/RevClear-Live%20Demo-2E9EF7?style=for-the-badge&logo=cloudflare&logoColor=white" /></a>
</p>

---

## 🎓 About Me

Cybersecurity graduate with hands-on experience in **penetration testing, SIEM monitoring, cloud security, and security automation**. I hold **CompTIA Security+** and **eJPT**, and I've implemented AWS security controls, run vulnerability assessments, and worked through incident response using NIST phases.

**I'm looking for an entry-level Cybersecurity Analyst, SOC Analyst, or Cloud Security role.**

- 🎓 **B.S. Cybersecurity**, Gannon University, Erie, PA (Jan 2022 – May 2026), GPA 3.5, Cum Laude
- 🛡️ Cyber Defense Club member • Saudi Student Association Treasurer
- 🗣️ Arabic (native) • English (fluent) • Spanish (intermediate)

---

## 🏆 Certifications

<div align="center">

### ✅ Earned
![CompTIA Security+](https://img.shields.io/badge/CompTIA-Security%2B%20(Jun%202025)-FF0000?style=for-the-badge&logo=comptia&logoColor=white)
![eJPT](https://img.shields.io/badge/INE-eJPT%20(Jul%202025)-4B275F?style=for-the-badge&logo=hackaday&logoColor=white)

### 🎯 In Progress
![CRTA](https://img.shields.io/badge/Pentester%20Academy-CRTA-orange?style=for-the-badge&logo=security&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Certified%20AI%20Practitioner-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

</div>

---

## 🚀 Featured Projects

### 🏥 [RevClear](https://github.com/hpppm/revclear): AI-Powered Medical Billing System (Senior Capstone, Aug 2025 – May 2026)

![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=flat-square)
![Repo](https://img.shields.io/badge/Repo-Public-brightgreen?style=flat-square&logo=github)
![HIPAA](https://img.shields.io/badge/HIPAA-Aligned-red?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)

Was Live at **[revclear.tech](https://revclear.tech)**, with the **[source code public on GitHub](https://github.com/hpppm/revclear)**. It automates the clinical billing pipeline end to end: audio recording → SOAP note → ICD-10/CPT code matching → EDI 837 claim file. I **led the security architecture and AWS infrastructure**.

**Key security implementations (HIPAA-aligned)**

| Area | Implementation |
|------|---------------|
| Encryption | AES-256-GCM for PHI, AWS KMS, RDS encrypted at rest with SSL enforced |
| Authentication | AWS Cognito with mandatory TOTP MFA, httpOnly JWT cookies, JTI replay protection |
| Audit Logging | CloudTrail + application audit logging (HIPAA §164.312(b)), 100+ PHI keys masked |
| Data Isolation | Every query enforces both `organization_id` AND `clinician_id` |
| Storage | S3 with KMS-only upload policy, presigned URLs, blocked public access |
| Threat Detection | Brute force, SQL/XSS pattern blocking, 404-scan detection → 15-min IP block |
| Edge / Deploy | Railway behind Cloudflare WAF, DNS proxying, and DDoS protection |
| CI/CD Security | GitHub Actions: `npm audit`, `tsc`, Jest, Semgrep SAST on every PR |
| Error Handling | Secure, non-leaking error responses; Zod validation at every boundary |

### 🔎 [Wazuh SOC Homelab](https://github.com/hpppm/wazuh-soc-homelab-) (Personal Lab, Dec 2026)

![Wazuh](https://img.shields.io/badge/Wazuh-5.0-005571?style=flat-square)
![Ubuntu](https://img.shields.io/badge/Ubuntu%20Server-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)

- Deployed a **Wazuh SIEM** on Ubuntu Server in VirtualBox and enrolled a Windows endpoint
- Generated and investigated failed logon and local account creation and deletion events
- Wrote investigation notes and documented setup problems and fixes

### 🛡️ Fullsoft Cybersecurity Series (Academic Project, Jan – May 2025)

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Nessus](https://img.shields.io/badge/Nessus-00C1DE?style=flat-square&logo=tenable&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white)

- Malware analysis and system hardening with **Nessus** and **Metasploit**
- Built **Splunk SIEM** workflows for endpoint monitoring and alerting
- Mapped every finding to **NIST incident response phases** and wrote formal security reports


---

## 🛠️ Skills & Technologies

<details open>
<summary><b>🔐 Security Operations</b></summary>
<br>

![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burp-suite&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0078D4?style=flat-square&logo=nmap&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-000000?style=flat-square&logo=owasp&logoColor=white)
![Nessus](https://img.shields.io/badge/Nessus-00C1DE?style=flat-square&logo=tenable&logoColor=white)
![Kali](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Semgrep](https://img.shields.io/badge/Semgrep-1B2A33?style=flat-square&logo=semgrep&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square)

- Web app penetration testing: SQLi, XSS, CSRF, auth bypass, JWT abuse
- Bug bounty, OSINT, API attack surface enumeration (Arjun, Burp Suite)
- SIEM monitoring and alerting, vulnerability assessment, threat modeling
- SAST in CI with Semgrep (TypeScript, Node.js, JWT, SQL injection, secrets patterns)

</details>

<details open>
<summary><b>☁️ Cloud & Systems</b></summary>
<br>

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0089D6?style=flat-square&logo=microsoft-azure&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows%20Server-0078D6?style=flat-square&logo=windows&logoColor=white)

- **AWS**: S3, RDS, Cognito, KMS, CloudTrail, IAM, CloudWatch
- **Cloudflare**: WAF rules, DDoS protection, SSL/TLS Full mode, DNS proxying
- **Azure**: NSGs, virtual networks, firewalls, load balancing, Application Gateway, Traffic Manager, Network Watcher, VM scale sets, Bastion
- Linux and Windows Server administration and hardening; Terraform (basic)

</details>

<details open>
<summary><b>💻 Development & Automation</b></summary>
<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

- Python, TypeScript, Express, Bash, PowerShell, SQL, Git
- AI agent development with Ollama and local LLMs
- Parameterized SQL, Zod validation, API rate limiting, and middleware design

</details>

<details open>
<summary><b>📋 GRC & Compliance</b></summary>
<br>

- **HIPAA-aligned engineering**: audit logging, PHI encryption, BAA-covered transcription, tenant isolation
- **Incident response** mapped to NIST phases; formal security reporting
- NIST and ISO 27001 concepts, risk assessment, security policy fundamentals
- Session security: httpOnly cookies only (never localStorage), JTI replay protection, mandatory MFA

</details>

---

## 💼 Experience

**Student Knight Watch Dispatcher**, Police & Safety Dept, Gannon University (Aug 2023 – Mar 2024)
- Dispatched emergency and non-emergency calls across a 100+ city block campus using multi-channel radio systems
- Monitored CCTV, intrusion alarm panels, and blue-light call boxes
- Logged incidents in digital records systems and coordinated officer responses under time pressure

---

## 🔬 Lab Projects

### 🤖 [Agent Skills Design Lab](https://github.com/hpppm/lab-agent-skills-design)
AI agents for security automation, from instruction engineering to workflow optimization.

### ☁️ [Azure Network Security Lab](https://github.com/hpppm/lab-azure-network-security)
Hands-on Azure security: NSGs, virtual networks, firewalls, and cloud-native controls.

### 🌐 [Azure Application Gateway Lab](https://github.com/hpppm/lab-azure-application-gateway)
Layer 7 load balancing with URL path-based routing to separate image and video backend pools.

### 🌍 [Azure Traffic Manager Lab](https://github.com/hpppm/lab-azure-traffic-manager)
DNS-based global routing between web apps in two regions, built with Azure CLI.

### ⚖️ [Azure Cross-Region Load Balancer Lab](https://github.com/hpppm/lab-azure-cross-region-load-balancer)
Regional load balancers with backend pools, health probes, and rules for web servers in East US 2 and West US 3.

### 🔍 [Azure Network Watcher Lab](https://github.com/hpppm/lab-azure-network-watcher)
Network troubleshooting with IP flow verify and Connection Monitor, tracing allowed and denied traffic to NSG rules.

### 🖥️ [Azure VM Scale Set Lab](https://github.com/hpppm/lab-azure-vmss)
Linux scale sets managed with Azure CLI and accessed securely through Azure Bastion.

---

## 🎯 Currently Focused On

```python
current_focus = {
    "certifications": ["CRTA", "AWS Certified AI Practitioner"],
    "soc_and_siem": ["Wazuh homelab", "Splunk detections", "Incident response (NIST)"],
    "pentesting": ["Web app security", "CTFs", "JWT abuse", "API enumeration"],
    "cloud_security": ["AWS security services", "Cloudflare WAF", "Terraform"],
}
```

---

## 📫 Let's Connect

Open to **Cybersecurity Analyst, SOC Analyst, and Cloud Security** roles.

<p align="center">
  <a href="mailto:aseel.g215@gmail.com">📧 Email</a> •
  <a href="https://www.linkedin.com/in/aseel-yg">💼 LinkedIn</a> •
  <a href="https://github.com/hpppm/revclear">🏥 RevClear</a> •
  <a href="https://github.com/hpppm">🐙 GitHub</a>
</p>

<div align="center">
  <i>"Security is not a product, but a process." - Bruce Schneier</i>
</div>
