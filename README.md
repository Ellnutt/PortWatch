# ⬡ PortWatch — CVE Intelligence Tool

> Red & Blue team port vulnerability reference for authorised security professionals.

![PortWatch Screenshot](https://img.shields.io/badge/ports-49%2B-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![Platform](https://img.shields.io/badge/platform-Kali%20%7C%20Linux%20%7C%20Windows%20%7C%20macOS-lightgrey) ![No Dependencies](https://img.shields.io/badge/dependencies-none-success)

---

## What Is It?

PortWatch is a **single-file, offline-capable** CVE intelligence tool designed for penetration testers and blue team defenders. Enter the open ports discovered during a network scan and instantly get:

- 🔴 **Red Team** — exploitation techniques, Metasploit modules, step-by-step attack methods, and tools
- 🛡️ **Blue Team** — detection rules, hardening steps, and incident response guidance
- 📋 **CVE references** — linked directly to NVD for each port/service
- ⚠️ **Severity ratings** — CRITICAL / HIGH / MEDIUM / LOW

No internet required after loading. No server. No dependencies. One `.html` file.

---

## Ports Covered (49+)

| Port | Service | Severity |
|------|---------|----------|
| 21 | FTP | CRITICAL |
| 22 | SSH | MEDIUM |
| 23 | Telnet | CRITICAL |
| 25 | SMTP | HIGH |
| 53 | DNS | MEDIUM |
| 69 | TFTP | HIGH |
| 79 | Finger | MEDIUM |
| 80 | HTTP | HIGH |
| 110 | POP3 | HIGH |
| 111 | RPC Portmapper | HIGH |
| 135 | MS-RPC | HIGH |
| 139 | NetBIOS | HIGH |
| 143 | IMAP | MEDIUM |
| 161 | SNMP | HIGH |
| 389 | LDAP | HIGH |
| 443 | HTTPS | MEDIUM |
| 445 | SMB | CRITICAL |
| 512 | rexec | CRITICAL |
| 513 | rlogin | CRITICAL |
| 514 | RSH / Syslog | HIGH |
| 554 | RTSP / IP Cameras | MEDIUM |
| 623 | IPMI / BMC | CRITICAL |
| 631 | CUPS / IPP | MEDIUM |
| 873 | rsync | HIGH |
| 902 | VMware ESXi | CRITICAL |
| 993 | IMAPS | LOW |
| 995 | POP3S | LOW |
| 1080 | SOCKS Proxy | HIGH |
| 1194 | OpenVPN | MEDIUM |
| 1433 | MSSQL | HIGH |
| 1521 | Oracle DB | HIGH |
| 2049 | NFS | HIGH |
| 2181 | ZooKeeper | HIGH |
| 2375 | Docker API | CRITICAL |
| 3000 | Grafana / Dev Server | HIGH |
| 3306 | MySQL | HIGH |
| 3389 | RDP | CRITICAL |
| 4443 | Alt HTTPS / C2 | HIGH |
| 4444 | Metasploit / Backdoor | CRITICAL |
| 5000 | Docker Registry | HIGH |
| 5432 | PostgreSQL | HIGH |
| 5601 | Kibana | HIGH |
| 5900 | VNC | CRITICAL |
| 6000 | X11 | CRITICAL |
| 6379 | Redis | CRITICAL |
| 6443 | Kubernetes API | CRITICAL |
| 7001 | WebLogic | CRITICAL |
| 8080 | HTTP-Alt / App Servers | HIGH |
| 8161 | ActiveMQ | CRITICAL |
| 8888 | Jupyter Notebook | CRITICAL |
| 9200 | Elasticsearch | CRITICAL |
| 10000 | Webmin | CRITICAL |
| 27017 | MongoDB | CRITICAL |

---

## Quick Start

### Option 1 — Open directly in browser
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/portwatch.git
cd portwatch

# Open in browser (Linux/Kali)
firefox index.html
xdg-open index.html

# macOS
open index.html

# Windows
start index.html
```

### Option 2 — Serve on your local network
```bash
# Python (built-in, no install needed)
python3 -m http.server 8080

# Then browse to:
# http://localhost:8080
# http://<your-ip>:8080  (accessible to other machines on your network)
```

### Option 3 — Host on GitHub Pages (free)
1. Fork this repo
2. Go to **Settings → Pages**
3. Set source to **Deploy from branch → main → / (root)**
4. Access at `https://YOUR_USERNAME.github.io/portwatch`

---

## Usage

1. Enter one or more open port numbers from your scan (comma or space separated)
2. Click **+ ADD** or press **Enter**
3. Add as many ports as needed — they appear as tags
4. Click **▶ RUN ANALYSIS**
5. Each result shows severity, CVEs, and two tabs:
   - **⚔ RED TEAM** — how an attacker would exploit this
   - **🛡 BLUE TEAM** — how to detect, harden, and respond

CVE numbers are clickable and link directly to NVD.

---

## Deployment on Kali Linux

```bash
# Install to a convenient location
sudo mkdir -p /opt/portwatch
sudo cp index.html /opt/portwatch/
sudo chmod 644 /opt/portwatch/index.html

# Create a quick-launch alias
echo "alias portwatch='firefox /opt/portwatch/index.html'" >> ~/.bashrc
source ~/.bashrc

# Launch
portwatch
```

---

## File Structure

```
portwatch/
├── index.html      # The entire tool — HTML, CSS, and JS in one file
├── README.md       # This file
└── LICENSE         # MIT License
```

The tool is intentionally a single file with no build process, no npm, no frameworks — just open and use.

---

## Contributing

Pull requests welcome. To add a new port:

1. Open `index.html`
2. Find the `const DB = {` section in the JavaScript
3. Add a new entry following the existing pattern:

```javascript
PORT_NUMBER:{
  service:"Service Name",
  severity:"CRITICAL|HIGH|MEDIUM|LOW",
  cves:["CVE-XXXX-XXXXX"],
  summary:"Brief description of the vulnerability surface.",
  red:{
    exploit:"Step-by-step exploitation technique",
    tools:"Tools used",
    impact:"What an attacker gains"
  },
  blue:{
    detect:"How to detect exploitation attempts",
    harden:"Hardening configuration steps",
    mitigate:"Incident response if already compromised"
  }
}
```

4. Submit a PR with the new port and a brief description

---

## ⚠️ Legal Disclaimer

This tool is intended **solely for use on systems you own or have explicit written authorisation to test**.

Unauthorised access to computer systems is a criminal offence under:
- **UK** — Computer Misuse Act 1990
- **US** — Computer Fraud and Abuse Act (CFAA)
- **EU** — Directive on Attacks Against Information Systems (2013/40/EU)
- And equivalent legislation in all other jurisdictions

The authors accept no liability for misuse. Use responsibly and legally.

---

## License

MIT — see [LICENSE](LICENSE)
