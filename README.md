# Abdelghafour Kaaious

**Cyber Security Enthusiast** · Networking · Linux · Security Monitoring (SIEM)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdelghafour-kaaious-302982372)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=red)](https://tryhackme.com)

---

### 🧭 About Me

- 🔐 Engineering student focused on **Cyber Security**, currently progressing through **TryHackMe**'s learning paths
- ✅ Completed **Pre Security** (Certified SEC0) — now working through **Cyber Security 101**
- 🛡️ Hands-on experience designing a **SIEM monitoring solution** during an engineering internship
- 🐧 Comfortable with **Linux** and **Windows Server** environments
- 🌐 Solid foundation in **Networking** — OSI/TCP-IP models, routing, DNS, subnetting, protocols
- 📍 Based in Morocco — Computer & Network Engineering (EMSI)

---

### 🛠️ Skills & Tools

**Security & Monitoring**

![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=for-the-badge&logo=wazuh&logoColor=white)
![SIEM](https://img.shields.io/badge/SIEM-1E293B?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-black?style=for-the-badge&logo=nmap&logoColor=white)
![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?style=for-the-badge)
![Shodan](https://img.shields.io/badge/Shodan-F00000?style=for-the-badge)

**Networking**

![TCP/IP](https://img.shields.io/badge/TCP%2FIP-00599C?style=for-the-badge&logo=cisco&logoColor=white)
![DNS](https://img.shields.io/badge/DNS-003545?style=for-the-badge)
![Firewalls](https://img.shields.io/badge/Firewalls-C1272D?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN%20%2F%20IPSec-00599C?style=for-the-badge)

**Systems & Infrastructure**

![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Scripting & Tools**

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

### 🚀 Featured Project

#### 🛡️ Wazuh SIEM — Security Monitoring & USB Device Detection
**Engineering internship project — Office Chérifien des Phosphates (OCP), 2026**

Designed and implemented a security monitoring and incident detection prototype based on the open-source **Wazuh** platform, addressing the need to centralize and detect several categories of Windows security events.

**What it does:**
- 🔌 **USB Monitoring** — detects USB device connections in real time via a custom PowerShell agent
- 🦠 **USB Threat Detection** — triggers a **Microsoft Defender** scan on every new device and converts the result into a Wazuh event (validated using the industry-standard **EICAR** test file)
- 🔑 **Failed Login Monitoring** — tracks failed authentication attempts via Windows Security Events
- 👤 **User Account Monitoring** — supervises account lifecycle events (Create / Enable / Disable / Delete)
- 📊 **SOC Dashboard** — custom Wazuh dashboard with widgets for alert severity, authentication timeline, top triggered rules, and USB activity

**Architecture & stack:**
`Wazuh (Manager · Indexer · Dashboard)` · `Docker / Docker Compose` · `PowerShell` · `Windows Event Logs` · `Microsoft Defender` · `Kali Linux` · `VMware`

The Windows endpoint runs the Wazuh agent alongside a PowerShell USB monitoring script; the Wazuh platform is containerized via Docker Compose. Custom detection rules were written in XML to translate raw events into actionable security alerts, and end-to-end testing validated each monitored scenario.

> 📄 Full technical report (architecture, UML diagrams, detection rules, dashboard screenshots) available on request.

---

### 🎯 Currently Learning

```
Pre Security          [██████████████████████████] 100% ✅
Cyber Security 101     [██████████░░░░░░░░░░░░░░░░]  in progress
```

---

📫 **Let's connect:** [LinkedIn](https://www.linkedin.com/in/abdelghafour-kaaious-302982372)
